# PGZXB/dsh-feishu

⭐ 38 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/PGZXB/dsh-feishu) · 个人维护 · 中文 README

**给 DeepSeek Harness 代理提供飞书聊天界面的插件**

以 dsh 原生插件形式为 DeepSeek Harness 提供飞书端 UI：控制面板卡片把每个 slash 命令渲染为按钮，会话输出以流式卡片呈现工具调用、推理与 markdown，权限审批与提问在聊天卡内点按完成，一次扫码完成飞书应用创建与配置。支持会话跨重启持久化、文件双向传输、消息队列与插话引导。要求 Node.js ≥22.13，可从 npm 或源码安装；宿主 dsh 仍处 pre-release，版本间可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面板卡片：全部 slash 命令映射为按钮
- 流式卡片实时展示工具调用、推理与表格，卡内完成审批与提问
- 一次飞书 QR 扫描完成应用创建、scopes、事件订阅与凭据配置
- 会话与工作目录跨守护进程重启持久化，可列出/恢复/归档/导出

## 适用场景

- 在飞书群聊或单聊里与 dsh 编码代理交互并审批其操作
- 把代理运行过程（工具调用、产出文件）流式呈现在聊天卡片中
- 通过会话列表跨重启恢复与导出代理会话日志

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: The Feishu UI for DeepSeek Harness (dsh) — a dsh-native plugin with a **panel-driven control console**: every slash
> L59: A Feishu chat is a dsh session — the bot is the agent's avatar. A typical

## 星数曲线

```mermaid
xychart-beta
    title "PGZXB/dsh-feishu 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-25", "2026-12-07"]
    y-axis "stars" 32 --> 39
    line [33, 37, 38, 38]
```

2026-11-07 33 → 2026-12-07 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `2029e8683a79` · [字段定义](../../DATASET.md)*
