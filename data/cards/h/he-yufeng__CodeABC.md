# he-yufeng/CodeABC

⭐ 22 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/he-yufeng/CodeABC) · 个人维护 · 中文 README

**给非程序员解释代码的 AI 阅读器，像读文章一样读懂项目**

面向需要接触代码但不会编程的人群（研究生跑数据分析脚本、产品经理验收开发成果、创始人评估外包代码）：拖入文件夹或粘贴 GitHub 链接后，先扫描项目构建无需 API key 的确定性地图（阅读路线、核心模块排名、测试覆盖、外部服务依赖等），再在其上叠加 AI 解释——白话项目手册、逐行悬停注释、代码问答与全项目对话。扫描时跳过构建产物和疑似密钥文件；自然语言改写只给出建议片段，不写入文件。技术栈为 React 前端 + FastAPI 后端，提供中英双语界面。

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

- 无需 API key 的确定性地图：阅读路线、核心模块排名（import 图 fan-in）、测试覆盖、外部服务依赖清单
- 逐行 AI 悬停注释，每 1-3 行一条，结果本地缓存
- 全项目对话可展示答案引用的文件与行范围，并显式标注证据截断
- 错误导航：解析堆栈跟踪并定位到已扫描源码，且不执行日志内容

## 适用场景

- 研究生读懂要运行的 Python 数据分析脚本
- 产品经理核查开发人员交付的代码
- 创始人评估外包项目的质量与风险点
- 对比交付前后两个文件夹的实际改动

## 场景标签

 · 领域:开发者工具/教育

## 证据(README 行号)

> L9: **Read code without learning to code.** An AI-powered code reader built for non-programmers.
> L23: Drop in a folder or paste a GitHub link. CodeABC scans the project (skipping build output, caches, and secret-shape

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/CodeABC 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-16", "2026-12-26"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-27 20 → 2026-12-26 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e5263a6d3081` · [字段定义](../../DATASET.md)*
