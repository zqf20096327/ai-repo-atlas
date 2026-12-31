# routeflags/ai-citation-monitor

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/routeflags/ai-citation-monitor) · [官网](https://blog.routeflags.com/2026/12/30/ec-llmo-taisaku-diagnosis-free-tools) · 个人维护

**面向站点方：从命令行测量 AI 回答引用网站的比率**

Go 编写的开源 CLI，将 GEO/AEO/LLMO 度量流程化：对一组带版本号的问题集调用启用了搜索的 AI API，从响应元数据中抽取引用证据并存入 SQLite，生成可见度、竞品对比与趋势报告。支持 JSON 输出、CSV/JSON/JSONL 导出、稳定退出码，无 Web UI。单静态二进制，覆盖 macOS/Linux/Windows。每次运行调用付费第三方 API，结果为抽样观察，不代表整体 AI 搜索排名。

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

- 从 provider 响应元数据提取引用证据而非从答案文本猜测 URL
- 保存问题版本、模型条件、时间戳与答案哈希以保证可复现
- 单静态二进制，无 C 编译器与运行时依赖
- 品牌提及、逐题引用率与按日/周/月的趋势对比

## 适用场景

- 量化我的网站在 ChatGPT 等 AI 回答中的被引用频率
- 在相同测试条件下对比竞品域名的引用份额
- 定期运行并追踪 AI 可见度随时间的变化

## 场景标签

 · 领域:AI 搜索可见度测量/营销分析

## 证据(README 行号)

> L13: AI Citation Monitor is an open-source, Go-based CLI for measuring **GEO (Generative Engine Optimization)**, **AEO (
> L39: - **Automation-friendly CLI:** JSON output, stable exit codes, and CSV/JSON/JSONL exports; no web UI or hosted acco


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `969b9cf73b14` · [字段定义](../../DATASET.md)*
