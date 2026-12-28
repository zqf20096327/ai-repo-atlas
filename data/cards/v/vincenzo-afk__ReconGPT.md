# vincenzo-afk/ReconGPT

⭐ 39 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vincenzo-afk/ReconGPT) · [官网](https://recon-gpt.vercel.app) · 个人维护

**面向安全分析师的被动 OSINT 侦察案卷系统，带 AI 分析助手**

面向授权渗透测试前期的侦察工作：接受域名、IP、URL、邮箱、用户名、组织、电话或 ASN，运行 52 个被动收集模块（证书透明、DNS、WHOIS、威胁情报等），通过 SSE 实时流式返回发现，按 direct/corroborated/context/lead 四级标注证据质量，并提供实体关系图与 Markdown/CSV/STIX 2.1 等导出格式。交叉分析规则为确定性实现，不依赖 AI 提供商；AI 分析师基于本次运行的存量证据回答，可指向本地 OpenAI 兼容端点。需 Node 22、pnpm 与 MySQL 兼容数据库；CLI 模式可脱离数据库与 AI 运行。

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

- 52 个被动收集模块 + 1 个默认关闭的直接检查，按目标类型选择模块
- 证据质量分级（direct/corroborated/context/lead）与来源健康追踪
- AI 分析师仅基于本 run 存量证据回答，引用不存在或编造的 CVE/主机名会被标记
- 导出支持 Markdown、CSV、GEXF、STIX 2.1 等，CLI 可配合 CI 做变更监控

## 适用场景

- 授权渗透测试前收集目标攻击面的公开证据
- 按预设（攻击面/Web 应用/漏洞/邮件品牌）做被动侦察
- 定时任务中监控目标资产的公开信息变化
- 在实体图谱中从已有发现出发做关联调查

## 场景标签

`网络安全` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L18: ReconGPT is built for the first practical question in an investigation: **what can be corroborated from public info
> L46: After collection, `server/recon/deep/correlation.ts` joins findings that mean more together than alone. For example
> L122: - Without an AI provider, or when one fails, the analyst answers from the evidence by fixed rules and says so.

## 星数曲线

```mermaid
xychart-beta
    title "vincenzo-afk/ReconGPT 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 38 --> 40
    line [39, 39]
```

2026-11-29 39 → 2026-12-28 39（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8cab89812025` · [字段定义](../../DATASET.md)*
