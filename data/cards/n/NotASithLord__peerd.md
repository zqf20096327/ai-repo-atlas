# NotASithLord/peerd

⭐ 439 · JavaScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/NotASithLord/peerd) · [官网](https://peerd.ai) · 个人维护

**面向浏览器用户的浏览器内 AI agent 运行时（扩展）**

以浏览器扩展形式运行的通用 agent 运行时，完全在 Chrome 与 Firefox 内部执行：读取并驱动用户标签页与登录会话，提供 JS Notebook、WASI 工具、浏览器 App 与 Linux WebVM 等沙箱计算环境，会话、记忆与技能保存在扩展内。推理通过用户自带密钥的云模型适配器、localhost 本地模型或初步的 WebGPU 本地模型完成；无需后端账户与遥测，Preview 构建支持基于 WebRTC 的浏览器间点对点通信。从源码加载安装，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 完全运行在浏览器内的 agent 循环，可读取并驱动标签页与会话
- 沙箱计算：sealed JS Notebook、WASI 工具、浏览器 App、Linux WebVM
- BYOK 云模型适配器、localhost 本地模型与初步 WebGPU 本地模型支持
- Preview 构建提供 WebRTC 浏览器间点对点通信，Store 构建移除该功能

## 适用场景

- 让 agent 在我日常使用的浏览器里操作网页应用完成任务
- 在本地沙箱环境运行代码而不暴露宿主操作系统
- 通过自带密钥使用云模型或本地模型驱动浏览器 agent

## 场景标签

`浏览器自动化` `Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L19: peerd is the first general-purpose agent runtime built directly on browser primitives: Workers, origins, sandboxing
> L23: For actual inference you can choose a supported hosted model provider, a local model using localhost, or check out 
> L152: |`peerd-runtime`|Agent loop, actors, tools, sessions, memory, and permissions|

## 星数曲线

```mermaid
xychart-beta
    title "NotASithLord/peerd 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 424 --> 440
    line [426, 425, 427, 428, 429, 432, 435, 436, 437, 438, 439, 439]
```

2026-11-12 426 → 2026-12-11 439（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `543ba55ba4d2` · [字段定义](../../DATASET.md)*
