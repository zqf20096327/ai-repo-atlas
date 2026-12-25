# zeeekh35k/sms

⭐ 59 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/zeeekh35k/sms) · [官网](https://zeeekh35k.github.io/sms/) · 个人维护

**面向开发者的 SMS CSV 解析 CLI：提取 OTP、垃圾短信评分**

以 Python CLI 形式提供的短信工具包：读取短信收件箱 CSV 导出，完成三类处理——OTP/验证码提取、基于关键词规则的垃圾短信评分、根据 CSV 生成转发规则。通过 git clone 仓库后 pip 安装依赖、python -m sms scan 运行，处理在 CSV 数据上进行，README 说明无需手机设备。README 标注仅供教育/信息用途。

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

- 从 CSV 短信导出中提取 OTP/验证码
- 基于关键词规则的垃圾短信评分
- 根据 CSV 生成短信转发规则
- 提供 CLI 命令 python -m sms scan 运行

## 适用场景

- 从短信备份 CSV 里批量提取验证码
- 对短信导出做关键词规则的垃圾短信标记
- 根据 CSV 数据生成转发规则

## 场景标签

 · 领域:开发者工具/消息处理

## 证据(README 行号)

> L9:  SMS toolkit: parse messages, extract OTP codes, score spam and generate forward rules from a CSV inbox.
> L13: - OTP/verification-code extraction
> L14: - Spam score with keyword rules

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/sms 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 6 --> 63
    line [10, 59, 59]
```

2026-12-21 10 → 2026-12-25 59（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `796a227dd91d` · [字段定义](../../DATASET.md)*
