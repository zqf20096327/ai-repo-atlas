# phibrowser/phibrowser-win

⭐ 81 · C++ · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/phibrowser/phibrowser-win) · [官网](https://phibrowser.com) · 组织维护

**面向 Windows 用户的本地优先原生 Chromium 浏览器**

基于 Chromium 的原生 Windows 浏览器（Win32 + DirectWrite），提供标签分组、分屏、Spaces、URL 规则等日常功能。AI 特性为可选项：支持运行本地模型（LM Studio/Ollama）或让已有 AI 工具驱动浏览器，记忆数据以本机文件形式存储、可读可改可清除。Windows 客户端以 Apache 2.0 开源，但浏览器引擎框架与 AI 服务端（模型/提示词/管道）以闭源二进制发布，不包含源码；自建版本不接入 Phi 账号、云同步与更新器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Win32/Direct2D UI 运行在 Chromium 引擎上
- AI 可选：支持 LM Studio 或 Ollama 本地运行模型，无需账号
- 记忆数据存于本机可读文件，可编辑或清除
- 客户端 Apache 2.0 开源，框架以预构建二进制提供

## 适用场景

- 作为 Windows 日常浏览器使用
- 在本地运行自有模型并由 AI 工具驱动浏览器
- 需要浏览器数据不出本机的隐私场景

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Phi Browser for Windows is a Chromium-based browser built as a real native Windows app (Win32 + DirectWrite). It is 
> L21: - **AI is optional.** On or off, your call. It is a great browser either way.
> L95: Apache License 2.0. See LICENSE. The Phi Browser framework (our Chromium build) that runs the client is not covered

## 星数曲线

```mermaid
xychart-beta
    title "phibrowser/phibrowser-win 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 72 --> 82
    line [73, 74, 75, 79, 80, 81, 81]
```

2026-12-16 73 → 2026-12-27 81（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `62621a9aa3b0` · [字段定义](../../DATASET.md)*
