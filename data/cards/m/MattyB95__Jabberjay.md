# MattyB95/Jabberjay

⭐ 18 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/MattyB95/Jabberjay) · [官网](https://mattyb95.github.io/Jabberjay/) · 个人维护

**统一 Python API 与 CLI，检测 AI 合成语音**

Jabberjay 将分散在多个研究仓库中的合成语音检测模型整合到统一的 Python API 与命令行工具之下：传入音频文件路径即返回统一的 DetectionResult（label/confidence/scores）。聚合 11 个模型家族（ViT、AST、Wav2Vec2、HuBERT、WavLM、RawNet2、Spectra 系列等），模型首次使用时从 Hugging Face Hub 下载并本地缓存，内存中复用已加载权重。需 Python ≥ 3.13；DF Arena 权重仅限研究与非商业用途，代码本身为 MIT。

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

- 统一 11 个模型家族到一个 Python API 与 CLI
- 所有模型返回一致的 DetectionResult（label/confidence/scores）
- 模型从 Hugging Face Hub 自动下载、缓存并在内存中复用
- 支持字符串与枚举两种模型指定方式及音频预加载

## 适用场景

- 检测一段录音是否为 AI 生成的合成语音
- 在同一音频上批量运行多个检测模型对比结果
- 研究中集成统一的合成语音检测接口

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > One API. Every state-of-the-art synthetic voice detector.
> L20: Synthetic voice detection is a fragmented landscape — state-of-the-art models are scattered across research reposit
> L23: - **Unified output** — every model returns the same `DetectionResult` with `label`, `confidence`, and `scores`

## 星数曲线

```mermaid
xychart-beta
    title "MattyB95/Jabberjay 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-16", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-03 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2f859c7664a6` · [字段定义](../../DATASET.md)*
