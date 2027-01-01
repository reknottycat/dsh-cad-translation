# dsh-cad-translation 验证地图（Verification map）

本文件记录当前绑定的验证入口、固定正/负例与未核边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/dsh-cad-translation`（GitHub） |
| 默认分支 | `main` |
| 地图绑定 commit | `f451e0050bb69204ca5129fdebdca50c1a92d1f5` |
| 平台读回日期（UTC） | 2027-01-01T09:49:33Z |
| 可见性与资料边界 | public；文档不含后端地址、令牌或真实图纸 |

DeepSeek Harness 的 CAD 翻译薄消费者插件：上传/轮询/下载图纸与 Excel；真实转换与翻译在后端。

## 2. 核心用户行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 当前事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| 启动翻译任务 | `cad_translate` 工具；`index.mjs`、`src/adapter.mjs`、`client.mjs` | 合法 `.dxf/.dwg` 上传并返回系统生成的 8 位十六进制 task id（mock 测试覆盖） | 不可读文件、非法扩展、错误配置应报错；真实后端未核 |
| 查询任务状态 | `cad_translation_status`、`CadTranslationClient` | 状态/阶段/进度/失败数结构；无 task id 时列最近任务并限制分页 | 非 8-hex task id 本地拒绝；不可达后端/非 JSON 错误；`partial` 不等同全部成功 |
| 下载产物 | `cad_download_drawing`（`translated_cad`/`excel`）与客户端下载 | 按允许的文件名写入并由调用方读回；不覆盖已有文件（mock 测试覆盖） | 文件名含路径组件必须拒绝；缺少产物返回错误；重定向不携带管理令牌 |
| 凭据保护 | `CAD_TRANSLATION_*` 环境变量与错误处理 | 合成令牌在普通/嵌套错误中被脱敏；跨源重定向不带令牌（测试覆盖） | 不读取/记录真实令牌；真实凭据从未写入仓库 |
| 插件注册/契约 | `package.json` exports、`tests/plugin.test.mjs`、`contract.test.mjs` | 3 个工具契约、schema 与实现一致（安装开发依赖后通过） | 缺 Harness 依赖时须失败；真实 Harness 0.2.1-rc.5 会话未验证 |

## 3. 已记录的隔离验证（绑定上述 commit）

在精确绑定提交的隔离副本中，使用 macOS arm64、Node v26.13.1、npm 11.20.0；未连接真实后端、未读取令牌：

| 命令（隔离副本） | 退出码 | 实际结果 | 说明 |
| --- | ---: | --- | --- |
| `npm test`（安装依赖前） | 1 | 20 tests：18 pass，2 fail；分别缺 `@deepseek-ai/schemastery` 与 `@deepseek-ai/dsh-tools` | 保留的依赖/环境失败 |
| `npm install --ignore-scripts --no-package-lock --no-audit --no-fund`（仅隔离副本） | 0 | added 23 packages | 准备条件 |
| `npm test`（安装依赖后） | 0 | tests 45，pass 45，fail 0；需要 `CAD_E2E_BASE_URL` 的真实后端 suite 未启用 | 客户端/插件/mock 契约通过 |

- 仓库中使用 Node 26 完成上述测试；README 声明支持矩阵为 Node 24 + DeepSeek Harness `0.2.1-rc.5`，运行版本差异保留。
- 仓库没有 CI workflow；`npm test` 本地通过不代替真实 Harness/后端端到端或平台必需 CI。

## 4. 固定负例与预期

- 非法 task id、路径组件文件名、覆盖已有下载目标、缺失产物 → 必须拒绝/报错，不能写出目标目录外文件。
- 错误文本中的管理令牌（含 JSON 转义、嵌套、与 marker 重叠）→ 必须脱敏；跨源重定向不得转发令牌。
- 不可读图纸、不可达后端、非 JSON 响应 → 结构化错误；取消可转发；未知后端 origin 或缺失 Harness 依赖应失败。

## 5. 未验证 / 限制（必须保留）

- 真实 DeepSeek Harness 0.2.1-rc.5 会话、真实 CAD 后端 E2E、Windows/DWG 转换、真实 LLM 翻译质量、并发/超时端到端与生产环境。
- CI 状态：仓库树中未见 `.github/workflows`；本地/隔离检查即使通过，也不代表平台必需 CI 绿。
- 真实外部系统、生产、真实设备/模型/客户数据不因本文件获得授权或验证。

## 6. 维护

- `src/**`、`client.mjs`、`index.mjs`、`tests/**`、`package.json`、Harness/后端接口、Node 支持矩阵或 `main` head 变化时。
- 维护触发：`main` head 变化，或上述入口/测试/依赖/政策变化时，重新运行并更新绑定 commit 与证据。
- 维护者：仓库所有者/维护者；本文件不是生产验收、合并或发布授权。
