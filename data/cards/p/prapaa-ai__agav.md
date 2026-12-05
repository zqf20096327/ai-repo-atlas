# prapaa-ai/agav

⭐ 205 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/prapaa-ai/agav) · [官网](https://agav.dev) · 组织维护

**终端内的 AI 编码助手：读代码、改文件、跑测试**

Agav 是一款以终端为主要界面的自主编码 agent，能在真实仓库中检查代码、编辑文件、运行测试并验证改动，支持交互式与非交互式（CI/脚本）两种运行方式。安装为自包含单文件二进制，无需 Node.js。机制上通过缓存复用、中断无效修复循环、限制重试与预算来控制调用成本，支持会话恢复、子代理隔离、跨会话记忆、按动作权限控制及 macOS/Linux 沙箱执行。当前为 preview 阶段，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 自包含单命令安装，无需 Node.js
- 支持交互与非交互模式，print 模式支持 JSON Schema 输出
- 会话可恢复/分支/搜索/导出，含跨会话项目记忆
- 本地优先运行，API key 加密，工具按动作授权

## 适用场景

- 在终端里让 agent 检查和修改真实项目代码
- 在 CI 脚本中非交互式运行代码分析任务
- 通过本地推理服务器搭配本地模型进行编码辅助

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Terminal-native autonomous agent for real repositories and projects**
> L69: Agav can connect to a local inference server using `--provider openai --openai-api chat`. For example, serve a GGUF

## 星数曲线

```mermaid
xychart-beta
    title "prapaa-ai/agav 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05"]
    y-axis "stars" 167 --> 208
    line [173, 170, 175, 177, 178, 181, 182, 183, 185, 188, 194, 198, 201, 203, 204, 205, 205]
```

2026-11-02 173 → 2026-12-05 205（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ee221f3a1b00` · [字段定义](../../DATASET.md)*
