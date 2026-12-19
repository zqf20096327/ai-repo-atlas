# itsthecsguy/makase

⭐ 42 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**为 Omarchy 桌面提供自然语言到白名单系统操作的本地模型工具**

在 Omarchy 4.5+ 桌面上，用户按快捷键输入自然语言请求，内置的 105 MB 本地模型（SmolLM2-135M 微调，GGUF 格式，CPU 运行）将其解析为计划，映射到 62 条 omarchy 命令、214 个菜单项与 61 项设置组成的白名单；模型在语法约束下解码、二进制侧二次校验、以参数列表形式执行且不经过 shell。显示计划后需再次确认，支持 undo 回退。通过 omarchy 插件机制安装，请求不出本机，二进制无网络代码。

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

- 本地 105 MB GGUF 模型在 CPU 运行，请求不出本机
- 语法约束解码 + 白名单：模型只能输出允许列表内的操作
- 计划确认制与 undo 回退，敏感操作（蓝牙/关机等）有标记
- 插件方式安装，无需 sudo，支持断点续传模型下载

## 适用场景

- 用一句自然语言切换 Omarchy 主题、调整栏位置等桌面设置
- 不进设置菜单直接改键位、鼠标速度、触摸板行为
- 让 AI 改动前先看计划、可一键撤销，避免误操作系统配置

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Press a key, type what you want changed on your Omarchy desktop, press Enter.
> L21: A 105 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can o
> L31: That is the whole install. You need Omarchy 4.5 or newer on an x86-64 CPU with AVX2, which covers Intel since 2013 

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 14 --> 44
    line [16, 31, 40, 42, 41, 42, 42]
```

2026-12-12 16 → 2026-12-19 42（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1d69464bfcb1` · [字段定义](../../DATASET.md)*
