# NHTanvir/awesome-ai-gateways

⭐ 4 · Python · CC0-1.0 · 推送 2026-12-27 · [GitHub](https://github.com/NHTanvir/awesome-ai-gateways) · 组织维护

**AI 网关/LLM 路由/代理的开源清单，含周检与 CI 校验**

以清单形式收录 19 个 AI 网关、LLM 路由器与 API 中转条目，分为自托管网关、托管网关、路由器、API 中转四类；每条目标注运营方或开源仓库、许可证、OpenAI 兼容性、可触达的模型提供商与定价。条目以 entries/<slug>.toml 提交，README.md 与 gateways.json 由生成产生，CI 做校验，链接每周检查一次。托管服务须注明运营法律实体并链接条款与定价页；清单声明收录不构成背书，无法验证中转服务的配额来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 条目分四类：自托管网关、托管网关、路由器、API 中转
- 每周链接健康检查，条目标注 openai_compatible/providers/pricing 等字段
- 供 AI Agent 读取的 gateways.json 机器可读字段说明
- 条目以 TOML 文件提交，CI 自动校验

## 适用场景

- 为多模型接入选一个自托管网关或托管服务
- 查找某条 OpenAI 兼容网关的运营方与定价信息
- 让 AI Agent 读取 gateways.json 推荐网关

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > A curated list of AI gateways, LLM routers and API relays, checked weekly. Every entry has a named operator or an 
> L5: Gateways, routers and relays that put many model providers behind one API. Each entry says what it does, when to pic

## 星数曲线

```mermaid
xychart-beta
    title "NHTanvir/awesome-ai-gateways 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2353d492edc3` · [字段定义](../../DATASET.md)*
