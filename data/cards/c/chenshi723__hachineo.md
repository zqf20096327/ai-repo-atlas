# chenshi723/hachineo

⭐ 33 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/chenshi723/hachineo) · [官网](https://github.com/chenshi723/hachineo/releases/latest) · 个人维护 · 中文 README

**把 Android 设备变成本地 AI 编码工作站（无 root）**

面向 Android arm64 的开源本地 AI 编码工作站：运行官方未修改的 Antigravity CLI（agy），支持 Google OAuth、Gemini API key 或自定义 Gemini 兼容端点，最多 16 个并发会话。内置 19 个模块化 Linux 工具包（329 个 Termux 包），可在设备上编译签名 APK、运行 Chromium/Blender/Godot/LibreOffice，可选 llama.cpp 本地推理。纯 Java 原生 UI，支持 144Hz、平板三栏布局、中英双语，零遥测、无需 root/proot。以 APK 分发，AGPL v3 许可，Android 8.0+ 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行官方未修改的 Antigravity CLI，支持 OAuth/API key/Gemini 兼容端点三种接入方式
- 19 个模块化工具包共 329 个 Termux 包，设备端编译并签名 APK，无 root 无 proot
- Android 16+ Work Island 原生进度通知，适配 Honor/ColorOS/小米/Pixel 等形态
- 9 个 Lean 4 形式化模型与 7 个 PBT 测试套件守护协议状态机

## 适用场景

- 在手机或平板上用 AI agent 写代码、编译 C/C++、构建 APK
- 混合多个 Gemini 账号与端点并行跑编码会话
- 无网络依赖地在本地维持持久化开发环境
- 通过 Shizuku 让 AI 读取屏幕、操作应用（屏蔽银行/密码类应用）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Turn your Android phone or tablet into a real local AI coding workstation: run the official unmodified Antigravity
> L41: |**Multiple accounts & endpoints in parallel**|Mix & match **official unmodified Google `agy`** (Free / Pro / Ultra
> L79: - **Official Antigravity CLI with a native GUI**: chat, streaming output, thinking, tool calls, file browser, sessi

## 星数曲线

```mermaid
xychart-beta
    title "chenshi723/hachineo 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 36
    line [3, 10, 14, 19, 17, 18, 20, 21, 23, 25, 28, 30, 32, 33, 33]
```

2026-12-14 3 → 2027-01-02 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `bfbb3843ead8` · [字段定义](../../DATASET.md)*
