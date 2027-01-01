# petrel-cn/prompt-generator

⭐ 60 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/petrel-cn/prompt-generator) · 个人维护 · 中文 README

**给绘图用户的中文/图片转英文提示词 Windows 小工具**

单文件 WinForms 桌面工具：把文本描述或上传的单张图片翻译/反推为英文 text-to-image 提示词，并可按额外指令修改，支持 Pony Mode 格式输出。内置 DeepSeek 默认配置，可添加多条 OpenAI 兼容接口并切换；提示词缓存、保存列表、API Key DPAPI 密文存储、prompt.txt 系统提示词可自行编辑。运行于 Windows 10/11，依赖系统自带 .NET Framework 4.8，Releases 下载 exe 双击即用，或用 build.cmd 零依赖编译。声明面向本地绘图工作流，翻译 NSFW 内容不做审查。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图片反推与文本翻译两种方式生成英文提示词，支持 Pony Mode
- 内置 DeepSeek 配置并支持多条 OpenAI 兼容接口切换，思考模式可选
- 提示词缓存（1~100 条）与保存列表管理，缩略图与记录回填
- 单文件分发，系统自带 csc.exe 编译，无第三方依赖

## 适用场景

- 用中文描述生成 SD WebUI / ComfyUI 可用的英文提示词
- 上传参考图反推英文提示词
- 为 Pony 类模型生成 Pony 格式正面提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把文本描述或上传的图片，翻译 / 反推为英文绘图提示词（text-to-image prompt）的单机 Windows 桌面工具。并且可以根据用户的额外指令，对提示词进行相应修改。
> L14: - **独立 API Key**：内置 DeepSeek 为默认配置，并可添加多条自定义 OpenAI 兼容接口（名称 / API 地址 / 模型 / API Key / 思考模式），可切换当前使用的配置；各配置的 API Key
> L19: - **零第三方依赖**：系统自带 `csc.exe` 编译，单文件 `PromptGenerator.exe` 分发

## 星数曲线

```mermaid
xychart-beta
    title "petrel-cn/prompt-generator 星数(近 8 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 45 --> 61
    line [46, 47, 48, 49, 50, 59, 60, 60]
```

2026-12-02 46 → 2027-01-01 60（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6bc4f0aad107` · [字段定义](../../DATASET.md)*
