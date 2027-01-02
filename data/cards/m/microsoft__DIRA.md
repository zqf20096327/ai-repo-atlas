# microsoft/DIRA

⭐ 59 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/microsoft/DIRA) · [官网](https://arxiv.org/abs/2612.19155) · 组织维护

**让 AI agent 从卫星影像生成地图，无需标注数据**

DIRA 是一个以 MCP server 形式注册到编码 CLI（Copilot CLI/Claude Code/Codex）的工具，由 vision-language agent 循环完成遥感影像标注与制图：Sampler 选点、多个 Labeler 并行标注并共享指令简报、Encoder 提取特征、Trainer 拟合模型把标注外推到未勘察区域，输出 map.tif、GeoParquet 标注与 report.md。四个组件接口可替换，支持只标注不训练、自定义 Dataset/Encoder/Trainer/Sampler。需 Git、Python 3.12–3.14 与 uv，本地运行、无托管服务，标注视图会发送给所登录的模型提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Sampler–Labeler–Encoder–Trainer 反馈循环，标注与建模迭代推进
- 以 MCP server 注册到 Copilot CLI、Claude Code、Codex 等编码 agent
- 四个组件接口可替换，附论文用例的参考实现与一键示例
- 输出 map.tif（类别+置信度）、WGS84 GeoParquet 标注与含 token 用量的 report.md

## 适用场景

- 从多时相 Sentinel-2 影像中提取作物分布地图
- 对航拍影像做土地覆盖分类迭代制图
- 只做影像标注采集而不训练地图
- 复现或扩展论文中的六种作物制图任务

## 场景标签

 · 领域:地球观测/遥感制图

## 证据(README 行号)

> L10: Distributed Imagery Reasoning Agents (DIRA) is a feedback loop for mapping Earth observation
> L64: Once `dira --help` lists the available commands, register DIRA as a Model Context Protocol
> L106: Once the setup is agreed on, the agent writes the pipeline in `dira/pipeline.py` and runs

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/DIRA 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 62
    line [15, 32, 41, 44, 46, 50, 52, 56, 58, 58]
```

2026-12-17 15 → 2027-01-02 58（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e1f4e33340e2` · [字段定义](../../DATASET.md)*
