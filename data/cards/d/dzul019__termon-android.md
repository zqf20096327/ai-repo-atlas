# dzul019/termon-android

⭐ 4 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/dzul019/termon-android) · 个人维护

**安卓 Root/Shizuku/无 Root 性能工具箱，内置本地 BYOK AI Agent**

以 Java/XML、Shizuku AIDL 与 C/C++（JNI/NDK）编写的开源 Android 应用，功能涵盖性能配置、Game Space、悬浮 FPS/温度/RAM HUD、bypass charging、设备安全审计与本地 AI Agent。AI Agent 采用多步工具循环、5 并行子代理与沙箱终端，通过用户自带的 API Key（BYOK）连接多家模型服务；API Key 经 Android Keystore 加密本地存储，无开发者中转服务器。支持 Non-Root、Shizuku 与 Root 三种访问模式，敏感权限默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Agent 支持多步工具循环、SSE 流式与 5 个并行子代理（6 条路由）
- 多 provider 客户端：Gemini/OpenAI/Claude/Groq/OpenRouter/DeepSeek/Custom
- 沙箱终端提供 read/write/patch/grep/gh_pull 等工具并含 SSRF 防护
- Non-Root/Shizuku/Root 三模式，RAM 3 GB 设备可运行的轻量架构

## 适用场景

- 对游戏与日常使用做性能调优并悬浮显示 FPS/温度/RAM
- 用自带 API Key 在手机上运行本地 AI Agent 操作设备
- 审计应用权限、检测 sideload 与内核安全状态

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Repositori ini berisi seluruh kode sumber aplikasi Android **Termon** (`com.ilmi.termon`) yang dibangun dengan Java
> L47: - `AgentBrain.java`: Otak orkestrasi utama AI Agent (multi-step tool loop, streaming SSE, 5-worker parallel sub-age
> L59: - `WorkerAI.java`: Klien HTTP/SSE multi-provider (Gemini, OpenAI, Claude, Groq, OpenRouter, DeepSeek, Custom) denga

## 星数曲线

```mermaid
xychart-beta
    title "dzul019/termon-android 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b56c67e407ca` · [字段定义](../../DATASET.md)*
