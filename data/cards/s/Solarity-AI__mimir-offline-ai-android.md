# Solarity-AI/mimir-offline-ai-android

⭐ 3 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Solarity-AI/mimir-offline-ai-android) · [官网](https://solarity-ai.github.io/mimir-offline-ai-android/) · 组织维护

**在 Android 手机上离线运行本地大模型的聊天应用**

PocketPal AI 的加固分支，在 Android 手机上离线运行 GGUF 格式本地语言模型进行对话。核心机制包括：能力代理在 GPU/NPU/CPU 间选择并失败回退、崩溃遏制（跳过曾致崩溃的设置）、模型下载的 SHA-256 校验与断点续传、加载前的内存规划，以及针对 Galaxy S25 的设备检查与基准测试。通过 Releases 发布 arm64 APK 安装，也提供源码构建路径（需 Node 22、JDK 17、Android SDK）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 离线运行 GGUF 本地模型，提供 OpenAI 兼容本地 API（规划中）
- GPU/NPU/CPU 能力代理与失败回退机制
- 模型下载含 SHA-256 校验、断点续传与剩余空间检查
- 内存规划器在加载前决定接纳、收缩或拒绝模型

## 适用场景

- 在无网络环境下用手机进行本地 LLM 对话
- 在 Galaxy S25 等设备上测试本地模型加载与运行
- 管理手机上的多个本地模型下载与切换

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A hardened fork of PocketPal AI by Asghar Ghorbani: offline LLM chat on your Android phone, tuned to fall back inste
> L29: |Capability broker: picks GPU, NPU or CPU and falls back on failure|MVP, in progress|

## 星数曲线

```mermaid
xychart-beta
    title "Solarity-AI/mimir-offline-ai-android 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0f145c357a40` · [字段定义](../../DATASET.md)*
