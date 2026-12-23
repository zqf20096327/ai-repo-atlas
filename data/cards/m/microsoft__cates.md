# microsoft/cates

⭐ 18 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/cates) · 组织维护

**为 coding agent 配置做 token 效率、安全与 CATES 合规评分的静态分析器**

CATES 标准的参考实现，对仓库级与路径级指令、prompt 库、chat modes、MCP 配置、hooks、编辑器设置等 coding agent 配置面进行静态扫描，按 token 效率、安全等 6 个维度（49 条稳定规则 + 10 条实验规则）打分并输出 CATES 合规级别。全程零 LLM 调用、无需 API key，结果确定性；评分初始为 100 后按发现扣减，README 明确声明评分不构成安全或经济性能的证明。提供 CLI、npm 包 ESM API、Docker 镜像、Helm Chart 与托管 UI/HTTP API，支持 SARIF 输出与 CI 门禁；首个 release 尚未发布，当前需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 零 LLM 的静态分析：49 条稳定规则、6 个评分维度、10 条实验规则
- 多配置面发现：指令文件、prompt 库、MCP 配置、hooks、编辑器设置
- CI 门禁（--min-score/--require-level 等）与 SARIF/JSON 输出
- CLI、库 API、Docker、Helm、托管 UI 与 HTTP API 多形态交付

## 适用场景

- 在 CI 中对仓库的 agent 配置设置评分与合规门禁
- 审计仓库中 Copilot/MCP/hooks 等配置的 token 效率与安全隐患
- 通过托管服务粘贴或扫描 GitHub URL 快速给配置打分

## 场景标签

 · 领域:开发者工具/agent 配置审计

## 证据(README 行号)

> L3: > Score coding-agent configurations for **token efficiency**, **security**, and **CATES conformance** — zero LLM cal
> L5: This is the reference implementation for the **Coding Agent Token Economics Standard (CATES)**. It is vendor-neutral
> L262: |**Zero-LLM static analysis**|Deterministic, fast, no API keys, no data exfiltration|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/cates 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-30", "2026-12-03", "2026-12-23"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-11-24 15 → 2026-12-23 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1b82dc3feae0` · [字段定义](../../DATASET.md)*
