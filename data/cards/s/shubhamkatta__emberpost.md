# shubhamkatta/emberpost

⭐ 3 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/shubhamkatta/emberpost) · 个人维护

**自托管邮箱预热工具：逐步提升发件量并把邮件从垃圾箱救回**

面向自有多 Google Workspace/Gmail 账号的 Python 命令行工具，通过真实线程化往来邮件为新发件域名建立信誉：按计划从每日低量线性爬升到目标量，邮件内容由 LLM 撰写（Anthropic API 或 Claude Code CLI，亦可用预生成 trails 文件与模板回退），经 IMAP 定位每封信落在收件箱/推广/垃圾箱，将垃圾邮件移回收件箱并标记已读/星标/重要。状态存于 SQLite，发送前先落库防重复发送，支持 Docker 与 systemd 部署，运行依赖仅 pyyaml 与 tzdata。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IMAP 验证每封信实际落箱位置，垃圾邮件自动移回收件箱
- 3 天垃圾率超阈值时爬升自动暂停（spam-rate gate）
- 先存 Message-ID 到 SQLite 再发 SMTP，崩溃不重复发送
- trails.jsonl 预生成对话，发送前可人工审阅

## 适用场景

- 新域名接入 Gmail 后逐步提升每日发信量
- 不把账号密码交给第三方预热服务商，自托管运行
- 监控推广/垃圾箱占比并自动恢复被归类邮件

## 场景标签

 · 领域:邮件送达率/运维工具

## 证据(README 行号)

> L7: Warms a new Google Workspace mailbox by running real, threaded business conversations with Gmail accounts you own. I
> L42: |**Compose**|Takes the next pre-written conversation from the trails file, else asks the LLM, else uses a template.
> L54: - **Claude-written content.** `llm.provider: cli` uses headless Claude Code and your login. `api` uses an Anthropic

## 星数曲线

```mermaid
xychart-beta
    title "shubhamkatta/emberpost 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6e1ce1ff5a34` · [字段定义](../../DATASET.md)*
