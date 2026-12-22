# thetahealth/ironm

⭐ 580 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/thetahealth/ironm) · [官网](https://ironm.mirobody.ai) · 组织维护 · 中文 README

**面向健身用户的 AI 教练：整合训练、饮食与睡眠数据生成计划**

基于 Python/FastAPI 与 Docker 的开源 AI 健身教练应用，可在线使用或自托管，支持自带 LLM 并将数据保留在本地。功能覆盖摄像头动作检测与实时计数提示、按用户伤病史/器械/睡眠与心率生成训练计划、拍照或语音记录饮食并计算热量、临时调整计划（需确认生效、可撤销）。应用界面与教练回复目前为中文。配套项目 Mirobody 提供健康数据引擎，并有 mirobody-env 用于测试 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头动作检测：71 个动作、实时计数与语音提示，视频不离开手机
- 训练计划基于用户水平、目标、器械、伤病与体检情况生成，每步给出理由
- 饮食支持拍照/一句话记录，热量来自食物数据库而非模型推测
- 计划与热量调整以预览卡形式呈现，确认后生效且可撤销

## 适用场景

- 根据昨晚睡眠与静息心率决定今天按原计划还是减量训练
- 出差只有一副哑铃时生成临时替代训练计划
- 拍照记录一餐并跟踪每日热量与蛋白质摄入
- 上传自己训练视频找出每次动作的问题和发生秒数

## 场景标签

`AI 助手` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L5: **The AI fitness coach that sees all your data**
> L39: - 📷 **It watches you train through your camera**: the moment a squat rep is too shallow, it tells you out loud
> L58: **Mirobody brought the data together first.** Mirobody is an open-source, self-hosted AI health data engine: lab re

## 星数曲线

```mermaid
xychart-beta
    title "thetahealth/ironm 星数(近 20 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 637
    line [10, 53, 182, 209, 236, 264, 286, 322, 381, 385, 399, 418, 436, 448, 468, 498, 525, 537, 554, 580]
```

2026-11-23 10 → 2026-12-22 580（+570）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `67d8e90cf10a` · [字段定义](../../DATASET.md)*
