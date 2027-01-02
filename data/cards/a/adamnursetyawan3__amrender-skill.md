# adamnursetyawan3/amrender-skill

⭐ 31 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/adamnursetyawan3/amrender-skill) · [官网](https://am.zervida.my.id/) · 个人维护

**供 AI agent 与终端使用的 Alight Motion 预设检查与渲染 CLI skill**

开源 CLI 封装与 AI agent skill：从终端读取 5MB QR 图获取预设链接、检查 alight.link 预设详情与媒体槽位数，并调用底层 am-render 引擎将预设渲染为 MP4（可选 js/native 引擎，可配置分辨率、帧率、水印保留）。渲染依托 am web 的 am-render 引擎（webgl2/gles/nanovg wasm/amcore）。附带 SKILL.md 供 Claude Code、Codex、Cursor、OpenCode、Antigravity、Muse 等 agent 使用。依赖 Node.js 24+ 与带 libx264/aac 的 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 QR 图片自动读取 5MB 预设链接
- 检查预设详情与所需媒体槽位数量
- 渲染预设为 MP4，支持 js/native 引擎与分辨率/帧率选项
- 附 SKILL.md，兼容多种支持该格式的 AI agent

## 适用场景

- 在终端直接检查 Alight Motion 预设链接的媒体槽位
- 用自己的照片或视频素材把预设渲染成 MP4
- 让支持 SKILL.md 的 AI agent 代为执行渲染流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Skill agen ai dan pembungkus cli sumber terbuka untuk memeriksa serta merender preset alight motion (`alight.link` m
> L73: - `SKILL.md`: Panduan skill siap pakai untuk berbagai agen ai (claude code, codex, cursor, opencode, antigravity, m

## 星数曲线

```mermaid
xychart-beta
    title "adamnursetyawan3/amrender-skill 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 33
    line [3, 17, 21, 24, 26, 30, 31, 31]
```

2026-12-21 3 → 2027-01-02 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0a2d0e3b55c2` · [字段定义](../../DATASET.md)*
