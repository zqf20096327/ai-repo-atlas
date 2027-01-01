# HS1CMU/SkySilent

⭐ 22 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/HS1CMU/SkySilent) · [官网](https://www.skysilent.app/) · 个人维护

**给 Mac 用户的无声语音接口：读唇替代麦克风向 Skydive 发指令**

运行于 Apple silicon Mac 的无声语音接口原型：按住右 Option 键做口型，摄像头读唇生成文本猜测，经 macOS Accessibility 送入 OpenAI Skydive 执行指令，或作为光标处听写。三种读唇器（Auto-AVSR、FLARE、BRAVEn）配合本地校准训练 LoRA 适配器，Astra 模式用 OpenAI API 将多个猜测重构成句子，默认 Direct 模式无需 API key。README 自述为英语研究原型，模型权重仅限非商业用途，测试样本来自单一说话者。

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

- 摄像头读唇生成文本，麦克风全程关闭，视频留在本机
- 校准流程为用户面部训练 LoRA 适配器，原权重不变
- 三种读唇器各出至多五个猜测，Direct 模式合并发送由 Skydive 借屏幕消歧
- README 附命令任务成功率（45/50）与词准确率（93.3%）基准数据

## 适用场景

- 在咖啡馆等公共场合静默向电脑下达指令
- 光标处无声听写输入文字
- 需要麦克风关闭的可访问性输入方式

## 场景标签

`语音识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L20: SkySilent is a silent speech interface for OpenAI Skydive. Hold the right Option key ⌥ , mouth a command, and let g
> L24: SkySilent reads your lips through your Mac’s camera. **The microphone stays off. Video stays on your Mac.** Only te

## 星数曲线

```mermaid
xychart-beta
    title "HS1CMU/SkySilent 星数(近 7 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 23
    line [11, 16, 17, 19, 20, 22, 22]
```

2026-12-21 11 → 2027-01-01 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd92e3e160a3` · [字段定义](../../DATASET.md)*
