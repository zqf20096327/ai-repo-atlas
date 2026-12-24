# DuongNAD/VN_AI_Innovation

⭐ 10 · TypeScript · 推送 2026-12-22 · [GitHub](https://github.com/DuongNAD/VN_AI_Innovation) · [官网](https://vn-ai-innovation-iota.vercel.app) · 组织维护

**面向越南公民与企业的行政手续 AI 助手**

为 VAIC 2026 比赛构建的公共服务应用：引导公民与企业办理行政手续，支持越南语文本与语音问答、生成带法律依据的材料清单、动态填表并在提交前拦截逻辑错误、导出规定格式的 PDF 申请书，并流转至一窗口审批人员。采用三阶段受控流程：意图识别→基于规程数据库的动态提问→纯定性规则引擎核验，AI 仅将错误码转译为易懂说明，不自行作出法律决定。提供 AI_PROVIDER=mock 模式，无 API key 也可运行完整演示流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三阶段 grounded 流程：意图识别→动态提问→规则引擎核验
- 越南语双向语音：Whisper STT 输入与 VITs TTS 输出（含缓存与预生成）
- 提交前表单错误拦截，错误定位到字段并附语音解释
- AI_PROVIDER=mock 无 API key 可运行完整演示

## 适用场景

- 公民在线办理行政手续并生成材料清单
- 表单填写时即时校验并提示修正方法
- 一窗口审批人员接收与审批市民提交的档案
- 为公共服务门户嵌入填表 widget

## 场景标签

`AI 助手` `RAG` `语音识别` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L3: Trợ lý AI hướng dẫn người dân và doanh nghiệp thực hiện thủ tục hành chính công: hỏi đáp bằng văn bản hoặc **giọng n
> L9: - **AI 3 giai đoạn được kiểm soát chặt (grounded):** nhận diện ý định → khảo sát bằng câu hỏi động lấy từ CSDL quy đ
> L17: Next.js 16 (App Router) · Prisma 5 + PostgreSQL · Docker · FPT AI Marketplace (LLM `DeepSeek-V4-Flash`, STT `FPT.AI

## 星数曲线

```mermaid
xychart-beta
    title "DuongNAD/VN_AI_Innovation 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-19 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e1724aa53780` · [字段定义](../../DATASET.md)*
