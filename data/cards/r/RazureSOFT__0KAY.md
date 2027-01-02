# RazureSOFT/0KAY

⭐ 16 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/RazureSOFT/0KAY) · 组织维护 · 中文 README

**自托管的本地 AI 伙伴：带持久记忆与可执行 agent**

0KAY 是一个本地运行的 AI 伙伴平台，围绕两点构建：一是持续状态——情绪、短期/长期记忆、作息节律、关系与主动消息；二是真实 agent——文件编辑、shell、网页抓取/搜索与桌面控制工具，风险调用需经审批门。架构上除 Go 编写的 Core 外全部为插件（模型网关 mocr、伙伴 L.I.F.E、agent、WebUI 等），可独立安装/禁用/替换，插件经 protobuf 契约通信。用户自带 OpenAI 兼容或 Anthropic 格式的模型 API key，数据以明文文件保存，服务默认绑定 loopback。安装提供 Docker Compose、桌面/终端安装包与 npm 包管理器三条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久记忆、情绪与作息节律的本地伙伴（L.I.F.E）
- 带审批门的 agent：文件/shell/网页/桌面控制
- 除 Core 外全部为插件，可独立装卸替换（0kay-pm）
- 支持 WebUI 或 QQ/OneBot 接入，Live2D 头像与 TTS

## 适用场景

- 在自己电脑上运行一个会记事的 AI 伙伴
- 让 AI 在审批门控制下代为完成编码/检索任务
- 通过 QQ/OneBot 在既有聊天渠道与伙伴对话
- 以插件方式扩展模型网关、人设、TTS 等能力

## 场景标签

`AI 助手` `Agent 记忆` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A self-hosted AI companion that remembers you — with a real agent underneath.**
> L11: - **The companion keeps state.** Emotion, short- and long-term memory, a
> L14: - **It is also a real agent.** File edits, shell, web and desktop control, behind

## 星数曲线

```mermaid
xychart-beta
    title "RazureSOFT/0KAY 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-26", "2027-01-02"]
    y-axis "stars" 12 --> 17
    line [13, 15, 16, 16]
```

2026-12-03 13 → 2027-01-02 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `328c487c10f4` · [字段定义](../../DATASET.md)*
