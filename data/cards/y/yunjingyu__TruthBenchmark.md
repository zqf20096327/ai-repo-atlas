# yunjingyu/TruthBenchmark

⭐ 65 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**在 200 道题上对比本地 LLM 答案、准确率与延迟的桌面基准工具**

Tauri 桌面应用（Windows/Linux x64），面向在 OpenAI 兼容服务器上运行模型的用户：对固定题集（Truth 200：AIME/LiveCodeBench/GPQA/IFEval 各 50 题）逐题发送请求，比较答案、准确率、token 用量与首 token 延迟，并可将对比渲染为 1080p MP4。内置评分与测试判分，支持世界排名（经 GitHub 发布/撤回结果）、量化与引擎对比、按模型族分组。运行时连接用户自备的服务器 URL，自身不托管模型；项目记录保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 200 道固定题集（数学/编程/科学/指令跟随）自动判分对比
- 支持准确率、token 用量、首 token/decode 速率等指标
- 可导出 1080p MP4 对比视频（英/韩语）
- 经 GitHub Gist 发布/撤回结果参与世界排名

## 适用场景

- 在本地 OpenAI 兼容服务器上对比不同量化版本的模型
- 生成模型对比视频分享评测结果
- 查看社区提交的世界排名数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L128: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`)

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 15 --> 69
    line [19, 28, 45, 53, 58, 65]
```

2026-12-21 19 → 2026-12-26 65（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `66c778be946b` · [字段定义](../../DATASET.md)*
