# xwdeshenghuo/verified-free-apis

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/xwdeshenghuo/verified-free-apis) · [官网](https://xwdeshenghuo.github.io/verified-free-apis/) · 个人维护 · 中文 README

**免费额度 API 核验清单：标注探活状态与注册门槛**

收录 60 条免费额度资源（LLM API、Search、Hosting、数据库、向量库等 11 类），每条带免费额度、免手机、免绑卡、注册门槛、探活状态、最后核验时间等结构化字段，结论附官方来源证据链接，查不到的字段标 unknown。提供 data.json 机器可读全量数据与 status.json 探活结果，probe.py 脚本以公开 HTTP GET 方式逐条探活（遵守 robots.txt、间隔≥2 秒）。种子数据来自 awesome-free-llm-apis（CC0-1.0），MIT 许可，经 Issue/PR 贡献扩充。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 条资源逐条结构化，含免手机/免绑卡/探活状态/最后核验时间
- 每条结论附官方来源证据 URL，查不到标 unknown 不编造
- probe.py 公开探活脚本，仅用 Python 3 标准库无第三方依赖
- data.json 与 status.json 机器可读数据文件

## 适用场景

- 开发者为项目挑选免手机/免绑卡即可注册的免费 LLM API
- 定期跑探活脚本检查已收录资源是否仍然可达
- 按 category 与注册门槛字段筛选托管、数据库、向量库等免费额度

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: > 免费 LLM API / 免费额度资源库，带每日探活状态与注册门槛结构化字段（免手机 / 免绑卡）。
> L11: 本库每条资源带：免费额度、免手机、免绑卡、注册门槛、探活状态、最后核验时间、来源链接。

## 星数曲线

```mermaid
xychart-beta
    title "xwdeshenghuo/verified-free-apis 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b9e21fb301c9` · [字段定义](../../DATASET.md)*
