# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdom.oqura.xyz) · 组织维护

**记录编码 Agent 会话并链接文件变更来源的本地工具**

Wisdom 通过 hooks/扩展接收 Claude Code、Codex CLI 和 Pi 的会话事件，存入本地 .wisdom/ 目录（SQLite、diff、转录副本），并在 .git 中将每次提交链接到产生它的请求与命令。提供 Usage 本地查看器逐轮浏览会话、跨工具搜索、会话导出为 Markdown、团队模式下通过 git remote 共享会话、CI 校验 agent 提交是否带 guide，可用模型为提交撰写 guide。需 Node 24+，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将文件 diff 链接到产生它的请求、工具调用与命令
- 统一浏览 Claude Code、Codex 与 Pi 会话，支持跨 agent 读取
- 从 git blame 追溯到写入该行的会话轮次
- 团队模式经自有 git remote 共享会话，推送前做敏感信息脱敏

## 适用场景

- 回顾 agent 会话上下文以辅助代码评审与后续工作
- 让下一个 agent 从上一个 agent 的实际操作记录接续
- 团队内查看彼此提交背后的会话记录
- CI 中校验 agent 提交是否附带 guide 与会话推送

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: Wisdom records Claude Code, Codex and Pi sessions on your machine and links every file change to the request, the r
> L25:  Claude Code, Codex CLI and Pi send events through hooks or an extension to a local daemon on 127.0.0.1, which save
> L64: |Agent|Tested with|Records through|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-26"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2026-12-26 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `255145bd7922` · [字段定义](../../DATASET.md)*
