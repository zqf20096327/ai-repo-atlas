# tanle-mtr/ChinaStudyFree

⭐ 236 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tanle-mtr/ChinaStudyFree) · [官网](https://chinastudy.tanle.cc.cd/) · 个人维护 · 中文 README

**面向小学到大学学生的免费公益 AI 学习平台，四端可用**

基于 Next.js 静态导出单源码的多端学习工程：Web、Windows（Tauri 封装）、安卓/iOS（Capacitor 封装）与 Docker 部署共用一套产物。内置 12 学科互动课程、教材中心（对接 ChinaTextbook 的 1886 本教材目录）、13 家出版社版本体系与多版本课程。AI 能力由统一 Node 后端提供出题/讲解/故事生成、课本配图与三级 TTS 音源（预生成音频、DashScope CosyVoice、免费 EdgeTTS），未配 Key 时接口返回 501 并优雅降级，本地课程内容离线可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四端统一：Web/Windows/安卓/iOS/Docker 共用单一 Next.js 静态源码
- 四学段 12 学科课程 + 13 出版社多版本教材体系（20 本多版本互动课程）
- AI 后端提供出题/讲解/故事生成 + 课本配图，未配 Key 返回 501 降级
- TTS 三级音源：预生成 opus、CosyVoice、免费 EdgeTTS（零 Key 兜底）

## 适用场景

- 给小学到大学学生提供免费离线可用的课程学习与刷题
- 自托管 AI 讲解服务供家庭或学校内网使用
- 按人教版/沪教版等多个出版社版本切换对应教材学习

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L11: - 统一在线 AI 后端（`apps/server`）：出题 / 讲解 / 故事生成 + 语音合成 + 课本配图
> L64: - **离线优先**：资源（音频 / 课本页 / 故事图）打包进 `out/`，无网也能学；AI 生成类能力按需联网。
> L86: - 浏览器 → `process.env.NEXT_PUBLIC_AI_BASE`（空则隐藏 AI 能力，仅本地学习）

## 星数曲线

```mermaid
xychart-beta
    title "tanle-mtr/ChinaStudyFree 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 222 --> 237
    line [223, 225, 230, 233, 236]
```

2026-11-30 223 → 2026-12-05 236（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `bfdd8041791c` · [字段定义](../../DATASET.md)*
