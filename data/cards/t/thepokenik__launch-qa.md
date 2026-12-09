# thepokenik/launch-qa

⭐ 3 · MIT · 推送 2026-10-28 · [GitHub](https://github.com/thepokenik/launch-qa) · 个人维护

**指导 agent 用五种模拟用户画像审计 Web 应用 UX 的技能**

launch-qa 是一个面向可接受 skills 的 agent 的技能包：引导 agent 用真实浏览器执行五条隔离的首用旅程（急躁、怀疑、移动端 375px/慢速 3G、非英语母语、Breaker），记录证据、按优先级归组 UX 摩擦点；提供代码访问时可修复确认的问题并复验。通过 npx skills 安装到 Codex 等 agent，Playwright CLI 为可选浏览器路径。README 声明模拟旅程不替代专业 QA、可访问性评估或真实用户研究，且仅在 Windows 本地 landing 页做过一次验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种模拟首用用户画像的隔离旅程审计，统一成功判据
- 输出含复现步骤、预期/实际、影响、严重度与证据的分组报告
- 可请求 agent 修复确认问题并重放受影响旅程验证
- 移动端画像支持 375px 视口与慢速 3G 网络模拟

## 适用场景

- Web 应用上线前让 agent 自动走查首用流程
- 用 Breaker 画像测试无效输入与重复点击等边界操作
- 审计后让 agent 在代码库内修复并复测问题

## 场景标签

`浏览器自动化` `代码审查` · 领域:效率与自动化

## 证据(README 行号)

> L7: `launch-qa` orienta um agente a auditar cinco jornadas simuladas de primeiro uso, da entrada de uma aplicação web at
> L21: - Um agente que aceite skills, acesso a um navegador real controlável e sessões isoladas; a lógica da skill não exi
> L27: Requer Node.js 22.20 ou superior e Git para o instalador de skills. A skill é distribuída diretamente pelo GitHub; 

## 星数曲线

```mermaid
xychart-beta
    title "thepokenik/launch-qa 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `5160b6fde782` · [字段定义](../../DATASET.md)*
