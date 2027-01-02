# Anionex/mac-inference-recipes

⭐ 55 · Metal · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Anionex/mac-inference-recipes) · 个人维护 · 中文 README

**给 Mac 用户的 Apple Silicon 大模型推理优化与实测数据集**

anionex 个人维护的非官方项目，收录其在 Apple Silicon 上修改的推理引擎、量化方案与部署脚本，并为每个模型提供复现部署入口与实测数据，覆盖速度、内存、精度与模型行为维度。表中列出 Qwen4-35B-A3B（混合精度权重合并、推测解码、KV 缓存量化、按需加载）与 MiniCPM-o 5.5（Metal 全双工推理、MoE 权重映射、工具调用、WebUI 等实验）。自有代码采用 Apache-2.0，模型权重与第三方组件许可见各模型目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen4-35B-A3B：混合精度权重合并、DFlash2 推测解码、NVFP4 KV 缓存、Engram 按需加载
- MiniCPM-o 5.5：Metal 全双工推理、MoE 权重映射、原生工具调用与 WebUI
- 每个模型提供复现部署脚本与实测数据
- 自有代码 Apache-2.0 许可

## 适用场景

- 在 Apple Silicon 上复现大模型推理的部署流程
- 查看量化与引擎改动对速度、内存、精度的影响数据
- 参考 Metal 全双工推理等引擎补丁方案

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L8: **Apple Silicon 上的大模型推理优化与实测**。这是 anionex 个人维护的非官方项目。在这里可以找到我改过的引擎、量化方案和部署脚本，也可以用原始数据复核每次改动对速度、内存、精度和模型行为的影响。
> L10: |模型|主要工作|复现|

## 星数曲线

```mermaid
xychart-beta
    title "Anionex/mac-inference-recipes 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 54 --> 56
    line [55, 55]
```

2027-01-01 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `cb2dbbc57270` · [字段定义](../../DATASET.md)*
