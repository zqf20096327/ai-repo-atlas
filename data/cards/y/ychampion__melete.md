# ychampion/melete

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-10-30 · [GitHub](https://github.com/ychampion/melete) · [官网](https://melete.si) · 个人维护

**自托管的全天候个人 agent，接管你的账户事务**

开源的个人 agent，用户自行托管，接入工作与个人邮箱、日历、文件、浏览器与服务器，持续监视并在无人值守时推进任务。引擎基于 Hermes Agent 定制，支持家庭共享房间（每人独立账户空间、仅忙碌时间的日历共享、代码层强制摘要）。模型无关：通过 configure.ts 指定 provider 与 model，含 openai-compatible 本地模型服务器；沙箱代码在 E2B/Modal/Daytona 运行；外发消息需用户批准，每个动作留有可撤销回执。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 agent 覆盖邮件、日历、Drive、MCP 服务器与本地设备
- 模型无关：内置 Fireworks/Nebius/Anthropic/OpenAI/Google/openai-compatible/ChatGPT 登录七种接入
- 动作审批制：外发消息需批准，所有操作留回执并可撤销，隐私路由器拦截敏感信息
- 沙箱代码执行（E2B/Modal/Daytona）与独立浏览器 worker

## 适用场景

- 让 agent 监视多账户邮箱与日历，自动发现冲突并起草处理
- 家庭共享一个 agent，各自账户隔离、共同看板协作
- 让 agent 用你已登录的浏览器读取账单与银行流水并核对发票
- 接入自有 MCP 服务器扩展 agent 能力

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Melete is an open-source personal agent you host yourself. Its engine is built
> L131: Run Melete with NVIDIA's open Nemotron models through Nebius Token Factory.
> L211: |`openai-compatible`|`OPENAI_COMPAT_BASE_URL` and `OPENAI_COMPAT_API_KEY`, which can point at a model server on yo

## 星数曲线

```mermaid
xychart-beta
    title "ychampion/melete 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-15", "2026-12-30", "2027-01-01"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 20, 21, 21]
```

2026-12-03 19 → 2027-01-01 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a9174eba6ee7` · [字段定义](../../DATASET.md)*
