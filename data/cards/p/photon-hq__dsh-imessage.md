# photon-hq/dsh-imessage

⭐ 27 · TypeScript · Apache-2.0 · 推送 2026-11-17 · [GitHub](https://github.com/photon-hq/dsh-imessage) · [官网](https://photon.codes) · 组织维护

**为 DeepSeek Harness 提供托管 iMessage 通道的插件**

dsh-imessage 是 DeepSeek Harness 的插件，为其 web profile 增加 Photon 托管的 iMessage 传输通道和 Settings 页面。用户通过设备码流程授权 Photon、登记发送方 E.164 号码，获得一个托管 iMessage 号码；来自该号路的入站消息作为 DSH prompt 进入会话，最终回答经脱去 markdown 后回传 iMessage。内置 /help、/new、/switch、/approve 等命令，支持审批请求与提问交互。限制包括：仅支持文本单聊、每实例绑定一个号码与托管线路、不忽略附件与群聊。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 入站 iMessage 消息转为 DSH prompt，最终回答回传 iMessage
- 仅回传最终回答，中间推理与工具活动留在 DSH 本地
- RFC 8628 设备码流程直接经 HTTPS 实现，凭据仅存宿主机
- 内置会话管理、审批/提问应答与失败关闭（fail-closed）机制

## 适用场景

- 通过 iMessage 远程向 DSH 发送任务并接收回答
- 手机上审批或回答 DSH 运行中的授权请求
- 在同一工作区切换和管理多个 DSH 会话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: # Photon iMessage for DeepSeek Harness
> L3: `dsh-imessage` adds a Photon-hosted iMessage transport and a **Settings → iMessage** page to the DeepSeek Harness we
> L7: - DeepSeek Harness `0.1.0-rc.6`

## 星数曲线

```mermaid
xychart-beta
    title "photon-hq/dsh-imessage 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-11-30", "2026-12-10", "2026-12-15", "2026-12-22"]
    y-axis "stars" 25 --> 28
    line [27, 26, 27, 26, 27, 27]
```

2026-11-23 27 → 2026-12-22 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `03072a95209f` · [字段定义](../../DATASET.md)*
