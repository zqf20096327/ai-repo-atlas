# acoyfellow/my-ax

⭐ 43 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/acoyfellow/my-ax) · 个人维护

**单人自托管的个人 AI Agent 运行环境（部署于 Cloudflare）**

作者自用的个人 AI 操作环境，部署在 Cloudflare（Workers、Durable Objects、D1、KV、R2、Workers AI、Browser Rendering）之上，以 Cloudflare Access 为唯一信任边界。Agent 可在多种表面执行动作：零容器 Spore 单元、常驻 Personal Apps、持久 Linux 沙箱（快照至 R2）、经出站配对的真实机器、Canvas 组件与公共网页浏览。提供 WebRTC 全双工语音、24/7 自主任务（Autonomous Missions）、带预算与验证回执的子 Agent 委派、90 天运行追踪查询（brain_query），以及 SIGKILL 级停止按钮。README 明确声明非通用产品、无 onboarding、无多租户与向后兼容承诺。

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

- 以 Cloudflare Access 为唯一信任边界，个人机器零入站端口
- 多种 Agent 执行表面：Spores、Personal Apps、持久沙箱、配对真实机器
- WebRTC 全双工语音与 24/7 自主 Mission（预算/tick 上限、二值验证门）
- 每次运行生成回执，brain_query 可查 90 天速度/成本/工具/错误

## 适用场景

- 自托管一个围绕个人设备与习惯构建的 AI Agent 环境
- 让 Agent 在沙箱和配对机器上写文件、跑命令并留审计回执
- 通过语音对话或异步 Mission 让 Agent 自主执行任务后回来查看结果

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: > My AX is a one-person personal AI operating environment on Cloudflare — built around my own machines, habits, tast
> L19: - **One identity owns everything.** Cloudflare Access is the sole trust boundary — browser sessions, **Managed OAut
> L40: - **Frontier + Workers AI catalog.** Routes across Anthropic (`Opus/Sonnet 5.6`, `Opus/Sonnet/Haiku 5.5`, `Fable 5.

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/my-ax 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 43, 43]
```

2026-11-25 40 → 2026-12-24 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `345636efacfd` · [字段定义](../../DATASET.md)*
