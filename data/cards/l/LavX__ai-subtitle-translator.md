# LavX/ai-subtitle-translator

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/LavX/ai-subtitle-translator) · 个人维护

**给 Bazarr 等字幕工作流提供 LLM 驱动的 SRT 翻译服务**

自托管微服务与 Python 库：读取 SRT 字幕文件，经 OpenRouter 调用模型完成翻译后输出 SRT，含异步任务队列、批量提交、实时进度与成本上报。为 Bazarr+ 提供一键 Docker 安装脚本并自动检测容器网络；也可作库使用或启用可选 Web UI 做单文件/批量翻译。提供基于共享密钥的令牌认证与 API key 加密；OpenRouter 之外的 Gemini/OpenAI 兼容后端不能承诺数据不收集，相关 failover 受限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SRT 输入输出，支持从右向左语言
- 经 OpenRouter 可选 300+ 模型并按请求配置 provider 路由与服务层级（:floor/:nitro/SmartFast）
- 异步任务队列、进度跟踪与成本上报，任务可取消
- 为 Bazarr+ 提供安装脚本，自动检测容器并配置网络与加密密钥

## 适用场景

- 为 Bazarr/Radarr/Sonarr 下载的影视字幕批量翻译成目标语言
- 通过 Web UI 上传 SRT 文件做单文件或批量翻译并查看成本
- 把字幕翻译能力作为 API 集成到自己的应用

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Translate SRT files and subtitle lines through OpenRouter. Run the service on your own machine, choose a model, and 
> L13: - **SRT in, SRT out.** Subtitle files and right-to-left language support.
> L42: pip install lavx-ai-subtitle-translator            # the core and the built-in back ends

## 星数曲线

```mermaid
xychart-beta
    title "LavX/ai-subtitle-translator 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-02 14 → 2026-12-31 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8d3b7e4aa73e` · [字段定义](../../DATASET.md)*
