# danalec/rgx

⭐ 33 · Rust · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/danalec/rgx) · 个人维护

**开发者CLI：深入文档、归档和模型文件内部进行兼容 ripgrep 的全文搜索**

以 ripgrep 兼容的命令行形式提供的全文搜索工具：读取 PDF、Office 文档、ZIP/RAR/7z 等归档、电子邮件、媒体元数据以及 GGUF/safetensors 模型文件内部文本，输出与 `rg` 相同的 `path:line:text` 格式与退出码，可直接替换进现有管道。所有格式适配器在进程内运行，无外部依赖；引擎为 `no_std` Rust crate，各格式通过 Cargo feature 按需裁剪构建。提供 `--filter` 谓词语法按文件元数据（作者、发件人、EXIF GPS、张量名）过滤，支持 JSONL 格式的 facts 索引；跨平台提供安装包与多指令集构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 PDF/Office/归档/邮件/媒体元数据/GGUF 等十八个格式家族的内部文本
- ripgrep 兼容：相同 flag、输出与退出码，可无缝替换进现有管道
- 适配器全部进程内运行，零外部依赖，单一二进制
- 引擎 no_std，可按格式 feature 裁剪构建，支持 AVX2/Zen 4 等 SIMD 分层

## 适用场景

- 在大量 PDF 和 .docx 中全文检索关键词
- 在归档压缩包内搜索文件内容而不解压
- 在 GGUF/safetensors 模型文件里查找张量名或配置文本
- 脚本与管道中原先调用 rg 的位置替换使用

## 场景标签

 · 领域:开发者工具/全文检索

## 证据(README 行号)

> L163: rgx "hidden_dim" model.gguf            # inside an LLM checkpoint
> L196: $ rgx 'layer.*weight' --filter 'tensor:name AND mime:safetensors'
> L3: `rg` that reads **inside** files — PDFs, Office documents, archives, 3D models,

## 星数曲线

```mermaid
xychart-beta
    title "danalec/rgx 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-18", "2026-11-22", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-11"]
    y-axis "stars" 24 --> 34
    line [25, 26, 27, 28, 29, 30, 29, 30, 31, 32, 33, 33]
```

2026-11-12 25 → 2026-12-11 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `dc7695f67232` · [字段定义](../../DATASET.md)*
