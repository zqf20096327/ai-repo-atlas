# VPSDance/ai-proxy-rules

⭐ 807 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/VPSDance/ai-proxy-rules) · [官网](https://vps.dance/) · 个人维护 · 中文 README

**AI 服务代理分流规则集：每日更新，适配主流代理客户端**

整合 v2fly、blackmatrix7 等上游来源并合并去重的 AI 服务分流规则集，针对 OpenAI、Anthropic 等服务汇集更多来源以补全遗漏并修正规则。按范围（all/global/cn）、用途（coding/model/media）和单个服务组织订阅地址，海外与中国 AI 服务分别汇总。以 jsDelivr CDN 分发 YAML/JSON/list 格式规则文件，支持 Clash/Mihomo、sing-box、Surge、Shadowrocket、Loon、Stash、Quantumult X 和 Egern 客户端；维护侧提供 pnpm 脚本生成规则并由 GitHub Actions 自动同步。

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

- 每日自动更新，整合 v2fly、blackmatrix7 等上游并合并去重
- 按范围/用途/单个服务三种维度组织规则集订阅地址
- 海外与中国 AI 服务分别汇总，覆盖 100 余项服务
- 适配 Clash/Mihomo、sing-box、Surge 等 8 类代理客户端

## 适用场景

- 在 Clash/Mihomo 中将 OpenAI、Claude 等服务流量分流到指定节点
- 按编程工具、模型 API、媒体生成等用途分类管理代理规则
- 汇总中国大陆与海外 AI 服务的域名分流配置

## 场景标签

 · 领域:网络工具/代理规则配置

## 证据(README 行号)

> L7: AI 服务分流规则, 每日自动更新. 整合 v2fly, blackmatrix7 等上游并合并去重; 针对 OpenAI, Anthropic 等热门服务汇集更多来源, 补全遗漏并修正规则. 海外与中国 AI 服务分别汇总, 支持
> L9: ## 规则订阅
> L161: ```text

## 星数曲线

```mermaid
xychart-beta
    title "VPSDance/ai-proxy-rules 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 803 --> 808
    line [804, 807]
```

2026-12-03 804 → 2026-12-04 807（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `261bca066784` · [字段定义](../../DATASET.md)*
