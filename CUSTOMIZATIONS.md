# Mastodon Sora 改造说明

本文记录本仓库相对上游 Mastodon v5.0.0 的改动，以及在升级 Mastodon 时重放改造的注意事项。目的是把“改了什么”和“如何迁移”集中保存，避免升级时直接覆盖上游文件而丢失定制。

## 项目结构与基线

本仓库不是 Mastodon 完整源码，而是一个源码覆盖层：

1. GitLab CI 下载 `.gitlab-ci.yml` 中指定的 Mastodon 上游版本压缩包。
2. 将 `src/` 下的内容复制到上游源码根目录；例如 `src/app/models/media_attachment.rb` 覆盖上游的 `app/models/media_attachment.rb`。
3. 将覆盖后的源码打包并构建 Docker 镜像。

5.0.0 已移除旧撰写容器：字数计数器与发布校验分别读取实例配置，缺失时均回退到 20,000。品牌图标与字标使用直接绘制的 SVG，不再通过 `symbol/use` 引用；媒体模型保留上游对 HEIC/HEIF/AVIF 的临时禁用。

当前上游版本为 **v5.0.0**。`src/` 下的文件大多是完整文件副本，而非独立补丁；升级时应将下面列出的定制逐项合并到新版本对应文件中，不要盲目将旧副本覆盖到新源码上，否则可能丢掉上游修复和新功能。

## 改造清单

### 1. 中文搜索与索引

涉及文件：

- `src/app/chewy/accounts_index.rb`
- `src/app/chewy/public_statuses_index.rb`
- `src/app/chewy/statuses_index.rb`
- `src/app/chewy/tags_index.rb`

改动内容：

- 账号索引的 `natural`、`verbatim` 分析器将 tokenizer 从 `standard` 改为 `ik_max_word`，改善中文账号名称、用户名及可搜索文本的分词。
- 公开状态与状态索引的 `content` 分析器改用 `ik_max_word`，并增加 `stconvert` 字符过滤器，将繁体中文转换为简体中文（`convert_type: 't2s'`、`keep_both: false`）。URL/邮件等 `verbatim` 分析器没有改成该中文分析器。
- 标签索引增加同样的繁转简过滤；`content` 分析器改用 `ik_max_word`，`edge_ngram` 分析器也应用繁转简过滤。
- 标签前缀字段的 `search_analyzer` 从 `content` 改为 `edge_ngram`，使查询端与前缀索引使用一致的 n-gram 分词。
- 标签索引移除了 `word_delimiter_graph`。历史上该过滤器曾导致 Sidekiq 导入 `TagsIndex` 时发生索引错误（`Index errors`）。

部署/升级注意：

- Elasticsearch 必须提供 `ik_max_word` tokenizer 和 `stconvert` 字符过滤器；安装的插件须与实际 Elasticsearch 版本兼容。
- 索引分析器设置变化后，应检查现有索引的映射/设置，并按当前 Chewy 运维方式重建或全量重索引账号、状态、公开状态和标签索引。仅部署 Ruby 文件不会自动改变已创建索引的分析器。
- 验证中文简繁查询、状态内容检索、账号检索、标签检索和标签前缀建议；同时检查 Sidekiq 索引导入日志。

### 2. 状态字数上限

涉及文件：

- `src/app/validators/status_length_validator.rb`
- `src/app/javascript/mastodon/features/compose/components/selectors.ts`
- `src/app/javascript/mastodon/reducers/slices/composer.ts`

改动内容：

- 状态上限从上游的 500 提高到 **20,000 个 grapheme clusters（字素簇）**。原有 URL、提及、内容警告文本的计数处理仍保留。
- 撰写界面从服务器配置读取 `max_characters`；当配置缺失时，前端默认值从 500 改为 20,000，与服务端上限保持一致。

升级时同步确认：服务端验证器、服务器返回的状态配置以及前端 fallback 没有彼此冲突。不要只改前端默认值；真正的服务端上限由验证器决定。

### 3. 投票选项上限

涉及文件：

- `src/app/validators/poll_options_validator.rb`

改动内容：

- 投票选项数上限从 **4** 提高到 **16**。
- 单个选项的 50 字符限制、至少 2 个选项、重复选项校验均沿用上游行为。

### 4. 媒体大小与像素上限

涉及文件：

- `src/app/models/media_attachment.rb`

改动内容：

- 图片上传大小上限从 **16 MB** 提高到 **32 MB**（`IMAGE_LIMIT`）。
- 图片原图像素数上限从 **8,294,400（3840×2160）** 提高到 **33,177,600（7680×4320）**，同时更新图像处理样式中原图的像素上限。

其他媒体限制未在此定制中调整，例如 `VIDEO_LIMIT` 仍为 99 MB、视频帧率限制仍为 120 fps、视频像素矩阵上限随 `MAX_VIDEO_MATRIX_LIMIT` 调整。升级时应以新上游模型为基础，仅重放有意修改的常量，避免将旧版整个模型带入新版本。

### 5. 品牌图像

