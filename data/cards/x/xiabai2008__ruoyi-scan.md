# xiabai2008/ruoyi-scan

⭐ 82 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**面向安全人员的若依（RuoYi）框架专项漏洞扫描器**

针对若依及国产 Java 生态（Spring Boot / JeecgBoot / 芋道 yudao）的漏洞扫描器，提供 77 个 POC 插件、5 种若依变体识别、版本感知过滤，并对每个结果输出三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常强制 UNKNOWN。支持批量扫描、7 种格式报告、WAF 绕过、漏洞利用链、FastAPI Web API 与 Docker 部署。AI 部分为 --ai 自然语言生成 POC 插件与 --ai-report 报告解读，无 Key 时降级为规则模板。能力数字基于自建仿真靶场实测，作者声明尚未经过大规模实战检验。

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

- 三态判定机制：CONFIRMED/SAFE/UNKNOWN，接口 401/403/429 如实改判 UNKNOWN
- 77 个 POC 插件含 CVE/CNVD 映射，兼容执行 nuclei http 协议模板
- AI POC 生成（LLM 自验证回灌）与 AI 报告解读，无 Key 降级规则模板
- 提供终端 exe、桌面单文件版、pip 包与 Docker 镜像四种分发形态

## 适用场景

- 对政企若依二开项目做授权漏洞扫描与三态判定
- 渗透测试后生成 HTML/Word/SARIF 等多格式交付报告
- 用自建靶场复现和复核扫描器的检出指标
- CI/CD 中按严重度阈值做安全门禁（SARIF 输出）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L248: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证 / `--ai-triage` UNKNOWN 智能降噪|
> L109: > Ruoyi-Scan **不与 nuclei / xray 竞争，而是互补** —— 它们负责广度，我们负责若依生态的深度与判定纪律。

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 13 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16"]
    y-axis "stars" 54 --> 84
    line [56, 57, 58, 59, 70, 72, 75, 77, 78, 80, 81, 82, 82]
```

2026-11-17 56 → 2026-12-16 82（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f876dc12161b` · [字段定义](../../DATASET.md)*
