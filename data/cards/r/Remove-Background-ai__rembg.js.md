# Remove-Background-ai/rembg.js

⭐ 43 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Remove-Background-ai/rembg.js) · [官网](https://www.rembg.com) · 组织维护

**调用 AI 服务移除图片背景并生成阴影的 Node.js SDK**

Node.js npm 客户端库，向 RemBG 服务的 POST /rmbg 接口发送单次请求，返回去除背景的图像、alpha 蒙版或带地面阴影的抠图。支持输入文件路径、Buffer 或 Base64，输出 WebP/PNG/JPEG/BMP，可缩放、旋转与换底色。处理由远端 API 完成，需在服务端设置 API_KEY 并要求 Node.js 18.17.0 以上；默认输出为临时 WebP 文件，需调用 cleanup() 清理。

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

- 一次请求完成背景移除、alpha 蒙版或地面阴影合成
- shadowNet V5 支持 360° 光向、高度、柔和度与不透明度独立调节
- 输入支持文件路径/Buffer/Base64，输出 WebP/PNG/JPEG/BMP
- 附完整 API 参数表与可运行示例脚本

## 适用场景

- 电商商品图自动抠图并添加阴影
- 为照片生成 alpha 蒙版用于透明合成
- 批量替换图片背景色

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove an image background, get an alpha mask, or add a ground shadow in a single request to POST /rmbg.
> L9: Use Node.js 18.17.0 or later. Get an API key and set the `API_KEY` environment variable on your server.
> L12: npm install @remove-background-ai/rembg.js

## 星数曲线

```mermaid
xychart-beta
    title "Remove-Background-ai/rembg.js 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-22"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-14 43 → 2026-12-22 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5e74e5b6d0db` · [字段定义](../../DATASET.md)*
