# wisdomlayer/wisdom

⭐ 36 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/wisdomlayer/wisdom) · [官网](https://wisdom.oqura.xyz) · 组织维护

**给编码 agent 会话留档的工具：把每次文件改动链接回请求与推理**

通过 hooks/扩展将 Claude Code、Codex CLI 和 Pi 的会话事件记录到本地 .wisdom/ 目录（SQLite、diff、transcript 副本），并在每次 commit 时于 .git 中留存变更与产生它的步骤的链接。提供 Usage 本地查看器、commit→session 回溯、可由模型或按记录生成的 commit guide、通过 git remote 分享的团队模式，以及导出/共享时的敏感信息检查。npm 全局安装，需 Node 24+，支持 Windows/macOS/Linux。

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

- 每个文件改动链接到请求、推理与工具调用，commit 反向回溯到会话
- 跨 agent 读取：Codex 可通过 skill 查询 Claude Code 的会话记录
- 团队模式经由自己的 git remote 隐藏引用分享会话，数据不发给 Wisdom
- 共享/导出前检查 API key、token、邮箱等已知敏感信息形状

## 适用场景

- 回看某次 diff 背后的需求与 agent 尝试过程
- review 与接手工作时快速了解 agent 改动的来龙去脉
- 团队间查阅彼此 commit 背后的 agent 会话

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L10: Wisdom records Claude Code, Codex and Pi sessions on your machine and links every file change to the request, the r
> L25:  Claude Code, Codex CLI and Pi send events through hooks or an extension to a local daemon on 127.0.0.1, which save

## 星数曲线

```mermaid
xychart-beta
    title "wisdomlayer/wisdom 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 34 --> 37
    line [35, 36, 36]
```

2026-12-03 35 → 2026-12-06 36（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `5313663fac70` · [字段定义](../../DATASET.md)*
