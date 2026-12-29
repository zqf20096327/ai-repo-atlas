# bex-co/muse-code-acp

⭐ 15 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/bex-co/muse-code-acp) · 组织维护

**让 Meta Muse Code 接入 Zed 等 ACP 编辑器的适配器**

非官方 ACP 适配器，通过 Agent Client Protocol over stdio 将 Muse Code 编码代理接入 Zed、VS Code 等 ACP 客户端。基于官方 Muse SDK，转换消息与工具调用为 ACP 更新、路由权限请求；支持流式输出、Default/Read-only/Plan 三种模式、会话列表/恢复/分叉、MCP 服务器接入、skills 斜杠命令与目标管理。Muse 需单独安装（验证版本 1.1.1-R2514.1，可用 MUSE_CODE_EXECUTABLE 指定），认证走浏览器登录或 META_API_KEY。部分 ACP 与 Muse 功能未实现，可用性取决于所用的 ACP 客户端。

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

- 将 Muse Code 的流式回复、工具调用与 diff 渲染进 ACP 编辑器
- Default/Read-only/Plan 三模式，权限请求路由到客户端且取消即失败关闭
- 会话管理：分页列表、完整历史加载、免重放恢复与原生分叉
- 支持客户端 MCP 服务器（stdio+HTTP）、skills 斜杠命令与目标控制

## 适用场景

- 在 Zed 的 Agent Panel 中直接使用 Muse Code 编写代码
- 在 ACP 编辑器中通过 /plan 先规划再执行编码任务
- 通过 /review、/goal、/skills 等斜杠命令管理编码工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **`muse-code-acp`** connects Muse Code to Agent Client Protocol (ACP) clients like **Zed** and **VS Code with an ACP
> L119: muse-code-acp  (this adapter)
> L124: The official Muse SDK communicates with `muse serve` over MSP. The adapter starts or resumes native sessions, tran

## 星数曲线

```mermaid
xychart-beta
    title "bex-co/muse-code-acp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-22", "2026-12-29"]
    y-axis "stars" 13 --> 16
    line [15, 14, 15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6bbc5d567c67` · [字段定义](../../DATASET.md)*
