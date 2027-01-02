# chessai/komugi

⭐ 4 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/chessai/komugi) · 个人维护

**《猎人》军棋 Gungi 的 AlphaZero 式开源引擎**

为漫画《猎人×猎人》中的棋类 Gungi 构建的 AlphaZero 式引擎，规则实现参照 gungi.js。项目分两部分：Python 侧（src/komugi）提供棋盘/走法表示、MCTS 搜索、自对弈与训练管线及 ONNX 导出；TypeScript 包 @komugi-ai/engine 在浏览器 Worker 内运行训练好的网络，含规则、搜索与 ONNX Runtime Web 推理。训练后的模型以 GitHub release 发布（ONNX/模型卡/索引/PyTorch 权重），附发布校验与 attestation 流程。开发环境经 Nix 提供，测试覆盖 Python 与 TypeScript 两端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python 自对弈训练管线与 MCTS 搜索，支持导出 ONNX
- TypeScript 包在浏览器 Worker 内以 ONNX Runtime Web 运行模型
- 模型以 GitHub release 发布，含模型卡、sha256 与 attestation 校验
- komugi.eval.v1runner 可与旧版引擎对局对比

## 适用场景

- 在网页中运行 Gungi 对弈引擎与 AI 走子
- 自对弈训练自己的 Gungi 网络并发布模型
- 对比新引擎与旧引擎的棋力表现

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Komugi is an AlphaZero-style engine for Gungi, the board game from *Hunter ×
> L9: - **Training and search**, in Python, under `src/komugi`:
> L12: - **The client engine**, `@komugi-ai/engine`, a

## 星数曲线

```mermaid
xychart-beta
    title "chessai/komugi 星数(近 3 点)"
    x-axis ["2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0018d096b6d1` · [字段定义](../../DATASET.md)*
