# MSG91/m91-skill

⭐ 45 · Shell · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MSG91/m91-skill) · [官网](https://m91.msg91.com) · 组织维护

**让 AI 助手触发全员手机强提醒告警的技能包**

一个可安装到 AI 编码助手的告警技能（Claude skill 格式）：助手可通过 scripts/m91.sh 向 M91 App 频道发送全量提醒，静音下响铃直至有人应答，未应答则升级为电话。脚本仅需 curl 与 POSIX shell，提供 check/send/close 子命令、响应校验与 4 种退出码（含'送达无人'的退出码 3）。需在手机端安装 M91 App 建频道并获取发送链接，链接为凭据需按机密保管。也可不依赖助手直接手动运行脚本。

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

- 通过 skills CLI 或手动复制安装，导出发送链接即可使用
- send/close/check 子命令，校验是否实际送达（退出码 3 标记送达无人）
- 仅依赖 curl 与 POSIX shell，可在最小容器中运行
- 支持全量响铃提醒、未应答升级为电话

## 适用场景

- 夜间任务失败时让编码助手自动呼叫值班团队
- 需要人工确认的操作（如 Approvals 频道）触发手机级提醒
- 在最小化容器或本地终端中手动调用告警脚本

## 场景标签

 · 领域:运维/告警与 human-in-the-loop

## 证据(README 行号)

> L3: Lets your AI assistant raise M91 alerts from your project — a full-volume alert
> L42: Ask your assistant — e.g. *"alert my team when the nightly job fails."* It runs

## 星数曲线

```mermaid
xychart-beta
    title "MSG91/m91-skill 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-27", "2027-01-02"]
    y-axis "stars" 44 --> 47
    line [46, 45, 45]
```

2026-12-16 46 → 2027-01-02 45（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `bb064ae04b8f` · [字段定义](../../DATASET.md)*
