# Claude 请求头与 Sub2–Anthropic 网关方案

方案日期为 2026 年 12 月 16 日。目标链路为 Sub2 → Claude 网关 → Anthropic，包含 Mac 客户端采样、请求头与正文处理、计数接口和 thinking 历史兼容设计。

| 方案 | 实现方向 | 下载 | 校验 |
|---|---|---|---|
| Mac 采样与历史兼容 v4 | 自研网关，运行语言和发送模块待选 | [ZIP](<Sub2-Anthropic网关方案-Mac采样与历史兼容-v4（26.12.16）.zip>) | [SHA-256](<Sub2-Anthropic网关方案-Mac采样与历史兼容-v4（26.12.16）.zip.sha256>) |
| Claude 原生版 | 以 ClaudeGate 1.24.4 为改造基础，采用 Anthropic 原生接口 | [ZIP](<Sub2-Anthropic网关改造方案-Claude原生版（26.12.16）.zip>) | [SHA-256](<Sub2-Anthropic网关改造方案-Claude原生版（26.12.16）.zip.sha256>) |

两份材料均处于方案与配置设计阶段。采样、实现和联调的具体完成范围以各包内说明为准。校验文件用于核对下载后 ZIP 的完整性。

## HSGuard（HS 守护） · Claude HS One 内容审计

2026 年 12 月 19 日的本地方案复用 TypeSafe AI 评分，按 Claude 及兼容入口各自的协议处理请求。四个入口在模拟命中时均返回 403，模拟模型上游收到 0 次请求。公开包包含方案、协议复核、合成请求样例和验证结果。

[下载 HSGuard 方案包](<HSGuard-Claude内容审计方案（26.12.19）.zip>) · [SHA-256](<HSGuard-Claude内容审计方案（26.12.19）.zip.sha256>)

[HSGuard 完整版（需项目访问权限）](https://github.com/conpera/sub2api/tree/330c1ddc3d9d5190641d5f4178a36ecde5cadd36/docs/claude-headers/HSGuard) 包含前后端源码、原始补丁、协议测试和完整验证记录。[下载完整 ZIP](<https://github.com/conpera/sub2api/blob/330c1ddc3d9d5190641d5f4178a36ecde5cadd36/docs/claude-headers/HSGuard/HSGuard-Claude内容审计完整版（26.12.19）.zip>)
