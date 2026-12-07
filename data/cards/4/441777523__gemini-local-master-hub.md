# 441777523/gemini-local-master-hub

⭐ 61 · JavaScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/441777523/gemini-local-master-hub) · [官网](https://www.npmjs.com/package/gemini-local-master-hub) · 个人维护 · 中文 README

**把 Gemini 网页版/桌面端接入本机 46 个工具的 Windows MCP 中控**

通过 Cloudflare Named Tunnel 将本机开发工具链封装为标准 MCP 服务，供 Gemini 网页版/桌面端以 Custom apps 方式接入，共提供 46 个工具：文件与 Git 读写、批量检索校验、UTF-8 PowerShell、cua-driver 与 chrome-devtools 双栈浏览器、Windows 桌面键鼠操控、WinRT OCR/模板找图/视觉裁剪定位，以及向本机 Antigravity (agy) 与 Gemini CLI 异步派活的任务管控和共享 MEMORY.md 记忆。可作为 Antigravity 插件安装，或 git clone 独立运行，仅支持 Windows 10/11。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将本机工具链封装为 46 个 MCP 工具，经 Cloudflare Tunnel 供 Gemini 接入
- 异步派活给本机 Antigravity (agy) 与 Gemini CLI，含任务状态/取消/增量日志管理
- 三套本地视觉定位：WinRT OCR、.NET 模板找图、vision_inspect 区域裁剪
- 纯 Node.js 实现，无需 Python/OpenCV/ripgrep

## 适用场景

- 在 Gemini 里直接读写本机代码仓库并跑校验命令
- 让 Gemini 通过浏览器与桌面自动化操作本机软件
- 把大型重构任务后台派给 Antigravity/Gemini CLI 并跟踪进度
- 手机上通过 Gemini App 续聊继续触发本机 MCP 工具

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **Gemini Local Master Hub（v1.4.0）** 通过一条**永久固定的公网 HTTPS 隧道（Cloudflare Named Tunnel）**，把全套本机开发工具链、双栈浏览器、Windows 桌面键鼠
> L33:  - **异步派活**：把大型重构、复杂 Bug 修复或长耗时脚本一键派给本机 **`Antigravity (agy)`**（不写死任何模型，支持自由指定或 `standard`/`heavy` 分流）或官方 **`Gemini

## 星数曲线

```mermaid
xychart-beta
    title "441777523/gemini-local-master-hub 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 66
    line [3, 6, 20, 61]
```

2026-12-04 3 → 2026-12-07 61（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e479d939ab02` · [字段定义](../../DATASET.md)*
