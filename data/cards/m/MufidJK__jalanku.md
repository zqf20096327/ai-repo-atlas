# MufidJK/jalanku

⭐ 6 · Jupyter Notebook · 推送 2026-12-01 · [GitHub](https://github.com/MufidJK/jalanku) · [官网](https://jalanku-id.vercel.app) · 组织维护

**视障行人手机实时障碍检测与语音警示 web 应用**

面向视障/低视力行人的 web 应用：手机摄像头检测 8 类障碍物、3 类道路分割，按左/中/右位置与近/中/远距离输出三级语音与振动警示，支持固定录音句与浏览器 TTS。提供两种运行方式：手机模式（ONNX Runtime Web + WebGPU/wasm 在浏览器本地推理，帧不出手机）与笔记本模式（帧发送至 FastAPI 服务器运行 4 模型 YOLO ensemble）。含唤醒词语音助手 Zanite（Gemini 主、Groq 备）、PWA 离线安装。模型文件不随仓库分发，笔记本模式 HTTPS 脚本未完整公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 手机浏览器端 WebGPU 推理，摄像头帧不离开手机
- 8 类障碍检测 + 3 类道路分割，三级危险等级与振动提示
- 唤醒词语音助手 Zanite 调用 LLM 描述周边环境
- PWA 可安装主屏并离线运行（Zanite 除外）

## 适用场景

- 视障或低视力行人行走时获得障碍物语音提示
- 无网络环境下使用本地推理的步行辅助
- 以语音提问方式了解周边场景

## 场景标签

`目标检测` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L30: JalanKu adalah aplikasi web yang mendeteksi rintangan dan jalur jalan secara real-time untuk pejalan kaki tunanetra
> L36: - 🎯 **Deteksi objek** - 8 kelas kotak: pilar, pohon (batang), tepian, orang, tanaman_pot, kursi, kendaraan, tangga 
> L42: - 📱 **Mode HP on-device** - model berjalan di browser dengan WebGPU (cadangan wasm); frame kamera tidak pernah meni

## 星数曲线

```mermaid
xychart-beta
    title "MufidJK/jalanku 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-03 6 → 2026-12-08 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `ea38cda5e43b` · [字段定义](../../DATASET.md)*
