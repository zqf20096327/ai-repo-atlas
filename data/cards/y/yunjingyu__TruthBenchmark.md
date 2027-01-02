# yunjingyu/TruthBenchmark

⭐ 71 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**跨平台桌面工具：对 LLM 做同题准确率与延迟基准测试**

基于 Tauri 的桌面应用，通过 OpenAI 兼容 API 连接本地或远程模型服务器，在 Truth 200 题集（AIME 数学、LiveCodeBench 代码、GPQA Diamond 科学、IFEval 指令各 50 题）上比较各模型的答案、准确率、token 用量与延迟，并提供 Truth Challenge 150 的 token 预算约束测试。提供 macOS/Linux/Windows 预编译包，成绩可发布到公开排名并按 OS/GPU/engine 过滤，支持导出 1080p MP4。评分由内置 Python grader 完成，项目记录留在本机。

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

- Truth 200 题集覆盖数学/代码/科学/指令四类，各 50 题
- 同一题集下对比准确率、token 用量、首 token 时间与解码速度
- 三平台提供预编译安装包（DMG/可执行文件/EXE-ZIP）
- 比较结果可导出 1080p MP4（英/韩语）并发布到公开排名

## 适用场景

- 在自己的服务器/硬件上跑分对比多个本地或远程模型
- 按 OS、GPU、推理引擎筛选公开排名中同款模型的成绩
- 评估推理模型在 token 预算限制下的准确率与等待时间权衡
- 生成 MP4 视频分享模型对比结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L77: All three platforms use the same grading rules. Connect to an OpenAI-compatible model server on this computer or an
> L119: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`)

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 14 --> 76
    line [19, 28, 45, 53, 58, 65, 67, 68, 71, 71]
```

2026-12-21 19 → 2027-01-02 71（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `20f3ddd8131a` · [字段定义](../../DATASET.md)*
