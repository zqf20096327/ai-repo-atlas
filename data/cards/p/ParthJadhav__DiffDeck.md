# ParthJadhav/DiffDeck

⭐ 29 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ParthJadhav/DiffDeck) · 个人维护

**在浏览器中可视化 Git diff、写评审注释并一键交给 AI agent 处理**

从终端启动本地 Web UI 渲染 git diff，参数与 git diff 兼容（--cached、HEAD~1 HEAD 等），汇总模式被拒绝。可在变更行上添加注释并打 Blocking/Nit/FYI 标签，注释可复制为 Markdown 评审包、下载为版本化 JSON 或发送到启动终端，附带代码上下文供 AI agent 处理。默认只读，--write 才启用 stage/unstage/revert；默认绑定 loopback，对外暴露时要求随机 token。支持 --watch、Difftastic 结构化视图、图片对比、键盘快捷键，注释状态跨刷新持久化。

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

- 浏览器中查看 diff，参数直通 git diff
- 行级注释打 Blocking/Nit/FYI 标签后一键复制/发送给 agent
- 默认只读、loopback 绑定，暴露时生成 capability token
- --watch 监听 diff 变化，注释状态跨刷新持久

## 适用场景

- SSH 到服务器时获得可读的 diff 视图
- 评审后把带标签的注释打包交给 Claude Code 等 agent 修改
- 大 diff（23k+ 文件）的文件列表浏览与进度追踪

## 场景标签

 · 领域:开发者工具/代码评审

## 证据(README 行号)

> L5: Open a Git diff in your browser from the terminal.
> L15: Optionally, you can comment on changed lines and copy all of them at once for your AI to resolve — the surrounding 
> L93: - Node.js 20 or newer

## 星数曲线

```mermaid
xychart-beta
    title "ParthJadhav/DiffDeck 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-27", "2026-12-28"]
    y-axis "stars" 27 --> 30
    line [28, 29, 29]
```

2026-11-29 28 → 2026-12-28 29（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `51f5644b3380` · [字段定义](../../DATASET.md)*
