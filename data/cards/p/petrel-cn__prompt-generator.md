# petrel-cn/prompt-generator

⭐ 60 · C# · MIT · 推送 2026-12-28 · [GitHub](https://github.com/petrel-cn/prompt-generator) · 个人维护 · 中文 README

**给画图用户的中文/图片转英文提示词的 Windows 单文件工具**

单机 Windows 桌面工具（WinForms，.NET Framework 4.8）：将文本描述或单张图片经大模型翻译/反推为英文 text-to-image 提示词，并支持额外指令修改与 Pony 格式输出。内置 DeepSeek 默认配置，可添加多条 OpenAI 兼容自定义接口；API Key 以 DPAPI 密文存储，提示词缓存 1~100 条，数据目录便携存储并可从旧版迁移。零第三方依赖，Releases 直接下载 EXE 双击运行，或用系统 csc.exe 由 build.cmd 编译；面向本地绘图工作流，不做内容审查。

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

- 图片反推与文本翻译双模式，支持 JPG/PNG/WebP/BMP 单图上传（上限 32 MiB）
- 内置 DeepSeek 配置（带余额查询与 thinking 参数），支持多条自定义 OpenAI 兼容接口
- prompt.txt 系统提示词纯文本可改，改完即生效
- 零第三方依赖：系统 csc.exe 编译，单文件 EXE 便携分发

## 适用场景

- 把中文画面描述转成可用的英文绘图提示词
- 上传参考图反推英文提示词用于复现画面
- 对接本地无鉴权 OpenAI 兼容服务生成提示词
- 为 Pony 系模型批量产出格式化正面提示词

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把文本描述或上传的图片，翻译 / 反推为英文绘图提示词（text-to-image prompt）的单机 Windows 桌面工具。并且可以根据用户的额外指令，对提示词进行相应修改。
> L14: - **独立 API Key**：内置 DeepSeek 为默认配置，并可添加多条自定义 OpenAI 兼容接口（名称 / API 地址 / 模型 / API Key / 思考模式），可切换当前使用的配置；各配置的 API Key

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a0a3290cfd8c` · [字段定义](../../DATASET.md)*
