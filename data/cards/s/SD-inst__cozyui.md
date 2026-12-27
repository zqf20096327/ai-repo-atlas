# SD-inst/cozyui

⭐ 18 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/SD-inst/cozyui) · 个人维护 · 中文 README

**为 ComfyUI 提供图像/视频/音频生成的易用前端**

基于 TypeScript/React/MUI 构建的 ComfyUI 前端界面，参考 AUTOMATIC1111 Web UI 设计并适配移动端。支持文生视频、图生视频、文生图、图生图、后期放大、视频插帧/拼接、文生音频、TTS 与音乐生成等多种模式，覆盖 Hunyuan、Wan、LTX、Flux、SD、Qwen Image 等模型。通过配置指向 ComfyUI API 地址工作（需开启 CORS 头），历史记录、预设与会话保存在浏览器 IndexedDB 中；Docker 方式同时部署 ComfyUI 与 CozyUI。不含插件系统，作者按自身服务需求扩展。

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

- 覆盖 T2V/I2V/T2I/I2I/T2A/TTS/音乐等多类生成模式及多种模型
- 浏览器本地历史、预设与会话管理（IndexedDB），支持导入导出与对比
- 可选 OpenAI 兼容 LLM 提示词助手，带视觉与音频输入
- Docker 一键部署 ComfyUI+CozyUI（NVIDIA）

## 适用场景

- 在浏览器（含手机）中通过 ComfyUI 生成图像、视频与音频
- 管理本地生成历史并对比不同参数的结果
- 用参考图/音素材制作可复用的风格或角色参考并套用到生成任务

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: This is a yet another frontend for ComfyUI to make it actually not so painful to use. It's designed after AUTOMATIC1
> L47:  - T2A (Text-to-Audio)
> L127: Make sure you have Yarn 4 installed (not classic). Change `conf/config.json`, find the `api` parameter at the very

## 星数曲线

```mermaid
xychart-beta
    title "SD-inst/cozyui 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-26", "2026-12-27"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-28 16 → 2026-12-27 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aea0892c5284` · [字段定义](../../DATASET.md)*
