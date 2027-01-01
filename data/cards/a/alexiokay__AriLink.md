# alexiokay/AriLink

⭐ 13 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/alexiokay/AriLink) · 个人维护

**把语音 Agent 接入 Asterisk/FreePBX 的自托管电话扩展**

AriLink 通过 ARI 控制 Asterisk 通话，配合 Rust 音频服务接收 RTP、做回声消除并转发音频转写；支持按按键或语音路由、LLM 问答坐席、按姓名转接及有限动作的 agent 工具，并提供可视化流程编辑器与通话仪表盘。语音识别与合成可在本地运行（Parakeet/Kokoro），也可用托管模型。提供 npm run demo 离线演示（模拟通话，无 PBX）。README 标注为实验性，建议先在私有测试网络部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 ARI 将语音 Agent 连接 Asterisk/FreePBX
- 本地语音识别与合成（Parakeet/Kokoro）
- 可视化流程编辑器与通话仪表盘
- npm run demo 提供无 PBX 的离线流程演示

## 适用场景

- 给公司电话线配置语音分流到部门分机
- 让 AI 助手接听电话并回答常见问题
- 把通话按姓名转接给同事
- 在业务系统中通过 agent 工具执行写入操作后回告来电者

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **AriLink connects voice agents to Asterisk and FreePBX.** Let callers ask for a department, speak to an AI assistan
> L41: Asterisk handles the phone line. AriLink controls the call through ARI. The Rust audio service receives RTP, handle

## 星数曲线

```mermaid
xychart-beta
    title "alexiokay/AriLink 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `919fd65745d3` · [字段定义](../../DATASET.md)*
