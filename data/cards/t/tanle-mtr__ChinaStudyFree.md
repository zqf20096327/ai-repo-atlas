# tanle-mtr/ChinaStudyFree

⭐ 238 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tanle-mtr/ChinaStudyFree) · [官网](https://chinastudy.tanle.cc.cd/) · 个人维护 · 中文 README

**面向小学到大学学生的免费公益 AI 学习平台（四端）**

基于 Next.js 静态导出统一源码，通过 Tauri（桌面）、Capacitor（移动）、Docker 打包为四端应用；覆盖小学/初中/高中/大学四学段、12 学科互动课程，内置 148 本教材、3412 节小课与 13450 道题，资源随包分发支持完全离线学习。AI 能力（出题/讲解/故事生成）需配置 OpenAI 兼容 LLM 地址与 Key，未配置时接口返回 501 并在前端降级为纯离线学习。语音走三级音源：预生成音频、DashScope CosyVoice 在线合成、免 Key 的 EdgeTTS 兜底。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Web 源码静态导出，Tauri/Capacitor/Docker 打包四端
- 资源打包进安装包，无网可学；AI 生成类能力按需联网
- 三级 TTS 音源：预生成 opus 音频 / DashScope / 免 Key EdgeTTS 兜底
- 教材中心接入 ChinaTextbook 1886 本开源教材目录与 13 家出版社版本体系

## 适用场景

- 给小学到大学的孩子做完全免费的离线学习工具
- 无网或内网环境下部署本地课程与题目练习
- 自建 AI 后端提供出题、讲解与故事生成
- 下载各学段开源教材 PDF 供查阅

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: 把开源公益项目 ChinaStudyFree（免费、公益的小学 AI 学习平台）改造为 **四端统一** 的版本，并扩展支持 **初中 / 高中 / 大学** 学段。
> L11: - 统一在线 AI 后端（`apps/server`）：出题 / 讲解 / 故事生成 + 语音合成 + 课本配图
> L63: - **AI 后端共用**：Tauri 桌面端在本地 spawn 一个 Node 服务（`apps/server`）监听 `127.0.0.1:8787`；Web / Docker / Capacitor 在线端连同一个服务端（由

## 星数曲线

```mermaid
xychart-beta
    title "tanle-mtr/ChinaStudyFree 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 222 --> 239
    line [223, 225, 230, 233, 236, 238, 238]
```

2026-11-30 223 → 2026-12-10 238（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `21ded193cafc` · [字段定义](../../DATASET.md)*
