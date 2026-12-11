# addozhang/dsh-discord

⭐ 10 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/addozhang/dsh-discord) · 个人维护 · 中文 README

**在 Discord 服务器中运行 DeepSeek Harness 会话的适配器插件**

以 DSH 插件形式安装的 Discord 适配器，挂载到 dsh web profile 上：在绑定的频道 @机器人提交任务后创建会话线程，答案流式就地编辑渲染，工具活动以行级展示，审批与提问以按钮/表单送达并可与 web 面板双向竞答。提供会话控制（/steer、/stop、队列）、模型选择、权限预设切换、guild↔workspace 绑定，中英双语界面，内置 guild 白名单与 deny-first 授权。依赖 dsh CLI、Node.js 22.19+/24 及开启 MESSAGE CONTENT 特权意图的 Discord 机器人。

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

- @mention 驱动会话线程，附件图片与文本文件随消息提交给多模态模型
- 审批/提问双面呈现：Discord 按钮与 web 面板镜像，先答者胜
- /model select 交互式 provider→model→reasoning 级联选择
- 中英双语开箱即用，guild 白名单与分层授权控制

## 适用场景

- 在 Discord 服务器里远程驱使编码 agent 执行任务并手机上点按审批
- 为团队 guild 绑定工作区并管理会话历史
- 在 Discord 线程中追加图片或代码文件作为多模态输入

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: A Discord-first adapter for DeepSeek Harness: run DSH sessions from your Discord guild — mention the bot with a tas
> L13: No extra process: the adapter is a DSH plugin that mounts straight onto your `dsh web` profile. Session state stays
> L31: - The dsh CLI, running a web profile. Match the dsh and adapter channels — see Versions.

## 星数曲线

```mermaid
xychart-beta
    title "addozhang/dsh-discord 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-11-30 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `0b5d1464298c` · [字段定义](../../DATASET.md)*
