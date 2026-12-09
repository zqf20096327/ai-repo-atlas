# AkviliAR26710/dsh-lossless-context

⭐ 3 · PowerShell · MIT · 推送 2026-11-14 · [GitHub](https://github.com/AkviliAR26710/dsh-lossless-context) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供无损上下文的 DSH 配置包**

面向 DeepSeek Harness（DSH）用户的插件与配置包：把每条会话消息逐字归档进本地 SQLite（FTS5 全文索引），压缩只缩减发给模型的内容，通过 lcm_grep/lcm_expand 按需取回原文。组件包括第三方归档插件 openseek-lcm、DSH 自带压缩器的水位/逐字保留调参，以及摘要走便宜模型（deepseek-flash）的配置；附带 bootstrap 安装脚本、验收测试、成本测算与空闲感知备份脚本。仅适用于 deepseek-official 接入，macOS/Linux 的 bootstrap 暂缺。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 消息逐字归档本地 SQLite+FTS5，压缩不碰归档
- lcm_grep/lcm_expand/lcm_artifact 按需回溯原文
- 压缩摘要路由到 deepseek-flash，主对话模型不受影响
- bootstrap 脚本探测插件 schema、幂等生成配置并自检

## 适用场景

- 长会话写代码，token 费用降下来但细节不丢
- 角色扮演/长篇写作等需要长期记忆的场景（memory-heavy 档）
- DSH 升级后重新生成压缩配置
- 排查压缩后"细节还在不在"并做归档备份

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 给 DeepSeek Harness 的无损上下文方案：
> L6: **In English** — Lossless context management for DeepSeek Harness (a DSH plugin / config pack). Every message is arc
> L39: - DeepSeek Harness（桌面版或 CLI 均可）

## 星数曲线

```mermaid
xychart-beta
    title "AkviliAR26710/dsh-lossless-context 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c61add6136d0` · [字段定义](../../DATASET.md)*
