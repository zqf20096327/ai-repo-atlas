# keepliu28/antigravity-turbo

⭐ 7 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/keepliu28/antigravity-turbo) · [官网](https://x.com/Keep_Liu) · 个人维护 · 中文 README

**让 Antigravity 调度本机 Gemini App 后台并发的双核效率工具**

以 Hook 插件与 MCP 服务器形式运行的本地调度层：通过 PreInvocation Hook 对任务做 A/B/C 三档自动分诊，将生图、音乐、批量读 PDF 等重活以 4 槽异步方式投递到本机官方 Gemini 桌面客户端执行，前台 Antigravity 保持不阻塞；附带中英双语会话标题看板、`.ga-brain` 共享规范目录、`ag-turbo` CLI（update/smoke/stats 等子命令）与增效规则包。底层基于 geminidock（MIT）迭代，采用系统辅助功能 API 投递文字，不做反代与凭据提取。要求已登录且开通 Task 模式的官方 Gemini 桌面客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免斜杠自动分诊 Hook，按任务类型与 Token 水位毫秒级路由
- 4 槽异步并发（dispatch_async/collect/stats），支持生图、音乐、TTS、批量多模态
- 双语会话标题任务看板，多任务分段追加不覆盖
- 一句话 AI 自动安装（INSTALL_BY_AI.md）与 ag-turbo 冒烟自愈闭环

## 适用场景

- 把生图、BGM、调研等重活分流到 Gemini App 独立额度后台执行
- 长任务派发后在前台继续做其他事不被阻塞
- 把 Antigravity 左侧会话列表整理成中英双语任务看板
- 通过口语命令或 CLI 控制分流模式、更新与自检

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L52:     U["用户自然口语提需求<br/>(无需手打 /ga)"] --> H["ga-auto-router 雷达<br/>PreInvocation Hook (<80ms)"]
> L62: |**并发与全媒体外包**|同步阻塞（发一单卡死主会话干等）|**4 槽异步并发 + 全媒体外包 + `.ga-brain` 共享外脑**：新增 `dispatch_async(profile=...)` / `collect` 
> L94: 把仓库里的 `templates/ga-brain/` 复制到你顶层已挂载工作区根目录下并改名为 `.ga-brain/`（按需改成你自己的 UI 审美、作图风格和 BGM 配方）。之后调用 `dispatch_async(dir

## 星数曲线

```mermaid
xychart-beta
    title "keepliu28/antigravity-turbo 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 8
    line [4, 6, 7, 7]
```

2026-12-18 4 → 2027-01-01 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `8a4a73449ba7` · [字段定义](../../DATASET.md)*
