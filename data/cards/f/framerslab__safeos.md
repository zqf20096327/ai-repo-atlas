# framerslab/safeos

⭐ 58 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/framerslab/safeos) · [官网](https://safeos.sh/) · 组织维护

**给宠物、婴儿、老人看护用的浏览器端离线监测 PWA**

SafeOS Guardian 是一个 Progressive Web App，把带摄像头和麦克风的设备变成监测站：在浏览器内做像素差动检测与响度阈值的声音检测，People/Wildlife 模式在设备端运行 TensorFlow.js COCO-SSD 模型输出检测与分级告警，另提供基于颜色/边缘指纹的 Lost and Found 匹配。可选部署 API 服务器做通知与本地 AI（Ollama）场景分析；纯浏览器模式下帧不离开设备、无账户、离线可用。README 明确其为辅助性实验工具，非医疗设备，不能替代人工看护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器端 on-device 推理：TensorFlow.js COCO-SSD + WebGL 后端，纯浏览器模式帧不出设备
- Service worker 离线缓存页面与模型（Cache Storage 保存 COCO-SSD 权重）
- 严重度分级告警路由（info–critical），可经 API 服务器 fan-out 到 email/SMS/Telegram
- 可选 Ollama 本地场景分析 + 多 provider 密钥轮替

## 适用场景

- 看护宠物：监测运动、异响与长时间静止
- 照看婴儿与老人：不活动与移动告警
- 后院野生动物/牲畜的动物检测（trail-cam）
- 小型场所的周界看护与入侵告警

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L25: SafeOS Guardian is a Progressive Web App that turns any device with a camera and microphone into a monitoring stati
> L52: **Local AI with Ollama:** the compose runs an Ollama container and pre-pulls its models on first start, so local sc
> L110: 2. **Model fetch.** After setup and explicit agreement, TensorFlow.js downloads COCO-SSD `lite_mobilenet_v2` from 

## 星数曲线

```mermaid
xychart-beta
    title "framerslab/safeos 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-18", "2026-12-04"]
    y-axis "stars" 56 --> 59
    line [58, 57, 58, 58]
```

2026-11-01 58 → 2026-12-04 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `907e576d55eb` · [字段定义](../../DATASET.md)*
