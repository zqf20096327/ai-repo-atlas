# gcerretani/antenati

⭐ 75 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/gcerretani/antenati) · [官网](https://gcerretani.github.io/antenati/) · 个人维护

**给家谱研究者从意大利民事登记档案下载册页并用 AI 查姓氏**

antenati 从意大利 Portale Antenati 州档案馆以 IIIF 方式下载登记册整册页面，支持页码范围、缩放、断点续传与 JSON 输出；姓氏搜索分两步：初筛后由未被告知目标姓氏的模型复核，结果分为 confirmed/similar/to check 三级。读取端可选择 OpenRouter API、Claude Code/Codex 订阅额度或本地 Ollama，发送页面前确认费用，搜索暂停于订阅额度 85%。提供桌面应用、CLI 与面向 AI agent 的两个技能包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 双通道读取手写页面：初筛 + 盲复核分级（confirmed/similar/to check）
- OpenRouter/Claude/Codex/Ollama 四种读取后端可选
- IIIF 下载支持分页、缩放、resume 与 SHA-256 索引文件
- CLI 输出稳定版本化 JSON，并附两个 AI agent 技能

## 适用场景

- 从 Portale Antenati 下载祖先登记册并查找其中的姓氏
- 对自己拍摄的文献照片做手写姓氏检索
- 在 Claude Code 中以 agent 技能执行家谱研究工作流

## 场景标签

`科研工具` `OCR` · 领域:学习与行业

## 证据(README 行号)

> L9: `antenati` downloads registers from the Italian Portale Antenati, the state archive of civil and parish records, and
> L12: - **Search** for one or more surnames. Flagged pages are read again by a model that is not told the surnames, and e
> L167: `antenati search` looks for surnames in the pages you downloaded, using AI models that read old handwriting:

## 星数曲线

```mermaid
xychart-beta
    title "gcerretani/antenati 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 74 --> 76
    line [75, 75]
```

2026-12-31 75 → 2027-01-02 75（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0e42cf6dcfbb` · [字段定义](../../DATASET.md)*
