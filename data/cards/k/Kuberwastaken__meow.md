# Kuberwastaken/meow

⭐ 168 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/Kuberwastaken/meow) · 个人维护

**面向 AI 工作流的图像文件格式：PNG 内嵌 AI 元数据**

MEOW 是一个 Python 实现的图像文件格式，将 AI 元数据（预处理参数、注意力图、边界框、显著性区域等）经 zlib 压缩后以 LSB 隐写方式嵌入标准 PNG 像素中，文件本身仍是有效 PNG。查看需改后缀为 .png 或运行文件关联脚本；提供命令行转换工具与 tkinter GUI 查看器。支持 RGBA 透明，跨 Windows/macOS/Linux，容量约每像素 6 比特，开销 15-25%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LSB 隐写将 AI 元数据嵌入有效 PNG（zlib 压缩，6 bits/pixel）
- 嵌入注意力图、边界框、显著性区域等 AI 注释数据
- 提供命令行转换工具与带元数据查看的 GUI
- 改后缀为 .png 后可在任意查看器与 Photoshop/GIMP 中打开

## 适用场景

- 为 AI 训练集内嵌标注，省去单独的元数据文件
- 计算机视觉任务携带预计算特征
- 数字资产管理中保留自描述元数据
- 为 LLM 视觉任务嵌入结构化上下文

## 场景标签

 · 领域:图像格式/AI 工作流工具

## 证据(README 行号)

> L39: MEOW uses a steganographic image format that embeds metadata that's needed for AI workflows while maintaining PNG c
> L97: MEOW uses **LSB (Least Significant Bit) steganography** to hide AI data inside standard PNG images:
> L19: Whether you're a developer looking for a lightweight image format, an AI locked-in person to use the best possible 

## 星数曲线

```mermaid
xychart-beta
    title "Kuberwastaken/meow 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 166 --> 169
    line [167, 168, 168]
```

2026-12-16 167 → 2026-12-23 168（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `c18ecafc540b` · [字段定义](../../DATASET.md)*
