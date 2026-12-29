# epam/ai-dial-chat-themes

⭐ 14 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/epam/ai-dial-chat-themes) · [官网](https://dialx.ai) · 组织维护

**为 AI DIAL Chat 托管主题静态资源的 nginx 服务**

AI DIAL Chat Themes 是一个静态资源托管服务：将主题所需的图片、字体、色板等文件存放在静态目录，通过 nginx 提供网络访问，供聊天应用在运行时读取。开发者在 config.json 中声明主题（默认含 light/dark）、自定义颜色、登录页配色、横幅图片和节日动画包（Celebration Packs），修改后重启主题服务即可生效，无需重建聊天应用 Docker 镜像。服务本身以 Docker 容器运行，也可通过 Helm chart 部署，支持 OTEL 可观测性配置。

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

- 以静态资源方式托管主题，修改主题无需重建聊天应用镜像
- config.json 声明主题、色板、登录页配色、横幅与 Model Garden/Launchpad 标识
- Celebration Packs 通过 index.json 与 SHA-256 校验分发 Lottie 动画
- 支持 OTEL 导出端点配置与 Helm 部署

## 适用场景

- 为 AI DIAL Chat 定制亮色/暗色主题与品牌标识
- 让设计与开发并行更新 UI 外观而不改动聊天应用构建
- 为企业部署自定义登录页配色与横幅图片
- 为节日启动页发布自定义动画场景包

## 场景标签

 · 领域:开发者工具/UI 定制

## 证据(README 行号)

> L16: > A theme is a collection of static resources including images, fonts, and color palettes that you can utilize to p
> L46: The HTTP server is run in Docker container. All you need is to install the latest Docker engine.

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-chat-themes 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-11-30 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `b5d709e3ef25` · [字段定义](../../DATASET.md)*
