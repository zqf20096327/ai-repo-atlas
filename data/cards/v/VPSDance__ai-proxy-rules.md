# VPSDance/ai-proxy-rules

⭐ 870 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/VPSDance/ai-proxy-rules) · [官网](https://vps.dance/) · 个人维护 · 中文 README

**面向代理客户端的 AI 服务分流规则集，每日自动更新**

整合 v2fly、blackmatrix7 等上游域名规则并合并去重，针对 OpenAI、Anthropic 等服务汇集额外来源补全与修正；按范围（all/global/cn）、用途（coding/model/media）与单个服务组织规则集，输出 Clash/Mihomo YAML、sing-box JSON、Surge list 等格式供订阅。规则通过 jsDelivr CDN 分发，维护端提供 pnpm 同步/生成/校验脚本并由 GitHub Actions 自动更新。本仓库只提供规则数据，不包含代理功能本身。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 海外与中国 AI 服务分别汇总，支持 8 种代理客户端格式
- 按范围、用途与单个服务多维组织规则集
- 每日自动更新，上游故障时用响应缓存兜底
- 覆盖 OpenAI/Anthropic/Gemini 等 60+ 海外与 15+ 中国 AI 服务

## 适用场景

- 让代理客户端把 ChatGPT、Claude 等流量分流到指定节点
- 按编程工具、模型 API、媒体生成等用途细分管理 AI 流量
- 同时追踪国内外 AI 服务的域名规则更新

## 场景标签

 · 领域:网络工具/代理规则

## 证据(README 行号)

> L7: AI 服务分流规则, 每日自动更新. 整合 v2fly, blackmatrix7 等上游并合并去重; 针对 OpenAI, Anthropic 等热门服务汇集更多来源, 补全遗漏并修正规则. 海外与中国 AI 服务分别汇总, 支持
> L49: ## 支持的服务

## 星数曲线

```mermaid
xychart-beta
    title "VPSDance/ai-proxy-rules 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 798 --> 876
    line [804, 807, 813, 820, 826, 827, 834, 839, 842, 844, 847, 853, 854, 864, 869, 870]
```

2026-12-03 804 → 2026-12-20 870（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7ba21c90ca2a` · [字段定义](../../DATASET.md)*
