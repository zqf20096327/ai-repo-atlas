# wwu-mmll/deepbet

⭐ 57 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/wwu-mmll/deepbet) · [官网](https://wwu-mmll.github.io/deepbet/) · 组织维护

**神经网络的 T1w MRI 脑提取工具**

deepbet 是基于神经网络（卷积网络）的脑提取（颅骨剥离）工具，针对健康成人 T1w MR 图像，单张约 1 秒完成，输出脑提取后的图像、脑掩码及颅内总容积 CSV。提供 GUI、CLI 与 Python API 三种使用方式，支持阈值细调与掩码膨胀粗调，可选用 NVIDIA GPU 加速；另有浏览器端 WebGPU/WASM 本地运行版本。pip 安装，含论文引用信息。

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

- GUI、CLI、Python API 三种使用方式
- 输出脑掩码与颅内总容积（TIV）CSV
- threshold 细调与 n_dilate 掩码膨胀粗调
- 浏览器本地 WebGPU/WASM 运行，数据不上传

## 适用场景

- 批量对 T1w MRI 做脑提取与颅骨剥离
- 计算研究队列的颅内总容积
- 在浏览器中无需安装地本地处理单张影像

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: deepbet is a neural network based tool, which achieves state-of-the-art results for brain extraction of T1w MR image
> L7: You can run deepbet directly in your browser at **wwu-mmll.github.io/deepbet** — processing runs locally via WebGPU/

## 星数曲线

```mermaid
xychart-beta
    title "wwu-mmll/deepbet 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-22", "2026-12-31", "2027-01-01"]
    y-axis "stars" 54 --> 58
    line [55, 56, 57, 57]
```

2026-12-05 55 → 2027-01-01 57（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `48fb9b9dc658` · [字段定义](../../DATASET.md)*
