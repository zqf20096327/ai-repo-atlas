# Razee4315/neurix

⭐ 24 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Razee4315/neurix) · [官网](https://razee4315.github.io/neurix/) · 个人维护

**在 Android 与桌面端本地离线运行大语言模型的聊天应用**

Neurix 是一个基于 Tauri 2 的桌面与 Android 双端应用，通过 llama.cpp（llama-cpp-2）在设备 CPU 上运行 GGUF 量化模型，模型下载后可完全离线使用，对话数据不离开设备。内置模型商店按设备内存推荐模型并做下载前容量校验，支持从 Hugging Face 链接添加任意 GGUF 模型；附带角色/Friends 人设、Connectors 本地只读数据源、聊天历史备份、测速等功能。Windows 提供 msi/exe，Android 提供 apk，macOS/Linux 需从源码构建且未经 CI 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 llama.cpp 在设备 CPU 上离线推理 GGUF 模型
- 同一代码库覆盖 Windows 与 Android（Tauri 2.0 移动支持）
- 模型商店按设备内存建议模型，支持 Hugging Face 链接添加任意 GGUF
- Connectors 只读接入 GitHub/Gmail/本地文件，仅将匹配片段交给模型

## 适用场景

- 无网络环境下在手机或笔记本上使用本地 AI 助手
- 不希望对话数据离开设备时进行私密聊天
- 下载一次模型后在离线场景长期使用

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L38: Neurix runs large language models entirely on your computer or phone. No server, no API calls, no internet required
> L81: - **On-device inference**: AI runs on your CPU through llama.cpp, no server involved
> L82: - **Desktop and mobile**: one codebase, native installers for Windows and Android

## 星数曲线

```mermaid
xychart-beta
    title "Razee4315/neurix 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-12-04 19 → 2027-01-02 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0676bade1454` · [字段定义](../../DATASET.md)*
