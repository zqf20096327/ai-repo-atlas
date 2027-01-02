# calderbuild/WeFinance

⭐ 132 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/calderbuild/WeFinance) · [官网](https://anna.partners/store/@calderbuild/wefinance) · 个人维护 · 中文 README

**用照片生成结构化收支记录的 AI 个人记账助手**

WeFinance 是一个个人财务助理项目：上传账单照片后由 GPT-4o Vision 生成结构化交易数据，再在其上提供对话式问答、附带决策理由的投资建议和基于自适应阈值的异常消费检测。支持多行截图逐行识别、PDF（pypdfium2 渲染）与 Excel 导入，简体中文为默认界面语言。提供 Streamlit 网页与 Anna 应用两种前端，共享同一套服务。作者自述在 10 张账单图像（72 笔交易）的测试集上全部识别正确，并注明样本量小、仅作 sanity check。运行需要自备 OpenAI API key（或兼容端点）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 账单照片经 GPT-4o Vision 生成结构化交易数据（约 3 秒/张）
- 支付应用多行截图按行计数并逐行提取（7-12 笔）
- 规则引擎生成决策日志、LLM 生成解释的混合式可解释建议
- 自适应阈值的异常消费检测与个体户现金流画像

## 适用场景

- 拍照导入纸质账单和支付截图，自动记账并跟踪月度预算
- 用自然语言询问自己的消费情况并获得带理由的建议
- 发现异常支出与个体户/自由职业者的现金流集中度

## 场景标签

`OCR` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: > AI personal finance assistant. Take a photo of a bill and a vision LLM turns it into structured transactions, then
> L23: WeFinance uses GPT-4o Vision to read bills directly, then layers a conversational advisor, explainable investment s
> L68: |**Vision OCR**|GPT-4o Vision (any OpenAI-compatible endpoint)|-|

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/WeFinance 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-21", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 130 --> 134
    line [131, 132, 133, 132, 132]
```

2026-12-16 131 → 2027-01-02 132（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d4bf675f1e7b` · [字段定义](../../DATASET.md)*
