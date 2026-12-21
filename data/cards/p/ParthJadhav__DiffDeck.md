# ParthJadhav/DiffDeck

⭐ 28 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ParthJadhav/DiffDeck) · 个人维护

**在浏览器中审阅 Git diff 并把注释打包发给 AI agent**

从终端启动本地 Web UI，在浏览器中渲染指定的 Git diff，支持逐行评论、已读标记、文件树/提交列表导航、图片对比与键盘快捷键。评论可导出为 Markdown 审查包或版本化 JSON，并可连同周边代码上下文复制或发送到终端供 AI agent 使用。默认只读，--write 启用暂存/还原等仓库写操作；超出 loopback 暴露时生成随机 capability token 保护访问。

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

- 接受与 git diff 相同的参数，浏览器内渲染补丁
- 行级评论可标注 Blocking/Nit/FYI 并打包为 Markdown 供 agent 使用
- --watch 监视 diff 变化并通知浏览器，审查状态本地持久化
- loopback 之外的暴露通过随机 capability token 保护

## 适用场景

- SSH 到服务器时仍想在浏览器里做可视化的 diff 审查
- 终端里 git diff 输出难以阅读时改用网页界面审阅
- 把带代码上下文的审查评论一次性交给 AI agent 修改

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Open a Git diff in your browser from the terminal.
> L15: Optionally, you can comment on changed lines and copy all of them at once for your AI to resolve — the surrounding 

## 星数曲线

```mermaid
xychart-beta
    title "ParthJadhav/DiffDeck 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-11-22 28 → 2026-12-21 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `20a85361faac` · [字段定义](../../DATASET.md)*
