# SpaceCoder-Kafka/codex-co2

⭐ 60 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/SpaceCoder-Kafka/codex-co2) · [官网](https://spacecoder-kafka.github.io/codex-co2/) · 组织维护 · 中文 README

**为 Codex Desktop 加多人协作：同事浏览器共享同一 AI 会话**

围绕官方 Codex Desktop 的会话共享工具：分享者保持 Codex Desktop 运行，Co² 通过现有本地接口或桥接插件接入（不修补、不替换），将选中的一条会话经出站 TLS 中继或内网 HTTP 开放给协作者浏览器。协作者无需安装或登录 Codex，可向同一 Agent 发消息，消息可逐条审批，工具审批仍在 Desktop 处理；支持导出问答为 HTML/Markdown 并导入自己的 Codex 继续。预览支持 Claude Code 与 DeepSeek Harness 互通。macOS 用 brew 安装，Windows/DMG 从 Releases 下载（未签名）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协作者通过浏览器加入同一 Codex 会话，无需安装与登录
- 分享者可逐条审批协作者与 Agent 消息，仅共享选中会话
- 问答可勾选导出为离线 HTML/Markdown，或导入自己的 Codex 继续
- 预览支持 Claude Code、DeepSeek Harness 互通

## 适用场景

- 团队多人结对使用同一个 AI 编程 Agent
- 评审者在浏览器跟进对话并查看引用文件
- 把有价值的 Codex 对话导出留存或转移

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  团队成员用浏览器加入你正在进行的 Codex 会话，直接与同一个 AI 编程 Agent 对话。
> L69:   D["官方 Codex Desktop<br/>（已在运行，不做修补）"] <-- "现有本地接口<br/>或桥接插件" --> H["Co² 主机应用"]
> L74: Co² 接入你已经打开的 Codex Desktop，不会重启、修补或替换它；接口不兼容时直接停止接入。只共享你选中的那条会话，协作者的消息进入原会话，Agent 始终在你的电脑上运行。

## 星数曲线

```mermaid
xychart-beta
    title "SpaceCoder-Kafka/codex-co2 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-24"]
    y-axis "stars" 38 --> 62
    line [40, 45, 46, 49, 48, 52, 55, 56, 58, 59, 60, 60]
```

2026-11-25 40 → 2026-12-24 60（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `44434071638e` · [字段定义](../../DATASET.md)*
