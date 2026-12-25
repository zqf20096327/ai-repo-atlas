# januspluto/ComfyUI-Krea2-Regional

⭐ 23 · Python · MIT · 推送 2026-11-05 · [GitHub](https://github.com/januspluto/ComfyUI-Krea2-Regional) · 个人维护

**ComfyUI 节点包：为 Krea 2 提供区域提示词与分区 LoRA 单次生成**

一组 ComfyUI 自定义节点，为 Krea 2 模型提供区域提示词与每区域 LoRA：在画布编辑器上绘制矩形/套索区域，为每个区域设置提示词与 LoRA，利用 Krea 2 单流 MMDiT 结构将所有提示词拼入同一文本序列并用联合注意力mask，在单次前向中完成区域生成（而非 N 次采样混合）。含 FreeFuse 式自适应mask、区域锁定、第二遍 Regional Detailer 修复身份渗色。需 ComfyUI v0.26+ 原生 Krea 2 支持，无额外 Python 依赖；边界处存在一定 LoRA/风格渗色，由多个选项控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向的区域生成：联合注意力mask 限定各区域图像 token 只关注自身提示词
- LoRA 增量按 token 门控，仅作用于所在区域mask，可与全局 LoRA 叠加
- 画布编辑器支持矩形/自由套索、逐区域 LoRA 下拉、前后景深排序与参考图底图
- 可选 Regional Detailer 配合 SAM3/Ultralytics 检测器做第二遍身份修复

## 适用场景

- 在一张图中为多个角色/主体分别指定提示词与 LoRA
- 用参考图或生成结果作底图绘制区域布局
- 多角色图像生成后修复主体越界与面孔相似度

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Regional prompting and **per-region LoRA** for Krea 2
> L22: Krea 2 is a single-stream MMDiT: text and image tokens share every attention
> L23: op. This pack exploits that to do regional generation in **one model pass per

## 星数曲线

```mermaid
xychart-beta
    title "januspluto/ComfyUI-Krea2-Regional 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 24
    line [19, 21, 22, 23, 23]
```

2026-11-26 19 → 2026-12-25 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8ad9bc67d0bf` · [字段定义](../../DATASET.md)*
