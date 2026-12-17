# Claude 请求头与 Sub2–Anthropic 网关方案

方案日期为 2026 年 12 月 16 日。目标链路为 Sub2 → Claude 网关 → Anthropic，包含 Mac 客户端采样、请求头与正文处理、计数接口和 thinking 历史兼容设计。

| 方案 | 实现方向 | 下载 | 校验 |
|---|---|---|---|
| Mac 采样与历史兼容 v4 | 自研网关，运行语言和发送模块待选 | [ZIP](<Sub2-Anthropic网关方案-Mac采样与历史兼容-v4（26.12.16）.zip>) | [SHA-256](<Sub2-Anthropic网关方案-Mac采样与历史兼容-v4（26.12.16）.zip.sha256>) |
| Claude 原生版 | 以 ClaudeGate 1.24.4 为改造基础，采用 Anthropic 原生接口 | [ZIP](<Sub2-Anthropic网关改造方案-Claude原生版（26.12.16）.zip>) | [SHA-256](<Sub2-Anthropic网关改造方案-Claude原生版（26.12.16）.zip.sha256>) |

两份材料均处于方案与配置设计阶段。采样、实现和联调的具体完成范围以各包内说明为准。校验文件用于核对下载后 ZIP 的完整性。
