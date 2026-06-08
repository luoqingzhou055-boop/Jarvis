# Handoff —— J.A.R.V.I.S 项目

> 最后更新: 2026-06-09 | 当前分支: main | 下一分支: phase-0

---

## 这是什么项目？

J.A.R.V.I.S —— 个人专属 AI 助手。给「我」一个人用的桌面端程序，复刻钢铁侠电影里托尼和贾维斯的协作体验。

核心诉求：**有主见的讨论伙伴 + 多 Agent 自动编排 + 语音交互 + 跨会话记忆**。

---

## 当前在哪里？

- 项目刚初始化，仓库已建好，PRD 已定稿
- 本地 main 分支已 commit，远端 GitHub 同步
- **正要做：Phase 0 —— Vibe Check 原型开发**

---

## 关键文件

- [docs/JARVIS-PRD.md](docs/JARVIS-PRD.md) —— 完整 PRD，7 章
- [progress.md](progress.md) —— 开发进度记录
- `CLAUDE.md` —— Claude Code 项目配置（如已存在）

---

## 关键决策

- **Python** 为核心语言（AI 生态最成熟）
- **DeepSeek API** 为主模型，Claude API 为备
- **SQLite** 做记忆存储（轻量、零运维）
- **语音**: Porcupine 唤醒 + Whisper 识别 + ElevenLabs/Azure TTS
- **桌面壳**: 后续补 Electron 或 FastAPI+Web UI，MVP 先命令行

---

## 下一步（Phase 0）

1. `git checkout -b phase-0`
2. 初始化 Python 项目（`requirements.txt`、`pip install`）
3. 接入 DeepSeek API，写命令行对话循环
4. 实现 SQLite 记忆系统
5. 调教 prompt 让它有"独立观点"
6. 注入本地项目上下文

---

## 风格备注

- 回复语言：中文为主
- J.A.R.V.I.S 的人称："老贾"或"贾维斯"
- 用户的人称："Sir"或"先生"
- 报错也要有 personality："Sir，我现在脑子不行了。"
