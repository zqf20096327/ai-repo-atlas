# hevnsnt/CVEngine

⭐ 828 · Python · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/hevnsnt/CVEngine) · 个人维护

**自托管外部攻击面评估平台，持续发现资产并验证漏洞**

自托管的外部攻击面与漏洞评估平台：输入域名后持续发现子域名、地址与证书，建立可搜索的主机/端口/服务清单，并使用 Nuclei、nmap 等开源扫描器对每台主机进行评估。CVE 情报每 30-60 分钟读取 cve.now、CISA KEV、EPSS 等源，通过 Sentinel 以只读检查在主机上复现匹配。AI 评审与 AI 起草检查默认关闭，由管理员开启，模型可自选云端或本地，无模型时平台仍可发现、扫描、匹配与验证。通过 Docker Compose 安装，GPL-3.0 许可。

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
- CVE 与主机产品版本匹配，Sentinel 只读复现并保留证据
- AI 评审与 AI 起草 Nuclei 模板默认关闭，支持云端或本地模型
- 暴露密钥清单（Kingfisher/TruffleHog）支持 SARIF/JSON 导出

## 适用场景

- 持续盘点组织暴露在互联网上的资产
- 新 CVE 公布后确认哪些主机受影响并有证据
- 降低漏洞扫描的误报并按风险排序待修复项
- 在内部网络部署 Sentinel 扫描内部资产

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02"]
    y-axis "stars" 371 --> 869
    line [412, 437, 465, 531, 545, 557, 691, 703, 710, 711, 715, 719, 738, 739, 742, 743, 744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828]
```

2026-10-28 412 → 2026-12-02 828（+416）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `d78d7b7baf2f` · [字段定义](../../DATASET.md)*
