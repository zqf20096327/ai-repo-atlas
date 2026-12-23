# itsthecsguy/makase

⭐ 42 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/itsthecsguy/makase) · [官网](https://huggingface.co/thecsguy/makase-GGUF) · 个人维护

**为 Omarchy 用户提供本地模型驱动的自然语言桌面设置工具**

面向 Omarchy（Arch/Hyprland）桌面用户的本地 AI 工具：按快捷键输入自然语言请求，内置的 64 MB GGUF 模型在 CPU 上本地运行，将其转换为白名单内的 62 条 omarchy 命令、214 个菜单项和 61 项设置。应用前显示计划并需按 Enter 确认，支持 undo 撤销、敏感变更二次确认、语法约束解码防止白名单外输出，二进制无网络代码，请求经标准输入且不存储。以 omarchy 插件形式安装，也可从源码构建。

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

- 64 MB 模型嵌入二进制，CPU 本地推理，请求不出机器
- 语法约束解码+白名单，模型不能产出白名单外的命令
- 计划预览、Enter 确认、undo 撤销与敏感变更标记机制
- 支持斜杠命令（/themes、/undo 等）绕过模型直接执行

## 适用场景

- 用自然语言切换主题、字体、壁纸和 bar 位置
- 调整 Hyprland 间距、透明度、模糊等窗口外观
- 管理按键绑定、开机自启和音量亮度等系统设置

## 场景标签

 · 领域:Linux 桌面工具

## 证据(README 行号)

> L21: A 64 MB model runs on your CPU, inside the `makase` binary. Your requests never leave the machine. The model can on
> L80: - The model never writes a shell command. It decodes under a grammar built from the allowlist, so a reply outside t

## 星数曲线

```mermaid
xychart-beta
    title "itsthecsguy/makase 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 14 --> 44
    line [16, 31, 40, 42, 41, 42, 42]
```

2026-12-12 16 → 2026-12-23 42（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc0953c5ef0c` · [字段定义](../../DATASET.md)*
