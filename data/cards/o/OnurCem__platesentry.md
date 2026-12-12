# OnurCem/platesentry

⭐ 7 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/OnurCem/platesentry) · 个人维护

**本地视觉模型监测 Bambu 打印机，识别断料与空打**

面向 Bambu Lab 打印机用户的本地打印监控工具：读取打印机摄像头帧与 MQTT 状态，将裁剪后的图像交给本地 Ollama 视觉模型判断托盘上有无实体与散丝，由规则层给出 ok/failure/uncertain 判定，连续多次失败触发通知（macOS 通知中心或 ntfy）。模型只描述画面、代码做裁决，温度为 0，无云端调用。经 P1S + 白色 PLA 实测，X1/H2 系列相机支持为实验性；暂停打印在云模式下不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 零样本本地 VLM 检测散丝/脱落/空打，默认 gemma3:4b，可换其他 Ollama 视觉模型
- 模型观察、规则裁决的温度 0 JSON 问答机制与时序过滤降低误报
- 基于 3MF 与相机标定的自动裁剪，跟随打印件位置逐层移动
- 帧录制、标注与回放工具支持多模型精确率/召回率/延迟对比

## 适用场景

- 夜间无人值守打印时监测失败并推送通知
- 检测 spaghetti、空打与打印件脱落等失败模式
- 在本地网络直接监控打印机，数据不出本机

## 场景标签

 · 领域:3D 打印/视觉监控

## 证据(README 行号)

> L7: **A night watch for your Bambu Lab printer.** A local vision-language model watches the built-in camera and tells yo
> L22: - **Zero-shot vision-language model, run locally.** No training data and no cloud API; any Ollama vision model can 
> L23: - **The model observes, the code decides.** The model is asked only what is on the plate (a description, "is there 

## 星数曲线

```mermaid
xychart-beta
    title "OnurCem/platesentry 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-03 6 → 2026-12-12 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `53d393f4e0bf` · [字段定义](../../DATASET.md)*
