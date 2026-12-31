# hevnsnt/CVEngine

⭐ 961 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**自托管外部攻击面评估平台：持续发现资产并用证据验证漏洞**

cvENGINE 是一个自托管的外部攻击面与漏洞评估平台，通过 Docker Compose 部署。用户提交域名后，平台持续发现子域名、地址与证书，形成可搜索的 Shodan 风格主机清单，并用内置及远程 Sentinel 扫描器评估每个主机。其机制包括：每 30 分钟读取 CVE feed（CISA KEV、EPSS 等）、将 CVE 匹配到受影响版本的主机、用六种只读检查在 Sentinel 上复现证据、AI 辅助的误报复核与 Nuclei 模板起草（默认关闭，支持 Anthropic/OpenAI/OpenRouter 云模型或 Ollama/LM Studio/vLLM 本地模型，也可完全不用模型运行）。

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
- CVE feed 每 30 分钟至每小时读取，并匹配到受影响主机
- Sentinel 只读检查复现漏洞匹配并保留命令与结果证据
- AI 审查员与 AI 起草检查默认关闭，硬证据设为模型不可推翻的下限

## 适用场景

- 企业安全团队持续监控自有域名暴露面并发现被遗忘资产
- 新 CVE 公布后自动核验哪些主机真的受影响并保留复现证据
- 用本地模型在不外发数据的前提下做误报复核
- 检查暴露的密钥与 SSH 配置并导出 SARIF/JSON 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L49: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 815 --> 974
    line [828, 833, 835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 867, 877, 884, 890, 891, 895, 897, 899, 943, 961]
```

2026-12-02 828 → 2026-12-31 961（+133）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3a7810f7b4a0` · [字段定义](../../DATASET.md)*
