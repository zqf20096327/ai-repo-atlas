# thetahealth/ironm

⭐ 399 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/thetahealth/ironm) · [官网](https://ironm.mirobody.ai) · 组织维护 · 中文 README

**个人 AI 健身教练应用：整合训练、饮食、睡眠数据给出建议**

开源 AI 健身教练应用，可在线使用或自托管，支持自带 LLM。基于 Mirobody 健康数据引擎，将训练、饮食、睡眠、心率、体检报告整合后由模型生成训练与饮食建议。摄像头姿态检查支持 71 个动作的计数与实时提示，视频不离开手机。所有计划与热量调整为预览卡片，需用户确认后生效，硬编码限制改动幅度。应用界面与内容当前为中文。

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

- 摄像头 AI 动作形态检查：71 个动作、自动计数、实时语音提示，视频不上传
- 基于个人睡眠/心率/伤病史/器械生成训练计划与当日调整
- 每项改动以预览卡片呈现，确认后生效且可撤销，代码内硬编码热量限制
- 拍照或一句话记录饮食，热量来自食物数据库而非模型估计

## 适用场景

- 训练、饮食、睡眠数据分散在多个应用，想合并由 AI 教练统一安排
- 需要摄像头实时纠正深蹲等动作幅度并自动计数
- 出差/生病时自动切换临时计划并自动恢复
- 想要数据留在本机、自带 LLM 的自托管健身应用

## 场景标签

 · 领域:健康/健身应用

## 证据(README 行号)

> L5: **The AI fitness coach that sees all your data**
> L15: Open source · Use it online or run it yourself · Uses your own LLM
> L60: **So we built IronM on it.** A fitness coach that sees your training, food, sleep, heart rate and lab results, and 

## 星数曲线

```mermaid
xychart-beta
    title "thetahealth/ironm 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 422
    line [8, 9, 10, 53, 182, 209, 236, 264, 286, 322, 381, 385]
```

2026-11-19 8 → 2026-12-12 385（+377）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `8c24c5fd975f` · [字段定义](../../DATASET.md)*
