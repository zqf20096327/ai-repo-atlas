# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/verseles/codewalk) · 组织维护

**跨平台客户端：从手机/桌面/浏览器跟进并操控远程编码 Agent**

面向 OpenCode、Codex 与 Claude Code 的原生客户端，由 Flutter 构建，覆盖 Android、Linux、macOS、Windows 与 Web。本机或服务器运行 Agent，用户从任意设备查看会话流、审批命令、发送后续提示；通过二维码配对或 SSH 连接服务器。提供 Mermaid 图表渲染、LaTeX 公式、语音听写（含约 35 MB 的本地 tinyasr 模型）与语音朗读、Provider 配额显示、文件浏览、终端与多项目/多服务器切换。需 OpenCode 2.0.20+、Codex 0.166+ 或 Claude Code 2.1.322+；SSH 连接不支持浏览器。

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

- Android/Linux/macOS/Windows/Web 五端原生客户端，二维码配对连接服务器
- 本地语音听写：tinyasr（约 35 MB，78 种语言）与 Parakeet v3，语音不出设备
- 显示 ChatGPT、Claude、Gemini、OpenRouter、DeepSeek 等订阅额度或余额
- 28 种 Mermaid 图原生渲染、LaTeX/SVG 展示、会话撤销/回退/分叉

## 适用场景

- 在工位发起编码任务，路上用手机审批命令和读取结果
- 给不擅长终端的成员提供图形界面操作编码 Agent
- 长时间任务前查看各 Provider 的配额与重置时间

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A native client for OpenCode, Codex and Claude Code, on your phone, desktop, and browser.**
> L11: Your computer or server runs the agents; CodeWalk lets you follow and steer them from any device. Start a task at y
> L205: The Flutter app lives in `lib/`. The domain model and the harness adapters are separate Dart packages in `packages

## 星数曲线

```mermaid
xychart-beta
    title "verseles/codewalk 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-22 191 → 2026-12-21 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `3115b8929fb9` · [字段定义](../../DATASET.md)*
