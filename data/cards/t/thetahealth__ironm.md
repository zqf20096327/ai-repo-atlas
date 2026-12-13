# thetahealth/ironm

⭐ 399 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/thetahealth/ironm) · [官网](https://ironm.mirobody.ai) · 组织维护 · 中文 README

**面向健身者的开源 AI 教练：综合训练、饮食、睡眠数据给出建议**

基于 Mirobody 健康数据引擎构建的 AI 健身教练应用，汇总训练记录、饮食、睡眠、心率和体检报告后生成个性化建议与训练/饮食计划。关键机制包括：摄像头动作检测（71 个动作，实时计数与提示，视频不离开手机）、所有计划变更先以预览卡片呈现、确认后才生效且可撤销。支持自带 LLM，可在线使用或自托管。应用界面与回复目前仅中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头动作检测：71 个动作实时计数与中程提示，视频不离开手机
- 计划与热量变更均以预览卡片先行呈现，确认生效、可撤销
- 训练计划由 AI 根据水平、目标、伤病与体检发现逐步生成并给出理由
- 照片或一句话记录饮食，热量取自食物数据库而非模型估计

## 适用场景

- 想根据睡眠和身体状况调整当天训练强度
- 出差酒店器械有限时让教练换动作安排
- 用拍照方式记录饮食并自动匹配热量
- 减脂或增肌期统一管理训练与饮食目标

## 场景标签

 · 领域:健康/健身应用

## 证据(README 行号)

> L5: **The AI fitness coach that sees all your data**
> L15: Open source · Use it online or run it yourself · Uses your own LLM
> L39: - 📷 **It watches you train through your camera**: the moment a squat rep is too shallow, it tells you out loud

## 星数曲线

```mermaid
xychart-beta
    title "thetahealth/ironm 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 0 --> 438
    line [8, 9, 10, 53, 182, 209, 236, 264, 286, 322, 381, 385, 399]
```

2026-11-19 8 → 2026-12-13 399（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b978c65c0d09` · [字段定义](../../DATASET.md)*
