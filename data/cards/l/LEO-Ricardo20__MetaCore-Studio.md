# LEO-Ricardo20/MetaCore-Studio

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-08-28 · [GitHub](https://github.com/LEO-Ricardo20/MetaCore-Studio) · 个人维护 · 中文 README

**面向嵌入式/IoT 开发者的 AI 硬件设计与固件生成平台**

MetaCore Studio 将自然语言硬件需求转化为覆盖需求澄清、硬件方案、固件实现、一致性验证到导出的嵌入式研发流程。前端为 React+TypeScript 浏览器应用，本地 localhost 服务负责 AI 代理、工作区分析、文件备份和构建验证。内置 8 个 MCU 与 33 个教学器件的结构化硬件知识库，为 Arduino/PlatformIO/ESP-IDF/STM32CubeIDE 生成 C/C++ 工程，ESP32 五个系列有专用开发板 profile 与 GPIO 约束校验。AI 服务需自行配置 DeepSeek、硅基流动、通义千问、OpenAI 或 Ollama 凭据，无公共云端 API；生成的代码定位为工程建议而非认证量产硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 Arduino、PlatformIO、ESP-IDF 和 STM32CubeIDE 生成模块化 C/C++ 工程
- 内置 41 个实体的本地硬件知识库（8 个 MCU、33 个教学器件），按需提取器件上下文
- ESP32 五系列开发板 profile 与 GPIO 约束校验，AI 一致性检查代码与硬件方案
- Agent Runtime 提供工具审批、Session 轨迹与白名单构建验证

## 适用场景

- 从自然语言需求生成 ESP32/STM32 固件工程与引脚方案
- 不确定器件型号时获取候选选型与保守推荐
- 对本地已有嵌入式工程做静态分析与诊断
- 生成流程图并对工程代码进行 AI 问答

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > 面向 ESP32、STM32 与自定义芯片的 AI 硬件设计、固件生成和本地嵌入式工程分析平台。当前版本集成了可选的 DeepSeek Harness Runtime，用于受控的 Agent 编排与工程协作。
> L16: MetaCore Studio 将自然语言硬件需求转化为以项目生命周期为中心的嵌入式研发流程：
> L22: 浏览器应用负责产品界面和 AI 工作流；localhost 服务负责 AI 代理、本地工作区分析、安全文件操作、备份和构建验证。

## 星数曲线

```mermaid
xychart-beta
    title "LEO-Ricardo20/MetaCore-Studio 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e3af7ca314d3` · [字段定义](../../DATASET.md)*
