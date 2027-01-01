# straff2002/OpenGlasses

⭐ 165 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/straff2002/OpenGlasses) · [官网](https://testflight.apple.com/join/1dcAytte) · 组织维护 · 中文 README

**面向 iPhone/耳机/手表/智能眼镜用户的私人语音 AI 助手**

iOS 端私人 AI 助手应用：将摄像头画面、语音对话、翻译、记忆笔记与设备控制接入同一会话，用户可分别选择云端模型、自建服务器或完全在设备上运行（Apple MLX / llama.cpp 本地推理，GGUF 导入，SenseVoice 语音识别）。支持 Meta/HeyCyan/Rokid 等多款智能眼镜及任意蓝牙眼镜；面向视障用户的 Reading/Blind Assistant 预设；Field Assist 为技术团队提供操作手册与远程专家协作（独立访问层级）。当前为 beta，经 TestFlight 分发，源码可自行构建。BSL 1.1 许可，商业使用需单独授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多硬件形态：iPhone、AirPods、Apple Watch、五类智能眼镜与任意蓝牙眼镜
- 完全离线语音链路：MLX/llama.cpp 本地模型 + SenseVoice + NeuTTS/Kokoro
- 模型/语音识别/发声可分别配置，不同请求可路由到不同模型
- Field Assist 团队功能：自建手册知识库、来源引用、临床录音合规选项

## 适用场景

- 通过眼镜或耳机免手操作，问所见、翻译对话、记录信息
- 视障场景下的语音阅读与实时环境描述辅助
- 现场技术人员按语音步骤执行手册并呼叫远程专家
- 在无网络环境用本地模型保持语音助手可用

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: Avenkin is a private AI assistant that works for you, not for a platform: your choice of AI, your memory on your dev
> L94: Take your assistant beyond Wi-Fi and mobile coverage. Run compatible local models with **Apple MLX** or **llama.cpp

## 星数曲线

```mermaid
xychart-beta
    title "straff2002/OpenGlasses 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 140 --> 167
    line [142, 143, 144, 146, 147, 148, 149, 150, 151, 153, 154, 155, 156, 158, 161, 162, 163, 165]
```

2026-12-03 142 → 2027-01-01 165（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2bb9e5d8ed87` · [字段定义](../../DATASET.md)*
