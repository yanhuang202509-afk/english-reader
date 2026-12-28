# TXT 英文整句高亮朗读器 (TXT English Reader)

一个轻量级、**纯前端单文件**的英文 TXT 文本朗读与阅读工具。无需后端服务器，打开即可使用，支持部署到 GitHub Pages 或直接在本地浏览器运行。

特别适合阅读带有中文括号释义（如 `definitive（权威性的，最终的）`）的英文原版学习材料——**屏幕保留原文与释义，朗读时自动跳过所有中文**。

---

## ✨ 主要功能

- **只读英文，跳过中文释义**：朗读时自动过滤中文括号 `（……）`、包含中文的英文括号 `(...)` 以及汉字和中文标点，屏幕显示仍保留完整对照。
- **双音源自由切换**：
  - **Google 在线美音 / 英音**：自然流畅，支持整句高亮与自动连播。
  - **浏览器内置语音 (Web Speech TTS)**：支持选择系统英文发音人，提供逐词回调/估算高亮。
- **智能长句断句**：按过滤中文后的**纯英文长度**计算，优先在句末标点处断句；超长句子会回退到最近的逗号或破折号处切分，避免在句子中间生硬截断。
- **即时点词查词**：点击正文任意英文单词即可弹窗查询中文释义，并支持单独调用有道发音或「从此处连播」。
- **沉浸式播放体验**：开始朗读后自动隐藏顶部和底部菜单栏，仅保留右下角极简悬浮「停止」按钮。
- **书目解析与进度保存**：自动识别 `[No. xxx]` 书目标题并合并 `Paragraph` 段落；利用 `localStorage` 自动保存导入的书目、阅读进度、音源及语速设置。

---

## 🚀 使用方法

### 方式一：在线访问（推荐）
直接访问你的 GitHub Pages 地址：
```text
[https://yanhuang202509-afk.github.io/english-reader/](https://github.com/yanhuang202509-afk/english-reader.git)
```

### 方式二：本地使用
1. 下载仓库中的 `index.html`（或最新的 `index-v14.html`）。
2. 直接双击用 Chrome、Edge 或 Safari 等现代浏览器打开即可。

### 操作步骤
1. 点击右上角 **「导入 TXT」** 选择你的 UTF-8 编码文本文件（也可以先点「加载示例段落体验」）。
2. 在底部控制栏选择喜欢的音源（Google 美音/英音 或 浏览器内置语音）并调节语速。
3. 点击 **「朗读本书」** 开始整句高亮连播；点击右上角可切换「点词: 查词」或「点词: 朗读」模式。

---

## 📄 支持的 TXT 格式示例

支持普通英文段落，也特别优化了以下学习笔记格式：

```text
[No. 226] Sample Book Title
Paragraph 1
Reading classic books in solitude（独处）allows the mind to contemplate（沉思）ideas beyond the noise of daily life.

Paragraph 2
Steady practice builds both vocabulary and intellectual resilience（韧性）.
```

---

## 📝 更新日志

- **v14**：优化 `buildSentenceQueue` 断句逻辑，改按纯英文长度计算并优先在完整句末/逗号处断开，解决长句在中间被截断的问题。
- **v13**：新增 `stripChineseForTTS` 过滤函数，在 Google 在线音源与 Web Speech 语音朗读时自动跳过中文及中文括号释义。
- **v12**：支持沉浸式播放隐藏菜单、进度自动保存、整句高亮与在线点词翻译。

---

## License

[MIT](https://opensource.org/licenses/MIT)
