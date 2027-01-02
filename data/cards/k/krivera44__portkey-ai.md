# krivera44/portkey-ai

⭐ 660 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/krivera44/portkey-ai) · [官网](https://krivera44.github.io/portkey-ai/) · 个人维护

**面向后端工程师的 LLM 网关：路由、回退与缓存**

开源 LLM 网关项目在 Windows 10/11 上的参考页面，以虚构用户问答形式描述日常工作流：在应用与各模型服务商之间充当中间层，集中管理路由规则、回退目标与缓存配置；核心机制包括 Virtual Keys 托管服务商密钥、带 slug 的 Config（含主目标与回退目标）、按 slug 过滤的请求日志查看与导出、缓存命中率观察。配置可导出 JSON 随应用代码版本化。MIT 许可，版本 2026.1。页面自述为独立撰写的参考文档，与 Portkey AI 维护者无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 网关集中管理路由规则、回退与缓存
- Virtual Keys 托管各服务商密钥
- Config 以 slug 引用，切换模型仅改配置
- Logs 视图支持按 slug 过滤与导出

## 适用场景

- 把分散在各处的 LLM 调用路由与回退逻辑收敛到网关统一管理
- 在 Windows 开发机与 Linux 生产节点间部署多模型应用后端
- 轮换服务商密钥时不改动应用的环境配置

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Portkey AI - LLM gateway, provider routing, fallback caching, Windows backend
> L25: It sits between my app and every model provider. Requests go through the gateway, and I get routing rules, fallback

## 星数曲线

```mermaid
xychart-beta
    title "krivera44/portkey-ai 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 618
    line [51, 175, 250, 376, 434, 493, 558, 567, 567]
```

2026-12-24 51 → 2027-01-02 567（+516）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `9f2d5cd50151` · [字段定义](../../DATASET.md)*
