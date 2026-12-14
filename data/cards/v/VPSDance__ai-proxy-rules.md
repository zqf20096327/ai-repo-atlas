# VPSDance/ai-proxy-rules

⭐ 844 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/VPSDance/ai-proxy-rules) · [官网](https://vps.dance/) · 个人维护 · 中文 README

**AI 服务代理分流规则集：每日更新、多客户端适配**

整合 v2fly、blackmatrix7 等上游域名规则，去重合并并针对 OpenAI、Anthropic 等服务补充来源，生成按范围（global/cn/all）与用途（coding/model/media）组织的分流规则集。通过 jsDelivr 提供订阅地址，适配 Clash/Mihomo、sing-box、Surge、Shadowrocket、Loon、Stash、Quantumult X、Egern 等客户端。维护侧提供 pnpm 脚本完成同步、生成、校验，GitHub Actions 自动更新。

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

- 每日自动更新，整合多上游来源并去重补全
- 按范围（global/cn/all）与用途（coding/model/media）多维度规则集
- 覆盖 Clash/Mihomo、sing-box、Surge 等 8 种客户端格式
- 维护流程含 pnpm sync/generate/check/test 与 GitHub Actions 自动化

## 适用场景

- 给代理客户端添加 AI 服务的分流规则
- 将编程工具、模型 API、AI 生成媒体分别路由到不同节点
- 单独订阅某个 AI 服务（如 Anthropic/Claude）的域名规则

## 场景标签

 · 领域:网络工具/代理规则

## 证据(README 行号)

> L7: AI 服务分流规则, 每日自动更新. 整合 v2fly, blackmatrix7 等上游并合并去重; 针对 OpenAI, Anthropic 等热门服务汇集更多来源, 补全遗漏并修正规则. 海外与中国 AI 服务分别汇总, 支持
> L14: |按用途|`coding`: 编程工具; `model`: 模型与 API; `media`: 图片, 视频和音频生成. 均含中国及海外服务|
> L163: data/sources/   人工维护的来源配置

## 星数曲线

```mermaid
xychart-beta
    title "VPSDance/ai-proxy-rules 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 800 --> 848
    line [804, 807, 813, 820, 826, 827, 834, 839, 842, 844]
```

2026-12-03 804 → 2026-12-14 844（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f655a39bfffd` · [字段定义](../../DATASET.md)*
