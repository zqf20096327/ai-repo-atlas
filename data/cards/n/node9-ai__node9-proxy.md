# node9-ai/node9-proxy

⭐ 226 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 工具调用设访问控制与审计的安全网关**

node9 是面向 AI 编码代理的安全控制工具，提供三种使用方式：通过 GitHub Action 在每次 PR 上扫描仓库中的 agent 配置、workflow、MCP 服务器与指令文件风险；以守卫模式拦截 agent 的每次工具调用（放行、阻止或暂扣待审）；以及在团队仪表盘上生成 OWASP Agentic Top 10 报告。核心机制包括凭据监狱（默认拦截 ~/.ssh、.env 等读取）、shell AST 解析、MCP 工具钉定、网络出站白名单。经 brew/npm 安装，需 Node.js 22+，本地保护无需账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 凭据监狱默认拦截 ~/.ssh、~/.aws、.env 等敏感路径读取
- 命令按 shell AST 解析而非文本匹配，防止包装绕过
- 支持 Claude Code、Codex CLI、Gemini CLI 等十二种 agent 及任意 MCP 服务器
- GitHub Action 在 PR 上扫描 agent 配置风险并输出注释与标注

## 适用场景

- 为团队里所有开发者的 AI agent 建立统一的工具调用审批与审计记录
- 在 CI 中扫描 pull request 是否引入可被利用的 agent workflow 配置
- 阻止 agent 读取 SSH 密钥、云凭据等敏感文件
- 生成覆盖全团队的 OWASP Agentic Top 10 合规报告

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L2:  Access control for AI agents
> L117: node9 sits between an agent and every tool it calls: files, commands, the network and every
> L24: |**Guard**|Put node9 in front of every tool call your agents make: allowed, blocked, or held for you.|Guard your ag

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-28", "2026-12-05"]
    y-axis "stars" 218 --> 227
    line [223, 219, 225, 226, 226]
```

2026-11-02 223 → 2026-12-05 226（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5cf1b525f0f6` · [字段定义](../../DATASET.md)*
