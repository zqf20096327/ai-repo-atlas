# maxkxd/extremely-autonomous-agents

⭐ 7 · TypeScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/maxkxd/extremely-autonomous-agents) · [官网](https://extremely.agency) · 个人维护

**开源 AI 代理机构桌面应用：多 agent 跑在已有 AI 账号上**

一个在本地电脑上运行的 AI 代理编队应用：每个 agent 由 CHARTER.md、TOOLS.yaml、KPI.yaml 几个纯文件定义，各有职责、工具与日程，可按销售/营销/支持等打包预设。工具按 silent/logged/approval 分级控制人类介入程度；agent 自行注册网站账号并保存登录，仅 CAPTCHA 需人。模型可接 ChatGPT/Claude/Copilot 套餐、各家 API key 或 Ollama 本地模型，每 agent 最多三模型故障切换；内置 Agency Engineer 自建工具、Agency Doctor 自检修复。Windows/Mac/Linux 安装包，另有浏览器演示版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 由 CHARTER.md/TOOLS.yaml/KPI.yaml 纯文件定义，含现成业务角色包
- 工具三级介入控制（silent/logged/approval），外部动作默认需审批
- Agency Engineer 自动发现/构建 HTTP、MCP 或沙箱插件工具并请求一次批准
- 每 agent 最多三个模型并支持失败降级切换

## 适用场景

- 让一组有分工的 agent 自动处理销售、营销、客服等业务任务
- 在本地电脑上托管团队共享的 agency，成员经加密中继访问
- 从 Claude Desktop、Cursor、VS Code 等 MCP 客户端查看和管理 agent

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Build your paperclip maximizer.** A free, open-source AI agency that runs on
> L27: - **You decide how involved you are, down to not at all.** Every tool has a

## 星数曲线

```mermaid
xychart-beta
    title "maxkxd/extremely-autonomous-agents 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-04 4 → 2026-12-12 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `883a99f6d3bd` · [字段定义](../../DATASET.md)*
