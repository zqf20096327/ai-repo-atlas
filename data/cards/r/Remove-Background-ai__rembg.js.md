# Remove-Background-ai/rembg.js

⭐ 43 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Remove-Background-ai/rembg.js) · [官网](https://www.rembg.com) · 组织维护

**调用 AI 服务移除图片背景并生成阴影的 Node.js SDK**

面向 Node.js 开发者的 SDK，通过向 POST /rmbg 端点发送请求获得去背景结果、alpha 蒙版或地面阴影；需在服务端配置 API_KEY。SDK 不读写文件，输入为 Buffer 或 Base64，输出 {image, format} 或 data URL；支持 shadowNet V5 的光源方向/仰角/柔和度/不透明度调节、汽车旧版阴影模型、五种主体类别、旋转/缩放/背景色等参数。要求 Node.js 18.17.0+，提供 API 参数表与示例脚本。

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

- 单次请求完成去背景、alpha 蒙版或地面阴影生成
- shadowNet V5 支持 360° 光源方向与柔和度/不透明度独立调节
- SDK 不读写文件，输入 Buffer/Base64，输出可直接入库或响应
- 提供完整 API 参数表与可运行示例脚本

## 适用场景

- 电商商品图自动去背景并加地面阴影
- 批量处理时把去背景结果直接写入数据库或上传
- 为汽车/人物/产品/动物照片生成透明蒙版

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Remove an image background, get an alpha mask, or add a ground shadow in a single request to POST /rmbg.
> L9: Use Node.js 18.17.0 or later. Get an API key and set the `API_KEY` environment variable on your server.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `34c15e2cd774` · [字段定义](../../DATASET.md)*
