# ThinkOffApp/tensorfold-android

⭐ 176 · Java · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/ThinkOffApp/tensorfold-android) · 组织维护

**安卓离线语音与文字聊天应用：Qwen 等模型在手机 GPU 上本地运行**

Android 端离线聊天应用 LocalFrontier，内置四个模型（LFM3-1.7B 至 Qwen4-35B-A3B），通过 TensorFold 引擎在手机 GPU（Vulkan）上运行，快充模式下 Snapdragon 的 Hexagon NPU 可读取提示。功能包括语音聊天、Canvas 代码页、本机图片/声音模型生成、Dreamworld 绘本、Rooms 聊天室，以及经 OpenAI 兼容 API 将本机模型共享给其他应用与设备。需 12 GB 以上 RAM、Vulkan 1.2，模型下载最大约 47 GB。应用为 AGPL-3.0，引擎为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个模型全部在手机端离线运行，最大 Qwen4-35B-A3B 约 47 GB
- 通过 Vulkan 在手机 GPU 运行，Snapdragon NPU（v81）可加速提示读取
- 提供 OpenAI 兼容 API（Connect/Server 模式）供其他应用与设备调用本机模型
- 首次回复前做 GPU 校验，若手机 GPU 答错会提示并支持诊断上报

## 适用场景

- 在无网络环境下用手机进行语音或文字 AI 对话
- 把手机作为局域网内的私有模型服务器供笔记本调用
- 在手机上本地生成绘本、图片与音效内容
- 通过语音指令控制手机完成打开应用、拍照等操作

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7:  Offline voice and text chat on Android. Choose from four AI models, up to Qwen4-35B, all running on the phone
> L26: > The app runs the models on the phone's GPU through Vulkan. Before the first reply it asks the model one question 
> L183: LocalFrontier shares its on-device model through an OpenAI-compatible API, so other software can use a

## 星数曲线

```mermaid
xychart-beta
    title "ThinkOffApp/tensorfold-android 星数(近 19 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 192
    line [13, 80, 115, 127, 143, 154, 157, 160, 162, 163, 164, 167, 170, 171, 173, 174, 173, 176, 176]
```

2026-12-10 13 → 2027-01-02 176（+163）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4345eedc9a0a` · [字段定义](../../DATASET.md)*
