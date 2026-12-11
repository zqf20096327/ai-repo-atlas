# sandbaseai/cli

⭐ 184 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/sandbaseai/cli) · [官网](https://sandbaseai.github.io/cli/) · 组织维护 · 中文 README

**把 25 个 AI 客户端接入 2900+ 模型与数据 API 的 CLI/MCP 桥**

SandBase CLI 通过本地 MCP 桥把 Claude Code、Cursor、Codex 等客户端连接到 SandBase 的 2,900+ 模型与数据 API（搜索、社交、抓取、图像/视频/音频生成、电商、金融）。运行 connect 完成浏览器 OAuth 授权，密钥以 0600 权限存本地；sandbase_discover/inspect/run 工作流提供调用前的模式与价格检查。数据 API 每组织每日 100 次免费额度，模型按调用或 token 计费；无后台守护进程。需 Node.js 20+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过本地 MCP 桥一次授权接入 25 个 AI 客户端
- discover→inspect→run 的调用前模式与价格核验流程
- doctor/catalog 等只读诊断命令，无需账号即可审计兼容性
- 每个 GitHub release 附 SHA-256 校验值支持固定版本

## 适用场景

- 让编码代理统一调用多个模型与数据 API 而不分别管理密钥
- 在终端直接搜索并调用社交媒体、电商、金融类数据 API
- 团队通过一个余额与每日免费额度控制 API 调用成本

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14:  SandBase CLI connects AI clients to 2,900+ AI models and APIs
> L52: inspect, and run available SandBase models and APIs through the local MCP bridge.

## 星数曲线

```mermaid
xychart-beta
    title "sandbaseai/cli 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 183 --> 187
    line [186, 185, 184, 184]
```

2026-11-12 186 → 2026-12-11 184（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f8f19ea6eaa4` · [字段定义](../../DATASET.md)*
