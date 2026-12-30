# hevnsnt/CVEngine

⭐ 943 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**给安全团队的自托管外部攻击面评估与漏洞验证平台**

自托管的外部攻击面与漏洞评估平台（GPL-3.0，Docker Compose 部署）：输入域名后持续发现暴露的子域名、地址与证书，形成 Shodan 式资产清单；用内置及远程 Sentinel 上的行业扫描器评估每个主机，并全天候读取 CVE 订阅源，将新 CVE 与主机版本匹配后在 Sentinel 上以只读检查复现并留存证据。AI 部分（默认关闭）：起草 Nuclei 模板、复核误报，需自备 Anthropic/OpenAI/OpenRouter key 或本地模型；无模型时发现、扫描、匹配、验证功能仍可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持续资产发现 + Shodan 式搜索清单，变更记录到时间线
- CVE 订阅源监控（CISA KEV、EPSS 等）与版本范围匹配
- Sentinel 只读检查复现 CVE 匹配并保留证据
- AI 误报复核与 AI 起草检查（默认关闭，本地模型可不出网）

## 适用场景

- 持续盘点组织暴露在互联网上的资产
- 新 CVE 公布后核验哪些主机实际受影响
- 减少漏洞扫描的误报并留存复现证据

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L49: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 24 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 815 --> 954
    line [826, 828, 833, 835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 867, 877, 884, 890, 891, 895, 897, 899, 943]
```

2026-12-01 826 → 2026-12-30 943（+117）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `db7d19f8cfac` · [字段定义](../../DATASET.md)*
