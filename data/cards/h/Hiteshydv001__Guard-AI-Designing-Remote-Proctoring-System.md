# Hiteshydv001/Guard-AI-Designing-Remote-Proctoring-System

⭐ 17 · TypeScript · 推送 2026-12-21 · [GitHub](https://github.com/Hiteshydv001/Guard-AI-Designing-Remote-Proctoring-System) · [官网](https://guard-ai-proctor.vercel.app/) · 个人维护

**面向教师的 AI 监考在线考试系统：身份核验、实时监控与证据回看**

前后端分离的在线考试平台：教师端提供学生/批次管理、组卷排期、实时网格监控、风险评分与带快照证据的违规时间线回看、成绩分析与 CSV 导出；学生端在浏览器内完成考试并先过摄像头与身份校准流程。关键机制是浏览器每秒上传一帧压缩画面加音频摘要，服务端以 YuNet/SFace、MediaPipe、YOLOX-Tiny 等 CPU 模型做人脸、视线、头部姿态与物品检测；不存储视频，仅保存违规快照，设计为单实例进程内运行，可整体部署到免费套餐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端 CV 监考：YuNet 人脸检测、SFace 余弦身份匹配、MediaPipe 头部姿态/视线、YOLOX-Tiny 物品检测
- 模型全部宽松许可、CPU-only、总计约 65 MB，不存储视频仅存违规快照
- 教师助手聊天（Groq 驱动）可生成题目、邀学生，敏感操作需显式批准
- WebRTC 点对点实时观看学生摄像头，视频不经服务器

## 适用场景

- 学校或培训机构组织远程在线考试并防止作弊
- 教师实时查看多名学生摄像头画面并一键警告或终止
- 考后回看违规快照证据并批改主观题
- 在零成本免费套餐上跑起一套完整的监考考试系统

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L22: Guard AI lets teachers run online exams that are proctored by computer-vision models running on the server. Teacher
> L47: **Server-side AI proctoring.** The browser uploads one compressed frame per second plus a short audio summary; all
> L87: |AI|OpenCV (YuNet, SFace), MediaPipe Tasks, ONNX Runtime (YOLOX)|Render (CPU)|

## 星数曲线

```mermaid
xychart-beta
    title "Hiteshydv001/Guard-AI-Designing-Remote-Proctoring-System 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `caeba99ef32f` · [字段定义](../../DATASET.md)*
