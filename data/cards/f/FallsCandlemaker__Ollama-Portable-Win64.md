# FallsCandlemaker/Ollama-Portable-Win64

⭐ 112 · 推送 2026-12-06 · [GitHub](https://github.com/FallsCandlemaker/Ollama-Portable-Win64) · 个人维护

**Ollama 的 Windows x64 便携版打包，支持配置与备份**

面向 64 位 Windows 用户的 Ollama 便携包：以自包含压缩包形式分发，解压到本地文件夹即可运行，不写入受保护的系统目录。内置 profile/configuration 管理器，通过 config/settings.json 存储本地设置，可在应用变更前备份用户数据（默认示例启用 autoBackup）；启动时由动态模块加载器解析所需组件。要求 Windows 10 22H2/Windows 11 及 Visual C++ Redistributable 运行时（vcruntime140.dll 已捆绑），最低 4 GB 内存。分发页要求压缩包密码。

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

- 自包含 x64 压缩包，从本地文件夹运行，不写系统目录
- config/settings.json 配置管理与可选的用户数据备份（autoBackup）
- 动态模块加载器在启动时解析组件
- vcruntime140.dll 已捆绑

## 适用场景

- 在 Windows 上以本地文件夹方式使用 Ollama，不改动系统位置
- 为不同使用场景保存多套 settings.json 配置
- 应用变更前自动备份用户数据

## 场景标签

 · 领域:LLM 基础设施/运行时分发

## 证据(README 行号)

> L9: Ollama Windows Portable is a standalone package for 64-bit Windows users who want a local-folder setup with configur
> L3:  Ollama on Windows x64 · Portable local package · Profiles and settings

## 星数曲线

```mermaid
xychart-beta
    title "FallsCandlemaker/Ollama-Portable-Win64 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 94 --> 113
    line [95, 112]
```

2026-12-07 95 → 2026-12-09 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1842d61f3290` · [字段定义](../../DATASET.md)*
