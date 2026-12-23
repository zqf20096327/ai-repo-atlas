# huggingface/pwc-cli

⭐ 230 · Python · 推送 2026-12-18 · [GitHub](https://github.com/huggingface/pwc-cli) · 组织维护

**面向 agent 与人的 Papers with Code 目录 CLI/Skill/MCP**

由 Hugging Face 维护的 Papers with Code 目录客户端，以三种形态分发：独立 CLI、供编码 agent 加载的 Skill、以及匿名只读的 Streamable HTTP MCP 服务器（含托管实例）。功能覆盖论文搜索、元数据与 Markdown 阅读、相关/趋势/谱系发现、任务/方法/会议/组织/框架/基准浏览与 SOTA 排行榜查询；公开读取无需账号或 API token。另有经认证的论文编辑工作流，限单篇确认论文、1 小时写入窗口、每日 20 篇限额。提供预编译二进制安装器（含 SHA-256 校验与构建来源证明）与源码安装两条路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI + Skill + MCP 服务器三形态分发，Skill 由本地 CLI 生成并与版本匹配
- 匿名只读访问公开目录，无需账号或 API token；--json/TSV/Markdown 多输出格式
- 基准与排行榜查询含模型规模过滤与官方实现覆盖统计
- 认证态论文编辑：单篇授权 1 小时写入，批次幂等，≤50 操作/1 MiB

## 适用场景

- 让编码 agent 查论文、找 SOTA、追踪某个方向的最新工作
- 在终端里按会议/作者/组织过滤浏览论文与基准
- 经认证后通过 agent 修正某篇论文的评测条目

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: Papers with Code catalog, alongside a Skill for
> L9: The `mcp_server` package exposes an anonymous, read-only,
> L63: Let your coding agent use `pwc` to:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/pwc-cli 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 218 --> 231
    line [219, 221, 222, 223, 224, 225, 226, 227, 228, 229, 230, 230]
```

2026-11-24 219 → 2026-12-23 230（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4cb4ec929216` · [字段定义](../../DATASET.md)*
