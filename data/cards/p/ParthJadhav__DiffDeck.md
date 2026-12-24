# ParthJadhav/DiffDeck

⭐ 28 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ParthJadhav/DiffDeck) · 个人维护

**给开发者：终端里在浏览器打开 git diff 并评论移交 AI**

一个 npm 全局安装的 CLI 工具，对指定的 git diff 启动本地 Web UI 并在浏览器中打开，支持 SSH 远程场景。用户可对变更行添加标注（Blocking/Nit/FYI），将评论连同代码上下文复制为 Markdown 包、下载 JSON 或发送到启动终端，交给编码 agent 处理。支持 --watch 监听 diff 变化、可选 Difftastic 结构化视图、图片对比与键盘导航；默认只读，需 --write 才允许 stage/unstage/revert。要求 Node.js 20+ 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端启动本地 Web UI 在浏览器查看 git diff，参数与 git diff 兼容
- 行级评论可复制为 Markdown 包或下载 JSON，连同代码上下文交给 agent
- 评论状态持久化，diff 变化后自动重锚定或标记 stale
- --host 暴露非 loopback 时生成随机 capability token 鉴权

## 适用场景

- SSH 到服务器时在本地浏览器做可视化代码审查
- 终端 git diff 不易阅读时获得结构化视图
- 整理审查评论后交给 Claude Code/Cursor 等 agent 修复

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: `diffdeck` starts a local web UI for the diff you ask Git for, then opens it in your browser. Use it when:
> L15: Optionally, you can comment on changed lines and copy all of them at once for your AI to resolve — the surrounding 
> L87: - Node.js 20 or newer

## 星数曲线

```mermaid
xychart-beta
    title "ParthJadhav/DiffDeck 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-25 28 → 2026-12-24 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `4439b009bc08` · [字段定义](../../DATASET.md)*
