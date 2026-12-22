# xiabai2008/ruoyi-scan

⭐ 90 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/xiabai2008/ruoyi-scan) · [官网](https://xiabai2008.github.io/ruoyi-scan/) · 个人维护 · 中文 README

**面向安全人员的若依框架专项漏洞扫描器**

针对若依（RuoYi）及其二开变体的漏洞扫描工具，插件化架构含 82 个 POC 插件，覆盖 RuoYi 五种变体、Spring Boot、JeecgBoot、芋道 yudao 的漏洞检测。核心机制为三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常强制标 UNKNOWN；支持 WAF 绕过、漏洞利用链、nuclei 模板兼容执行、AI 生成 POC 与报告解读、7 种格式报告输出、Web API 与 Docker 部署。能力声明基于自建仿真靶场的 Ground Truth 实测，明确标注适用边界；SIEM 导出与分布式扫描已声明弃用。提供 pip、exe、桌面端、源码与 Docker 多种分发形态。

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

- 三态判定（CONFIRMED/SAFE/UNKNOWN），网络异常强制 UNKNOWN 不冒充 SAFE
- 82 个 POC 插件含 CVE/CNVD 映射，RuoYi 5 变体识别与逐版本 POC 过滤
- AI POC 生成（--ai，LLM 自验证回灌）与 AI 报告解读（--ai-report）
- nuclei 模板兼容执行（http 协议子集）+ 11 种 WAF 绕过策略

## 适用场景

- 对若依及二开项目做授权漏洞扫描与三态判定
- 安全服务交付中生成等保 2.0/OWASP 映射的多格式报告
- 用自建靶场复现扫描器的检出指标
- CI/CD 中以 SARIF 集成 GitHub Code Scanning

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。
> L262: |AI POC 生成|`--ai` 自然语言生成插件（LLM 自验证回灌，无 Key 降级规则模板）+ `--ai-validate` 生成即验证 / `--ai-triage` UNKNOWN 智能降噪|
> L14: > 一款合法授权的**若依（RuoYi）专项漏洞扫描器**，插件化架构，三态判定（CONFIRMED / SAFE / UNKNOWN）。

## 星数曲线

```mermaid
xychart-beta
    title "xiabai2008/ruoyi-scan 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 56 --> 93
    line [59, 70, 72, 75, 77, 78, 80, 81, 82, 83, 84, 86, 87, 90]
```

2026-11-23 59 → 2026-12-22 90（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `eaacc8c1af5e` · [字段定义](../../DATASET.md)*
