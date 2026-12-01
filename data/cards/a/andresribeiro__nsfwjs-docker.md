# andresribeiro/nsfwjs-docker

⭐ 99 · TypeScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/andresribeiro/nsfwjs-docker) · [官网](https://hub.docker.com/r/andresribeiroo/nsfwjs) · 个人维护

**自托管 NSFW 图像检测 API，Docker 一键部署**

基于 NSFWJS 的自托管内容审核 API，以 Docker 容器交付：接收 JPEG/PNG/WebP/AVIF/TIFF/GIF（首帧）或原始像素数据，输出 Neutral/Drawing/Sexy/Hentai/Porn 五类概率，自述准确率约 93%、单次预测约 80ms、内存占用低于 200MB。可选 API_KEY 启用鉴权（Bearer 或 X-API-Key），提供 /status 健康检查，支持 x64 与 arm64。原始字节传输与 SIMD 图像解码是其性能路径，Node.js 26+ 用于本地开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五分类 NSFW 检测：Neutral/Drawing/Sexy/Hentai/Porn
- 支持 6 种图像格式输入与原始像素数据
- 可选 API_KEY 鉴权（Bearer token 或 X-API-Key 头）
- 多架构镜像（x64/arm64），内存占用低于 200MB

## 适用场景

- 为用户上传的图片做内容审核
- 在自己的服务器上部署图片分类服务
- 通过 HTTP API 批量调用图片检测

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: High-performance, self-hosted NSFW detection API powered by
> L13: - **Output:** 5-class classification — Neutral, Drawing, Sexy, Hentai, Porn;
> L22: docker run -p 3333:3333 -d --name nsfwjs andresribeiroo/nsfwjs

## 星数曲线

```mermaid
xychart-beta
    title "andresribeiro/nsfwjs-docker 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 97 --> 100
    line [98, 99, 98, 99, 99]
```

2026-10-29 98 → 2026-12-01 99（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `9abd94ef7a3b` · [字段定义](../../DATASET.md)*
