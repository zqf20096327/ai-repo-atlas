# NEGIAO/NEGIAO.github.io

⭐ 15 · HTML · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/NEGIAO/NEGIAO.github.io) · [官网](http://www.negiao.cn/) · 个人维护 · 中文 README

**个人主页与作品集：WebGIS 可视化、笔记系统与边缘 API**

作者 NEGIAO 的静态个人站点，托管于 GitHub Pages 并绑定自定义域名 www.negiao.cn。内容包含个人介绍、课程表、笔记渲染系统（note-viewer + 插件加载器 + 独立 Markdown）、3500+ 词的词汇学习与单词测试页面、ArcGIS 工具箱说明页，以及由上游仓 CI 推送的 Vue3 + OpenLayers/Cesium WebGIS 产物。另含部署在 Cloudflare 的边缘 Worker（negiao-api），将 GitHub 统计、贡献图、51.la 访客数据等第三方接口统一封装为 JSON/SVG 并带边缘缓存与北京时间戳。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 笔记系统：统一渲染器 + 按插件目录加载 + 词汇按月归档按需加载
- Cloudflare Worker 将第三方数据接口统一封装为 JSON/SVG，含边缘缓存与数据新鲜度 meta 字段
- WebGIS 产物由 WebGIS-Dev 仓 CI 构建后同步到本仓 WebGIS/ 目录
- 本地预览仅需 start_server.bat 或 python -m http.server

## 适用场景

- 搭建带笔记、词库与可视化专题的个人静态主页
- 用 Cloudflare Worker 封装跨域受限的第三方数据接口
- 托管 WebGIS 可视化演示页面

## 场景标签

 · 领域:个人站点/地理空间可视化

## 证据(README 行号)

> L3: > 🌟 个人主页与技术作品集：WebGIS、地理空间可视化、学习工具与笔记系统。
> L8: - 自适应深浅色主题静态站，整合课程表、笔记、词库、工具箱与可视化专题。

## 星数曲线

```mermaid
xychart-beta
    title "NEGIAO/NEGIAO.github.io 星数(近 5 点)"
    x-axis ["2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 15, 15]
```

2026-12-24 10 → 2027-01-02 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `7ba4e321fb15` · [字段定义](../../DATASET.md)*
