# Vulnpire/Banshee-AI

⭐ 11 · Go · MIT · 推送 2026-03-08 · [GitHub](https://github.com/Vulnpire/Banshee-AI) · [官网](https://vulnpire.github.io/Banshee-AI/) · 个人维护

**面向安全研究者的 AI 辅助搜索引擎 dorking/OSINT 工具**

Go 编写的命令行工具，用自然语言提示生成搜索引擎 dork，在 Google CSE 与 Brave Search 上执行，查找暴露文档、敏感配置、管理面板等。支持多引擎执行、去重输出、SMART 优化、按目标学习的历史情报复用、多语言 dork、技术检测与 CVE 关联 dork、定时重复扫描，以及文档/响应/代码内容分析。AI 功能依赖外部 gemini-cli 与 API key，为可选路径；传统手工 dork 模式不依赖 AI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言提示经 AI 生成 dork 并直接执行扫描
- SMART/LEARN 模式复用历史扫描情报优化后续 dork
- 文档、响应与代码内容分析，敏感指标过滤
- stdin/文件驱动的管道式批量扫描与去重输出

## 适用场景

- 漏洞赏金项目中搜索目标的暴露文档与备份文件
- 排查泄露的配置文件、密钥与调试端点
- 对域名列表做周期性监测式侦察
- 与 subfinder 等工具串联构建侦察流水线

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L125: For AI prompt-based dork generation, Banshee can use `gemini-cli`.
> L134: - You can use Banshee without every feature enabled.

## 星数曲线

```mermaid
xychart-beta
    title "Vulnpire/Banshee-AI 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-30 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `863a66b571c1` · [字段定义](../../DATASET.md)*
