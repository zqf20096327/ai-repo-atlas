# theMikudev/NinoCut

⭐ 3 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/theMikudev/NinoCut) · 个人维护

**为 AI agent 设计的无界面确定性视频编辑器 CLI**

用 Rust 实现的 headless 视频编辑器，无 GUI 与交互式时间线，所有能力以确定性 JSON CLI 命令提供。支持 CPU 参考渲染与可选 wgpu GPU 渲染（2D/3D），纯 Rust 原生编解码器（无 FFmpeg 或系统编解码依赖），glTF/GLB 3D 导入，沙箱化 WASM 效果插件及 SDK，音频合成与母带处理，会话快照与资源限制器。内置 8 个 agent 技能，提供 capabilities 发现、dry-run 验证等面向 agent 的机制。支持 Windows 与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON CLI 面向 agent：稳定信封、能力发现、dry-run 计划、零试用 agent 技能
- 纯 Rust 原生编解码器，无需 FFmpeg/Python/Node.js 系统依赖
- CPU 参考渲染 + 可选 wgpu GPU 渲染，支持 2D 与 3D（glTF/GLB）
- 沙箱化 WASM 效果插件、SDK 与 GitHub-topic 市场

## 适用场景

- 让 AI agent 通过 JSON 命令批量生成与渲染视频
- 无 GUI 的服务器/流水线环境做确定性视频渲染
- 以 WASM 插件扩展视频/音频效果并通过市场分发

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13:  Headless, deterministic, AI-native video editor in Rust — JSON CLI, GPU renderer, native codecs, sandboxed WASM pl
> L23: > **Built for AI agents, not for clicks.** There is no GUI and no interactive timeline. Every capability is a deter
> L58: |**Agent skills**|Exactly eight bundled skills (`editor-cli`, `video-creation`, `rendering`, `html-scenes`, `motion

## 星数曲线

```mermaid
xychart-beta
    title "theMikudev/NinoCut 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f7c7f32841a6` · [字段定义](../../DATASET.md)*
