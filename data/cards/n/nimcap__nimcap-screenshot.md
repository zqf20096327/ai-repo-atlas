# nimcap/nimcap-screenshot

⭐ 45 · C# · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/nimcap/nimcap-screenshot) · [官网](https://jietu.nimcap.com/) · 个人维护 · 中文 README

**Windows 离线截图工具：截图标注贴图录屏加本地 OCR/翻译/抠图**

面向 Windows 的桌面截图工具，驻留系统托盘并通过全局快捷键调用，功能覆盖区域/窗口/延时截图、标注、贴图、滚动长截图与 MP4/GIF 录屏。AI 部分以本地推理方式提供：PaddleOCR 等多种 OCR 引擎、表格（SLANet）与公式识别、Qwen3.5 GGUF + llama.cpp 本地翻译、U²-Net/BiRefNet 抠图、MI-GAN/LaMa 去水印。模型按需下载配置，基础截图功能无需 AI 模型；图像推理走 ONNX Runtime（CPU/DirectML），可断网使用。发布包附独立命令行 nimcap.exe，供脚本与 Agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线推理：OCR、表格、公式、翻译、抠图、去水印均在本机运行
- 图像 AI 使用 ONNX Runtime，可选 CPU 或 DirectML；本地翻译用 llama.cpp（CPU/Vulkan）
- 一键脱敏：OCR+规则定位手机号、身份证、银行卡等并模糊
- 独立 nimcap.exe CLI 支持截图、窗口/显示器查询、JSON 输出与环境诊断

## 适用场景

- 内网/断网环境下截图并提取文字、表格、公式
- 整理外文文档时在本地完成 OCR 加翻译
- 分享截图前对敏感信息做脱敏处理
- 制作教程时的标注、长截图与录屏

## 场景标签

`OCR` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **离线 AI 是它的核心能力：图片和文字在本机处理，无需上传云端完成本地识别、翻译与图像处理。** 提前准备好程序、对应模型和运行依赖后，这些功能可在断网电脑或无互联网连接的内网中使用，适合整理内部资料、制作教程、阅读外文文档和日
> L11: 项目属于 `nimcap`，原名 SnapSharp，当前 GitHub 主仓库为 `nimcap/nimcap-screenshot`；Gitee 作为镜像入口保留旧仓库名。软件使用 C#、WPF 和 .NET 10 构建，面向
> L36: 模型按需配置，不必为了截图一次性下载所有模型。OCR、表格、公式、抠图和本地翻译可在设置中下载配置；去水印页面支持下载或导入对应模型。内置模型下载流程提供来源选择、进度、文件校验与配置，普通使用无需安装 Python 或 CUDA

## 星数曲线

```mermaid
xychart-beta
    title "nimcap/nimcap-screenshot 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 34 --> 46
    line [35, 37, 38, 39, 40, 41, 42, 43, 44, 45]
```

2026-12-02 35 → 2026-12-31 45（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f5c2e5680606` · [字段定义](../../DATASET.md)*
