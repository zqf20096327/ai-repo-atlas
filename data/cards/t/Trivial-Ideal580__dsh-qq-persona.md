# Trivial-Ideal580/dsh-qq-persona

⭐ 4 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/Trivial-Ideal580/dsh-qq-persona) · 个人维护 · 中文 README

**给 QQ 官方机器人装上可编辑人设的 DeepSeek Harness 插件**

运行于 DeepSeek Harness（Cordis 插件）的 QQ 开放平台官方机器人插件，附带本地可视化工作台（127.0.0.1:7788），支持在表单中编辑性格、说话风格、禁忌与示例对话并生成 YAML 人设。机制上：人设注册为 Agent 的 system prompt 章节，会话持久化交给 dsh；聊天输出模拟真人分条发送、打字停顿；支持每群/每人独立记忆、最多 3 个机器人账号共用一套人设。限制：启动脚本按 Windows 编写；需要 QQ 开放平台的 AppID/AppSecret；群聊全量消息需群主在 QQ 客户端开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人设以 YAML 编辑：性格、语气、emoji 比例、口头禅、示例对话、硬约束
- 分条发送、打字停顿、群聊滚动缓冲上下文与随机插话策略
- 知识库：文档抽取、关键词索引（中文 bigram）、聊天时检索注入，不依赖 embedding
- 多模态：OpenAI 兼容视觉模型识图、QQ 平台语音转写、画图与语音包/表情包输出

## 适用场景

- 在 QQ 群里运营一个固定人设的聊天机器人
- 给机器人挂载产品手册/FAQ 让它回答相关资料
- 配置视觉模型让机器人能识别群里发的图片
- 用工作台快速试多个不同性格的人设变体

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: > 让 AI 以你设定的人设、性格和说话风格，接管一个 QQ 机器人的聊天。
> L37: |**DeepSeek Harness**|已安装、能正常对话（默认模型可用）。本插件是 dsh 的 Cordis 插件，跑在 dsh profile 里|

## 星数曲线

```mermaid
xychart-beta
    title "Trivial-Ideal580/dsh-qq-persona 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `84deffa6178c` · [字段定义](../../DATASET.md)*
