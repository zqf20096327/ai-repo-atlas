# huanweide/zhihuishu-yuketang-xuexitong-helper

⭐ 23 · JavaScript · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/huanweide/zhihuishu-yuketang-xuexitong-helper) · [官网](https://github.com/huanweide/rui-course-assistant) · 个人维护 · 中文 README

**智慧树/学习通/雨课堂三平台网课自动化 Tampermonkey 脚本**

单个 user.js 装入 Tampermonkey 后按域名自动识别超星学习通、知到智慧树、雨课堂三个网课平台，提供自动连播、静音倍速、断点续播、课中/直播弹题作答、作业与考试自动作答提交、讨论自动评论及打印存 PDF。AI 部分为多模型解题：默认 DeepSeek，可切 Moonshot/DashScope/OpenAI/Gemini/自定义或本地 Ollama，雨课堂经 html2canvas 截图加 Tesseract 中文 OCR 后由模型判定答案。付费题库入口已移除，可接社区题库或自建 TikuAdapter。不依赖后端服务，API Key 仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 user.js 文件按域名白名单自动识别并接管三个平台
- 雨课堂 OCR（Tesseract chi_sim）+ 多模型判定题型并点选提交
- 六家服务商预设 OpenAI 兼容接口，支持本地 Ollama 与自定义地址
- npm test / test:browser 共 273 项回归与真 Chrome 仿真验收门禁

## 适用场景

- 网课视频自动连播与自动跳节，减少手动守着页面
- 课中弹题与作业/考试用 LLM 或题库自动作答
- 本地配置 Ollama 模型离线解题，Key 不出本机

## 场景标签

`OCR` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # ReTri · 网课助手
> L52: **ReTri 网课助手** = 智慧树 / 学习通沿用既有看课与答题内核；雨课堂由 v2.8.0 暖橙工作台 + 全量融合引擎接管。一个产物装进 Tampermonkey，不依赖后端服务。
> L187: ## AI 配置

## 星数曲线

```mermaid
xychart-beta
    title "huanweide/zhihuishu-yuketang-xuexitong-helper 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-15", "2026-12-18", "2026-12-25"]
    y-axis "stars" 20 --> 24
    line [21, 22, 23, 23]
```

2026-12-06 21 → 2026-12-25 23（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `70032b854233` · [字段定义](../../DATASET.md)*
