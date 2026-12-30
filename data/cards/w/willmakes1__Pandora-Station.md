# willmakes1/Pandora-Station

⭐ 5 · Python · 0BSD · 推送 2026-12-29 · [GitHub](https://github.com/willmakes1/Pandora-Station) · [官网](https://github.com/willmakes1/Pandora-Station/wiki) · 个人维护

**本地 AI Agent 工作台：对话、记忆、工具与沙箱一体**

用 Python 和 Qt 构建的本地 AI agent 工作台，平台自带入门 agent HarleyQwen，用户可自定义 agent 名称、persona 并选择受支持的本地模型。工作区整合对话、持久记忆、头像、可见活动与工具，覆盖代码、Blender/CAD、图像和文档任务；agent 在 WSL2 沙箱中以非特权用户运行，网络受配置边界限制，工具经宿主校验的 harness 执行。Windows 提供安装器 ZIP，也可从源码运行。不含模型权重，模型下载需用户批准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | 0BSD |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话、持久记忆、知识图谱与工具（代码/Blender/CAD/图像/文档）一体化工作区
- agent 在 WSL2 沙箱内以非特权用户运行，宿主驱动访问保留、网络被配置边界阻止
- 模型仅使用已批准并缓存的本地文件，推理不得静默下载替代文件
- 可选语音与图像/网格模型以隔离环境安装；Trials 模块可跑本地视觉模型的游戏试验

## 适用场景

- 在本地运行带持久记忆和工具的个性化 AI agent
- 让 agent 生成 Python 项目、Blender/CAD 文件、PDF 报告等产物
- 用本地视觉模型在游戏环境中跑带统计结果的视觉试验

## 场景标签

`AI 助手` `知识图谱` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A local AI agent workbench built with Python and Qt. **Pandora Station is the
> L7: and supported local models. The workspace combines conversation, persistent
> L29: 6. Select a cached reasoner in **AI Agent**, then click **Activate** in the main

## 星数曲线

```mermaid
xychart-beta
    title "willmakes1/Pandora-Station 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-23", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `a3a03347175a` · [字段定义](../../DATASET.md)*
