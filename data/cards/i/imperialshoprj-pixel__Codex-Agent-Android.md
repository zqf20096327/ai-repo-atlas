# imperialshoprj-pixel/Codex-Agent-Android

⭐ 3 · C++ · MIT · 推送 2026-11-26 · [GitHub](https://github.com/imperialshoprj-pixel/Codex-Agent-Android) · 个人维护

**安卓端自主工程 Agent：手机上执行 shell/逆向/编译 APK 任务**

Kotlin + Jetpack Compose 编写的 Android 应用，定位为运行在手机上的自主 AI 工程 Agent：提供 36 个工具（shell、文件、网页、Git、APK 逆向、本地编译等），按用户自然语言指令逐步自主执行任务，默认 YOLO 模式逐项执行不需逐步确认。智能部分 100% 走云端 API，支持 7 家提供商各配两个模型，不下载本地模型。安装需 Termux 桥接与 Shizuku 授权，提供预编译 APK 与源码构建两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 36 个对模型可见的工具，覆盖 shell、APK 逆向（apktool/jadx/Frida）与手机端编译安装 APK
- 7 家云端 LLM 提供商接入，每家配置主 Coder 模型与经济模型
- 本地 TF-IDF 索引的长期记忆与上下文压缩
- API key 存于 Android Keystore，带命令护栏与防提示注入机制

## 适用场景

- 在手机上完成 Android 项目的创建、修改、编译与安装
- 对 APK 做逆向分析与安全审计
- 通过 Termux 桥在移动设备执行开发命令行任务

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L15: App Android (Kotlin + Jetpack Compose) estilo OpenAI Codex / OpenCode / Claude Code, rodando
> L23: **Em uma frase:** é um agente de IA autônomo que roda dentro do seu celular android e executa
> L33: |**Provedores de IA suportados**|**7** (Gemini, OpenAI, Anthropic, Groq, OpenRouter, DeepSeek, Vyce)|

## 星数曲线

```mermaid
xychart-beta
    title "imperialshoprj-pixel/Codex-Agent-Android 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `ec9ba34d5a0b` · [字段定义](../../DATASET.md)*
