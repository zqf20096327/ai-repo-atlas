# ustczz/openclaw-ai-calls-china-phone

⭐ 19 · Python · MIT-0 · 推送 2026-11-04 · [GitHub](https://github.com/ustczz/openclaw-ai-calls-china-phone) · [官网](https://www.steponeai.com/skill) · 个人维护 · 中文 README

**给 OpenClaw 的 AI 电话外呼/呼入接待 Skill，面向中国大陆手机号**

以 OpenClaw Skill 形式发布的电话能力插件：通过 ClawCall/StepOneAI 服务让 AI 拨打真实电话，覆盖外呼（订位、回访、催办、询价）、电话机器人自主交流与打断处理、网页控制台配置的 AI 呼入接待，以及通话状态、费用与转写查询。通过 openclaw skills 命令安装，注册 API Key 后使用；强制单号码逐次确认、白名单机制（最多 20 个号码）与每日验证码限额，仅支持中国大陆 11 位及 +86 手机号，国际号码指向 ClawCall International。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 外呼、电话机器人与 AI 呼入接待三类通话能力
- 通话记录支持状态、费用、转写与实时对话查询
- 每次仅拨一个号码并需逐次确认，API Key 仅从环境变量读取
- 号码白名单短信验证码机制，支持 CLI 与自然语言添加

## 适用场景

- 让 OpenClaw 帮我打电话订餐厅、催快递、做售后回访
- 配置一个电话机器人自动接待客户来电并记录需求
- 查询已拨打电话的转写文本和通话状态

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: 对 OpenClaw 说一句话，让 AI 帮你拨打真实电话、完成沟通任务并返回通话结果。支持中文
> L29: 在 OpenClaw 工作区执行：
> L56: 本 Skill 处理中国大陆手机号码，支持 11 位和 `+86` 格式。国际号码请使用

## 星数曲线

```mermaid
xychart-beta
    title "ustczz/openclaw-ai-calls-china-phone 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b8c6e4d92e25` · [字段定义](../../DATASET.md)*
