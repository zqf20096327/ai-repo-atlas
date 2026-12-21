# Yrzsh/rongke

⭐ 7 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Yrzsh/rongke) · [官网](https://github.com/Yrzsh/rongke) · 个人维护 · 中文 README

**面向科研人员的自研内核开源 agent 框架**

以纯 Python（3.10+、零第三方硬依赖）提供的科研 agent 框架：内核包含目标契约、Plan-Act-Observe-Verify 主循环、九条程序化完成判定、写作体检、图面契约、引文核验与 MCP 客户端等模块，模型调用走 OpenAI 兼容接口、密钥由用户自备（BYOK）。安装分两条路：Windows 桌面安装包（专有，30 天试用+离线激活码）或 pip 安装开源框架自行搭建。产出图/PDF 等能力依赖可选扩展包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完成前程序化过九条判定，不采信模型自述
- 纯标准库 svgplot 出带中文的 SVG 矢量图，带 14 项结构自检
- 框架 Apache-2.0 开源，桌面软件为专有发行件
- MCP 客户端 stdio + 手写 JSON-RPC，零依赖直连外部服务

## 适用场景

- 辅助科研论文写作与写作体检
- 生成并审计科研数据图表
- 用 MCP 接入本机 workbench 工具做研究任务

## 场景标签

`Agent 框架` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L10: > 自研内核的科研 agent。模型调用、主循环、完成门禁都是本仓代码，不租 DSH / Claude Code / Codex 这类运行时；领域能力来自你本机的 workbench，同进程直调。
> L173: |目标契约 `contract.py`|一句话目标 → 交付物 / 验收标准 / 约束 / 禁止，常驻注入防漂移|
> L183: |执行引擎 `llm.py`|OpenAI 兼容，不经过任何 agent 运行时|

## 星数曲线

```mermaid
xychart-beta
    title "Yrzsh/rongke 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-16 6 → 2026-12-21 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `689352b40e2f` · [字段定义](../../DATASET.md)*
