# dilpreet92/coldtrail

⭐ 17 · JavaScript · MIT · 推送 2026-11-16 · [GitHub](https://github.com/dilpreet92/coldtrail) · [官网](https://trycanonical.ai) · 个人维护

**面向独立创始人的本地优先冷邮件外联工具，从发现到起草发送**

单二进制 Rust 程序，启动后在浏览器打开本地应用。用户用自然语言描述目标客户画像，通过 Canonical 检索经核验的长尾公司，agent 按 source→enrich→draft 流程找出创始人联系方式（OSINT 工具、GitHub 元数据、WHOIS 等）并基于用户的公司档案起草个性化邮件。发送走用户自己的 Gmail/LinkedIn，默认仅存草稿，auto-send 需双重确认且有每日/每周上限。agent 可选 Claude Code/Codex/opencode 或 OpenAI 兼容端点/本地 Ollama，定时任务用 launchd/systemd 定时器实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言描述 ICP，Canonical 源并按域名去重导入
- enrich 阶段走 OSINT 技术梯级找 MX 核验的创始人邮箱或 LinkedIn 主页
- 默认 draft-only，auto-send 需 opt-in 加显式确认双重门槛
- named schedules 通过 launchd/systemd 定时器独立运行

## 适用场景

- 独立创始人为自己的产品寻找长尾潜在客户并起草冷邮件
- 通过 LinkedIn 连接请求触达没有公开邮箱的创始人
- 设置定时任务让外联在你离开时持续运行
- 在本地管理外联管道、跟进与回复记录

## 场景标签

 · 领域:销售/获客工具

## 证据(README 行号)

> L14: `coldtrail` is a single binary. Run it and it opens a **local app in your browser** — an **Agent**
> L96: In **Agent**, say something like _"find companies for &lt;my ICP&gt; and draft intros."_ The agent
> L121: The standing default is **draft-only** — a human reviews and sends every message. When you're

## 星数曲线

```mermaid
xychart-beta
    title "dilpreet92/coldtrail 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `79436b0d6e96` · [字段定义](../../DATASET.md)*