涉及文件：

- `src/app/javascript/images/app-icon.svg`
- `src/app/javascript/images/logo-symbol-icon.svg`
- `src/app/javascript/images/logo-symbol-wordmark.svg`
- `src/app/javascript/images/logo.svg`

以上资源替换为 Sora 品牌图像。升级时检查新版本是否新增、移动或更名了图标资源，并确认页面、应用图标及 PWA/安装图标仍使用预期品牌资产。

### 6. 版本与源码仓库标识

涉及文件：

- `src/lib/mastodon/version.rb`

改动内容：

- Mastodon 版本号当前为 `5.0.0`。
- 构建元数据固定为 `sora`，因此运行时版本字符串带有 `+sora`。
- 源码仓库标识固定为 `yanranxiaoxi/Mastodon-Sora`，用于生成源码链接；上游配置读取逻辑被注释。

升级时同步更新 `major`、`minor`、`patch` 与 CI 下载的上游版本。若希望保留上游运行时可配置仓库/元数据的能力，需重新评估当前固定值，而不是简单复用旧实现。

### 7. GitLab CI 构建与发布

涉及文件：

- `.gitlab-ci.yml`

工作流：

- 仅在 Git tag 上运行。
- `replace` 阶段下载 Mastodon v5.0.0、应用 `src/` 覆盖并产出 `mastodon.tar.gz` artifact。
- `build` 阶段使用 Docker-in-Docker 构建 `linux/amd64` 镜像，tag 使用当前 Git tag，并额外标记 `stable`。
- 镜像同时推送到 Docker Hub 和当前 GitLab Container Registry。构建命令显式关闭 provenance 与 SBOM（`--provenance=false --sbom=false`），避免生成相关 attestation/manifest 造成私有 Registry 兼容问题。
- 发布需要 GitLab CI 中预先配置 Docker Hub 和 Registry 凭据变量。

升级时检查 `.gitlab-ci.yml` 中的上游下载 URL、目标平台、镜像仓库/标签、CI runner 标签和凭据变量；确认下载版本与 `src/lib/mastodon/version.rb` 一致。当前 CI 源码 tag（例如 `v5.0.0-a`）与应用运行时版本字符串（`5.0.0+sora`）是不同用途，不应误认为是同一个值。

## 升级时的重放步骤

1. 将 `.gitlab-ci.yml` 中的上游下载 tag 更新到目标 Mastodon 版本，并确认压缩包解压目录与 CI 的移动/复制步骤仍适用。
2. 下载目标版本源码，逐一定位上述覆盖层对应的上游文件（去掉 `src/` 前缀），比较新旧实现。
3. 以目标版本文件为主体，重新应用本说明记录的行为差异；保留上游新增逻辑、修复和重命名。若上游已实现相同功能，则只保留仍缺失的部分。
4. 更新 `src/lib/mastodon/version.rb` 的版本号；检查版本元数据和源码仓库链接是否仍符合项目预期。
5. 确认 Elasticsearch 的 IK 与繁转简分析器插件可用，并准备索引重建/重索引。
6. 对 CI 做 tag 构建验证，检查源码替换产物、镜像构建、两个 Registry 的推送，以及应用启动后的版本字符串。
7. 验证重点功能：中文（含简繁转换）搜索、标签前缀搜索、20,000 字状态及撰写界面提示、最多 16 项投票、32 MB 图片及 7680×4320 原图处理、品牌图像显示。

## 当前文件覆盖索引

| 覆盖层文件 | 上游源码路径 | 主要改造 |
|---|---|---|
| `src/app/chewy/accounts_index.rb` | `app/chewy/accounts_index.rb` | 账号中文分词 |
| `src/app/chewy/public_statuses_index.rb` | `app/chewy/public_statuses_index.rb` | 公开状态中文分词及繁转简 |
| `src/app/chewy/statuses_index.rb` | `app/chewy/statuses_index.rb` | 状态中文分词及繁转简 |
| `src/app/chewy/tags_index.rb` | `app/chewy/tags_index.rb` | 标签中文分词、繁转简及前缀搜索 |
| `src/app/validators/status_length_validator.rb` | `app/validators/status_length_validator.rb` | 状态上限 20,000 |
| `src/app/javascript/mastodon/features/compose/components/selectors.ts` | `app/javascript/mastodon/features/compose/components/selectors.ts` | 字数计数器上限 fallback |
| `src/app/javascript/mastodon/reducers/slices/composer.ts` | `app/javascript/mastodon/reducers/slices/composer.ts` | 发布校验上限 fallback |
| `src/app/validators/poll_options_validator.rb` | `app/validators/poll_options_validator.rb` | 投票最多 16 项 |
| `src/app/models/media_attachment.rb` | `app/models/media_attachment.rb` | 图片大小与像素上限 |
| `src/app/javascript/images/*.svg` | `app/javascript/images/*.svg` | Sora 品牌图像 |
| `src/lib/mastodon/version.rb` | `lib/mastodon/version.rb` | 版本元数据与源码仓库标识 |
