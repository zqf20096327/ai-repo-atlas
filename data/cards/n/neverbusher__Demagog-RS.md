# neverbusher/Demagog-RS

⭐ 3 · Rust · MIT · 推送 2026-11-28 · [GitHub](https://github.com/neverbusher/Demagog-RS) · 个人维护

**俄语 TTS 文本与词典处理器，输出 ComfyUI 分块 JSON**

面向 TTS 与 ComfyUI 的俄语文本预处理桌面工具：把书籍和大段文本转换为适合语音合成的形式，包括数字与日期转写、ё 化、同形异读词消歧、重音标注、文本清理、按句子边界切分 chunk，以及将书籍切分为 TXT 分卷。可读取 TXT/MD/LOG/FB2/EPUB/DOCX/ZIP，输出 TXT 或供 ComfyUI 使用的 JSON。Windows x64 提供双 exe（OpenGL 版与 CPU 软件渲染版），附带 33 个词典，MIT 许可（词典除外），从源码可用 Cargo 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数字/日期转写、ё 化、同形词、重音标注与文本清理的流水线处理
- 读取 FB2/EPUB/DOCX 等格式，输出 TXT 或 ComfyUI 用的 JSON chunk
- 批量处理队列、词典分组开关、替换日志与词典校验（--check-dictionaries）
- 提供 OpenGL 版与无 GPU 依赖的 CPU 软渲染版，CLI 批处理模式

## 适用场景

- 为 FishAudio/ComfyUI 语音合成准备长篇俄语书籍文本
- 给电子书加注重音并做 ё 化后再送 TTS
- 把大书批量切成 TXT 分卷或合成用 chunk

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: Процессор текста и словарей для TTS и ComfyUI. Подготавливает книги и большие тексты: числа и даты словами, ё-фикаци
> L12: 6. Готовый текст можно сохранить в TXT или экспортировать чанки в JSON для ComfyUI. Несколько книг сразу — кнопка «

## 星数曲线

```mermaid
xychart-beta
    title "neverbusher/Demagog-RS 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4a20485b8f00` · [字段定义](../../DATASET.md)*
