# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**在 Omarchy 桌面上把自然语言转为白名单内系统操作**

面向 Omarchy（Arch/Hyprland）桌面用户的本地工具：按快捷键输入自然语言请求，内置 64 MB GGUF 模型（基于 SmolLM2-135M）在 CPU 上通过 llama.cpp 运行，从 62 条 omarchy 命令、214 个菜单项和 61 项设置的允许清单中生成操作计划，按回车执行、undo 可撤销。安全机制包括语法约束解码、参数列表运行无 shell、请求不存储不上传。通过 omarchy plugin 安装，需 Omarchy 4.5+ 与支持 AVX2 的 x86-64 或 64 位 ARM CPU。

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

- 模型在语法约束下只能从 62 命令/214 菜单项/61 设置的允许清单中输出，从不生成 shell 命令
- 请求经标准输入送本地二进制，不存储、无网络代码，模型下载校验 SHA-256
- 显示计划+二次回车确认，敏感操作（关机/蓝牙/默认应用）额外确认，undo 撤销
- 支持斜杠命令免模型直查主题/字体/设置，单请求最多 8 项修改，支持终端模式 makase ask/apply

## 适用场景

- 用一句自然语言切换 Hyprland 主题、字体、栏位置
- 改指针速度、键位绑定等设置而不手动改配置文件
- 向桌面提问当前主题、蓝牙是否开启等状态

## 场景标签

 · 领域:Linux 桌面工具

## 证据(README 行号)

> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L31: That is the whole install. You need Omarchy 4.5 or newer on an x86-64 CPU with AVX2, which covers Intel since 2013 

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-31"]
    y-axis "stars" 14 --> 46
    line [16, 31, 40, 42, 41, 42, 44, 44]
```

2026-12-12 16 → 2026-12-31 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7bc0a73c9afe` · [字段定义](../../DATASET.md)*
