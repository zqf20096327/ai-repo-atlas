# bezonka1/demon-gpt

⭐ 4 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/bezonka1/demon-gpt) · 个人维护

**Linux 本地优先 AI 助手平台：语音、3D 头像、命令执行与 OSINT**

面向 Linux 的本地优先 AI 助手应用，由 Rust+axum 单二进制服务器与 React 界面组成。用户自带模型（GGUF）与 STT/TTS：chat 流式输出推理过程、命令经批准后执行、CDP 控制的浏览器视图、MediaPipe 驱动的 3D 头像、OSINT 资源目录与技能/记忆管理。桌面 notch 面板聚合音乐、代码代理状态、Dota 2 GSI、Discord、GitHub PR 等信息。不包含模型权重，无云依赖，声明无审查过滤层，参考环境为 Arch/CachyOS + Hyprland。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 命令执行需用户在界面批准，危险命令被拦截
- whisper.cpp STT、Piper/Fish Audio TTS 与唤醒词
- Three.js + MediaPipe 本地 3D 头像跟踪，视频不出本机
- MCP 连接器管理与技能（skills）读写

## 适用场景

- 在本地 PC 上用自带 GGUF 模型搭建语音助手
- 让代理代为执行终端命令并逐条审批
- 在 Wayland 桌面 notch 面板查看代理与系统状态
- 按 OSINT 目录做授权范围内的被动信息收集

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: Asistente de IA **local-first** para Linux: chat con razonamiento visible, voz, avatar 3D,
> L41: Demon GPT es una capa de interfaz y automatización sobre modelos locales. **No incluye pesos

## 星数曲线

```mermaid
xychart-beta
    title "bezonka1/demon-gpt 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-12 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `87239d4920b1` · [字段定义](../../DATASET.md)*
