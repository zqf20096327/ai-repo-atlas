# xiabai2008/ruoyi-scan

⭐ 83 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**若依框架专项漏洞扫描器：三态判定、插件化 POC、AI 生成**

面向若依（RuoYi）及国产 Java 框架生态的合法授权漏洞扫描工具：插件化架构覆盖 82 个 POC（含 RuoYi 5 变体识别、Spring Boot、JeecgBoot、芋道 yudao），核心机制是 CONFIRMED/SAFE/UNKNOWN 三态判定——网络异常强制 UNKNOWN 不冒充 SAFE。支持 WAF 绕过、漏洞利用链 DAG 编排、7 种格式报告、批量与分布式扫描、FastAPI Web API、nuclei 模板兼容执行，以及 --ai 自然语言生成插件与 AI 报告解读（无 Key 时降级为规则模板）。能力声明基于自建仿真靶场的 GT 指标，作者明确列出适用边界。提供 pip、免安装 exe、桌面端单文件与 Docker 多种分发形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常强制 UNKNOWN
- 82 个 POC 插件 + 5 种若依变体识别 + 逐版本感知过滤
- nuclei-templates YAML 模板兼容执行（http 协议子集）
- --ai 自然语言生成插件，--ai-validate 生成即验证，--ai-triage UNKNOWN 降噪

## 适用场景

- 对若依二开项目做授权渗透测试与漏洞确认
- 安服交付场景生成多格式报告并做整改复测
- CI/CD 中接入 SARIF 扫描门禁
- 在自建靶场上复现扫描器的 Precision/Recall 指标

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L248: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证 / `--ai-triage` UNKNOWN 智能降噪|
> L109: > Ruoyi-Scan **不与 nuclei / xray 竞争，而是互补** —— 它们负责广度，我们负责若依生态的深度与判定纪律。

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 55 --> 84
    line [57, 58, 59, 70, 72, 75, 77, 78, 80, 81, 82, 82]
```

2026-11-18 57 → 2026-12-17 82（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a5863161dfa5` · [字段定义](../../DATASET.md)*
