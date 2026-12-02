# QianYan-Art/SafetyRAISE-OS

⭐ 42 · Python · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/QianYan-Art/SafetyRAISE-OS) · [官网](https://safetyraise.cn) · 组织维护 · 中文 README

**为交管等用户从图片视频生成交通事故分析报告**

FastAPI + React 的道路交通事故分析报告生成系统：上传事故图片/视频后，经草稿整理、专家指导意见、检索增强（本地稀疏/稠密混合 RRF）生成结构化报告，支持 md/docx/pdf 导出。视频链路接入 YOLO + ByteTrack + 自适应抽帧。内置用户注册登录、管理员控制台与按账户隔离。运行前需自行准备模型服务、非空知识库正文与 ffmpeg/YOLO 权重；不含真实事故材料与知识库正文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片/视频到结构化事故信息、检索增强报告与文书导出的完整链路
- YOLO + ByteTrack + 自适应抽帧 + 视觉模型的视频处理
- 报告 Harness 提供证据快照、独立审查修订、预算与审计
- md/docx/pdf 三种报告导出与用户/角色体系

## 适用场景

- 从现场图片和视频材料整理生成事故分析报告
- 在团队内按账户隔离管理事故会话与报告质量反馈
- 基于自有知识库做检索增强的专家意见生成

## 场景标签

`RAG` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L5: 道路交通事故分析报告生成系统。
> L41:     -> 检索增强分析报告
> L50: 4. 检索链路：本地知识库文件 + embedding + 稀疏/稠密混合 RRF（reranker 可选，服务器默认停用）

## 星数曲线

```mermaid
xychart-beta
    title "QianYan-Art/SafetyRAISE-OS 星数(近 3 点)"
    x-axis ["2026-10-30", "2026-11-25", "2026-12-02"]
    y-axis "stars" 41 --> 44
    line [43, 42, 42]
```

2026-10-30 43 → 2026-12-02 42（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `d30f1033e295` · [字段定义](../../DATASET.md)*
