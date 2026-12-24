# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**Omarchy 桌面的自然语言设置工具：输入需求转为白名单内操作**

面向 Omarchy 4.5+ 用户的桌面配置工具：按快捷键输入自然语言请求，本地 64 MB 模型将其映射到 62 条 omarchy 命令、214 个菜单项与 61 项设置，展示计划后按 Enter 才执行，支持 undo。模型内嵌于 Rust 二进制、仅 CPU 推理，请求不出本机；解码受白名单语法约束，二进制无网络代码。以 omarchy 插件安装，斜杠命令（/themes 等）无需模型即可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 343 MB/64 MB 本地模型嵌入二进制，CPU 推理，请求不离开本机
- 模型只能从 62 条命令、214 个菜单项、61 项设置的白名单解码
- 先展示计划、Enter 确认后执行，支持 undo 回退
- 斜杠命令无需模型即可列出与切换主题/字体/设置

## 适用场景

- 用自然语言调整 Omarchy 的主题、字体、栏位与窗口设置
- 修改键位、音量、亮度等系统设置并一键撤销
- 受限白名单机制下安全地自动化桌面变更

## 场景标签

 · 领域:桌面工具/Linux 桌面配置

## 证据(README 行号)

> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L54: A request that starts with a slash is a command, and needs no model. `/themes`, `/fonts` and `/settings` list what 
> L80: - The model never writes a shell command. It decodes under a grammar built from the allowlist, so a reply outside t

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 14 --> 46
    line [16, 31, 40, 42, 41, 42, 44]
```

2026-12-12 16 → 2026-12-24 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b391e2b17677` · [字段定义](../../DATASET.md)*
