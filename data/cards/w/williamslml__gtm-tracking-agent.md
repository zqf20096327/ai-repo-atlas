# williamslml/gtm-tracking-agent

⭐ 4 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/williamslml/gtm-tracking-agent) · 个人维护

**聊天即建 GTM/GA4 埋点的 Windows 桌面应用，人工审批发布**

面向营销与站点分析场景的 Electron 桌面应用：用户在聊天中描述要追踪的事件，应用在 GTM workspace 中生成 tags、triggers 与 variables，用 Playwright 驱动的真实浏览器测试，仅在人工审批后发布。包含待审列表、发布历史与回滚、事件目录定期复查、GA4 监控告警与团队事件命名知识库。需 Windows、Node.js 22+、GTM/GA4 账号与一个 AI 服务密钥；团队空间依赖部署者自己的 Cloudflare 账号。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天生成 GTM tags/triggers/variables 并在真实浏览器中 QA 测试
- 发布须人工审批，审批一次性且会过期
- 支持 GA4、Google Ads、Meta、TikTok、LinkedIn 等平台官方模板
- 本地数据存储，聊天记录加密

## 适用场景

- 用自然语言为站点添加转化与点击追踪
- 团队协作管理 GTM 埋点发布审批
- 监控 GA4 数据异常并回滚错误发布

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Una aplicación de escritorio que crea, prueba y publica el tracking de tu sitio en Google Tag Manager y GA4.**
> L29: Pide en el chat lo que quieres medir, por ejemplo "mide los clics del botón Comprar en la portada". La app prepara 

## 星数曲线

```mermaid
xychart-beta
    title "williamslml/gtm-tracking-agent 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `96a8c4412fe6` · [字段定义](../../DATASET.md)*
