# hevnsnt/CVEngine

⭐ 865 · Python · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 组织维护

**面向企业的自托管外部攻击面评估与漏洞验证平台**

cvENGINE 是自托管的外部攻击面与漏洞评估平台：输入域名后持续发现子域名、地址与证书，形成可搜索的 Shodan 风格清单；用 Nuclei、nmap 等开源扫描器评估主机，读取 CISA KEV、EPSS 等漏洞源并按产品版本范围匹配 CVE；通过 Sentinel 以六种只读检查复现命中并保留证据。AI 功能（草拟检查、审查误报、分级）默认关闭，可用 Anthropic/OpenAI/OpenRouter 按自有 key，或 Ollama/LM Studio/vLLM 本地运行；无模型时发现、扫描、匹配、验证功能仍可用。通过 install.sh 引导的安装向导部署。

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

- 持续资产发现与 Shodan 风格可搜索主机清单，变更进入时间线
- CVE 订阅源每 30 分钟至 1 小时读取，按受影响版本范围匹配主机
- Sentinel 每 5 分钟复现最多 20 个匹配，保存命令与结果证据
- AI 审查者/草拟检查默认关闭，支持云模型或本地模型

## 适用场景

- 持续盘点企业对外暴露的子域名、端口与证书
- 新 CVE 出现后核验哪些主机实际受影响并取得复现证据
- 暴露密钥的实时核验与可达范围映射，导出 SARIF/JSON

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 732 --> 877
    line [744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828, 833, 835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 865]
```

2026-11-20 744 → 2026-12-19 865（+121）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `81f3d5c7d737` · [字段定义](../../DATASET.md)*
