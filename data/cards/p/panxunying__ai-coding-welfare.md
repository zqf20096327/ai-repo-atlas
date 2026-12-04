# panxunying/ai-coding-welfare

⭐ 1,460 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/panxunying/ai-coding-welfare) · [官网](https://panxunying.github.io/ai-coding-welfare/) · 个人维护 · 中文 README

**为 AI 编程用户汇总免费额度的中转/公益站点导航**

收录十余个提供免费额度的 API 中转站与公益站，表格列出各站首日可得额度、签到机制、兼容协议（Anthropic/OpenAI）、注册要求与邀请码；站点数据由脚本抓取公开接口自动生成，并提供按次/按量折算、可用性历史、变动日志与 Atom 订阅。配套一键配置脚本（bash/PowerShell）写好 Claude Code 环境变量，逐站给出环境变量、Codex CLI config 与通用客户端配置示例及风险提示（倍率、站内刀计价、SLA 缺失等）。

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

- 站点表格含首日额度、协议、模型与注册门槛，脚本自动抓取更新
- 一键脚本写入 Claude Code 环境变量（bash/PowerShell）
- 逐站提供 Claude Code/Codex CLI/通用客户端接入配置与连通性自测
- 含倍率折算、站点可用性快照与变动日志

## 适用场景

- 想找免费额度来跑 Claude Code 或 Codex CLI
- 对比各中转站的协议兼容性与每日签到额度
- 按脚本快速完成某站的 API Key 接入配置

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L5:  免费额度 · 白嫖 Claude Code / Codex / Cursor 的中转与公益站合集
> L69: # 交互式写好 Claude Code 的环境变量（macOS / Linux，需要 Node.js）
> L93: - Anthropic 与 OpenAI 两条原生路由都开着（不带 key 探 /v1/messages 与 /v1/chat/completions 都回 New API 的 401 Invalid token），Claude 

## 星数曲线

```mermaid
xychart-beta
    title "panxunying/ai-coding-welfare 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1140 --> 1489
    line [1203, 1214, 1169, 1291, 1305, 1307, 1311, 1316, 1320, 1334, 1344, 1353, 1366, 1372, 1380, 1385, 1394, 1402, 1410, 1419, 1423, 1428, 1435, 1444, 1453, 1460]
```

2026-11-01 1,203 → 2026-12-04 1,460（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `10f0ef2ce87a` · [字段定义](../../DATASET.md)*
