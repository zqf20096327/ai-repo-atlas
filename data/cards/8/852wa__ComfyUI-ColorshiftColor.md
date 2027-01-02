# 852wa/ComfyUI-ColorshiftColor

⭐ 57 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/852wa/ComfyUI-ColorshiftColor) · 个人维护

**ComfyUI 调色板换色自定义节点：按调色板减色与替换图像颜色**

为 ComfyUI 提供的自定义节点集，包含 ColorshiftColor、CsCPaletteEditor 与 CsCFill 三个节点，功能覆盖指定色数减色、HSV 调整、按色号掩码保护、填充/阴影分离输出等。颜色可通过 JSON 或 `0 = #RRGGBB` 文本指定，支持 seed 固定以复现减色结果，提供 rgb/oklab 两种色距基准。安装需将目录放入 ComfyUI 的 custom_nodes 并在其 Python 环境安装依赖后重启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指定色数减色并进行色相/彩度/明度调整，参数可随机化
- JSON 或逐行文本指定调色板颜色（#RRGGBB/#RGB/HSV）
- 色号掩码保护、掩码反转、彩色掩码与阴影透明图输出
- seed 固定与 oklab 色距选项，减色结果可复现

## 适用场景

- 在 ComfyUI 工作流中按调色板替换插画颜色
- 分离并单独输出图像中的阴影区域
- 为单色背景动画批量生成连续编号图像
- 锁定部分颜色不变、只调整其余颜色的配色实验

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: これはComfyUIのカスタムノードです。
> L11: - 指定数で減色して色相/彩度/輝度の変更を行う

## 星数曲线

```mermaid
xychart-beta
    title "852wa/ComfyUI-ColorshiftColor 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-28", "2027-01-02"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-26 56 → 2027-01-02 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `030c823d21a8` · [字段定义](../../DATASET.md)*
