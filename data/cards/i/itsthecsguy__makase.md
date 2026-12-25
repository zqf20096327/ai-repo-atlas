# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**在 Omarchy 桌面上用自然语言改设置并执行白名单命令**

为 Omarchy（Arch/Hyprland）桌面提供的 omarchy 插件：按快捷键输入自然语言请求，内置的 64 MB 本地模型（SmolLM2-135M 微调、GGUF 格式）将其解析为 62 条 omarchy 命令、214 个菜单项与 61 项设置中的动作，先展示计划、按 Enter 后应用，支持 undo 回退与 /themes 等无需模型的斜杠命令。模型在 CPU 上随二进制运行，请求不出本机。需 Omarchy 4.5+、x86-64（AVX2）或 64 位 ARM；可通过 omarchy plugin add 安装，或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 64 MB 本地模型随二进制在 CPU 运行，请求不出本机
- 语法约束解码加二进制复核：回复限定在动作白名单内
- 计划先览、Enter 确认、undo 回退与变更警示机制
- 斜杠命令（/themes、/undo 等）无需模型即可列出与切换

## 适用场景

- 用一句话把 Hyprland 栏移到底部或切换主题字体
- 调整鼠标速度、亮度、音量等系统设置而不用翻菜单
- 给应用或窗口动作绑定快捷键并支持撤销

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L80: - The model never writes a shell command. It decodes under a grammar built from the allowlist, so a reply outside t

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 14 --> 46
    line [16, 31, 40, 42, 41, 42, 44, 44]
```

2026-12-12 16 → 2026-12-25 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `060743660192` · [字段定义](../../DATASET.md)*
