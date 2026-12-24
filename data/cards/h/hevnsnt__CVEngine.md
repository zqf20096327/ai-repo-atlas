# hevnsnt/CVEngine

⭐ 890 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 组织维护

**给企业的自托管外部攻击面评估与 CVE 验证平台**

cvENGINE 是自托管的外部攻击面管理与漏洞评估平台：给定域名后持续发现暴露的子域名、地址与证书，形成 Shodan 式资产清单；用开源扫描器评估主机，将 CVE 流与主机版本匹配，并由 Sentinel 以只读检查复现证明。AI 功能默认关闭：AI 可起草只读检测脚本（经系统验证后运行）、审核 finding 降噪，支持自带模型密钥（Anthropic/OpenAI/OpenRouter）或本地模型。以 Docker Compose 自托管，另有托管付费服务。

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

- 持续资产发现与 Shodan 式可搜索清单
- CVE 流匹配主机版本，Sentinel 只读检查复现并保留证据
- AI 审核与 AI 起草检测脚本均默认关闭、可自定义模型（云或本地）
- 机密清单（Kingfisher/TruffleHog）与 SARIF/JSON 导出

## 适用场景

- 持续监控公司外部暴露资产与新 CVE 影响面
- 在私有网络内部署 Sentinel 扫描内部资产
- 用 AI 复核漏洞报告减少误报

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L49: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L57: |**Set up in the browser**|`install.sh` is a thin bootstrap. A setup wizard takes your organization, project and fi

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 733 --> 904
    line [747, 776, 807, 817, 822, 826, 828, 833, 835, 839, 840, 842, 845, 846, 847, 849, 852, 862, 864, 865, 867, 877, 884, 890]
```

2026-11-25 747 → 2026-12-24 890（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `3a5bcc83abc8` · [字段定义](../../DATASET.md)*
