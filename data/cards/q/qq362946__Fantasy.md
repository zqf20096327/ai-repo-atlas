# qq362946/Fantasy

⭐ 1,498 · C# · 推送 2026-11-29 · [GitHub](https://github.com/qq362946/Fantasy) · [官网](https://github.com/qq362946/Fantasy) · 个人维护 · 中文 README

**给游戏开发者的 C# 分布式游戏服务器框架，配套官方 AI Skills**

基于 .NET 10/11 的 C# 游戏服务器框架，服务器按 Scene 划分并在各自单线程上运行，协议、消息处理器与实体注册代码由源码生成器在编译期生成，支持 TCP/KCP/WebSocket/HTTP 多协议、Gate 漫游路由与 Terminus 无缝传送、Entity 组件化、MongoDB 持久化、热重载与 Native AOT。提供 .NET 与 Unity 客户端包。配套 4 个官方 AI Skills，使 Claude Code、Codex、Cursor 等 AI 编程助手按框架规则生成代码，并可用 dotnet add package 安装 NuGet 包或引用源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单线程 Scene 模型，await 后回到所属 Scene 线程，无需加锁
- 源码生成器在编译期生成注册代码，零运行时反射，错误以 FANTASY00x 编译报错暴露
- TCP/KCP/WebSocket/HTTP 多协议与漫游路由、Terminus 无缝传送
- 官方 AI Skills（fantasy、fantasy-setup、fantasy-add-message、fantasy-unity）供 AI 编程助手读取

## 适用场景

- 搭建 MMORPG 的 Gate + 多 Map 分布式服务器
- 开发实时对战游戏服务端（KCP 低延迟通信）
- 为 H5/小游戏提供 WebSocket 服务端
- 搭建 GM 后台与运营 HTTP 接口

## 场景标签

 · 领域:游戏/网络框架

## 证据(README 行号)

> L22: Fantasy-Next 是Fantasy的新一代版本：一个基于 **.NET 10 / 11** 的**零反射、高性能 C# 游戏服务器框架**。
> L28: 框架自带官方 **AI Skills**：装上之后，Claude Code、Codex、Cursor、GitHub Copilot 这些 AI 编程助手都按框架的真实规则写代码，**一句话就能安装框架、完成开发需求**。
> L104: - 🤖 **机器人 / 压测工具** —— `Fantasy-Next.DotNet` 控制台客户端

## 星数曲线

```mermaid
xychart-beta
    title "qq362946/Fantasy 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 1463 --> 1501
    line [1467, 1470, 1472, 1473, 1475, 1476, 1466, 1483, 1485, 1486, 1487, 1488, 1489, 1493, 1492, 1493, 1496, 1497, 1498, 1498]
```

2026-10-27 1,467 → 2026-11-30 1,498（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d66aac80d01e` · [字段定义](../../DATASET.md)*
