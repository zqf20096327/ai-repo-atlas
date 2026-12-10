# react-minecraft/plugin

⭐ 3 · Java · MIT · 推送 2026-12-08 · [GitHub](https://github.com/react-minecraft/plugin) · [官网](https://www.react-ac.space) · 组织维护

**Minecraft 服务器反作弊插件：用 AI 转向分析检测瞄准作弊**

面向 Paper/Spigot/Folia 等 Minecraft 服务端的反作弊插件，通过将转向数据发送到外部推理端点进行 AI 分析来检测瞄准作弊，分析结果供统计、历史记录与插件处理（封禁/踢出/人工复查可自定）。模型与推理连接不在插件本体，而以 RCP（Runtime Communication Protocol）形式在首启时下载加载，支持 SHA-256 与 Ed25519 签名校验；可通过 API 开发 addon 扩展（示例含自定义模型 RCP）。MIT 许可，支持 ru/en 语言与命令行监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 转向分析检测瞄准作弊，支持接入自建模型（example-rcp 示例）
- 模型以 RCP 提供者形式加载，自动下载并校验 SHA-256 与 Ed25519 签名
- 适配 Paper/Spigot/Folia/Fabric/Minestom/Sponge 多平台
- 提供 addon API（ExtensionBootstrap、context.require）与 JitPack 依赖接入

## 适用场景

- 给 Paper/Folia 服务器部署反作弊并查看玩家分析历史
- 自建推理模型并通过 RCP 替换官方分析端点
- 基于插件事件开发封禁/全息/菜单类 addon

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  Защита основанная на AI аналитике поворотов
> L78: Модели и подключение к React живут не в плагине, а в RCP (Runtime Communication Protocol).
> L113: - Суть плагина в том, что он лишь отправляет запросы на внешний настроенный сайт, вы можете использовать наш

## 星数曲线

```mermaid
xychart-beta
    title "react-minecraft/plugin 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b50d8dbcc679` · [字段定义](../../DATASET.md)*
