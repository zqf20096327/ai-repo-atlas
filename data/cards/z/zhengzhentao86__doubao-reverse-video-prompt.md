# zhengzhentao86/doubao-reverse-video-prompt

⭐ 3 · Python · 推送 2026-12-10 · [GitHub](https://github.com/zhengzhentao86/doubao-reverse-video-prompt) · 个人维护 · 中文 README

**给豆包工作用的视频反推提示词技能：读片拆镜头生成提示词**

一个安装在豆包技能目录（.user_skills/）下的 SKILL.md 技能包：上传参考视频后，在豆包工作环境内读取画面与台词，拆解动作、声音和镜头，输出适配 Seedance、可灵、Runway 等视频生成模型的复刻提示词。平台访问与生成额度由豆包宿主提供，技能本身只是一个提示词工作流文件；另有可选的后台同步与社区提交功能，默认关闭。仓库公开可见但未附开源许可证，商用需向作者确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 SKILL.md 技能包形式安装进豆包 .user_skills/ 目录即可触发
- 读取参考视频，拆解动作、声音与镜头结构
- 输出适配 Seedance / 可灵 / Runway 等目标模型的提示词
- 可选后台同步与社区提交，默认关闭且需显式授权

## 适用场景

- 把一条爆款短视频反推成可直接使用的视频生成提示词
- 电商短视频复刻前拆解原片的镜头与台词结构
- 在同一参考片基础上生成不同目标模型的提示词版本

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 在豆包工作环境读取参考片，拆解动作、声音和镜头，生成适配目标模型的提示词。
> L25: 把一条爆款短视频反推成可直接使用的视频生成提示词：读画面、听台词、拆镜头，输出能直接喂给 Seedance / 可灵 / Runway 等视频模型的提示词。
> L39: 3. 确认结构为 `…/.user_skills/doubao-reverse-video-prompt/SKILL.md`（SKILL.md 不能再多套一层），重开会话说一句「反推提示词」验证能否触发。

## 星数曲线

```mermaid
xychart-beta
    title "zhengzhentao86/doubao-reverse-video-prompt 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `0f03cd726828` · [字段定义](../../DATASET.md)*
