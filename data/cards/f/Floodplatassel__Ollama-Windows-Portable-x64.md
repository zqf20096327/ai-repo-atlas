# Floodplatassel/Ollama-Windows-Portable-x64

⭐ 112 · 推送 2026-12-06 · [GitHub](https://github.com/Floodplatassel/Ollama-Windows-Portable-x64) · 个人维护

**面向 Windows x64 用户的 Ollama 本地文件夹便携包**

将 Ollama 以独立便携包形式发布到 64 位 Windows（10 22H2/11 23H2/24H2），从本地文件夹运行、不写入受保护系统位置。包含三部分：自包含压缩包（内含 vcruntime140.dll）、启动时解析组件的动态模块加载器（面向小幅更新时维持会话稳定）、以及基于 config/settings.json 的配置管理器，附可选的用户数据备份机制。文档版本 v3.7.1（build 1439bfad），要求至少 4 GB 内存，压缩包设有密码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从本地文件夹运行的独立便携包，不写入受保护系统位置
- 启动时解析组件的动态模块加载器
- settings.json 本地配置管理，变更前可选备份用户数据
- 压缩包内置 vcruntime140.dll

## 适用场景

- 在 Windows 机器上以本地文件夹方式运行 Ollama
- 需要将配置保留在本地并通过配置文件管理
- 在小幅更新间保持已有会话稳定

## 场景标签

 · 领域:开发工具/运行时打包

## 证据(README 行号)

> L9: Ollama Windows Portable is a standalone Windows x64 package for users who prefer to run the application from a local
> L21: 💜 Required components are resolved when the application starts. The loader is intended to maintain session stabilit

## 星数曲线

```mermaid
xychart-beta
    title "Floodplatassel/Ollama-Windows-Portable-x64 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 94 --> 113
    line [95, 112]
```

2026-12-07 95 → 2026-12-09 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `367b77a5ed4e` · [字段定义](../../DATASET.md)*
