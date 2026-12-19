# yoanbernabeu/NanoThumbnail

⭐ 56 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yoanbernabeu/NanoThumbnail) · [官网](https://nanothumbnail.com) · 个人维护

**用 Nano Banana 模型生成、编辑和测试 YouTube 封面的浏览器工具**

在浏览器中运行的 YouTube 缩略图工作室，通过自备的 Replicate、Google Gemini 或 OpenRouter 密钥调用 Google Nano Banana 系列图像模型，实现 brief 驱动生成、对话式与区域编辑、图层化输出（Nano Banana 3）、AI 评审与 feed 预览对比，并可导出 YouTube Studio 的 Test & Compare 格式。项目存于浏览器 IndexedDB，无账号无数据库，支持 PWA 离线；另提供 MCP 服务器供 agent 驱动。本地运行需 Node.js 22+ 及至少一个 API 密钥；Replicate 因 CORS 需经 Netlify 函数代理。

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

- brief 驱动生成：1–4 变体、1K/2K/4K、16:9/9:16/4:3/1:1、14 种风格
- Nano Banana 3 图层化输出，图层编辑无需 AI 调用、即时生效
- 对话式编辑与遮罩区域编辑，版本保留且可追溯
- MCP 服务器支持 Claude/Cursor 等 agent 驱动工作室操作

## 适用场景

- 为 YouTube 视频批量生成多风格封面变体做 A/B 测试
- 对已有封面做局部对话式修改并保留历史版本
- 在模拟 YouTube 信息流环境中预览并与竞品封面对比

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: NanoThumbnail is a free, open-source studio to **generate, edit and test YouTube thumbnails** with Google's Nano Ban
> L17: - **Brief-driven generation**: video title, scene, on-thumbnail text (rendered by the AI, or clean space left to ad
> L58: - **Gemini** is called directly from the browser (Google's API supports CORS). The key is sent in the `x-goog-api-k

## 星数曲线

```mermaid
xychart-beta
    title "yoanbernabeu/NanoThumbnail 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-14", "2026-12-19"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-20 54 → 2026-12-19 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `11373ac6054c` · [字段定义](../../DATASET.md)*
