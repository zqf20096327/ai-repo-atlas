# hevnsnt/CVEngine

⭐ 835 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/hevnsnt/CVEngine) · 组织维护

**自托管外部攻击面评估平台：持续发现资产并验证漏洞**

cvENGINE 是自托管的外部攻击面与漏洞评估平台：输入域名后持续发现暴露的子域名、地址与证书，构建 Shodan 风格资产清单；每 30 分钟至每小时读取 CVE 订阅源（CISA KEV、EPSS 等）并与主机产品版本匹配；Sentinel 以六种只读检查复现匹配并保留证据。AI 功能包括起草 Nuclei 模板、分诊与误报审查，默认关闭、有每日上限与规则约束（模型无法单独确认发现），支持云端或本地模型。AI 关闭时平台仍可发现、扫描、匹配与验证。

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

- 持续 CVE 订阅监控，按产品与受影响版本范围匹配主机
- Sentinel 只读复现检查并保留命令与结果证据
- AI 审查默认关闭，规则优先于 AI，硬证据设确认下限
- 秘密清点（Kingfisher/TruffleHog）在线验证暴露密钥，导出 SARIF/JSON

## 适用场景

- 持续监控组织域名的外部暴露资产与证书变化
- 新 CVE 出现后确认哪些主机实际受影响并获得复现证据
- 清点代码托管与存储中的暴露密钥并验证其可达范围
- 按风险排序处理需要人工处理的发现列表

## 场景标签

`网络安全` `工作流自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L27: **Bring your own AI:** Anthropic, OpenAI or OpenRouter on your own key, or fully local with Ollama, LM Studio or vL
> L45: cvENGINE is a self-hosted external attack surface and vulnerability assessment platform. Give it your domains and i
> L38: - **Floors.** Hard evidence sets a floor the model cannot go below: a template hit, a database that answered or a v

## 星数曲线

```mermaid
xychart-beta
    title "hevnsnt/CVEngine 星数(近 27 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 428 --> 872
    line [465, 531, 545, 557, 691, 703, 710, 711, 715, 719, 738, 739, 742, 743, 744, 745, 747, 748, 747, 776, 807, 817, 822, 826, 828, 833, 835]
```

2026-10-30 465 → 2026-12-04 835（+370）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `aedea7532fee` · [字段定义](../../DATASET.md)*
