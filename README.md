# USC Study Quiz · 南华大学思政课在线刷题与原题题库

面向南华大学同学的开源期末复习与互动刷题站，作为 [USC Wiki](https://uscwiki.com)（[GitHub 仓库](https://github.com/hzxyayaya/USC-wiki)）课程资料板块的配套在线刷题仓库。

- **在线访问（开启 GitHub Pages 后可用）**：`https://allenmengfz.github.io/usc-study-quiz/`
- **零外部依赖**：全部刷题页面均为纯前端单文件 HTML，手机与电脑浏览器免安装直开，做题记录保存在本地浏览器中。

---

## 收录内容一览

每门课程均分为 **「在线刷题软件（`quiz/`）」** 与 **「原题打印版（`printable/`）」** 两大板块：

### 1. 马克思主义基本原理（`mayuan/`）

- **在线刷题端**：
  - [`mayuan/quiz/index.html`](./mayuan/quiz/index.html) — 全七章共 **2,074 题**（单选 903 + 多选 527 + 判断 472 + 填空 158 + 简答论述 14），支持按章筛选、乱序、错题集、收藏、暗色模式与超短记忆码跨设备同步。
- **原题打印版（Word `.docx`，文末独立分页附答案与解析）**：
  - `mayuan/printable/马原_选择题打印版（单选903+多选527·全七章）.docx`
  - `mayuan/printable/马原_判断题打印版（全七章·472题）.docx`
  - `mayuan/printable/马原_填空题打印版（全七章·158题）.docx`

### 2. 习近平新时代中国特色社会主义思想概论（`xigai/`）

- **在线刷题与速记端**：
  - [`xigai/quiz/mobile.html`](./xigai/quiz/mobile.html) — 习概期末刷题 · 手机极速版（92 高错单选 + 99 填空）
  - [`xigai/quiz/desktop.html`](./xigai/quiz/desktop.html) — 习概期末刷题端 · 电脑宽屏模拟抽测版（含随机抽卷批改）
  - [`xigai/quiz/judge.html`](./xigai/quiz/judge.html) — 习概判断题 · 手机左右滑动刷题端（115 题）
  - [`xigai/quiz/fill.html`](./xigai/quiz/fill.html) — 习概填空题 · 手机默写与卡片速背版（99 题）
  - [`xigai/quiz/timeline.html`](./xigai/quiz/timeline.html) — 重要会议与时间线 · 滑动速记版（24 个核心节点）
  - [`xigai/quiz/cram-mobile.html`](./xigai/quiz/cram-mobile.html) — 新思想 / 习概 · 考前速记手机版（204 条高频考点）
  - [`xigai/quiz/cram-desktop.html`](./xigai/quiz/cram-desktop.html) — 新思想 / 习概 · 考前一夜通关全能包（电脑宽屏版）
- **原题打印版（Word `.docx`，文末独立分页附答案）**：
  - `xigai/printable/习概_错题打印版_第一份.docx`（43 题）
  - `xigai/printable/习概_错题打印版_第二份.docx`（49 题）
  - `xigai/printable/习概_填空题打印版_第一份.docx`（54 题）
  - `xigai/printable/习概_填空题打印版_第二份.docx`（45 题）

---

## 本地离线使用

直接点击仓库右上角 `Code → Download ZIP` 解压后，双击根目录的 `index.html`（或任意 `quiz/*.html`）即可在无网络环境下使用。

## 开源许可与声明

- 前端页面与交互代码采用 [MIT License](./LICENSE)。
- 整理与汇编的学习笔记与复习资料遵循 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可协议，仅供校内复习与学习交流，严禁用于任何商业用途。
- 欢迎通过 Issue / Pull Request 勘误或补充更多课程题库。
