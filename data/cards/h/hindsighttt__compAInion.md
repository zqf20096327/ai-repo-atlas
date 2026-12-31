# hindsighttt/compAInion

⭐ 3 · C++ · 推送 2026-12-28 · [GitHub](https://github.com/hindsighttt/compAInion) · [官网](https://compAInion.cc) · 个人维护

**Windows 语音对话 3D 动漫桌面伴侣，带口型同步与桌面悬浮**

C++/OpenGL 实现的实时桌面伴侣：卡通着色 3D 角色通过本地语音转文字听取输入，由 DeepSeek 生成回复，经 Fish Audio 配音并做口型同步，经用户批准后可代为操作电脑。Studio 用于更换模型、命名与性格设定；Live 模式将角色以透明悬浮窗置于桌面。Windows 提供安装包（内置 Python/Node.js/FFmpeg，支持每日自动更新与 SHA-256 校验）；macOS 需从源码构建且无自动更新。语音聊天需 DeepSeek 与 Fish Audio 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音转文字 + DeepSeek 回复 + Fish Audio 语音与口型同步的语音对话链路
- Studio 编辑角色外观，Live 模式透明桌面悬浮
- 支持加载 .glb/.gltf 自定义模型与自定义性格提示词
- Windows 安装包内置 Python/Node.js/FFmpeg 并支持自动更新

## 适用场景

- 在桌面上与 3D 角色进行语音聊天
- 加载自己的 .glb/.gltf 模型定制伴侣角色
- 经逐项批准让角色代为执行电脑操作
- 无需语音的纯 3D 模型查看与渲染（--viewer-only）

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: compAInion is a real-time desktop companion. A toon-shaded 3D character renders in C++ and OpenGL. She listens throu
> L113: Voice chat uses two services: DeepSeek for replies and Fish Audio for her voice. Get keys at platform.deepseek.com
> L11: 1. Download `compAInion-Setup-<version>.exe` from the release and run it. It installs for your user only (no admini

## 星数曲线

```mermaid
xychart-beta
    title "hindsighttt/compAInion 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3cf1f6883ca1` · [字段定义](../../DATASET.md)*
