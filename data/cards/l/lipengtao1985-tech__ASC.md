# lipengtao1985-tech/ASC

⭐ 3 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/lipengtao1985-tech/ASC) · 个人维护 · 中文 README

**材料科研人员用本地 LLM 自然语言构建原子结构模型**

面向原子级建模的桌面集成工作台：用户用自然语言描述结构，本地运行的聊天模型（经 Ollama 或 LM Studio）规划步骤，ASC 调用本机已安装的 Atomsk、ASE 及可选 pymatgen、atomman、LAMMPS 适配器执行晶体与几何操作，在 3D 视图查看、同会话修订、多版本回溯，导出 XYZ 与 LAMMPS data。支持无 AI 时完全手动分步构建；Windows/macOS 以源码预览分发，交互式 GPU 图形与开放式规划仍在验证中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地模型规划步骤、本机调用 Atomsk/ASE 等工具，无需云端模型
- 同会话修订、多版本回溯（Continue from this version）
- 本地模型不可用时回退到完全解析指令与手动工作台
- 内置 OVITO DXA 位错检测与示例复现

## 适用场景

- 对话式构建铜晶体、超胞、界面与多晶等原子模型
- 教学或研究中不查手册直接生成 XYZ/LAMMPS 输入
- 离线环境下用本地模型做材料结构建模

## 场景标签

`科研工具` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: **That’s how you can start your first atomistic model.** Describe the structure you want. A small model running loca
> L73: ASC connects to local Ollama or LM Studio for inference. Dependency installation, model downloads and online manual

## 星数曲线

```mermaid
xychart-beta
    title "lipengtao1985-tech/ASC 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c9bac82d70e1` · [字段定义](../../DATASET.md)*
