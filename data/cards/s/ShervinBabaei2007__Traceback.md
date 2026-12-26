# ShervinBabaei2007/Traceback

⭐ 6 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/ShervinBabaei2007/Traceback) · [官网](https://shervinbabaei2007.github.io/Traceback/) · 个人维护

**本地运行的 Python/JS 错误调试与教学助手**

本地优先的调试助手：接收粘贴或上传的错误日志，用正则解析 Python/JS/Node 堆栈，按类别确定性归类并以 SHA-256 指纹去重，再通过本地 PolyStrata 服务的 Qwen4 模型（OpenAI 兼容 API）按六个教学问题生成解释，含初学者/进阶模式、术语表与练习题。AI 不可用时回退到确定性基线分析；数据与推理全程不出本机。提供 Web 前端（Vite+React）、FastAPI 后端、官方 VS Code 扩展与 186 例基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM（PolyStrata/Qwen4）六问题式错误分析，日志与源码不出本机
- 确定性解析/归类/指纹去重，AI 不可用时回退基线分析
- 官方 VS Code 扩展接入 Problems 面板与侧边栏
- 186 例可复现基准套件与 40 例本地模型评测报告

## 适用场景

- 在本地分析并归类应用报错日志，去重与追踪处理状态
- CS 初学者通过渐进提示与练习题学习调试
- 在 VS Code 中选中代码或日志一键生成错误解释

## 场景标签

 · 领域:开发者工具/调试与教学

## 证据(README 行号)

> L3: **Local-first debugging assistant and learning platform.** Traceback ingests application error logs, parses and grou
> L38: - **Analyze with local AI** (Qwen4 via PolyStrata), structured around six questions: *what happened, where, why, ho

## 星数曲线

```mermaid
xychart-beta
    title "ShervinBabaei2007/Traceback 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-18 6 → 2026-12-26 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e1ac6898e0b3` · [字段定义](../../DATASET.md)*
