# hevnsnt/CVEngine

⭐ 891 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**自托管外部攻击面评估平台：持续发现资产并验证漏洞**

cvENGINE 是一个自托管的外部攻击面与漏洞评估平台：输入域名后持续发现暴露的子域名、地址与证书，形成可搜索的 Shodan 风格资产清单，并用开源扫描器对每个主机做评估。核心机制包括：每 30 分钟至每小时读取 CISA KEV、EPSS 等 CVE 源并匹配到主机版本；Sentinel 节点用只读检查复现 CVE 匹配并保留证据；可选 AI 用于起草检测模板与分诊/复核发现，AI 功能默认关闭且可自选模型提供商。通过 Docker Compose 自托管，另提供付费托管选项。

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

- 持续发现暴露资产并建立 Shodan 风格可搜索清单
- CVE 源监测匹配主机版本，Sentinel 只读复现并提供证据
- AI 分诊/复核默认关闭，主机名脱敏且本地模型不出网
- 密钥清单（Kingfisher/TruffleHog）在线验证并支持 SARIF/JSON 导出

## 适用场景

- 管理公司域名暴露的子域名、端口与服务清单
- 新 CVE 公布后验证哪些主机实际受影响
- 用 AI 复核降低漏洞误报数量
- 在私有网络中放置 Sentinel 扫描内部资产

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L49: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L31: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 765 --> 902
    line [776, 807, 817, 822, 826, 828, 833, 835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 867, 877, 884, 890, 891]
```

2026-11-26 776 → 2026-12-25 891（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5d18feaeb5da` · [字段定义](../../DATASET.md)*
