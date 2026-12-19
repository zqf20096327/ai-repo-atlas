# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**跨平台 OpenCode/Codex 客户端：手机桌面远程跟随与操控 AI 编码代理**

用 Flutter 构建的 OpenCode 与 Codex 原生客户端，覆盖 Android、Linux、macOS、Windows 与 Web。代理在用户的电脑或服务器上运行，CodeWalk 让用户从任意设备跟进任务：流式阅读回复、批准命令、发送下一条提示。提供 Mermaid/LaTeX/图表原生渲染、语音听写（系统识别、本地 tinyasr/Parakeet 模型或在线服务）、上下文配额显示、对话撤回/分叉、项目文件浏览与终端。需 OpenCode 2.0.20+ 或 Codex 0.166+；iOS 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五端原生客户端（Android/Linux/macOS/Windows/Web），QR 码配对连接服务器
- 本地语音听写（tinyasr 78 语言约 35 MB / Parakeet v3），语音不出设备
- 显示 ChatGPT/Claude/Gemini 等订阅配额与 OpenRouter/DeepSeek 余额
- 对话支持撤回、倒回、分叉、/btw 侧问与目标驱动的连续运行

## 适用场景

- 在手机上远程跟进和操控电脑上运行的编码代理任务
- 多设备审批代理的命令执行请求
- 在小屏设备上原生查看代理生成的图表与代码回复

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A native client for OpenCode and Codex, on your phone, desktop, and browser.**
> L11: Your computer or server runs the agents; CodeWalk lets you follow and steer them from any device. Start a task at y
> L201: The Flutter app lives in `lib/`. The domain model and the harness adapters are separate Dart packages in `packages

## 星数曲线

```mermaid
xychart-beta
    title "verseles/codewalk 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-20 191 → 2026-12-19 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `897d25463cdc` · [字段定义](../../DATASET.md)*
