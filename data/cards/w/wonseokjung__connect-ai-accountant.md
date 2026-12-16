# wonseokjung/connect-ai-accountant

⭐ 11 · JavaScript · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/wonseokjung/connect-ai-accountant) · [官网](https://wonseokjung.github.io/connect-ai-accountant/) · 个人维护

**面向韩国个体创业者的 AI 记账/税务代理（CFO 报告）**

以 ELDO 浏览器为核心运行路径的税务会计 AI 代理（skill 形式，供编码代理安装执行）：通过人工登录交接读取홈택스清单、Gmail/Naver 邮件收据，解析 KakaoBank PDF 与 23 种银行/卡对账单格式，支持纸质收据照片韩文 OCR；生成含实时公式的 8 标签页 Google Sheets 工作簿、12 个月 ECharts 仪表盘、带官方法条来源的 2026 税率模拟器，并输出税务师交接包。个人+一人公司双主体合规模块覆盖 30 条 2026 官方规则。需 Node.js 20+，无 API key。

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

- ELDO 浏览器内端到端执行：hometax/mail/card/bank/sheets/cfo 命令，无需 API key
- 解析 KakaoBank PDF 与 23 种银行/卡布局，支持纸质收据照片韩文 OCR
- 生成 8 标签页实时公式 Google Sheets（Apps Script 自动建 4 个原生图表）
- 30 条 2026 官方税规则，附 law.go.kr 等官方来源链接

## 适用场景

- 每月关账：汇总收据、卡、홈택스数据并打包给税务师
- 同时经营个体户与一人公司的双主体合规检查
- 在 Google Sheets 里自动搭建 12 个月记账仪表盘
- 用 2026 税率模拟器测算薪资/分红/经营收入组合

## 场景标签

`OCR` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8: **세무회계 AI 에이전트: an ELDO-first AI CFO & bookkeeping agent for Korean solo founders (개인사업자 + 1인 법인). Collects receipts
> L37: |**ELDO All-in-One Automation (`eldo`)**|Runs **everything end-to-end inside ELDO Browser** with zero API keys or e

## 星数曲线

```mermaid
xychart-beta
    title "wonseokjung/connect-ai-accountant 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-16"]
    y-axis "stars" 4 --> 12
    line [5, 8, 9, 11, 11]
```

2026-12-05 5 → 2026-12-16 11（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `61b55075518d` · [字段定义](../../DATASET.md)*
