# legatolabs/legato

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/legatolabs/legato) · [官网](https://legato.computer) · 组织维护

**开源 computer-use 运行时：接任意 OpenAI 兼容模型操控桌面**

Legato 是一个 computer-use 运行时/框架，驱动有视觉能力的模型在桌面 GUI 上执行任务：读发票入应用、查网页信息等。提供四种接入方式——Mac 应用（按 Fn 语音下任务）、CLI、Python API、以及作为 MCP server 交给 Claude Code/Codex/Cursor 等编码代理驱动。加速机制包括等待屏幕停止变化而非固定延时、每回合最多三个动作、JPEG 截图与提示缓存。支持 Docker 沙箱、E2B 云桌面；自身无服务器、不发送遥测。声明为 alpha，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种接入：Mac 应用、CLI、Python API、MCP server
- 等待屏幕停止变化替代固定延时，单回合最多三动作
- 支持本地 vLLM 后端，数据不出本机
- 危险按键等待确认，支持 Docker 沙箱与超时/步数限制

## 适用场景

- 让编码代理通过 MCP 获得一台可操控的桌面来测试 GUI 应用
- 用自选模型批量执行桌面软件的数据录入任务
- 在本地 GPU 上运行模型完成涉密数据的桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: The fast, open-source computer-use runtime. Bring any model.
> L38: The CLI, Python and delegated MCP tasks share the model saved by `legato setup`. A coding agent can also drive the 
> L45: |**Python**|`legato.run("...")`, or `legato.Harness(...).run(task, desktop)`|Your own agent (docs)|

## 星数曲线

```mermaid
xychart-beta
    title "legatolabs/legato 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-02 3 → 2026-12-26 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `71e6ca959079` · [字段定义](../../DATASET.md)*
