# Diogoprogramador/linux-game-perf

⭐ 3 · Python · 推送 2026-12-11 · [GitHub](https://github.com/Diogoprogramador/linux-game-perf) · 个人维护

**在启动游戏前预测该游戏在 Linux 上的兼容性与 FPS 的工具**

输入 Steam appid 或游戏名，工具将本机检测到的硬件（CPU/RAM/GPU/内核/驱动，仅用 stdlib 从 /proc、lspci、glxinfo 等读取）、ProtonDB 社区摘要与 RandomForest 预测模型（或线性启发式）结合，输出兼容性等级、建议的 Proton 版本、启动选项与各画质档位的 FPS 估计。游玩后通过 MangoHud 遥测（CSV 解析、平均 FPS 与 1% low）校准预测。提供 CLI 与 FastAPI 接口；核心零依赖，训练分组的反数据泄漏设计被文档说明。FPS 前瞻估计被标注为启发式，非实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 融合本机硬件检测、ProtonDB 摘要与预测模型给出运行前评估
- 按 appid 分组划分训练/测试集以避免数据泄漏
- MangoHud CSV 遥测解析输出 fps_avg 与 1% low，闭环校准估计
- 提供 CLI（recommend/collect/train/telemetry/serve）与 FastAPI 端点

## 适用场景

- 在购买或启动游戏前预判其在 Linux/Proton 下能否流畅运行
- 为 Steam 游戏选择 Proton 版本与启动参数
- 用实测遥测数据校准 FPS 预估
- 通过 API 集成游戏兼容性预测

## 场景标签

 · 领域:游戏/Linux 桌面工具

## 证据(README 行号)

> L5: Você informa o appid (ou nome) do jogo na Steam; a ferramenta cruza **o seu hardware real** (detectado na máquina), 
> L30: |`src/linux_game_perf/model.py`|RandomForest (sklearn) ou heurística linear interpretável. Prevê o rank de compatib

## 星数曲线

```mermaid
xychart-beta
    title "Diogoprogramador/linux-game-perf 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-17 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f72f3c97c5e5` · [字段定义](../../DATASET.md)*
