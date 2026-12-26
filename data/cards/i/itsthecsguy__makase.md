# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**在 Omarchy 桌面用自然语言执行白名单内的系统更改**

面向 Omarchy（Arch/Hyprland）桌面用户的本地自然语言控制工具：按快捷键输入请求，64 MB 本地模型（基于 SmolLM2-135M，内嵌于 Rust 二进制）在 CPU 上运行，将其映射为 62 条 omarchy 命令、214 个菜单项与 61 项设置的组合；语法约束保证输出不超出白名单，执行前展示计划需二次确认，支持 undo 与斜杠命令。请求不经网络，二进制无网络代码。仅支持 Omarchy 4.5+，x86-64 需 AVX2。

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

- 内嵌 64 MB GGUF 模型在 CPU 本地推理，请求不出机器
- 语法约束+白名单解码，模型无法生成列表外命令
- 执行前显示计划、二次 Enter 确认，支持 undo 回退
- 斜杠命令（/themes、/theme 等）无需模型即可列出与切换

## 适用场景

- 用一句话调整 Omarchy 主题、栏位置、鼠标速度等设置
- 不方便记快捷键时通过自然语言绑定/移除键位
- 系统默认设置管理之外，调音量、亮度、蓝牙、电源档

## 场景标签

 · 领域:Linux 桌面工具/自然语言系统控制

## 证据(README 行号)

> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L80: - The model never writes a shell command. It decodes under a grammar built from the allowlist, so a reply outside t

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26"]
    y-axis "stars" 14 --> 46
    line [16, 31, 40, 42, 41, 42, 44, 44]
```

2026-12-12 16 → 2026-12-26 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0716aeff41e5` · [字段定义](../../DATASET.md)*
