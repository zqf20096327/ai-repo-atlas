# helgurt574-cpu/abliteration-lab

⭐ 4 · Python · 推送 2026-12-03 · [GitHub](https://github.com/helgurt574-cpu/abliteration-lab) · 个人维护

**对本地语言模型做 abliteration 并转 GGUF、量化前后效果的桌面工具**

桌面程序，流程为三步：在模型权重中定位并移除拒绝方向（abliteration）、将原模型与处理后模型转换为 GGUF、用量化对比评估（含拒绝率、GSM8K、MMLU），输出 rapor.md 报告。支持 Instruct、thinking 与 MoE 模型，自动按张量形状定位层并提供手动换层重扫。提供 Tk/GTK 图形界面、聊天试用、土耳其语与 Kurmancî 双语切换；全流程可由命令行直接执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拒绝方向移除 + GGUF 转换 + 前后测量在同一直观窗口完成
- 自动层扫描与手动换层重扫，MoE 模型按形状定位权重
- 拒绝率测量使用裁判模型，能力测试覆盖 GSM8K 与 MMLU
- 界面与说明支持土耳其语和 Kurmancî

## 适用场景

- 我下载的模型拒绝太多，想移除它的拒绝行为并量化变化
- 转换处理后的模型为 GGUF 并在本地跑基准对比
- 给 Instruct、thinking、MoE 模型做 abliteration 实验

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Bir dil modelinin **reddetme yönünü** bulup ağırlıklardan siler ("abliteration"). Sonra modeli GGUF'a çevirir
> L134: 3. **Başlat**'a basın. Aşamalar sırayla çalışır:
> L137:  3. **Ölçüm:** reddetme (hakem), GSM8K ve MMLU ölçülür; sonuç `rapor.md`'ye yazılır.

## 星数曲线

```mermaid
xychart-beta
    title "helgurt574-cpu/abliteration-lab 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-30 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5e3a42076fee` · [字段定义](../../DATASET.md)*
