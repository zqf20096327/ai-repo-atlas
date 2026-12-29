# yunjingyu/TruthBenchmark

⭐ 68 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yunjingyu/TruthBenchmark) · 个人维护

**桌面 LLM 基准测试工具：跨模型比较 200 题答案、准确率与延迟**

基于 Tauri 的桌面应用，通过 OpenAI 兼容 API 向同一套 200 题题集（AIME 数学、LiveCodeBench 编码、GPQA Diamond 科学、IFEval 指令各 50 题）发送请求，比较各模型的答案、准确率、token 用量与首 token 延迟等指标，并支持导出 1080p MP4 对比视频和社区排行榜查询。面向需要评估量化与推理配置效果的用户，需自备一个 OpenAI 兼容模型服务器；项目记录保留在本机，支持 Windows/macOS/Linux 三平台安装。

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

- Truth 200 题集覆盖 AIME、LiveCodeBench、GPQA Diamond、IFEval 四类任务
- 接入任意 OpenAI 兼容服务器（如 http://127.0.0.1:8080/v1）进行对比
- 导出 1080p MP4 对比视频，支持英文/韩文
- 社区排行榜可按模型或量化方式比较准确率、速度与 token 用量

## 适用场景

- 比较同一服务器上切换不同量化模型后的准确率与解码速度
- 评估模型的推理 token 消耗与答题速度之间的平衡
- 将模型对比结果录制为视频分享

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6:  Compare model answers, accuracy and token usage on the same questions.
> L86: 3. Open **Connect & run**. Enter your OpenAI-compatible server's base URL (for example `http://127.0.0.1:8080/v1`) 

## 星数曲线

```mermaid
xychart-beta
    title "yunjingyu/TruthBenchmark 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 15 --> 72
    line [19, 28, 45, 53, 58, 65, 67, 68, 68]
```

2026-12-21 19 → 2026-12-29 68（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `25e6f66f5fa6` · [字段定义](../../DATASET.md)*
