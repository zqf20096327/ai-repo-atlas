# Robusr/Vulcan

⭐ 26 · C# · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/Robusr/Vulcan) · [官网](https://robusr.github.io/Vulcan/) · 组织维护 · 中文 README

**SolidWorks 用户：一句自然语言生成可编辑参数化特征树**

Vulcan 是一个 SolidWorks AI 插件，将工程语句转换为可在 SolidWorks 中编辑的原生参数化特征。架构分三部分：C#/WPF 客户端以 add-in 形式注册到 SolidWorks 2025，Python/Flask 服务器组装领域提示词并调用 OpenAI 兼容端点，LLM 返回带类型的 JSON 特征树而非代码；客户端校验、预览、经人工确认后通过 COM API 执行原生特征。模型输出不直接执行代码，文档操作需人工确认。仅客户端需 Windows，服务器可本地/Docker/隧道部署。许可证 GPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 返回类型化 JSON 特征树，C# 客户端确定性执行原生 SolidWorks 特征
- 双门控机制：schema 校验 + 人工确认，模型从不执行代码
- 支持拉伸、切除、旋转、钣金、配置族、工程视图与装配插入等特征类型
- 运行时验证：捕获实体数、包围盒、体积与 BMP 快照，支持 50 次运行历史回滚

## 适用场景

- 用一句话生成带孔安装板等参数化零件
- 在预览窗口迭代修改已有特征树并回滚
- 多语言（中英法）提示词驱动 SolidWorks 建模

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6:  An AI add-in that turns a plain engineering request into editable SolidWorks features.
> L69: 2. **The model fills a schema.** The server prepends a versioned SolidWorks domain prompt and calls any OpenAI-comp
> L131: |Model|OpenAI-compatible API or Anthropic Messages API|JSON feature tree generation|

## 星数曲线

```mermaid
xychart-beta
    title "Robusr/Vulcan 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-20"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-21 25 → 2026-12-20 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `804ae4091b42` · [字段定义](../../DATASET.md)*
