# SpaceCoder-Kafka/codex-co2

⭐ 56 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/SpaceCoder-Kafka/codex-co2) · [官网](https://spacecoder-kafka.github.io/codex-co2/) · 个人维护 · 中文 README

**给开发团队共享 Codex 会话，浏览器协作同一个编程 Agent**

Co² 是官方 Codex Desktop 的配套主机应用：接入分享者已打开的 Codex Desktop（不修补、不替换），通过桥接插件或现有本地接口读取选中的会话，生成邀请供团队成员用浏览器加入，直接向同一个 AI 编程 Agent 发消息，历史与回复保持同步，并支持「导入到我的 Codex」导出独立副本。分享者保留工具审批与成员批准权，支持附件/截图开关、仅内网 HTTP 与公网 TLS 中继两种通道，但不提供端到端加密。分发方式为 Homebrew cask、DMG 与 Windows 安装/便携版（均未签名/未公证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协作者免安装、免登录 Codex，浏览器直连同一会话
- 通过桥接插件接入官方 Codex Desktop，不重启或修补原应用
- 访客可粘贴截图/拖入文件，文件保存在分享者电脑
- 「导入到我的 Codex」导出独立会话副本继续推进

## 适用场景

- 团队成员围绕同一条 Codex 会话结对编程、补充指令
- 工作交接时把会话副本导入同事自己的 Codex
- 评审者在浏览器实时跟进 Agent 回复与附件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  团队成员用浏览器加入你正在进行的 Codex 会话，直接与同一个 AI 编程 Agent 对话。
> L67: Co² 接入你已经打开的 Codex Desktop，不会重启、修补或替换它；接口不兼容时直接停止接入。只共享你选中的那条会话，协作者的消息进入原会话，Agent 始终在你的电脑上运行。

## 星数曲线

```mermaid
xychart-beta
    title "SpaceCoder-Kafka/codex-co2 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 39 --> 57
    line [40, 45, 46, 49, 48, 52, 55, 56]
```

2026-11-25 40 → 2026-12-13 56（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `25970710f067` · [字段定义](../../DATASET.md)*
