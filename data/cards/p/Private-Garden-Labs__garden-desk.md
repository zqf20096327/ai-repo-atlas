# Private-Garden-Labs/garden-desk

⭐ 216 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/Private-Garden-Labs/garden-desk) · [官网](https://gardendesk.ai) · 组织维护

**本地运行的桌面 AI agent：处理本地文件且不上云**

面向处理本地私有文件的桌面 agent 应用：选择文件夹或附加文件、描述所需结果、审核产出。运行在本机，无需账号、遥测或云服务。架构上由 Tauri/React 桌面层、TypeScript/Node.js Core 与无网络 microVM 组成：模型提出工作，Core 在 microVM 中运行文件工具与代码，所选文件夹只读，结果保存位置由用户决定。内置 Bonsai 2.5 27B 本地模型。提供 Apple silicon macOS 与 Windows 11 x64 签名构建包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机运行，无账号、遥测或云服务依赖
- 无网络 microVM 隔离执行文件工具与代码，源文件夹只读
- 内置 Bonsai 2.5 27B 本地模型（Ternary 模型）
- Core 提供文件夹访问控制、审批、审计与恢复机制

## 适用场景

- 在不上传云端的前提下让 AI 整理、加工本地文件夹中的文件
- 对隐私敏感的工作文档做本地化 agent 处理
- 需要审批与审计机制的本地 agent 文件操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Garden Desk is a free desktop agent for work with local files. Choose a folder or attach files, describe the result 
> L16:        ├─ Supervised local model (Ternary Bonsai 2.5 27B)
> L26: Download signed builds for Apple silicon macOS or Windows 11 x64. Both need 16 GB of memory. Windows also needs an 

## 星数曲线

```mermaid
xychart-beta
    title "Private-Garden-Labs/garden-desk 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 213 --> 252
    line [249, 246, 245, 246, 247, 217, 216, 216]
```

2026-11-20 249 → 2026-12-19 216（-33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `dfe597983080` · [字段定义](../../DATASET.md)*
