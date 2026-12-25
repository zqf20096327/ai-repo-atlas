# yangyi-student/dsh-plugin-muse2api-media

⭐ 3 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/yangyi-student/dsh-plugin-muse2api-media) · [官网](https://harness.deepseek.com) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供图像/视频生成聊天卡片插件的工具包**

面向 DeepSeek Harness（DSH）的插件包：注册 muse_generate_image / muse_generate_video / muse_configure 三个工具，通过 muse2api 网关生成图像与视频，结果以原生聊天卡片形式内嵌渲染——图片存入 DSH 附件存储、视频用原生播放器播放，失败时显示网关返回信息。需要独立运行的 muse2api（或任何实现同一后端契约的网关）与 API key；配置支持 agent 指令、插件设置页与环境变量三种方式。安装方式为 git clone 后经 pnpm link 进 DSH profile。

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

- 三个 JSON-Schema 工具：文本/参考图生成图片、文本/首帧生成视频、配置并校验网关连接
- 生成媒体以持久附件与原生视频卡片内嵌展示，失败卡片可见网关原始消息
- 支持任意实现其后端 HTTP 契约（/v1/images、/v1/videos、/v1/media 等）的网关
- 安全设计：仅访问单一 baseUrl、key 不进入浏览器端、URL scheme 与引用图尺寸校验

## 适用场景

- 在 DSH 对话中直接生成图片并让图片成为后续轮次可引用的附件
- 通过对话生成竖屏/横屏短视频并在聊天中播放
- 自建网关后按同一契约接入自有媒体生成后端

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **Image and video generation for DeepSeek Harness — real chat cards, not bare links.**
> L35: |**DeepSeek Harness** (`@deepseek-ai/dsh-*`)|`0.2.2-rc.5`|The host application. It supplies the tool registry (`ctx

## 星数曲线

```mermaid
xychart-beta
    title "yangyi-student/dsh-plugin-muse2api-media 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `384069f25b8c` · [字段定义](../../DATASET.md)*
