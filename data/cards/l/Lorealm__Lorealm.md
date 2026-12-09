# Lorealm/Lorealm

⭐ 15 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Lorealm/Lorealm) · [官网](https://docs.lorealm.app/) · 组织维护

**可自托管的 LLM 聊天/角色扮演前端，逻辑随内容携带**

面向 LLM 聊天与角色扮演场景的自托管前端：角色、世界书或整个世界可携带自身脚本、状态与工具，导入者无需额外安装配置即可运行。核心机制包括 Weaver 编程语言、支持状态演化的世界书、以 Realm 组织多角色/群聊/游戏系统的舞台模型，以及沙盒化插件系统。支持 Windows/Linux/macOS 与 Docker 部署，默认仅本机可访问，密码与 API key 采用加密保护。初始 9 种语言翻译由 Claude 生成，经 Crowdin 管理并需人工审校。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Weaver 语言使内容可携带脚本、状态与工具
- 世界书支持演化状态而非仅关键词检索
- Realm 系统统一支持一对一、群聊与游戏系统
- 插件运行于沙盒并需逐项申请权限

## 适用场景

- 自托管 LLM 聊天与角色扮演前端
- 搭建带演化世界书的多角色对话或游戏系统
- 通过沙盒插件扩展聊天前端功能

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: Lorealm is a self-hosted frontend for LLM chat and roleplay where the logic travels with the content. A character, l
> L17: - **The Weaver Language**: A small programming language designed to let you express yourself. It's what allows us t

## 星数曲线

```mermaid
xychart-beta
    title "Lorealm/Lorealm 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-06", "2026-12-09"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-11-28 12 → 2026-12-09 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `06bc5dadfbf9` · [字段定义](../../DATASET.md)*
