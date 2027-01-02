# AndreiAvadanei/loona-robot

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AndreiAvadanei/loona-robot) · 组织维护

**为 KEYi Loona 机器人宠物提供可定制、可离线的非官方软件**

运行在 Loona 机器人本体上替代出厂系统的非官方软件，通过家庭 Wi-Fi 提供浏览器端 Web 应用，包含新歌曲、游戏、表情脸、家居地图、亲子编排工作室与交互故事等。关键机制是离线模式（Offline Mode）：唤醒词、人脸/手势/物体识别、地图均在机器人本地运行；对话可选 Google Gemini 或自建 Ollama；安装需 Mac/Linux + Docker 与终端操作，保留出厂固件并可一键回退。首次配置需 KEYi 账号解锁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线模式下对话、摄像头画面与地图留在机器人本地或自有网络
- 逐项列出可流出家庭的数据类型及对应的隐私控制方法
- 保留 KEYi 原版动画、声音、视觉库与 8 个原版游戏
- 安装器失败自动回滚，一条命令卸载恢复原版软件

## 适用场景

- 让孩子的机器人宠物在无云端连接的离线模式下使用
- 为 Loona 录制自定义歌曲、表情和编排动作
- 绘制带房间名与禁行区的家庭地图并用语音导航
- 在自有 Wi-Fi 网络内通过浏览器控制摄像头与摇杆

## 场景标签

`人脸识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: `loona-robot` is unofficial software for the Loona robot by KEYi Tech. It runs on the
> L71: - **Natural conversation:** talk freely and interrupt her, with Google Gemini, or use an Ollama model on your own c
> L120: **With Offline Mode on, conversations, camera pictures and maps stay on the robot**, or on your own network if you

## 星数曲线

```mermaid
xychart-beta
    title "AndreiAvadanei/loona-robot 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `89bf0bee3ab1` · [字段定义](../../DATASET.md)*
