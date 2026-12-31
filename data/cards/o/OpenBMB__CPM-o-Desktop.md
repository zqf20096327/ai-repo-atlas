# OpenBMB/CPM-o-Desktop

⭐ 246 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenBMB/CPM-o-Desktop) · [官网](https://openbmb.cn/en/application/cpm-o-desktop) · 组织维护 · 中文 README

**面向 MiniCPM-o 5.5 等全双工多模态模型的桌面 Agent 运行框架**

为 MiniCPM-o 5.5 及其他全双工 omni 模型提供的开源桌面 Agent harness，包含本地运行时与桌面客户端：前台语音模型持续听/说并处理打断，后台任务模型拆解步骤、调用工具并协调本地子 Agent，两者经异步消息总线通信。支持音频/视频/文本/事件混合输入、插件与 MCP 工具接入、SQLite 记忆检索、权限审批与请求链路追踪。可自定义模型端点，桌面安装包从 Releases 下载，也可 Node.js/pnpm 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 前台全双工对话与后台任务执行分离的异步消息总线架构
- 支持 MiniCPM-o、OpenAI GPT-Live、MOSS Live、Gemini Live、Qwen-Omni Realtime 五种语音协议适配
- 工具经 Cordia 插件、MCP 服务器或运行时注册接入，新工具启用前可审查
- 长会话记忆：本地归档、L1/L2 压缩摘要与关键词+向量检索

## 适用场景

- 与桌面 AI 助手全双工语音对话并随时打断
- 对话中委托后台执行多步任务并语音追问进度
- 通过语音指挥本地编码 Agent 修改代码
- 连接机器人等硬件展示全双工交互

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L17: **CPM-o Desktop** is an open-source agent harness for MiniCPM-o 5.5. It includes a local runtime and a desktop clie
> L19: Developers can connect their own model endpoints, add tools through plugins and MCP, and use the built-in task mana
> L68:  Voice model support · MiniCPM-o 5.5, GPT-Live, MOSS Live, Gemini Live and Qwen-Omni Realtime

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/CPM-o-Desktop 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 268
    line [17, 42, 81, 90, 97, 128, 246]
```

2026-12-24 17 → 2026-12-31 246（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3b17e757daf` · [字段定义](../../DATASET.md)*
