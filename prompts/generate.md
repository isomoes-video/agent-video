# 视频生成

按[项目目录约定](README.md#项目目录)，以下路径均相对于仓库根目录下的 `out/<项目名>/`。根据 `storyboard.md` 和 `assets/` 中的参考素材生成视频片段，保存结果并更新 `takes.md` 后结束。

补写或修订 HappyWan 提示词时，遵循 [happywan-pe](../.agents/skills/happywan-pe/SKILL.md)。使用百炼生成视频前，先按 [bailian-protocol](../.agents/skills/bailian-protocol/SKILL.md) 完成执行前检查，再按 [bailian-gen](../.agents/skills/bailian-gen/SKILL.md) 提交任务并取回结果。

## 生成缺少的画面

1. 只处理范围内需要生成的镜头。先查 `takes.md`、`takes/` 中的任务回执和本地视频。已有相同要求的结果就复用，有任务编号就先查状态，避免重复提交。
2. 逐项核对提示词、实际参考文件及用途、目标画幅和时长。区分首帧约束与风格参考。若工具无法满足关键约束，说明差异并保留可执行的镜头卡。
3. 默认使用百炼 HappyWan（`happywan`），每镜先生成一个候选。首次生成和重做均遵循以下设置：
   - 分辨率默认使用 `480P`。遇到帮助文本与模型能力不一致时按下文预检。确实不支持时，说明限制并确认替代分辨率后再提交。
   - 除非明确要求保留水印，否则显式关闭水印：百炼 CLI 传 `--watermark false`，直接调用 API 时将 `parameters.watermark` 设为布尔值 `false`。
   - 在 `takes.md` 中记录实际提交的完整提示词、参考文件顺序、工具与模型、参数（含分辨率和水印设置）、任务编号和状态。异步任务按编号取回结果。
4. 将生成的视频保存到 `takes/<镜头编号>-v<两位版本号>.<实际扩展名>`，例如 `takes/S02-v01.mp4`，并在 `takes.md` 中更新任务状态和文件路径。按要求重做时递增版本，记录相对上一版改动的内容。

## 百炼 HappyWan 请求排障

以下为 `bl 2.24.0` 的实际处理经验。以当前版本、账号和地域为准，命令调用遵循 `bailian-protocol`。

| 现象 | 处理 |
| --- | --- |
| `The old shared DashScope base URL does not support HappyWan` 或 `This model needs a workspace endpoint` | 用 `bl config show` 核对生效配置、地域与地址。普通 API Key 使用同地域工作空间的 API Host；有控制台权限时可用 `bl workspace list` 核对。仅设 `BAILIAN_WORKSPACE_ID` 仍报错时，单次显式传 `--base-url https://<workspace-id>.<region>.maas.aliyuncs.com`。Token Plan 保留其专用地址。无法确定工作空间时询问用户，不猜地址、不切换模型。 |
| `API_KEY_BASE_URL_SOURCE_MISMATCH` | 核对环境变量中的 Key 与参数中的地址是否属于同一账号、工作空间和地域。来源不同是警告；若已返回 `task_id`，按该编号继续，不要再提交。日志不写密钥和临时签名链接。 |
| `bl video ref --help` 只列出 720P、1080P | 用实际模型、参考文件与参数执行 `--dry-run --output json`，检查请求中的 `model`、`resolution`、`duration`、`ratio` 和 `watermark`。本次 `happywan` 接受了 `480P`，不能只凭帮助文本升档。预检通过不代表服务端已接受；若明确拒绝 480P，暂停并确认替代方案。 |

## 异步提交与中断恢复

1. 长视频优先用 `--async --output json`。例如将完整提示词保存为 `takes/S01-v01.txt`，成功取得 `task_id` 后立即将 `task_id`、`base_url`、`config` 存入 `takes/S01-v01-submit.json`，同步更新 `takes.md`。分开处理标准输出和错误输出；空文件或无编号的响应不能当作回执，也不要覆盖已有有效回执。
2. 用 `bl video task get` 查询，成功后用 `bl video download --out <本地路径>` 下载。两条命令都传 `--task-id`、`--base-url` 和 `--config`，取值沿用提交回执，并沿用原鉴权来源。排队或运行中按间隔等待，同一任务只保留一个取回流程。
3. 本地超时、进程中止或断网不代表云端失败。恢复时从回执续查；云端已成功但下载中断，只重试下载。若提交结果不明且没有编号，先核对任务历史，无法确认就报告阻塞。明确失败时记录错误码、原因和受影响镜头，不自动重拍。
4. 分开记录“已提交、生成中、云端成功、已下载、失败”。下载完成并确认本地文件写入后再标记已下载。任务仍在后台时，报告任务编号和实际进度。

## 前后镜头有依赖时

前一镜下载后再准备下一镜。例如 S02 需要 S01 的末帧、指定秒数的人物图和带声片段时，从实际文件提取最后一个可解码帧，按分镜的**源时间**抽帧、截取音视频，核对引用路径、时长、音轨和上传顺序。记录来源版本、时间点或区间，区分提示词指定首帧与工具提供的强制首帧约束。缺少必需参考时先停在该镜头，不提交残缺请求。

生成阶段只做提交、取回及下游所需的技术检查。下载并更新记录后结束，不自动调用视频理解、审片、选片或重做。
