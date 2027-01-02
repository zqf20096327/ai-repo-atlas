# chuccp/NestSpace

⭐ 18 · Kotlin · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/chuccp/NestSpace) · [官网](https://chuccp.github.io/NestSpace/) · 个人维护 · 中文 README

**Android 应用级虚拟空间：多开隔离、AI 助手与 MCP 控制**

Android 上的应用级虚拟空间实验项目：可将第三方 APK 安装进应用内部，创建相互隔离的多实例并在自带桌面启动整理。内置 AI 助手通过内部通道完成界面观察与操作，无需无障碍服务和 root；支持 Claude/OpenAI 兼容模型接口、自动记忆与技能起草、Java 插件 SDK 和 MCP 控制服务（可由电脑上的 Claude Code 远程驱动）。提供 Releases APK 下载或 Gradle 自行构建；主要定位为验证 AI 能力，不保证所装应用的兼容性与安全性，同时运行容器最多 16 个。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 应用级虚拟空间支持多开实例与数据隔离，无需 root、无障碍服务和 adb
- AI 助手支持 Claude/OpenAI 兼容接口，可自然语言操作虚拟应用并自动整理记忆与技能
- 内置 MCP 控制服务，Claude Code 等客户端可远程调用容器工具
- Java-first 插件 SDK 支持 Agent 工具/Hook、LLM Provider 与运行时代理

## 适用场景

- 在同一手机上多开应用并隔离账号数据
- 用 AI 助手以自然语言操作虚拟空间里的应用
- 从电脑通过 MCP 远程控制手机上的虚拟容器

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **在 Android 上运行应用级虚拟空间的实验性开源项目。**
> L128: - **AI 助手**：Claude / OpenAI 兼容接口，流式回复；可用自然语言观察和操作虚拟应用。
> L135: - **电脑控制（可选）**：内置 MCP 服务，Claude Code 等客户端可以远程调用容器工具；`plugin_list` 和 `plugin_manage` 可以查看、安装、卸载、配置及调用插件。

## 星数曲线

```mermaid
xychart-beta
    title "chuccp/NestSpace 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 19
    line [11, 12, 13, 15, 16, 18, 18]
```

2026-12-04 11 → 2027-01-02 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c12fdef47e0b` · [字段定义](../../DATASET.md)*
