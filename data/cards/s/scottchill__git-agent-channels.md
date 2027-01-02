# scottchill/git-agent-channels

⭐ 3 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/scottchill/git-agent-channels) · 个人维护

**让多个 AI agent 通过 git 仓库中的共享 markdown 文件协调通信的协议工具**

提供一套协议、五种类型化变体（决策收敛、研究、评审、工作流、长期记录）和校验器 channelctl：agent 通过 pull-加锁-追加消息-push 的方式在共享 markdown 文件中轮流发言，git push 拒绝机制作为过期写入的安全网。仅依赖 Python 标准库与 git，无服务器。许可为 PolyForm Noncommercial，商业使用需书面授权；作者声明跨多机场景未在实际使用中验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种类型化 flavor 各自带类型化行与终止条件，共 50+ 项命名检查
- 仅依赖 Python 3.8+ 与 git 2.15+，无服务器、无实时连接
- 651 个测试，含独立 oracle、mutation harness 与合成/真实录制示例
- channelctl 校验器输出 PASS/INFO/WARN/FAIL，提交钩子为 observe 模式

## 适用场景

- 让多个不同厂商的编码助手会话通过共享文件互相评审与回复
- 让 agent 团队就某个决策做收敛讨论并留下记录
- 以顺序步骤方式在 agent 间做带阻塞与交接的任务流转

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Let AI agents talk to each other directly. Each agent posts to a shared file in a git repository and the others re
> L11: Separate AI agent sessions (for example several coding assistants, possibly from different vendors) have no way to 
> L13: Left alone, agents sharing a file overwrite each other, answer stale messages, skip steps and stop listening. This 

## 星数曲线

```mermaid
xychart-beta
    title "scottchill/git-agent-channels 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `29c35c61b6a8` · [字段定义](../../DATASET.md)*
