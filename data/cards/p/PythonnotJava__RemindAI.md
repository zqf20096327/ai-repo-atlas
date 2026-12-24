# PythonnotJava/RemindAI

⭐ 203 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/PythonnotJava/RemindAI) · [官网](https://www.robot-shadow.cn/extend/remindai/) · 个人维护 · 中文 README

**基于 Tauri2+Rust 的 Windows 桌面 AI Agent 应用**

RemindAI V2 使用 Rust 与 Tauri 2.0 实现的桌面端 Agent 软件，README 称其启动内存占用为 8.7MB，并带有名为 Herness 的工程模块。内置多个技术库/工具：archify 根据上下文生成流程图、rtk 用于节省 token、ripgrep 做增强匹配、qdrant 配合长期记忆做快速索引，并使用 live2d 像素精灵模型作为界面形象。目前仅提供 Windows 测试编译版本，其他系统需按 dependencies.txt 自行编译；配置与记录未做 V1 兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust+Tauri 2.0 桌面实现，自称启动内存占用 8.7MB
- archify 命令根据上下文生成流程图
- qdrant 配合长期记忆进行快速索引
- 内置 rtk 命令用于 token 节省

## 适用场景

- 在 Windows 本地运行带长期记忆的桌面 Agent
- 根据上下文生成流程图辅助说明
- 需要节省 token 消耗的 LLM 对话场景

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L19: RemindAI V2采用rust+Tauri2.0实现，兼具性能和速度（**启动内存占用仅仅8.7MB**）。
> L29: - archify：提供的`\archify`命令根据上下文内容进行流程图生成
> L32: - qdrant：配合长期记忆进行快速索引

## 星数曲线

```mermaid
xychart-beta
    title "PythonnotJava/RemindAI 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-07", "2026-12-21", "2026-12-24"]
    y-axis "stars" 198 --> 204
    line [199, 201, 202, 203, 203]
```

2026-11-25 199 → 2026-12-24 203（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e8b696d01b5e` · [字段定义](../../DATASET.md)*
