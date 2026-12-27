# pennyzhaozhao/AI-interview-Assistant

⭐ 41 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/pennyzhaozhao/AI-interview-Assistant) · [官网](https://pennyzhaozhao.github.io/AI-interview-Assistant/) · 个人维护 · 中文 README

**用自己简历练面试的 macOS/Windows 桌面 AI 应用**

InterviewAssistant（应用内名 Jomi）是一款 macOS（SwiftUI）与 Windows（WPF/.NET 10）桌面应用，围绕求职面试流程提供功能：整理岗位 JD 与公司资料、建立多个本地知识库、悬浮提示板实时识别语音与截图并生成回答建议、截图代码题的本地 WebAssembly 沙箱验证（含随机数据对比的深度验证）、模拟面试评分与 PDF 导出。AI 请求由应用直接发往用户自选服务商，支持 Ollama 本地模型以减少数据离开设备；提示板隐藏功能不能保证在所有录屏方式下不可见。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时提示板：语音转写、截图分析与 Markdown 回答流式输出
- 代码题三种验证模式，本地 WebAssembly 沙箱运行用例
- 本地知识库支持 OCR 扫描 PDF、网页/GitHub 链接导入
- 支持 Ollama 本地模型与系统本地语音识别（Apple/Windows）

## 适用场景

- 面试前用自己简历和 JD 做模拟面试并获取逐题反馈
- 练习算法题时截图题目并本地验证候选代码
- 把公司资料、岗位要求整理成本场面试可用的知识库

## 场景标签

`AI 助手` `知识库管理` `科研工具` · 领域:对话与助手

## 证据(README 行号)

> L47: InterviewAssistant（应用内显示为 **Jomi**）是一款桌面端应用，提供 **macOS** 与 **Windows** 两个版本：macOS 版使用 SwiftUI 构建，Windows 版使用 WPF（.N
> L51: - 通过悬浮提示板识别语音、分析截图并生成回答建议；
> L55: AI 请求由应用直接发送到用户自己选择的模型服务商。

## 星数曲线

```mermaid
xychart-beta
    title "pennyzhaozhao/AI-interview-Assistant 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27"]
    y-axis "stars" 17 --> 43
    line [19, 21, 23, 24, 27, 30, 32, 33, 34, 35, 37, 39, 41, 41]
```

2026-11-28 19 → 2026-12-27 41（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c15a2d7f0146` · [字段定义](../../DATASET.md)*
