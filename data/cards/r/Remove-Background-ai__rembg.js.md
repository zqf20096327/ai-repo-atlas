# Remove-Background-ai/rembg.js

⭐ 43 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Remove-Background-ai/rembg.js) · [官网](https://www.rembg.com) · 组织维护

**Node.js 开发者的图像背景移除/遮罩/阴影生成 SDK**

面向 Node.js 的 SDK，封装对 POST /rmbg 端点的请求：传入图像字节即可获得去背景结果、alpha 遮罩或地面阴影。支持按主体类别（car/person/product/animal）配置，shadowNet V5 可调节光照方向、仰角、柔和度与不透明度；输出格式支持 webp/png/jpeg/bmp，可返回 Base64 数据 URL。2.x 版本不读写文件系统，由调用方决定结果去向。使用需在服务端设置 REMBG_API_KEY，要求 Node.js 18.17.0 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次请求完成去背景、alpha 遮罩或地面阴影生成
- shadowNet V5 支持 360° 光照方向与柔和度/不透明度独立调节
- SDK 不读写文件，结果以 Buffer/Base64 返回
- 提供 TypeScript 类型 RembgOptions 与示例脚本

## 适用场景

- 电商商品图批量去背景
- 生成带地面阴影的产品展示图
- 提取图像主体 alpha 遮罩用于后续合成

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove an image background, get an alpha mask, or add a ground shadow in a single request to POST /rmbg.
> L9: Use Node.js 18.17.0 or later. Get an API key and set the `REMBG_API_KEY` environment variable on your server.
> L12: npm install @remove-background-ai/rembg.js

## 星数曲线

```mermaid
xychart-beta
    title "Remove-Background-ai/rembg.js 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-14 43 → 2026-12-25 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `17ae82185280` · [字段定义](../../DATASET.md)*
