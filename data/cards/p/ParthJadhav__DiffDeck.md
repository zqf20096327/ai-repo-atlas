# ParthJadhav/DiffDeck

⭐ 28 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ParthJadhav/DiffDeck) · 个人维护

**在浏览器中查看 Git diff 并将审阅注释交给 AI agent 处理**

从终端启动本地 Web UI，在浏览器中渲染 `git diff`，接受与 git diff 相同的参数并透传。面向在没有 diff 视图的环境（如 SSH 远程服务器）下做代码审阅的开发者。关键机制包括：逐行评论与标注（Blocking/Nit/FYI），注释可打包为 Markdown/JSON 复制、下载或发送回启动终端供 coding agent 使用；审阅状态持久化到浏览器本地；默认只读，`--write` 才启用 stage/revert；默认绑定 loopback，暴露时需能力令牌。要求 Node.js 20+ 与 PATH 中的 Git，Difftastic 为可选结构化视图。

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

- 接受与 `git diff` 相同参数并透传，`alias gd='diffdeck'` 即可替换使用
- 逐行评论可打包为 Markdown/JSON 复制或发回终端，附带代码上下文供 agent 使用
- 审阅状态按仓库持久化，刷新后进度保留、变更文件重新打开
- 默认只读且绑定 loopback；`--write` 启用受确认的 stage/unstage/revert

## 适用场景

- SSH 到服务器时在浏览器里做可视化的 diff 审阅
- 对改动逐行写评论并标注优先级，批量交给 AI agent 修复
- 大 diff（文件列表虚拟化，支持 23k+ 文件）的逐文件过审
- 终端 `git diff` 输出难以阅读时的替代查看方式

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
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-23 28 → 2026-12-22 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c25d912563a6` · [字段定义](../../DATASET.md)*
