# xiabai2008/ruoyi-scan

⭐ 75 · Python · MIT · 推送 2026-11-23 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**给安全人员用的若依框架专项漏洞扫描器**

面向若依（RuoYi）及国产 Java 框架生态的专项漏洞扫描工具，提供插件化架构（63 个 POC 插件）、三态判定（CONFIRMED/SAFE/UNKNOWN）、5 种若依变体识别与版本感知 POC 过滤。支持 WAF 绕过、漏洞利用链编排、7 种格式报告输出、FastAPI Web API、批量与分布式扫描。AI 部分为可选功能：`--ai` 自然语言生成 POC 插件、`--ai-report` 生成漏洞分析报告，无 Key 时降级为规则模板。作者声明验证基于自建靶场，未承诺检出率。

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

- 三态判定机制：网络异常时强制 UNKNOWN，不冒充 SAFE
- 63 个专项 POC 插件，含 CVE/CNVD 编号与影响版本区间映射
- 兼容执行 nuclei-templates YAML 模板（http 协议子集）
- 桌面端单文件 exe 分发，引擎在编译期嵌入

## 适用场景

- 对政企二开若依项目做授权漏洞扫描与判定
- 渗透测试后输出等保 2.0 / OWASP 章节映射的合规报告
- CI/CD 中以 SARIF 格式接入 GitHub Code Scanning 做回归门禁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L227: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证 / `--ai-triage` UNKNOWN 智能降噪|
> L229: |批量扫描|`-f targets.txt` 多目标 + 批量汇总报告|

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 42 --> 78
    line [46, 47, 48, 45, 53, 54, 55, 56, 57, 58, 59, 70, 72, 75]
```

2026-10-28 46 → 2026-11-30 75（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `985f6c8d834a` · [字段定义](../../DATASET.md)*
