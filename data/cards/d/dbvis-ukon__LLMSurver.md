# dbvis-ukon/LLMSurver

⭐ 19 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/dbvis-ukon/LLMSurver) · [官网](https://llmsurver.dbvis.de) · 组织维护

**浏览器内多 LLM 共识投票的文献筛选工具，面向综述研究**

在浏览器中运行的系统性文献综述筛选工具：输入论文语料与文本化研究描述，由多个 LLM 端点进行共识投票以筛选相关论文，支持提示词迭代细化、重采样与不同 LLM agent。全部数据存于浏览器 IndexedDB，语料仅发送给用户自行提供的 OpenAI 兼容端点（商用 API 或本地服务器均可）。在线版可直接试用，本地开发需 Docker。README 声明其为研究原型，代码质量未达生产级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多 LLM 共识投票筛选论文语料（自述召回率 > 98.8%）
- 完全浏览器内运行，数据本地存储于 IndexedDB
- 支持任意 OpenAI 兼容端点，含商用 API 与本地 LLM 服务器
- 交互式提示词细化、重采样与多 agent 切换

## 适用场景

- 系统性文献综述中快速筛选论文语料
- 本地 LLM 端点保障隐私的文献筛选
- 通过迭代提示词逐步细化研究方向

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: **LLMSurver** is an automatic structured literature review creation tool for filtering a paper corpus through a text
> L23: *Note*: You require OpenAI-compatible endpoint(s) (i.e. either a public endpoint with auth secret, e.g. `OpenAI`, `

## 星数曲线

```mermaid
xychart-beta
    title "dbvis-ukon/LLMSurver 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-30 19 → 2026-12-31 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `48a550035cd2` · [字段定义](../../DATASET.md)*
