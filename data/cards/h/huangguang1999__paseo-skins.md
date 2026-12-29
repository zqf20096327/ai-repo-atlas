# huangguang1999/paseo-skins

⭐ 13 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/huangguang1999/paseo-skins) · [官网](https://huangguang1999.github.io/paseo-skins/) · 个人维护 · 中文 README

**给 Paseo 用户换主题皮肤：画廊、本地生成器与 macOS CDP 加载器**

面向 Paseo 桌面应用的非官方主题生态项目：静态网站提供 259 套主题画廊与浏览器端 Studio，从一张本地图片自动取色生成 Theme v2；CLI 通过 127.0.0.1 上的 Chrome DevTools Protocol 向 paseo://app/ 渲染窗口注入样式，不 patch 官方文件，提供 doctor/verify/pause/reset 等安全与恢复命令，支持 macOS 登录代理持久应用。另提供标准 Agent Skill，可由 Codex、Claude Code、Cursor 等工具调用完成换肤流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Theme v2 JSON Schema，加载前校验图片类型、SHA-256、尺寸与像素数
- CDP 固定绑定回环地址并校验 page target，pause/reset 可恢复原生 UI
- 浏览器端从一张 PNG/JPEG/WebP 自动取色生成主题，图片不上传
- 标准 Agent Skill，支持 Codex、Claude Code、Cursor 调用换肤

## 适用场景

- 给 Paseo 换背景主题并可随时恢复原生界面
- 从一张本地图片生成可校验的 Paseo 主题
- 让 AI 编码工具代理完成换肤与验收流程
- 在 GitHub Pages 上离线浏览与下载主题 ZIP

## 场景标签

 · 领域:桌面定制/工具

## 证据(README 行号)

> L11: 一个面向 Paseo 的非官方开源主题皮肤画廊、Agent Skill 与本地加载器。网页负责主题预览和主题包直下；Skill 负责安全工作流，CLI 负责校验声明式主题，并通过 `127.0.0.1` 上的 Chrome Dev
> L69: 安装后可直接对支持 Agent Skills 的 Codex、Claude Code、Cursor 等工具说“使用 `$paseo-skins` 换成晨雾山水”。Skill 源码位于 `skills/paseo-skins/`，网

## 星数曲线

```mermaid
xychart-beta
    title "huangguang1999/paseo-skins 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `89c7adac433f` · [字段定义](../../DATASET.md)*
