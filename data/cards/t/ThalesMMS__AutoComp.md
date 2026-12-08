# ThalesMMS/AutoComp

⭐ 34 · Swift · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/ThalesMMS/AutoComp) · 个人维护

**为 macOS 用户提供菜单栏文本自动补全建议**

AutoComp 是一款运行于 macOS 14+ Apple Silicon 的菜单栏应用，监测当前激活的文本输入框并给出补全建议，按 Tab 接受下一个词、按反引号接受整条建议。支持三种后端：远程 OpenAI 兼容端点、Apple Intelligence（FoundationModels）、进程内运行 GGUF 模型的本地 Llama（可选 llama.cpp 运行时）。提供隐私设置显示文本何时可能离开本机，远程回退需手动开启。需授予辅助功能权限，屏幕录制权限可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tab 接受下一词、反引号接受整条建议的补全交互
- 三种后端可选：远程 OpenAI 兼容 / Apple Intelligence / 本地 GGUF
- 隐私设置面板显示文本何时可能发送至 Mac 之外
- 本地 Llama 构建支持环境变量显式指定编译参数与模型路径

## 适用场景

- 在 macOS 任意文本框中获得补全建议
- 在本地离线运行模型以控制文本流向
- 使用 Apple Intelligence 作为补全后端

## 场景标签

`代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: AutoComp is a macOS 14+ menu bar app for Apple Silicon Macs that suggests text in the active field. Press Tab to acc
> L13: - **Remote OpenAI-compatible** sends autocomplete text to the configured endpoint.
> L15: - **Local Llama** runs in-process with a GGUF model and the optional llama.cpp runtime.

## 星数曲线

```mermaid
xychart-beta
    title "ThalesMMS/AutoComp 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-12-02", "2026-12-06", "2026-12-08"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-08 32 → 2026-12-08 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bd758d6b0a72` · [字段定义](../../DATASET.md)*
