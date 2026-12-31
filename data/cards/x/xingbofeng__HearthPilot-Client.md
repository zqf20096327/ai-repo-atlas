# xingbofeng/HearthPilot-Client

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xingbofeng/HearthPilot-Client) · 个人维护 · 中文 README

**面向 AI 研究者的炉石模型训练、配对评测与复盘工作台**

基于上游开源项目 HearthPilot 构建的第三方训练评测客户端：以 FasterStone 离线模拟器为核心，提供自博弈/轨迹训练（PyTorch、ExIt/Gumbel）、同种子镜像配对评测（输出胜率 pp 与 McNemar p 值）、全通道轨迹录制与错题复盘闭环。附带纯日志双侧记牌器 HUD、竞技场多数据源选牌评分工作台、.pt2 便携模型导出、MIT 协议模板仓与本地 stdio MCP 服务。首次启动须签署非商业承诺协议，全程本地离线运行；操作层代码声明搬运自社区开源项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同种子镜像配对评测：胜率净变化、McNemar p 值与学习曲线
- 全通道轨迹旁路录制（.jsonl.zst + SQLite WAL 索引）与错题基准集回归检验
- 支持 Metal MPS / CUDA / CPU 多后端训练与 .pt2 便携计算图导出
- 内置 stdio MCP 服务（11 个工具），支持 Codex/Claude Code 等外部 Agent 检索样本与发起评测

## 适用场景

- 在同一随机种子下对比自训模型与基线模型的胜负差异
- 录制实盘对局轨迹并复盘定位估值网络失误
- 用 LLM API 或规则算法编写自定义策略并在模拟器中评测
- 将薄弱对局自动带回离线模拟器做定向加练

## 场景标签

`模型评测` `模型训练` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3:  基于上游 HearthPilot 构建的第三方非官方 AI 模型训练、评测与对局复盘客户端 —— 面向 PyTorch 强化学习训练、全通道轨迹采样、错题复盘与 Electron 架构交流
> L36: - **离线博弈仿真与本地模型训练中心（PyTorch / ExIt / Gumbel · 官方冠军集成引擎）**：基于开源高速离线模拟器 `FasterStone` 与最新上游 `HearthPilot`，默认以官方 **8 模
> L43: - **同种子镜像配对评测与端到端实测验证**：在离线侧严格隔离随机发牌种子，支持 52 套标准卡组池抽样评测与指定单卡组定向评测，在相同随机种子下先后手镜像对弈（40–500 局），输出胜率净变化（`pp`）、McNemar `

## 星数曲线

```mermaid
xychart-beta
    title "xingbofeng/HearthPilot-Client 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 68 --> 93
    line [70, 73, 74, 79, 81, 83, 91]
```

2026-12-24 70 → 2026-12-31 91（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1f469f1b35db` · [字段定义](../../DATASET.md)*
