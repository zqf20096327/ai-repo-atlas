# hevnsnt/CVEngine

⭐ 985 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**自托管外部攻击面评估平台：持续发现资产并验证漏洞**

cvENGINE 是一个自托管的外部攻击面与漏洞评估平台：给定域名后持续发现暴露的子域名、地址与证书，形成 Shodan 风格的可搜索资产清单；对每个主机用开源扫描器评估，读取 CVE 喂源（CISA KEV、EPSS 等）并按产品版本匹配到主机，再用只读检查在 Sentinel 节点上复现取证。AI 部分（AI 检查草拟、AI reviewer、误报降级）默认关闭，需管理员自行接入 Anthropic、OpenAI、OpenRouter 云端模型或 Ollama、LM Studio、vLLM 本地模型；无模型时发现、扫描、匹配与验证功能照常运行。通过 Docker Compose 自托管，另有 cvengine.live 托管付费服务。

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
- CVE 喂源匹配主机版本，Sentinel 只读检查复现取证
- AI reviewer 与 AI 草拟检查默认关闭，硬证据设置模型无法逾越的置信下限
- 密钥清点（Kingfisher/TruffleHog）与 SARIF/JSON 导出

## 适用场景

- 管理企业对外暴露的域名与资产清单
- 新 CVE 发布后核查自己的主机是否受影响
- 对漏洞扫描结果做证据化分诊、压降误报

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L49: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L60: |**You hold the switches**|The AI reviewer, AI-written checks and anything else that costs money stay off until an 

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 821 --> 991
    line [835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 867, 877, 884, 890, 891, 895, 897, 899, 943, 961, 977, 977]
```

2026-12-04 835 → 2027-01-02 977（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b7b7c0591be8` · [字段定义](../../DATASET.md)*
