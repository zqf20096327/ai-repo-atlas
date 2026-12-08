# earthtoolsmaker/forest-elephants-rumble-detection

⭐ 14 · Python · 推送 2026-12-05 · [GitHub](https://github.com/earthtoolsmaker/forest-elephants-rumble-detection) · [官网](https://www.earthtoolsmaker.org/projects/elephants_passive_acoustic_monitoring/) · 个人维护

**检测森林大象低频鸣叫的被动声学监测工具集**

面向森林大象被动声学监测（PAM）的软件包集合，与 Elephant Listening Project 和 Cornell Lab 合作开发。流程为：将音频生成 0-250Hz 频谱图，用 YOLOv8 目标检测模型检测 rumble（基础频率 14-35 Hz），预测结果以 CSV 保存（含概率、频率/时间区间）。提供 Python 脚本与 Docker 镜像两种运行方式，支持多进程利用 CPU/GPU 核，基准测试给出 8 核 CPU 约 35 秒、T4 GPU 约 20 秒处理 24 小时音频的数据。面向保育与科研人员分析加蓬热带森林 50 麦克风阵列的 TB 级录音。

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

- YOLOv8 目标检测模型在频谱图上检测大象 rumble 并输出 CSV 预测
- 提供 Docker 镜像，支持挂载目录分析自定义音频
- 多进程利用 CPU/GPU，24 小时音频 CPU 约 35 秒 / T4 GPU 约 20 秒
- 使用 DVC 定义可复现数据管道，MLFlow 跟踪实验

## 适用场景

- 批量分析野外声学录音设备采集的 TB 级音频，检测大象鸣叫
- 为保育研究提供鸣叫检测预测结果用于声学监测
- 用 DVC/MLFlow 复现和跟踪模型训练实验

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L160: 2. Run the rumble object detector on batches of spectrograms
> L101: python ./scripts/model/yolov8/predict_raven.py \

## 星数曲线

```mermaid
xychart-beta
    title "earthtoolsmaker/forest-elephants-rumble-detection 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-06 14 → 2026-12-08 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `99e6e48a8467` · [字段定义](../../DATASET.md)*
