# zjmdong/studypal

⭐ 212 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zjmdong/studypal) · 个人维护 · 中文 README

**面向学生：指尖指纸面提问，即时给出步骤提示的多模态 AI 家教**

一款桌面端多模态 AI 学习伙伴：摄像头检测并展平纸面、追踪指尖，按住 1.5 秒后语音提问，返回针对该步骤的简短语音提示而非完整答案。支持离线双语唤醒词、PDF/照片读取、KaTeX 数学渲染与口语化公式朗读，并长期记录学习者的薄弱点与偏好（本地数据库与本地向量检索，仅必要内容发送至模型服务）。提供 macOS（Apple Silicon）与 Windows x64 安装包，也可从源码构建，需自备模型服务 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头纸面检测（ONNX+OpenCV）与指尖追踪的点选提问交互
- 离线唤醒词检测（可自定义录制五个样本训练）
- 本地记忆系统：关键词与设备端向量（multilingual E5）混合检索
- Rust 模块化 harness：上下文、工具、记忆、模型客户端分离

## 适用场景

- 在纸质作业上指着卡住的步骤要提示
- 口语向 AI 家教提问数学/物理/化学问题
- 上传 PDF 讲义按需精读相关页面

## 场景标签

`语音 Agent` `多模态` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L5: A nonintrusive multi-modal AI tutor that looks at the paper you are working on.
> L28: Most AI homework helpers want you to type the whole problem or photograph the page and wait for a full solution. St
> L101: **Requirements:** Windows 10/11 (x64) · macOS 13+ (Apple Silicon) · a webcam (a 1080p USB camera like the Logitech

## 星数曲线

```mermaid
xychart-beta
    title "zjmdong/studypal 星数(近 22 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 230
    line [24, 37, 57, 60, 65, 70, 79, 83, 85, 81, 94, 125, 136, 154, 171, 182, 185, 189, 198, 202, 212, 212]
```

2026-12-07 24 → 2027-01-02 212（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c04ac0da205d` · [字段定义](../../DATASET.md)*
