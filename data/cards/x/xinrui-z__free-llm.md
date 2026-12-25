# xinrui-z/free-llm

⭐ 31 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/xinrui-z/free-llm) · [官网](https://free-llm-apis.pages.dev/) · 个人维护 · 中文 README

**免费 LLM API 目录：收录限速、价格与探活监测**

一个免费 LLM API 目录站点：按官方文档收录提供方的免费额度、RPM/TPM 限速、价格与使用条款标签，并用 Cloudflare Worker 定时探活生成状态、延迟和 90 天每日探测历史。提供方目录、模型族浏览、价格对比、变更日志（Atom/JSON feed）与 LiteLLM 配置生成等页面。只收录官方文档声明可循环免费额度（日/月配额或零价模型）的提供方，一次性试用额度归档处理。贡献者以 JSON 文件新增提供方并经 npm 校验脚本验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每提供方含限速、价格、使用条款标签及来源链接
- 90 天每日探活历史与 15 分钟一次的健康检查
- 生成所选提供方的 LiteLLM YAML 配置
- 机器可读的变更日志 JSON 与 Atom feed

## 适用场景

- 为项目挑选有免费额度且限速满足需求的 LLM API
- 按能否从中国大陆直连、是否限商用筛选提供方
- 跟踪免费提供方上下线与模型变更

## 场景标签

 · 领域:LLM 基础设施/资源目录

## 证据(README 行号)

> L5: Free LLM API directory with sourced limits, prices and probe monitoring, including status, latency and 90-day daily 
> L15: Each provider page shows current status, response latency, RPM / TPM limits, model list, sources and a 90-day daily
> L45: A provider is listed as `active` only when its official documentation describes a **recurring** free API allowance 

## 星数曲线

```mermaid
xychart-beta
    title "xinrui-z/free-llm 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-09", "2026-12-14", "2026-12-19", "2026-12-25"]
    y-axis "stars" 26 --> 32
    line [27, 28, 29, 30, 31, 31]
```

2026-11-26 27 → 2026-12-25 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `585b5a9d5255` · [字段定义](../../DATASET.md)*
