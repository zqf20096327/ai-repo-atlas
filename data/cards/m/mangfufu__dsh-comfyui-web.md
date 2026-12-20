# mangfufu/dsh-comfyui-web

⭐ 26 · JavaScript · 推送 2026-11-27 · [GitHub](https://github.com/mangfufu/dsh-comfyui-web) · 个人维护 · 中文 README

**dsh 插件：网页内编辑 ComfyUI 并让 AI 操作工作流**

以 dsh 插件形式提供的 ComfyUI 集成面板：在 dsh 网页右侧嵌入 ComfyUI 画布，左侧对话中通过 MCP 让 AI 修改提示词、调整节点参数并提交生成，节点变化与预览实时可见。支持 Windows 本机启动 ComfyUI（自动检测或手动指定启动入口）、Docker/WSL 挂载目录接入，提供改动历史回退、图片库、任务取消与完成通知。需已安装 dsh、pnpm、本机 ComfyUI 与 Node.js 22+，宿主版本兼容关系有明确列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 在 dsh 对话中让 AI 读取/修改工作流并提交生成
- Windows 下自动检测并启动本机 ComfyUI（支持便携包/启动器/快捷方式）
- 改动历史还原点、撤销/重做与快照（浏览器刷新后仍可用）
- 图片/视频结果自动展示在对话回复正文下方

## 适用场景

- 在对话里让 AI 改提示词、加节点并生成图片
- Docker/WSL 中运行的 ComfyUI 接入 dsh 网页面板
- 通过快照回退检查 AI 对工作流做的修改

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: 在 dsh 里直接使用 ComfyUI，让 AI 通过 MCP 操作当前工作流。改提示词、调参数、运行生图，节点变化和生成预览都在同一个页面里看得见。
> L106: MCP 默认开启，dsh 已自动接入。这里也能关闭 MCP，或复制配置给其他本机 AI 客户端使用。

## 星数曲线

```mermaid
xychart-beta
    title "mangfufu/dsh-comfyui-web 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-20"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-21 24 → 2026-12-20 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7af60d165a25` · [字段定义](../../DATASET.md)*
