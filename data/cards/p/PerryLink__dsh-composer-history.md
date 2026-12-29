# PerryLink/dsh-composer-history

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-composer-history) · [官网](https://www.npmjs.com/package/dsh-composer-history) · 个人维护 · 中文 README

**给 DeepSeek Harness Web 作曲器加终端式输入历史管理的插件**

面向 DeepSeek Harness（DSH）Web GUI 作曲器的纯前端插件，不改动会话发送机制：按边缘方向键召回历史并暂存/还原未发送草稿与光标位置，历史与片段存于浏览器 localStorage，支持 Ctrl+R 反向搜索、/save 与 /load 片段模板（含变量展开）、复用统计、会话压缩摘要感知与 JSON 备份导入导出。仅作用于 Web 客户端（不含 TUI），声明权限仅 browser:local-storage，无网络外发。通过 dsh plugin 命令安装，要求 DSH 0.4.0-rc.1 以上与特定 Node 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边缘优先 ArrowUp/ArrowDown 历史召回，自动暂存并还原草稿与光标
- Ctrl+R 增量反向搜索浮层，localStorage 持久化跨刷新保留
- /save、/load 片段模板库，支持 {{workspace}} 等变量展开
- 识别压缩摘要并给出 /compact 提示，支持版本化 JSON 备份迁移

## 适用场景

- 在 DSH Web UI 里找回上一条提示词或写到一半的草稿
- 把常用评审/排障提示词存成片段模板反复复用
- 清理浏览器数据前导出历史与片段做跨设备迁移

## 场景标签

 · 领域:开发者工具/Agent 交互增强

## 证据(README 行号)

> L27: `dsh-composer-history` 是面向 DeepSeek Harness Web GUI 作曲器的纯前端输入历史插件。它在不改动会话发送机制的前提下，提供边缘优先的 `ArrowUp` / `ArrowDown` 历
> L57: 插件仅运行在浏览器 Web 客户端内：监听作曲器按键与命令前缀，检索内存会话消息与 `localStorage` 分区索引，所有选中或展开结果都只通过 `setDraft` 写入输入框草稿，绝不代用户自动发送消息。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-composer-history 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-30 22 → 2026-12-29 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3ae895695880` · [字段定义](../../DATASET.md)*
