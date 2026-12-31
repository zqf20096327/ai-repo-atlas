# Private-Garden-Labs/garden-desk

⭐ 216 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/Private-Garden-Labs/garden-desk) · [官网](https://gardendesk.ai) · 组织维护

**本地运行的桌面 AI agent：在私有文件上离线完成工作**

面向处理敏感/私有文件的用户：选择文件夹或附加文件，用自然语言描述所需结果，agent 在本地模型驱动下生成产出供人工审核。架构为 Tauri+React 桌面端、TypeScript/Node.js 核心、监督式本地模型（Qwen4-35B-A3B），并在无网络设备的 microVM 中执行文件工具与代码；选定文件夹只读，核心负责访问控制、审批、审计与恢复。无账号、无遥测、无云服务。硬件门槛较高：Mac 需 M3+ 与 24GB 统一内存，Windows 需 Hyper-V 与 Blackwell GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地模型推理，无账号、无遥测、无云服务
- 无网络 microVM 执行文件工具与代码，选定文件夹只读
- 核心提供审批、审计与恢复机制，产出由用户审核后保存
- 提供架构与安全模型文档及 demo

## 适用场景

- 在不上传文件的前提下让 AI 处理本地文档并生成产出
- 对隐私敏感的工作文件做本地 AI 加工与整理
- 需要审批与审计机制的受控本地 agent 工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: Garden Desk is a free desktop agent for work with local files. Choose a folder or attach files, describe the result 
> L16:        ├─ Supervised local model (Qwen4-35B-A3B)
> L22: Core controls folder access, approvals, audit, and recovery. The model proposes work; Core runs file tools and code

## 星数曲线

```mermaid
xychart-beta
    title "Private-Garden-Labs/garden-desk 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-31"]
    y-axis "stars" 213 --> 250
    line [245, 246, 247, 217, 216, 216]
```

2026-12-02 245 → 2026-12-31 216（-29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5258973c5ab4` · [字段定义](../../DATASET.md)*
