# hyyyyyyz/dramai

⭐ 47 · TypeScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/hyyyyyyz/dramai) · [官网](https://hyyyyyyz.github.io/dramai/) · 个人维护 · 中文 README

**本地运行的 AI 短剧工作室：从小说/剧本生成带旁白字幕的成片**

在本机运行的开源 AI 短剧制作工具：输入小说或剧本，按章节拆分集、场景与镜头，通过用户自行配置的模型服务商生成图片与视频，并用本机 ffmpeg 合成带旁白与字幕的成片。项目以普通文件夹加 SQLite 存储，API key 留在本机，服务器仅监听 127.0.0.1。支持字符/场景/道具等资产库与参考图，付费生成前有检查与成本估算，任务队列可在重启后恢复，重新生成保留版本。处于 Beta（0.5.0-beta.1），安装器不含 ffmpeg 且为未签名构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地服务器架构：项目为普通文件夹+SQLite，API key 不经过第三方服务
- 四类服务商（语言/文生图/图生视频/配音）通过统一表单按 API 协议接入
- 镜头级资产管理：每个资产一份参考图，生成前拦截未注册资产并显示成本估算
- 任务队列跨重启恢复，重新生成保留历史版本不覆盖

## 适用场景

- 把长篇小说拆成短剧分集并生成成片
- 在本机管理短剧项目的镜头、角色与场景资产
- 用自己配置的模型服务商控制生成成本与数据

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: dramai is an open-source AI short-drama studio that runs on your own computer. Give it a novel or a script and it pl
> L96: - **Your choice of providers.** Language model, image, video and speech providers are added with one form, by API p
> L100: - **Native ffmpeg composition.** The cut is rendered with the ffmpeg installed on your machine, in 9:16, 16:9 or 1

## 星数曲线

```mermaid
xychart-beta
    title "hyyyyyyz/dramai 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-07"]
    y-axis "stars" 40 --> 48
    line [41, 42, 45, 44, 43, 44, 46, 47, 47]
```

2026-11-07 41 → 2026-12-07 47（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `04239cc51b65` · [字段定义](../../DATASET.md)*
