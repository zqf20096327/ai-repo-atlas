# compphoto/RecurrentHDR

⭐ 11 · Python · NOASSERTION · 推送 2026-09-25 · [GitHub](https://github.com/compphoto/RecurrentHDR) · [官网](https://yaksoy.github.io/RecurrentHDR/) · 组织维护

**研究者：将单张图像递归扩展至 HDR 的模型实现**

SIGGRAPH Asia 2026 论文 "Recurrent Dynamic Range Extension" 的官方代码仓库：将图像的高光动态范围递归扩展——网络每次将输入扩展一个曝光值，循环执行逐步恢复完整 HDR，输出 EXR 文件。训练使用对抗损失与 Memory Replay 机制，可利用易获取的 RAW 图像。源码方式运行（Python 3.9、venv、git clone 后 pip install），另提供 Colab 在线试用；方法处于专利申请中，许可需联系 SFU 技术转让办公室。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 递归执行网络逐步扩展动态范围至完整 HDR
- Memory Replay 机制支持多阶段递归训练
- 输入动态范围无关，可用 RAW 图像重建
- 提供 Colab 在线试用与 inference.py 命令行推理

## 适用场景

- 把单张 LDR 照片扩展为 HDR 图像
- 复现论文中的 HDR 重建实验
- 在 Colab 中对自己的图像测试重建效果

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: We present an approach to progressively extend the highlights of an image.
> L21: Once this is mastered, we retrieve the full HDR image for the scene by executing
> L54:  Now, run our HDR reconstruction pipeline. The results will be saved as EXR files in --output_path:

## 星数曲线

```mermaid
xychart-beta
    title "compphoto/RecurrentHDR 星数(近 5 点)"
    x-axis ["2026-10-20", "2026-10-22", "2026-12-03", "2026-12-16", "2026-12-18"]
    y-axis "stars" 3 --> 12
    line [4, 5, 10, 11, 11]
```

2026-10-20 4 → 2026-12-18 11（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `cc730691b23a` · [字段定义](../../DATASET.md)*
