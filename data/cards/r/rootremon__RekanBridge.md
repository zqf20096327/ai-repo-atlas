# rootremon/RekanBridge

⭐ 8 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rootremon/RekanBridge) · 个人维护 · 中文 README

**让 AI agent 通过无障碍服务操控你自己的 Android 手机**

由三部分组成：Android 无障碍伴侣 App（读屏、点击、输入、打开应用）、自部署在 Cloudflare Workers 上的中继（AES-256-GCM 端到端加密，中继只见密文，命令队列 TTL 60s/结果 120s）、Python CLI（rb3）。提供屏幕元素引用与增量快照、带 expect 守卫的多步程序、技能编译与回放、20 个固定意图快捷方式、ML Kit 本地 OCR，以及会话开关、敏感操作确认、银行类应用封锁、审计日志等安全机制。适合想用自己的手机给 agent 做自动化操作的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 受守卫的多步程序与技能编译回放（屏幕指纹不匹配时拒绝回放）
- 端到端加密中继，用户自部署于 Cloudflare Workers 免费额度
- 安全机制：会话开关、敏感操作手机端确认、银行/设置/锁屏永不操作、审计日志
- ML Kit 本地 OCR 与模板匹配，覆盖无障碍树描述不了的画面

## 适用场景

- 让 AI agent 替我在自己的手机上执行多步操作任务
- 把成功跑通的自动化流程编译成技能，之后一键回放
- 用本地 OCR 读取 WebView/画布类界面的文字

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: RekanBridge lets an AI agent (or any program you run) operate **your own
> L37: - **Guarded programs** — a JSON list of steps runs on the phone in one round
> L41: - **Skills: compile & replay** — a successful guarded program can be compiled

## 星数曲线

```mermaid
xychart-beta
    title "rootremon/RekanBridge 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-20", "2026-12-28", "2026-12-31"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-14 6 → 2026-12-31 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 low · 依据 README sha `1ba7fb28f3a0` · [字段定义](../../DATASET.md)*
