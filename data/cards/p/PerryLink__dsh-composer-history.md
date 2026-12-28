# PerryLink/dsh-composer-history

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-composer-history) · [官网](https://www.npmjs.com/package/dsh-composer-history) · 个人维护 · 中文 README

**给 DeepSeek Harness 网页输入框加终端式历史召回的插件**

面向 DeepSeek Harness Web GUI 作曲器的纯前端插件，提供边缘优先的 ArrowUp/ArrowDown 历史召回、未发送草稿暂存与 Esc 还原、Ctrl+R 增量反向搜索、/save 与 /load 片段模板库、复用统计、压缩摘要感知与带 schemaVersion 的 JSON 备份。数据仅存于浏览器 localStorage，所有写入仅经 setDraft 填充草稿框，不代发消息、无网络外发；仅适用 Web 客户端，不适用 dsh tui。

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

- 边缘优先方向键召回，自动暂存并还原草稿与光标位置
- Ctrl+R 增量反向搜索，历史/片段/模板经 localStorage 持久化
- 识别会话压缩摘要并给出 /compact 提示
- 声明权限仅 browser:local-storage，无网络外发与子进程调用

## 适用场景

- 找回打到一半未发送的提示词草稿
- 在长会话中快速搜索和复用之前的输入
- 跨浏览器迁移输入历史与片段模板库

## 场景标签

 · 领域:开发者工具/浏览器插件

## 证据(README 行号)

> L23: `dsh-composer-history` 是面向 DeepSeek Harness Web GUI 作曲器的纯前端输入历史插件。它在不改动会话发送机制的前提下，提供边缘优先的 `ArrowUp` / `ArrowDown` 历
> L49: 插件仅运行在浏览器 Web 客户端内：监听作曲器按键与命令前缀，检索内存会话消息与 `localStorage` 分区索引，所有选中或展开结果都只通过 `setDraft` 写入输入框草稿，绝不代用户自动发送消息。
> L77: - **声明权限**：仅使用 `browser:local-storage`；无网络外发、无主机文件系统写入、无子进程调用。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-composer-history 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 21 --> 24
    line [22, 23]
```

2026-11-29 22 → 2026-12-28 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ed5aadf0abbd` · [字段定义](../../DATASET.md)*
