# fcoouto/opencode-predictions

⭐ 3 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/fcoouto/opencode-predictions) · [官网](https://www.npmjs.com/package/opencode-predictions) · 个人维护

**OpenCode 插件：预测下一条提示词并作为幽灵文本补全**

OpenCode V2（Desktop 与交互式 CLI）的插件，在回复完成后调用所选模型预测用户下一条提示词，以幽灵文本形式显示，Tab 接受并插入草稿（不自动发送）；支持 Alt+Shift+P 手动触发、备用模型回退、上下文窗口 32,768 字节截断策略。设置保存到服务器端 predictions.json，含备份与文件权限检查。建议不持久化，仅存内存。Windows 有兼容性说明。通过 opencode plugin add 或配置文件安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复完成后自动或手动（Alt+Shift+P）触发下一条提示词预测
- Tab 插入草稿、Enter 才发送，支持备用模型回退与 Escalation Mode
- 设置存于 predictions.json，含备份恢复与严格 JSON 校验
- 建议仅存内存，重载或重启即清除

## 适用场景

- 在 OpenCode 中让 AI 预先起草下一条命令或提示词
- 重复性调试流程（如先跑测试再看失败）的快速输入
- 远程服务器场景下在客户端与服务端使用同一插件配置

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L4:  AI-powered next-prompt suggestions for OpenCode Desktop and the interactive CLI.
> L8:  Requires OpenCode V2

## 星数曲线

```mermaid
xychart-beta
    title "fcoouto/opencode-predictions 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2f5a1810d04` · [字段定义](../../DATASET.md)*
