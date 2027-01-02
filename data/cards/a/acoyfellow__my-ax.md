# acoyfellow/my-ax

⭐ 43 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/acoyfellow/my-ax) · 个人维护

**个人自托管的 Cloudflare AI agent 运行环境**

面向单一操作者的个人 AI agent 环境，部署在 Cloudflare（Workers、Containers、D1、KV、R2、Durable Objects、Access）。Agent 可在零容器 Spore 单元、持久 Linux 沙箱、已配对个人机器上写文件与执行命令，通过 Signet 代理对外发 least-privilege 凭据；支持语音（WebRTC 实时模型）、自主 Mission 循环、子 agent 并行委派、MCP 接入与 90 天运行轨迹查询。README 明确声明这是作者个人的单租户环境，无引导向导、无向后兼容承诺，仅供 fork 参考加固模式。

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

- agent 可在沙箱/配对机器上写文件并执行命令，动作可审计且可 SIGKILL 终止
- Signet 代理使容器零原始凭据，强制 repo 白名单与受保护分支
- 零容器 Spores（Durable Object 单元，Plan 9 风格 /mnt/* VFS、原子检查点）
- 语音模式支持 OpenAI Realtime / Gemini Live / Workers AI 多后端

## 适用场景

- 自托管一个可操作文件与命令的个人 AI agent
- 参考其沙箱隔离与凭据代理加固模式
- 通过语音或异步 Mission 让 agent 长时间执行任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > My AX is a one-person personal AI operating environment on Cloudflare — built around my own machines, habits, tast
> L22: - **Voice-first or async — never babysitting a spinner.** Talk full-duplex over WebRTC (`GPT Live 1.2`, `GPT Realti
> L42: - **Frontier + Workers AI catalog.** Routes across Anthropic (`Opus/Sonnet 5.6`, `Opus/Sonnet/Haiku 5.5`, `Fable 5.

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/my-ax 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 40 --> 45
    line [41, 42, 43, 44, 43, 43]
```

2026-12-03 41 → 2027-01-02 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9dfbf87da1a2` · [字段定义](../../DATASET.md)*
