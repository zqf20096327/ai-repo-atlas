# nazharmooduto37-hue/dsh-kezhou

⭐ 3 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nazharmooduto37-hue/dsh-kezhou) · [官网](https://github.com/nazharmooduto37-hue/dsh-kezhou) · 个人维护 · 中文 README

**DSH 划词答疑插件：浮层即时解析，不占上下文**

面向 DeepSeek Harness 用户的浏览器/桌面端插件：在对话中划选文字后浮出「解析/提问」选项，解析输出四段固定结构（卡点、术语与隐含前提、上下文作用、一句话总结），提问则弹出输入框即问即答。机制上通过 Host 注册同源路由做一次性流式生成，不追加会话事件、不注册系统提示、不向 agent 注入消息，因此不改变对话上下文。支持桌面端快捷键、纯键盘操作、钉住与复制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即解析/提问，答案在浮层呈现且不进对话上下文
- 桌面端快捷键 Ctrl/⌘+Shift+K 与剪贴板读取、纯键盘操作
- 可配置 provider/model、maxTokens、temperature 等生成参数
- 同会话内相同问答命中前端缓存，输出上限默认 700 token

## 适用场景

- 读 DeepSeek 对话时遇到不懂术语，划词就地解析
- 不打断正在跑的任务，临时追问可疑结论
- 从编辑器/网页复制一段代码，用桌面端快捷键发问

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L43: - Host 半边（`index.js`）注册一条同源路由 `POST /kezhou/ask`，用 `ctx.llm.stream()` 做一次**一次性生成**，把文本回给浮层。
> L49: 这是一个 DSH bundle（`dsh.bundle.patch` + `dsh.client`），两种装法任选：

## 星数曲线

```mermaid
xychart-beta
    title "nazharmooduto37-hue/dsh-kezhou 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `ed79c7957649` · [字段定义](../../DATASET.md)*
