# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**给 Omarchy 用户：输入自然语言即可安全更改桌面设置**

面向 Omarchy 桌面（4.5+）的自然语言配置工具：按快捷键输入请求，本地内嵌的 64 MB 模型将其映射为 62 条 omarchy 命令、214 个菜单项与 61 项设置的动作，模型解码受允许清单语法约束、不生成 shell 命令，应用前展示计划并需确认，支持 undo 与 /themes 等无需模型的斜杠命令。以 omarchy 插件安装，模型从 Hugging Face 下载并校验 SHA-256；要求 x86-64 AVX2 或 64 位 ARM 的 CPU。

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

- 64 MB 本地模型内嵌于 Rust 二进制，请求不离开本机
- 模型解码受允许清单语法约束，二进制二次校验并以参数列表执行命令
- 计划需 Enter 确认，风险操作二次确认，支持 undo
- 斜杠命令（/themes、/undo 等）无需模型即可使用

## 适用场景

- 用一句话切换主题、字体、调整栏位置等桌面设置
- 修改键绑定、蓝牙、音量等设置时先看计划再确认
- 通过 undo 撤销上一次桌面更改

## 场景标签

 · 领域:Linux 桌面工具

## 证据(README 行号)

> L3:  Press a key, type what you want changed on your Omarchy desktop, press Enter.
> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L84: - The model never writes a shell command. It decodes under a grammar built from the allowlist, so a reply outside t

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 8 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-28"]
    y-axis "stars" 14 --> 46
    line [16, 31, 40, 42, 41, 42, 44, 44]
```

2026-12-12 16 → 2026-12-28 44（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e0f27aacfeb7` · [字段定义](../../DATASET.md)*
