# zr9959/auto-xhs

⭐ 51 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zr9959/auto-xhs) · 个人维护 · 中文 README

**用云端 AI 助手自动化运营与发布七个社交平台账号**

开源系统：通过 Muse、Dots、Grok Bot 三个云端 AI 助手在自己的云浏览器中人工式操作账号，完成搜素材、写脚本、生成视频、发布、回评的全链条，不使用非官方 API。小红书为默认完整管线，抖音/X/YouTube/公众号/LinkedIn/Reddit 为独立模块。视频由视频模型分段生成（单段≤30秒）后由 ffmpeg 拼接，发布前有验收脚本检查字数、时长、分辨率、封面等。提供全自动/半自动/手动三级自动化，推荐半自动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个平台模块化：小红书默认完整管线，其余六个独立可选用
- 视频按脚本分段生成再由 ffmpeg 拼接，配验收脚本逐项检查
- 三级自动化（全自动/半自动/手动），新账号推荐半自动审核后发布
- 安装依赖检查脚本 check-env.sh 与环境自检

## 适用场景

- 全自动运营小红书账号：搜素材、做视频、发布、回评
- 按历史朝代顺序自动制作抖音讲故事视频
- 微信公众号草稿生成加人工最终发布
- Reddit 真诚养号并控制自我推广比例

## 场景标签

`视频生成` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Auto-xhs is an open-source system that runs a Xiaohongshu (RedNote) account end to end — finding topics, writing sc
> L20: - Works with three cloud AI agents: Muse, Dots, and Grok Bot. All three work in their own cloud computer and browse

## 星数曲线

```mermaid
xychart-beta
    title "zr9959/auto-xhs 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 54
    line [19, 20, 38, 40, 43, 44, 46, 48, 50, 51, 51]
```

2026-12-03 19 → 2027-01-02 51（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5d15d21f01d6` · [字段定义](../../DATASET.md)*
