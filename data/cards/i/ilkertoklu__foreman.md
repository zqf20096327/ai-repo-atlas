# ilkertoklu/foreman

⭐ 3 · Ruby · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ilkertoklu/foreman) · 个人维护

**给团队的 AI 代理聊天：代理自主执行工具，变更需人工批准**

Foreman 是一个团队聊天应用，AI 代理在其中自主使用团队工具执行例行任务，任何变更在被人工批准前不会生效。基于 Rails 构建，代理可在沙箱中运行生成的代码、读取上传的 PDF 与图像；支持配置多家模型供应商的 API key，计费功能默认关闭。开发环境通过 bin/setup 一键完成依赖安装、数据库准备与服务启动，部署使用 Kamal。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 代理自主使用团队工具，变更需人工批准后生效
- 沙箱运行模型生成代码，Linux 上用 bubblewrap 隔离
- 支持 OpenAI/Anthropic/Gemini 等多家模型供应商 key
- 提供 bin/setup 开发启动与 Kamal 部署流程

## 适用场景

- 把团队例行工作交给 AI 代理执行
- 在审批机制下让代理操作团队内部工具
- 自托管部署一套带代理的团队协作聊天

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Leave the routine to agents. Foreman is a team chat where AI agents use your
> L4: team's tools on their own, and nothing changes until someone approves it.
> L10: You need Ruby 4.0.10, libvips, and Python 3 with venv. Python is for the

## 星数曲线

```mermaid
xychart-beta
    title "ilkertoklu/foreman 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `09eb8781690b` · [字段定义](../../DATASET.md)*
