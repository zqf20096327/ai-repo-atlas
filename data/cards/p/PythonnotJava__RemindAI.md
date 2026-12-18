# PythonnotJava/RemindAI

⭐ 202 · Dart · MIT · 推送 2026-12-17 · [GitHub](https://github.com/PythonnotJava/RemindAI) · [官网](https://www.robot-shadow.cn/extend/remindai/) · 个人维护 · 中文 README

**桌面端个人 AI 工作台：执行工具、装技能、连 MCP、建记忆**

基于 Rust + Tauri 2.0 的桌面 AI 客户端，README 称启动内存占用约 8.7MB。内置绑定多项工具库：archify 提供根据上下文生成流程图的 \archify 命令、rtk 用于 token 节省、ripgrep 做增强匹配、qdrant 配合长期记忆快速索引；另附 live2d 像素精灵模型素材（hiyori_free，仅演示参考）。目前仅提供 Windows 测试编译版本，其他系统需自行按依赖编译；本地完整依赖见 dependencies.txt，快速上手文档为 how_to_work.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust + Tauri 2.0 实现，README 称启动内存占用 8.7MB
- 内置 archify 流程图生成、rtk token 节省、ripgrep 匹配等工具命令
- qdrant 配合长期记忆快速索引
- live2d 模型素材（hiyori_free，仅演示参考）

## 适用场景

- 在桌面端统一调用多个模型执行工具与任务
- 为 AI 助手安装技能并连接 MCP 服务器
- 为 agent 建立长期持久记忆

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L19: RemindAI V2采用rust+Tauri2.0实现，兼具性能和速度（**启动内存占用仅仅8.7MB**）。
> L23: 我们目前仍仅提供Windows测试的编译版本，其他系统请根据依赖自行测试编译。对于软件本地完整依赖（包含Herness工具依赖）请阅读dependencies.txt。

## 星数曲线

```mermaid
xychart-beta
    title "PythonnotJava/RemindAI 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-07", "2026-12-18"]
    y-axis "stars" 123 --> 209
    line [130, 141, 188, 194, 195, 199, 201, 202, 202]
```

2026-11-19 130 → 2026-12-18 202（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `a08dead9d009` · [字段定义](../../DATASET.md)*
