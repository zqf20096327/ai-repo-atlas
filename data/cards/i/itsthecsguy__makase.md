# itsthecsguy/makase

⭐ 44 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**为 Omarchy 桌面提供本地模型驱动的自然语言配置修改**

Rust 编写的 Omarchy 插件：按下快捷键输入自然语言请求，内置 64 MB GGUF 模型在 CPU 上本地运行，将其映射到 62 条 omarchy 命令、214 个菜单项与 61 项设置的白名单动作，应用前先展示计划并需 Enter 确认，支持 undo。模型解码受白名单语法约束，二进制无网络代码。要求 Omarchy 4.5+、x86-64 AVX2 或 64 位 ARM。版本 0.5.0，作者自述处于早期阶段。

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

- 64 MB 本地模型嵌入二进制，请求不出机器
- 62 命令/214 菜单项/61 设置的白名单加语法约束解码
- 计划确认制、undo 回滚与二次 Enter 保护敏感操作
- 斜杠命令（/themes、/undo 等）无需模型即可列出与切换

## 适用场景

- 用自然语言调整 Omarchy 主题、栏位、间隙等桌面设置
- 不记快捷键时快速改键绑定或开关蓝牙/夜间模式
- 在终端中以 makase ask/apply/undo 脚本化修改配置

## 场景标签

 · 领域:Linux 桌面工具/本地 LLM 应用

## 证据(README 行号)

> L3:  Press a key, type what you want changed on your Omarchy desktop, press Enter.
> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `26f5caf84965` · [字段定义](../../DATASET.md)*
