# cosimo-curri/low-light-enhancement-cross-dataset

⭐ 6 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/cosimo-curri/low-light-enhancement-cross-dataset) · 组织维护

**低光照图像增强的跨数据集深度学习实验框架**

Politecnico di Bari 硕士课程开发的 PyTorch 项目，在统一实验协议下比较四种低光照增强模型家族（U-Net、光照引导 U-Net、FAC-ECL、ECL-FAR）。流程覆盖数据清单生成、256×256 离线预处理、GPU 训练、检查点保存、SSIM/PSNR 等指标评估、JSONL 日志解析与分析。实验采用 144 组超参筛选加多种子复训的选型协议，在 LOL-v2、MILLs、ExDark 等数据集上做跨数据集泛化测试。数据集图像不随仓库分发，需自行下载并按目录布局放置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种模型家族在同一实验基础设施下实现与比较
- 144 组超参筛选、多种子验证选型、12 检查点最终评估的实验协议
- 跨 LOL-v2 Real/Synthetic、MILLs、ExDark 的泛化评测与 SSIM 按光照分层分析
- Kaggle notebook 提供相同的目录布局与运行方式

## 适用场景

- 复现低光照增强的跨数据集泛化实验
- 比较不同图像增强架构在统一协议下的表现
- 学习离线预处理、清单构建与实验日志分析流程

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: This **PyTorch** computer-vision project compares four low-light image enhancement model families under a common exp
> L9: Developed at **Politecnico di Bari** as part of the **Master's Degree in Computer Engineering**, **Artificial Intell

## 星数曲线

```mermaid
xychart-beta
    title "cosimo-curri/low-light-enhancement-cross-dataset 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-10 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `09be011b43c9` · [字段定义](../../DATASET.md)*
