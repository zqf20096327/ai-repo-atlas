# mikepenz/adbfriend

⭐ 77 · Kotlin · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/mikepenz/adbfriend) · 个人维护

**开发者用的 Android ADB 管理 CLI，内置 MCP Server**

通过 ADB 管理 Android 设备的命令行工具，面向开发者的测试辅助场景：同步文件到设备（跳过已存在文件）、配置设备测试状态（禁用动画、启用触摸）、按模式卸载应用、对匹配包执行 immersive 标记/强停/清数据等。自 1.4.0 起内置 MCP Server，暴露约 19 个工具（文件读写、包管理、截屏、安装 APK 等），可在 Claude Desktop 等支持 MCP 的 AI 工具中配置。SSE 模式默认仅接受本机连接且无鉴权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件同步、设备测试配置、按模式卸载应用等 ADB 操作
- MCP Server 暴露约 19 个工具（文件读写/包管理/截屏/APK 安装）
- adb-speed 工具识别 USB 连接线速率问题
- 基于 Kotlin/KMP 与 gradle 构建，提供 shadow fat-jar 打包

## 适用场景

- 开发调试时向手机批量同步测试数据
- 让 AI 工具通过自然语言执行设备操作（卸载/强停应用）
- 测试前批量配置设备状态（禁用动画等）
- 排查 USB 连接线传输速率问题

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: ADB Friend is a tiny cli tool, which helps you to manage your Android device via ADB.
> L17: - Model Context Protocol MCP Server
> L46: ADB Friend (Since version 1.4.0) also provides

## 星数曲线

```mermaid
xychart-beta
    title "mikepenz/adbfriend 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-26 77 → 2026-12-25 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2735202ed8e7` · [字段定义](../../DATASET.md)*
