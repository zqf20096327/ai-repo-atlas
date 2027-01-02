# hoornet/home-mind

⭐ 102 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/hoornet/home-mind) · [官网](https://hoornet.github.io) · 个人维护

**为 Home Assistant 提供带持久记忆与语音控制的 AI 助手**

作为 Home Assistant 集成运行的自托管 AI 助手：通过 HA Assist（Wyoming 协议）接收语音或文本指令，调用 LLM 与 Shodh Memory 组件实现跨会话的长期记忆，可记住传感器基线、设备昵称、用户偏好，并支持按请求遗忘并先确认再删除。启动时构建 Home Layout Index 与 Device Capability Index 注入每次提示，使 AI 具备楼层空间与灯光色彩参数知识。提供 HA add-on 与 Docker Compose 两种部署路径，服务器另暴露 REST API。不保存门禁、报警、Wi-Fi 密码类代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Shodh Memory 的长期记忆，支持请求式遗忘并确认后删除
- 多 LLM 支持：Anthropic、OpenAI、Ollama 本地推理及 OpenAI 兼容端点
- Home Layout Index 与 Device Capability Index 自动注入系统提示
- 自定义提示词支持按请求、集成配置、环境变量三种方式

## 适用场景

- 让家庭语音助手记住我的习惯和纠正，跨会话生效
- 在 Home Assistant 中用自然语言查询传感器并控制设备
- 本地推理部署，不让家庭数据离开内网

## 场景标签

`AI 助手` `语音 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: AI assistant for Home Assistant with cognitive memory. Adds learning capabilities, persistent memory, and voice cont
> L28: - **Multi-LLM support.** Anthropic (Claude), OpenAI, Ollama (local inference), or any OpenAI-compatible endpoint su
> L84: The short path: **HA Assist (voice or text) → Home Mind integration → Home Mind server → LLM + Shodh Memory + HA RE

## 星数曲线

```mermaid
xychart-beta
    title "hoornet/home-mind 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 99 --> 103
    line [100, 101, 102, 102]
```

2026-12-03 100 → 2027-01-02 102（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `acbbfd53e521` · [字段定义](../../DATASET.md)*
