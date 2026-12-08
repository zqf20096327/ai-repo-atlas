# hevnsnt/CVEngine

⭐ 845 · Python · GPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/hevnsnt/CVEngine) · [官网](https://cvengine.live) · 个人维护

**自托管外部攻击面评估平台：资产发现+CVE验证+AI分诊**

自托管的外部攻击面与漏洞评估平台：输入域名后持续发现暴露的子域名、地址与证书，构建 Shodan 风格的资产清单，并用内置扫描器与可部署的 Sentinel 节点评估每台主机。平台每 30 分钟至 1 小时读取 CVE 情报源（CISA KEV、EPSS 等），将新 CVE 匹配到受影响主机，用六种只读检查在 Sentinel 上复现并保留证据。AI 功能包括起草只读检测脚本与评审疑似误报，默认关闭，支持云端或本地模型。面向企业安全团队，GPL-3.0，Docker Compose 部署，浏览器安装向导。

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

- 持续资产发现与 Shodan 风格可搜索清单
- CVE 匹配后在 Sentinel 上以只读检查复现并保留证据
- AI 分诊与 AI 起草检查默认关闭，规则优先于 AI，硬证据设不可降低的下限
- 暴露密钥实时核验与密码学就绪评估，可导出 SARIF/JSON/CycloneDX CBOM

## 适用场景

- 持续盘点组织暴露在互联网上的子域名、端口与证书
- 跟踪新 CVE 情报并验证是否真正影响自有主机
- 发现并核验泄露的密钥、开放数据库与管理入口
- 评估 TLS/SSH 服务的密码学强度与后量子就绪状态

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L38: - **Floors.** Hard evidence sets a floor the model cannot go below: a template hit, a database that answered or a v

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 676 --> 857
    line [691, 703, 710, 711, 715, 719, 738, 739, 742, 743, 744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828, 833, 835, 839, 840, 842, 842]
```

2026-11-08 691 → 2026-12-08 842（+151）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f3bde1f7a8ca` · [字段定义](../../DATASET.md)*
