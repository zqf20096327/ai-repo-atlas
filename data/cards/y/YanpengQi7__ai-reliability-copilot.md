# YanpengQi7/ai-reliability-copilot

⭐ 74 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/YanpengQi7/ai-reliability-copilot) · [官网](https://ai-reliability-copilot.vercel.app) · 个人维护 · 中文 README

**只读 AI 事故诊断代理：每条结论附带可验证证据**

面向生产事故的只读诊断代理，读取 Prometheus 指标与 Loki 日志及部署/运行手册，输出可能原因、严重度、含回滚步骤的缓解方案与事后复盘草稿。核心机制：代码自动核验每条引用的记录与结构化数字是否存在，核验失败则修正或撤回诊断。模型只能从预配置指标中选择，不能写 PromQL/LogQL。提供 Web、CLI（sre 命令）与两类 MCP 服务器，附单文件 vLLM 卡死检测。README 自述尚无真实事故验证结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引用核验机制：引用不成立时诊断被修正或不予输出
- 单文件 vLLM 引擎卡死检测，无需模型与 API key
- Web/CLI/MCP 三种接入方式，测试与其失败记录公开发布
- 支持配置 DeepSeek/OpenAI/Anthropic/本地 Ollama 模型

## 适用场景

- 粘贴生产告警后获得带证据引用的初步诊断
- 快速检测 vLLM 服务健康状态返回 200 但引擎已卡死的情况
- 通过 MCP 让 Claude Code 等客户端读取自建遥测数据
- 自托管事故诊断服务并接入自有 Prometheus/Loki

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: A read-only agent collects metrics, logs, deploys and runbooks. It returns likely causes, a severity, mitigations w
> L89: The model can only pick from the metrics you list and supply literal search text; it never writes PromQL or LogQL. 

## 星数曲线

```mermaid
xychart-beta
    title "YanpengQi7/ai-reliability-copilot 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2027-01-02"]
    y-axis "stars" 73 --> 83
    line [81, 82, 74, 74]
```

2026-12-04 81 → 2027-01-02 74（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5c761f074087` · [字段定义](../../DATASET.md)*
