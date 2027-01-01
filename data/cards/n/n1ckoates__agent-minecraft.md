# n1ckoates/agent-minecraft

⭐ 3 · Go · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/n1ckoates/agent-minecraft) · [官网](https://agent-minecraft.nickoates.com) · 个人维护

**让编码 agent 用命令行控制 Minecraft 客户端并渲染素材**

一个命令行工具，供编码 agent 控制真实的 Minecraft Java 版客户端：支持移动玩家、读取世界状态、截图与录像、多玩家本地会话，并能在不启动游戏的情况下把方块、物品、纹理渲染为 PNG 以及校验资源包。通过 npm 全局安装，面向使用编码 agent 的开发者；首次使用会自动下载 Minecraft，实时会话需要 Java 25 与图形桌面，录像功能依赖 FFmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 控制 Minecraft 客户端：移动、点击、输入、GUI 操作等约 40 个命令
- snapshot 返回紧凑 JSON（玩家、背包、实体、准星目标），支持 @REF 引用与 inspect
- 不启动游戏即可将方块/物品/纹理渲染为 PNG 并校验资源包
- batch 批量执行、wait 事件等待、事件游标与录像（MP4/WebM）

## 适用场景

- 让编码 agent 在本地服务器上操控玩家并截图/录像验证
- 自动化检查资源包缺失素材与后处理效果
- 无头渲染建筑与游戏素材为 PNG
- 批量执行游戏操作序列并在失败处停止

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A command-line tool that lets coding agents control real Minecraft clients and render builds and assets. Like `agent
> L20: The CLI supports macOS and Linux. Install Java 25 for live clients, reading Minecraft saves and structures, pack va
> L34: ## For coding agents

## 星数曲线

```mermaid
xychart-beta
    title "n1ckoates/agent-minecraft 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a54a25e75b52` · [字段定义](../../DATASET.md)*
