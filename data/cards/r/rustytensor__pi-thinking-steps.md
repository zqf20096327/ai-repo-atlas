# rustytensor/pi-thinking-steps

⭐ 144 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/rustytensor/pi-thinking-steps) · [官网](https://www.npmjs.com/package/pi-thinking-steps) · 个人维护

**Pi 终端代理的思考过程可视化扩展：三模式展示与审查导出**

面向 Pi 终端代理的扩展，将提供商返回的原始推理流渲染为结构化 TUI 视图，保持源文本含义不变。提供 collapsed/summary/expanded 三种显示模式、会话内审查浏览器、JSON/Markdown 导出（按当前分支或全部分支）、可选择的自动快照（默认关闭）、页脚令牌速率显示，以及字面文本搜索与原文查看。模式设置支持会话/项目/全局三级持久化；导出文件为 owner-only 权限，包含隐私范围说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种显示模式（collapsed/summary/expanded）与 Alt+T 切换
- JSON/Markdown 会话思考树导出与内置只读审查浏览器
- 页脚与消息区令牌速率统计（Alt+Shift+T 切换会话均值）
- 会话/项目/全局三级模式持久化与恢复优先级

## 适用场景

- 在终端中快速浏览模型的推理路径而不读完整转录
- 导出会话思考树供离线审查或存档
- 按字面关键词在会话的提示/回复/思考文本中定位内容

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5:  Faithful, terminal-native thinking visualization for Pi.
> L16: Pi already exposes provider thinking, but raw reasoning streams are hard to scan in a real terminal. Pi Thinking St

## 星数曲线

```mermaid
xychart-beta
    title "rustytensor/pi-thinking-steps 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-23", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 137 --> 145
    line [138, 139, 140, 142, 143, 144, 144]
```

2026-11-06 138 → 2026-12-06 144（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4d6b29b62456` · [字段定义](../../DATASET.md)*
