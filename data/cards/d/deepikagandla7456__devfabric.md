# deepikagandla7456/devfabric

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/deepikagandla7456/devfabric) · [官网](https://devfabric.vercel.app) · 个人维护

**为开发者提供代码解释、潜在 bug 检测与测试片段生成的 Web 平台**

将代码解释、潜在问题检测与测试片段生成集成到一个 Web 应用：React 前端通过 FastAPI 后端提供 /api/ai/explain、/api/ai/debug、/api/ai/generate-tests 三个端点，接受 Python/JavaScript/TypeScript 代码。内置分析器使用本地代码检查与启发式规则，无 LLM API key 也可运行；可选配置 OpenAI 兼容 provider 获取 LLM 响应。仓库另有早期 Rust CLI 与 server 脚手架，尚不属于主工作流。README 明确说明输出为建议与起点，需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地启发式分析器无需 LLM API key 即可运行
- 可选配置 OpenAI 兼容 chat completions provider（可自定义 base_url 与模型名）
- 一条命令 python dev.py --run 同时启动前端与后端
- 提供 Vercel 部署配置与 GitHub Actions 检查工作流

## 适用场景

- 阅读不熟悉的代码并获取结构解释
- 检查代码中的常见陷阱与反模式作为起点
- 为 Python/JS/TS 代码生成可改编的测试片段

## 场景标签

`代码生成` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L21: DevFabric brings code explanation, potential bug detection, and test generation into one web application. The proje
> L29: - Generate test snippets that developers can review and adapt.
> L43: - Local analysis that works without an LLM API key.

## 星数曲线

```mermaid
xychart-beta
    title "deepikagandla7456/devfabric 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-31 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8b96ad6d9100` · [字段定义](../../DATASET.md)*
