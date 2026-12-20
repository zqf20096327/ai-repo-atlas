# PerryLink/dsh-composer-history

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-composer-history) · [官网](https://www.npmjs.com/package/dsh-composer-history) · 个人维护 · 中文 README

**给 DeepSeek Harness Web 作曲器加终端式输入历史的插件**

面向 DeepSeek Harness（DSH）Web GUI 的社区插件，把终端的输入历史行为搬进作曲器：光标在首行按 ↑ 召回已发送消息并精确还原暂存的草稿与光标，历史持久化在浏览器 localStorage，`Ctrl+R` 在合并的历史、片段与模板上做反向搜索，另提供 `/save`/`/load` 片段、带 `{{workspace}}` 等变量的提示词模板与本地使用洞察，并把 harness 的上下文压缩摘要以 `[compacted]` 条目纳入召回。纯 UI 行为，不发模型请求；通过 `dsh plugin` 命令安装，也可从 DSH Desktop 市场添加。已知限制：拦截依赖宿主私有 DOM，宿主变更可能静默失效。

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

- 边缘优先的 ↑/↓ 召回，暂存并精确还原 {draft, caret}
- 历史、片段、模板、洞察四个 localStorage 库，可版本化 JSON 导出/导入
- Ctrl+R 反向搜索覆盖压缩摘要与片段/模板徽标区分
- 压缩检查点落地时弹出通知并一键填入 /compact

## 适用场景

- 在 DSH Web GUI 里用方向键翻找并复用之前发送过的提示词
- 把常用检查/发布命令存为片段，跨会话一键插入
- 上下文被自动压缩后仍能检索到早期轮次的原始输入
- 迁移浏览器或机器时导出/导入完整输入历史库

## 场景标签

 · 领域:AI 工具链/交互增强

## 证据(README 行号)

> L11: DeepSeek Harness Web GUI 作曲器的输入历史层：边缘优先的方向键召回、浏览器本地持久化、`Ctrl+R` 反向搜索、片段与模板库，全部只落在普通草稿里。
> L46: 纯 UI 行为：不产生会话事件、不改 agent-loop、不发模型请求。召回的文本只进入普通作曲器草稿；只有你按下 Enter，它才会到模型。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-composer-history 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-21 20 → 2026-12-20 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0f4a68f5e0d8` · [字段定义](../../DATASET.md)*
