# Remove-Background-ai/rembg.js

⭐ 43 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/Remove-Background-ai/rembg.js) · [官网](https://www.rembg.com) · 组织维护

**Node.js 库：调用 AI API 自动去除图片背景、生成 alpha 遮罩**

封装 RemBG 云端 POST /rmbg 接口的 Node.js npm 库：上传图片后返回去背景结果、alpha 遮罩或带地面阴影的汽车抠图。输入支持文件路径、Buffer 或 Base64（含 data URL），输出支持 WebP/PNG/JPEG/BMP，可指定背景色、目标宽高、旋转角度与缩放模式，提供上传/下载进度回调与 TypeScript 类型。需要 API key 与 Node.js 18.17.0+，默认输出临时 WebP 文件需调用 cleanup() 清理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次请求完成去背景、alpha 遮罩或汽车地面阴影合成
- 输入支持文件路径/Buffer/Base64，输出支持 WebP/PNG/JPEG/BMP
- 按主体类型（car/person/product/animal）提示控制阴影行为
- 提供上传/下载进度回调与 RembgOptions TypeScript 类型

## 适用场景

- 电商图片自动去除产品背景并替换底色
- 批量处理汽车照片生成带地面阴影的抠图
- 获取透明背景 PNG/WebP 或纯 alpha 遮罩用于后续合成

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove an image background, get an alpha mask, or add a ground shadow to a car in a single request to POST /rmbg.
> L9: Use Node.js 18.17.0 or later. Get an API key and set the `API_KEY` environment variable on your server.
> L12: npm install @remove-background-ai/rembg.js

## 星数曲线

```mermaid
xychart-beta
    title "Remove-Background-ai/rembg.js 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-14 43 → 2026-12-16 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `48da3acf2119` · [字段定义](../../DATASET.md)*
