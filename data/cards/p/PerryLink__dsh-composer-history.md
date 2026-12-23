# PerryLink/dsh-composer-history

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-composer-history) · [官网](https://www.npmjs.com/package/dsh-composer-history) · 个人维护 · 中文 README

**为 DeepSeek Harness 作曲器提供终端式输入历史召回的插件**

DSH Web 作曲器的社区插件（与 DeepSeek 官方无关）：光标在首行时按 ↑ 召回已发送消息，首次召回暂存 {draft, caret} 并可精确还原草稿；历史持久化在浏览器 localStorage，跨刷新与会话可用；Ctrl+R 对历史、片段、模板做反向搜索；提供 /save、/load 片段与带变量提示词模板、版本化 JSON 备份导出导入，并感知 harness 的滑动上下文压缩（[compacted] 摘要进入召回与搜索）。纯 UI 行为，不发模型请求，数据不出浏览器。已知限制：拦截依赖宿主私有 DOM，宿主变更可能静默失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边缘优先方向键召回，草稿与光标位置精确还原
- Ctrl+R 对合并历史/片段/模板的反向搜索
- 感知滑动上下文：压缩摘要进入召回与搜索，附一键 /compact 填入
- 四个浏览器本地库的版本化 JSON 备份导出/导入

## 适用场景

- 在 DSH Web 界面用 ↑ 快速找回之前发过的提示词
- 跨会话复用常用命令片段与提示词模板
- 上下文压缩后仍能检索早期轮次的原文

## 场景标签

 · 领域:开发工具/AI 编排界面增强

## 证据(README 行号)

> L11: DeepSeek Harness Web GUI 作曲器的输入历史层：边缘优先的方向键召回、浏览器本地持久化、`Ctrl+R` 反向搜索、片段与模板库，全部只落在普通草稿里。
> L46: 纯 UI 行为：不产生会话事件、不改 agent-loop、不发模型请求。召回的文本只进入普通作曲器草稿；只有你按下 Enter，它才会到模型。
> L237: harness 核心给每个 dsh 会话提供滑动上下文窗口——与 Claude Code 和 Codex 同款的工作流：当会话接近模型的上下文上限（或提供方回报溢出）时，harness 会**自动压缩**——更早的轮次被总结为留

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-composer-history 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-24 21 → 2026-12-23 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3172c36622ca` · [字段定义](../../DATASET.md)*
