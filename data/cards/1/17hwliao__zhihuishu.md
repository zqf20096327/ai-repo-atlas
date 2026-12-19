# 17hwliao/zhihuishu

⭐ 9 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/17hwliao/zhihuishu) · [官网](https://github.com/17hwliao/zhihuishu/releases/latest) · 个人维护 · 中文 README

**智慧树知到课程掌握度自动答题油猴脚本**

面向知到（Zhihuishu）AI 智慧课程的 Tampermonkey/ScriptCat 用户脚本，用于知识点掌握度练习的自动作答：按用户设定的达标百分比扫描课程目录、跳过已达标项，复用历史解析匹配填空与图题，提交前核对保存回执与平台判分，失败时限次重试或暂停。LLM 调用走 DeepSeek 官方地址或 OpenAI 兼容端点（含六个预设服务商），Key 本机保存，题图发送需单独授权。仅限掌握度练习，排除视频、签到与正式考试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自定义掌握度目标（1–100%）与必学/选学筛选，逐轮复核后决定是否继续
- 支持 DeepSeek 官方端点与 OpenAI 兼容/自定义中转站（含 Ollama 本地预设）
- 填空与图题按历史解析内容匹配，题图发送需单独授权
- Worker 心跳降低后台标签页休眠影响，支持验证码与完成提醒

## 适用场景

- 对有权限使用辅助工具的课程知识点做掌握度练习
- 只补足未达目标百分比的必学知识点
- 使用本地 Ollama 或自选中转站模型作答

## 场景标签

 · 领域:教育/浏览器自动化

## 证据(README 行号)

> L12: 面向知到（Zhihuishu）AI 智慧课程的开源 Tampermonkey / ScriptCat 油猴自动答题脚本，支持自定义掌握度达标阈值、必学/选学筛选、图题视觉作答、历史解析复用、后台防冻结与 DeepSeek / Op
> L55: - **OpenAI 兼容 / 自定义中转站**提供 SiliconFlow 硅基流动、OpenAI、Moonshot Kimi、智谱 GLM、阿里云百炼和本地 Ollama 六个预设，也可手填地址。


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7e0d0836d123` · [字段定义](../../DATASET.md)*
