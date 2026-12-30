# tanle-mtr/ChinaStudyFree

⭐ 264 · TypeScript · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/tanle-mtr/ChinaStudyFree) · [官网](https://chinastudy.tanle.cc.cd/) · 组织维护 · 中文 README

**面向小学到大学学习者的免费公益多端 AI 学习平台**

以 Next.js 静态导出为单一源码，封装为 Web、Windows（Tauri）、Android（纯原生）、iOS（Capacitor）四端；内容覆盖小学到大学 12 个学科、多出版社教材版本，题库与音频打包进安装包实现离线可用。AI 能力（出题/讲解/故事生成/课本配图/TTS）由独立 Node 后端提供，未配置 API Key 时接口返回 501 并在前端优雅降级，仅保留离线学习功能；TTS 提供预生成音频、DashScope、EdgeTTS 三级音源。安装包可从 Releases 下载或自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四端共用一套 Next.js 静态产物，Android 端为纯原生实现（零 WebView，仅申请 INTERNET 权限）
- AI 出题/讲解/故事生成由统一 Node 后端（127.0.0.1:8787）提供，无 Key 时优雅降级
- TTS 三级音源：预生成音频 / DashScope CosyVoice / 免费 EdgeTTS 兜底
- 教材中心接入 ChinaTextbook 1886 本真实课本目录，按学段/出版社/学科分组

## 适用场景

- 让孩子在无网环境下使用内置教材课程与朗读音频学习
- 自建服务器通过 Docker 部署站点与 AI 后端
- 为不同出版社教材版本选择对应的互动课程

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: - 单一 Web 源码（Next.js 静态导出）作为所有端的基础
> L64: - **离线优先**：资源（音频 / 课本页 / 故事图）打包进 `out/`，无网也能学；AI 生成类能力按需联网。
> L201: 未配置 Key 时，相关接口返回 `501` + 错误码（`LLM_NOT_CONFIGURED` / `TTS_NOT_CONFIGURED` / `IMAGE_NOT_CONFIGURED`），前端优雅降级。

## 星数曲线

```mermaid
xychart-beta
    title "tanle-mtr/ChinaStudyFree 星数(近 18 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 219 --> 268
    line [223, 225, 230, 233, 236, 238, 240, 242, 243, 244, 245, 249, 250, 252, 253, 258, 259, 264]
```

2026-12-01 223 → 2026-12-30 264（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d1855dbd5291` · [字段定义](../../DATASET.md)*
