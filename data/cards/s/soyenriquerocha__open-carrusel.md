# soyenriquerocha/open-carrusel

⭐ 551 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/soyenriquerocha/open-carrusel) · 个人维护

**与 Claude 对话生成 Instagram 轮播图并导出精确尺寸 PNG 的本地应用**

本地运行的 Next.js 单用户 Web 应用：用户在编辑器中与 Claude 对话，由 Claude CLI 子进程生成 HTML/CSS 幻灯片，经 Puppeteer 无头 Chromium 截图导出为 Instagram 三种精确像素尺寸（1:1、4:5、9:16）的 PNG 并打包下载。品牌配置、参考图与模板注入每次生成的系统提示以保持风格一致；幻灯片、品牌、上传与导出全部存于本地 /data/ 与 /public/uploads/，唯一网络调用是 Claude Code 与 Anthropic 通信。不装 Claude Code 时编辑与导出仍可用，但无 AI 对话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Claude CLI 子进程对话生成 HTML/CSS 幻灯片并流式返回浏览器
- 同一 HTML 同时驱动沙箱 iframe 预览与 Puppeteer 截图导出
- 支持三种 Instagram 尺寸一键导出 PNG 并打包下载
- 品牌配置、模板与参考图片注入生成过程以保持风格

## 适用场景

- 为 Instagram 制作多页轮播图文案与版式
- 按品牌色、字体与 logo 批量生成风格一致的幻灯片
- 在本地离线环境中管理、复用轮播模板并导出成品图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L27: **Open Carrusel takes a different bet.** You chat with Claude — the same model many designers already trust — and i
> L92: The in-app agent is the **Claude CLI** spawned as a subprocess from `/api/chat` with `--allowedTools Bash WebFetch`

## 星数曲线

```mermaid
xychart-beta
    title "soyenriquerocha/open-carrusel 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 544 --> 552
    line [545, 546, 547, 549, 550, 551, 551]
```

2026-12-12 545 → 2026-12-31 551（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `d5294a79b763` · [字段定义](../../DATASET.md)*
