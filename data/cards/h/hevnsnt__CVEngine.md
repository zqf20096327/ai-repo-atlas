# hevnsnt/CVEngine

⭐ 840 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/hevnsnt/CVEngine) · 个人维护

**自托管外部攻击面评估平台：持续发现资产并实证验证漏洞**

自托管的外部攻击面管理与漏洞评估平台，通过 Docker Compose 部署。输入域名后持续发现暴露的子域名、地址与证书，形成可搜索的主机清单；每 30 分钟读取 cve.now、每小时读取 CISA KEV 等源，将 CVE 匹配到受影响主机，并在 Sentinel 上以只读检查复现留证。AI 分级与审查、AI 起草的 Nuclei 模板均默认关闭，由管理员自行接入 Anthropic、OpenAI、OpenRouter 或本地模型；无模型时发现、扫描、匹配与验证功能仍可运行。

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

- 持续资产发现与 Shodan 风格主机/端口/证书清单
- CVE 订阅源匹配并在 Sentinel 上只读复现取证
- AI 审查与 AI 起草检查默认关闭，支持本地模型与主机名脱敏
- 密钥清单（Kingfisher/TruffleHog）实时验证并导出 SARIF/JSON

## 适用场景

- 梳理组织暴露在互联网上的资产并跟踪变化时间线
- 新 CVE 发布后确认自己的主机是否真实受影响
- 对暴露密钥做在线验证并按可及范围分级
- 评估 TLS/SSH 服务的密码学就绪状态并导出 CBOM

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 27 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 516 --> 869
    line [545, 557, 691, 703, 710, 711, 715, 719, 738, 739, 742, 743, 744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828, 833, 835, 839, 840]
```

2026-11-01 545 → 2026-12-06 840（+295）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d521369f2146` · [字段定义](../../DATASET.md)*
