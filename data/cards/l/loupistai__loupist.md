# loupistai/loupist

⭐ 196 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护 · 中文 README

**本地优先的 AI 投资研究桌面应用，为个人投资者提供持久研究记忆与实时工具**

开源桌面应用（MIT），通过连接用户已有的 CLI agent 订阅（OpenAI Codex、Claude、Gemini、Grok、OpenCode）来驱动投资研究工作流。核心机制包括：World 知识图谱保存可验证事实、报告数字与实体关系，跨会话累积；Lens 提供 Obsidian 式 Markdown 研究维基与 0-LLM 精确十进制数值检查；agent 可读取用户在原生 K 线图上的画线并编写 Chart Script 指标脚本，生成 Python/Node 数据采集脚本（带 SHA-256 校验与人工启动确认）；支持券商/交易所 Open API 与自定义 MCP 接入，本地定时自动化运行。应用本身不下单，无账户与遥测。macOS 13.4+ Apple Silicon 与 Windows x64 提供安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- World 事实图谱与 Lens Markdown 维基，研究知识跨会话累积
- 0-LLM 精确十进制数值检查，对报告数字做确定性校验
- agent 读取用户图表画线并编写 Chart Script 自定义指标
- 本地 collectors/自动化、券商 Open API 与自定义 MCP 接入，应用本身不执行订单

## 适用场景

- 跨会话累积公司基本面事实与供应链关系并溯源核验
- 为持仓生成同行对比页与自动触发的指标检查
- 编写只读 Python 桥接脚本将券商持仓同步到组合账本

## 场景标签

`金融量化` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3:  The local-first AI Investment OS.
> L26: Loupist connects both halves in one open-source desktop app powered by the AI subscription you already pay for (**O
> L154: Loupist is a fork of Orca by Lovecast Inc. The desktop source is MIT licensed. See NOTICE and third-party notices 

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 17 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 215
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 133, 141, 144, 145, 196]
```

2026-11-25 4 → 2026-12-22 196（+192）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bd466ea6988d` · [字段定义](../../DATASET.md)*
