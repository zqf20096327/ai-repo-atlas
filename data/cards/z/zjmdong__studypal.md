# zjmdong/studypal

⭐ 212 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/zjmdong/studypal) · 个人维护 · 中文 README

**看纸面手指位置、语音提问给步骤提示的多模态 AI 学习伙伴**

面向纸笔学习的桌面应用：摄像头检测纸面并透视校正，追踪指尖，按住某一步 1.5 秒后语音提问，获得针对该步骤的简短口播提示而非完整答案。唤醒词与语音端点检测离线运行，数学公式以 KaTeX 渲染并按教学口吻朗读；内置长期记忆板记录薄弱点与学习偏好，支持照片/PDF 读取、项目分组与本地数据库存储。仅问题所需内容发送至模型服务，摄像头与麦克风数据在本机处理。提供 macOS（Apple Silicon）与 Windows 安装包，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指尖指向纸面步骤 + 语音提问，输出针对性提示而非完整答案
- 离线唤醒词（可自定义训练）与语音端点检测
- 长期记忆板记录卡点与学习偏好，可编辑导出
- KaTeX 公式渲染与教师口吻的语音朗读

## 适用场景

- 写作业卡在某一步时口头提问获取提示
- 把整份 PDF 讲义或照片交给 AI 逐页讲解
- 按科目组织学习项目并追踪自己的薄弱环节

## 场景标签

`语音 Agent` `多模态` `语音识别` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: A nonintrusive multi-modal AI tutor that looks at the paper you are working on.
> L27: Most AI homework helpers want you to type the whole problem or photograph the page and wait for a full solution. St
> L91: 3. Open **Settings → API** and enter your API key (or set the `DEEPSEEK_API_KEY` user environment variable), then c

## 星数曲线

```mermaid
xychart-beta
    title "zjmdong/studypal 星数(近 21 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 230
    line [24, 37, 57, 60, 65, 70, 79, 83, 85, 81, 94, 125, 136, 154, 171, 182, 185, 189, 198, 202, 212]
```

2026-12-07 24 → 2027-01-01 212（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `512c105b8da3` · [字段定义](../../DATASET.md)*
