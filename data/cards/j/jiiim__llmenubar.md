# jiiim/llmenubar

⭐ 27 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/jiiim/llmenubar) · [官网](https://llmenubar.app/) · 个人维护

**macOS 菜单栏应用：启动、停止并配置本地推理引擎 Splash**

用 Swift 编写的原生 macOS 菜单栏应用，运行 `splash serve` 来管理单独安装的 Splash 推理引擎，替代 Splash 自带桌面应用。覆盖全部 `splash serve` 选项：draft 模型、vision projector、LoRA/loop adapter、KV-cache 精度、Neural Engine 等；提供 OpenAI/Anthropic 端点复制、Keychain 存密、Hugging Face 模型下载与容量提示、无遥测声明。要求 Apple silicon 与 macOS 26+，无内置聊天/终端/日志窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 菜单栏启动/停止/配置 splash serve，内存占用峰值为 Splash.app 的一个分数
- 暴露全部 splash serve 选项并预览实际运行命令
- 设置页含模型下载状态、显存/内存占用提示与离线模式
- Qwen4-35B-A3B loop adapter（2/3 次中间层循环）的一键配置流程

## 适用场景

- 在菜单栏管理本地 Splash 推理服务，为 agent/编辑器提供本地 OpenAI 兼容端点
- 浏览器聊天而不使用 Splash 内置窗口
- 在 M 系列 Mac 上为 Qwen4 模型配置 loop adapter 与量化选择

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: LLMenuBar is a lightweight, native macOS menu bar app that starts, stops, and configures a local inference engine th
> L15: Splash has its own desktop app. LLMenuBar is a menu bar app that runs `splash serve` instead.
> L36: - Splash, installed or built separately: the Splash desktop app, the `splash` command installed with `brew install 

## 星数曲线

```mermaid
xychart-beta
    title "jiiim/llmenubar 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1 --> 29
    line [3, 5, 8, 10, 11, 13, 17, 18, 19, 20, 23, 26, 27]
```

2026-11-22 3 → 2026-12-21 27（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `49609edce087` · [字段定义](../../DATASET.md)*
