# xingbofeng/HearthPilot-Client

⭐ 91 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xingbofeng/HearthPilot-Client) · 个人维护 · 中文 README

**炉石 AI 模型训练与同种子配对评测的 Electron 研究客户端**

围绕上游开源项目 HearthPilot 构建的第三方非官方训练、评测与复盘客户端：封装 FasterStone 离线模拟器开展自博弈轨迹训练（ExIt/Gumbel）与同种子镜像配对评测（输出胜率 pp、McNemar p 值），支持 `.jsonl.zst` 全通道轨迹旁路录制、错题基准集回归检验、`.pt2` 便携模型导出，以及多数据源加权的竞技场选牌评分。桌面壳为 Electron 34 + React 18 + Python 3.12/.NET 10 混合运行时，stdio JSON-RPC 无端口通信。首次启动须签署非商业承诺协议，全程本地离线运行、导出样本强制脱敏；操作层代码搬运自 hslegend-arriver 等上游项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同种子镜像配对评测：40–500 局、胜率净变化与 McNemar 显著性检验
- 全通道轨迹旁路录制（.jsonl.zst + SQLite WAL）与错题基准回归检验
- PyTorch torch.export 导出零源码便携计算图（.pt2）
- MIT 开放策略评测协议，支持纯 Python/树搜索/LLM HTTP 策略接入

## 适用场景

- 对比自训模型与官方基线权重的对局决策质量
- 录制实战对局轨迹并做错题复盘与定向加练
- 用纯 Python 规则或树搜索策略参与卡组池基准测试
- 研究 Electron + Python/.NET 跨平台桌面混合架构

## 场景标签

`模型评测` `强化学习` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L3:  基于上游 HearthPilot 构建的第三方非官方 AI 模型训练、评测与对局复盘客户端 —— 面向 PyTorch 强化学习训练、全通道轨迹采样、错题复盘与 Electron 架构交流
> L36: - **离线博弈仿真与本地模型训练中心（PyTorch / ExIt / Gumbel · 官方冠军集成引擎）**：基于开源高速离线模拟器 `FasterStone` 与最新上游 `HearthPilot`，默认以官方 **8 模
> L38: - **同种子镜像配对评测与端到端实测验证**：在离线侧严格隔离随机发牌种子，支持 52 套标准卡组池抽样评测与指定单卡组定向评测，在相同随机种子下先后手镜像对弈（40–500 局），输出胜率净变化（`pp`）、McNemar `

## 星数曲线

```mermaid
xychart-beta
    title "xingbofeng/HearthPilot-Client 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 68 --> 93
    line [70, 73, 74, 79, 81, 83, 91]
```

2026-12-24 70 → 2026-12-31 91（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `28cfaf7790e2` · [字段定义](../../DATASET.md)*
