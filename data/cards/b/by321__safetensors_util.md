# by321/safetensors_util

⭐ 102 · Python · 推送 2026-12-14 · [GitHub](https://github.com/by321/safetensors_util) · 个人维护

**读取/校验/压缩 safetensors 模型文件元数据的 CLI 工具**

纯 Python 编写的轻量 safetensors 文件命令行工具，无重大外部依赖。提供 9 个子命令：将 F32/F64 张量压缩为 F16、检查文件头错误、判断是否为 SD 1.x LoRA 文件、提取张量与文件头、打印键名列表等；核心功能是读取和写入 __metadata__ 元数据（如训练学习率、epoch 数、图片数量），-pm 标志可将引号包裹的非字符串值转为可读格式。面向需要查看或编辑模型文件元数据的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取/写入 safetensors 文件 __metadata__，-pm 标志格式化非字符串值
- cf 命令将 F32/F64 张量压缩为 F16
- checkhdr/checklora 检查文件头错误与 SD 1.x LoRA 身份
- 纯 Python 实现，无重大外部依赖

## 适用场景

- 查看 LoRA 训练文件记录的学习率、epoch、图片数等元数据
- 为 safetensors 文件写入描述、触发词等自定义元数据
- 压缩模型文件中的 F32/F64 张量为 F16

## 场景标签

 · 领域:深度学习/模型文件工具

## 证据(README 行号)

> L3: This is a light-weight utility program for safetensors files written in Python only (no major external dependencies)
> L15:  checklora see if input file is a SD 1.x LoRA file
> L27: Many safetensors files, for example LoRA files, have a \_\_metadata\_\_ field that records metadata such as learnin

## 星数曲线

```mermaid
xychart-beta
    title "by321/safetensors_util 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-12-16 102 → 2026-12-22 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `99557658b611` · [字段定义](../../DATASET.md)*
