# alpertarhan/pi-smart-compact

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**为 Pi Coding Agent 提供上下文清理、压缩、导航与项目记忆的扩展**

面向 Pi Coding Agent 的上下文管理扩展：将可恢复的工具输出归档为检索标记以清理上下文噪声；以 Extract→Explore→Synthesize→Verify 流程压缩长对话，并在应用前做确定性校验与备份；提供锚点、检查点/回退、Pivot、Handoff 等会话导航操作；记忆存储需可选组件 Mnemopi 或自备 Hindsight 服务器。依赖 Pi 1.6.1+ 与 Node.js 22.19+，通过 pi install 从 npm 安装，压缩、清理、导航与 handoff 无需额外组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可恢复工具输出清理，归档后经 smart_context 检索读取
- 四阶段压缩流程含确定性缺失事实与无依据声明检查
- 锚点、检查点/回退、Pivot、Handoff 会话导航操作
- 可拆分安装 pi-smart-session 与 pi-smart-memory 两个独立包

## 适用场景

- 长编码会话中在上下文压力下清理与压缩对话
- 在会话间以记录状态开启新的 handoff 会话
- 按项目保存与检索关键决策、约束等事实

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Smart Compact is a context-management extension for
> L18: Requires Pi 1.6.1+ and Node.js 22.19+. Compaction, cleanup, navigation and

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-16", "2026-12-10"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-11 39 → 2026-12-10 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bbae3db89921` · [字段定义](../../DATASET.md)*
