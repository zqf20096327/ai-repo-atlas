# damiansire/web-ar-molecule-lab

⭐ 28 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/damiansire/web-ar-molecule-lab) · [官网](https://damiansire.github.io/web-ar-molecule-lab/) · 个人维护

**浏览器内化学合成实验游戏：用手势与语音混合原子生成分子**

一个完全在浏览器中运行的化学教育实验项目：用户通过摄像头手势追踪（MediaPipe Tasks Vision，Web Worker 中本地推理）和语音识别（Web Speech API）召唤原子并投入'炼金坩埚'，按配方解析生成真实分子，进入可持久化的库存并继续组合出更复杂的化合物（炼金树）。无摄像头/麦克风时可用键盘鼠标完整游玩；界面与语音支持西/英/意/葡四种语言；视频流全程留在本地设备。提供 GitHub Pages 在线版本与 npm 开发流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手势+语音交互召唤原子与分子，库存进度可跨页面刷新持久化
- 9 种元素、17 种一级分子与炼金树化合物的配方解析系统
- MediaPipe 手部追踪在 Web Worker 中本地运行，不阻塞渲染循环
- 无摄像头时键盘鼠标模式可完整游玩

## 适用场景

- 化学课堂上演示原子如何组合成分子
- 在浏览器里用语音念出元素名做互动式学习
- 让孩子在没有手柄和安装的情况下体验 AR 交互

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: **Combine atoms with your hands and your voice.** A chemistry lab in your browser:
> L97: Everything runs **on your device**. The camera stream and the hand-tracking model execute
> L104: the camera flow — you can still play fully with the keyboard/mouse mode,

## 星数曲线

```mermaid
xychart-beta
    title "damiansire/web-ar-molecule-lab 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-04 28 → 2027-01-02 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `a9ef4c648155` · [字段定义](../../DATASET.md)*
