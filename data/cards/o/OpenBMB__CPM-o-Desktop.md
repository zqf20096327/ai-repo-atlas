# OpenBMB/CPM-o-Desktop

⭐ 367 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/OpenBMB/CPM-o-Desktop) · [官网](https://openbmb.cn/en/application/cpm-o-desktop) · 组织维护 · 中文 README

**为 MiniCPM-o 5.5 提供全双工多模态 agent 的桌面运行时与客户端**

开源的桌面 agent harness，包含本地运行时与桌面客户端，面向 MiniCPM-o 5.5 及其他全双工全模态模型。前景模型持续听、说并处理音频/视频/文本，后台模型分解任务、调用工具并委派给本地子 agent，异步消息总线分离实时对话与任务执行。支持通过插件与 MCP 接入工具、经 ACP 连接 CLI agent、SQLite 记忆与检索、权限审批与请求追踪。桌面版提供安装包，也可用 Node.js 22 与 pnpm 从源码运行。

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

- 全双工对话：边听边说，可随时打断并追问
- LivePilot 全双工计算机操作（macOS，需辅助功能权限）
- 通过 Cordis 插件、MCP 服务器与运行时注册接入工具
- SQLite 记忆档案：原始媒体归档、L1/L2 压缩与关键词/向量检索

## 适用场景

- 共享摄像头或屏幕，语音打断并追加指令进行多模态对话
- 语音指挥 AI 操作 Mac 并在过程中追加或纠正步骤
- 接入自有模型端点与 MCP 工具构建可追踪的多 agent 任务流
- 在机器人等硬件上演示全双工多模态交互

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7:  A desktop agent harness for MiniCPM-o 5.5, a full-duplex, omni-modal model.
> L23: **CPM-o Desktop** is an open-source agent harness for MiniCPM-o 5.5. It includes a local runtime and a desktop clie
> L143: Download a desktop build from Releases or run the web interface from source. See platform support for macOS and Li

## 星数曲线

```mermaid
xychart-beta
    title "OpenBMB/CPM-o-Desktop 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 363
    line [17, 42, 81, 90, 97, 128, 246, 332, 332]
```

2026-12-24 17 → 2027-01-02 332（+315）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4c9b0bd86328` · [字段定义](../../DATASET.md)*
