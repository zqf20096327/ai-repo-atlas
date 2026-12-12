# hevnsnt/CVEngine

⭐ 849 · Python · GPL-3.0 · 推送 2026-12-11 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**自托管外部攻击面评估平台：资产发现与CVE验证**

自托管的外部攻击面管理与漏洞评估平台：用户提供域名，平台持续发现暴露的子域名、地址与证书，形成 Shodan 风格的可搜索资产清单，并用开源扫描器对主机评估。CVE 匹配后由 Sentinel 以只读检查复现并保留证据；AI 审查者与 AI 起草的 Nuclei 模板默认关闭、经系统验证后才运行，且无模型时发现、扫描、匹配、验证功能照常工作。通过 Docker Compose 自托管，含安装向导、周报邮件与 SARIF/JSON 导出。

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
- CVE 按 30/60 分钟读取多源情报并匹配受影响主机
- Sentinel 只读复现检查并保留命令与结果证据
- AI 审查者/AI 模板默认关闭，主机名脱敏且模型无工具

## 适用场景

- 持续盘点组织互联网暴露面与被遗忘资产
- 新 CVE 公告后核实哪些主机真正受影响
- 对漏洞发现做证据分级、降低误报处理量
- 导出 SARIF/JSON 与 CycloneDX CBOM 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L56: |**You hold the switches**|The AI reviewer, AI-written checks and anything else that costs money stay off until an 

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 702 --> 860
    line [715, 719, 738, 739, 742, 743, 744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828, 833, 835, 839, 840, 842, 845, 846, 847]
```

2026-11-13 715 → 2026-12-12 847（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a903670eb9b3` · [字段定义](../../DATASET.md)*
