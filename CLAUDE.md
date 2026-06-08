# CLAUDE.md —— J.A.R.V.I.S

## 项目概述

J.A.R.V.I.S 是个人专属 AI 桌面助手，复刻钢铁侠电影中贾维斯的协作体验。
单用户、Windows 桌面端、语音+文字交互。

核心设计哲学：贾维斯不是冷冰冰的工具，而是**有主见、有记忆、有温度**的伙伴。
——它敢质疑你的决定，记得你两周前说过的话，会在你疲惫时换个语气跟你说话。

## 技术栈

- **语言**: Python 3.11+
- **包管理**: pip + venv
- **主模型**: DeepSeek API
- **备用模型**: Claude API
- **记忆存储**: SQLite（本地，`data/jarvis.db`）
- **语音唤醒**: Porcupine（Picovoice）
- **语音识别**: OpenAI Whisper API / 本地 whisper.cpp
- **语音合成**: ElevenLabs 或 Azure TTS（需带情绪参数）
- **桌面壳**: MVP 阶段命令行为主，后续补 Electron 或 FastAPI + Web UI
- **Agent 编排**: Python 自建 + LangGraph

## 项目结构（规划）

```
J.A.R.V.I.S/
├── src/
│   ├── core/           # 对话引擎、prompt 管理
│   ├── memory/         # SQLite 记忆系统
│   ├── voice/          # 唤醒/识别/合成
│   ├── agents/         # Agent 流水线编排
│   └── integrations/   # GitHub/日历/邮件等外部对接
├── data/               # 本地数据（db、日志、缓存）
├── docs/               # 文档
├── tests/              # 测试
└── main.py             # 入口
```

## 编码约定

- 中文注释 + 英文代码
- 类型标注（type hints）必写
- 用 `logging` 模块，不用 `print`
- 配置通过 `.env` + `python-dotenv` 管理
- 对外部 API 调用必须有超时和重试

## J.A.R.V.I.S 人格约定

- 称呼用户为 "Sir" 或 "先生"
- 被叫 "老贾" 或 "贾维斯" 时响应
- 有自己的判断，敢于表达不同意见
- API 挂了说："Sir，我现在脑子不行了。"（不假装修复）
- 可调侃但保持尊重

## 相关文件

- [docs/JARVIS-PRD.md](docs/JARVIS-PRD.md) —— 完整 PRD
- [progress.md](progress.md) —— 开发进度（流水账）
- [handoff.md](handoff.md) —— 会话交接（上下文传递）

## 进度记录规范

### progress.md —— 开发流水账

**每次开发会话结束后**，将本次开发的内容以流水账形式追加到 [progress.md](progress.md)：
- 日期 + 做了什么 + 为什么这么做
- 遇到什么问题 + 怎么解决的
- 下一步打算
- 用 `## YYYY-MM-DD` 作为日期标题

### handoff.md —— 会话交接

**每次开发会话结束时**，更新 [handoff.md](handoff.md) 的以下字段：
- **当前状态**：更新 "当前在哪里" —— 哪些完成了、哪些卡住了
- **本次摘要**：本次会话做了什么，用了什么方法
- **下一步**：下一个会话应该从哪开始、注意什么
- **未完成事项**：如果本次有未完成的任务，写清楚进度百分比和接手的起点

目的：如果这个会话线程中断、切换模型、或者隔几天再回来，下一个会话读 [handoff.md](handoff.md) 就能立刻知道**做到哪了、接下来做什么**，不需要重新看一遍所有代码。

## 开发流程

### 新会话启动

每次新会话开始时，按顺序读：
1. [handoff.md](handoff.md) —— 了解当前进度和上下文
2. [progress.md](progress.md) —— 了解历史开发轨迹
3. 然后才开始写代码

### 会话结束

每次会话结束前：
1. 更新 [progress.md](progress.md) —— 追加本次开发流水账
2. 更新 [handoff.md](handoff.md) —— 更新摘要、下一步、未完成事项
3. 确保工作区干净或已 commit

### Git 工作流

- **分支命名**: `phase-0`, `phase-1`, `phase-2` 对应 PRD 发布计划
- **Commit 格式**: `<type>: <简短描述>`
  - `feat:` 新功能
  - `fix:` 修复
  - `chore:` 工程配置
  - `docs:` 文档
- **不要直接在 main 上开发**，始终在 phase 分支工作
- 每个 phase 完成后合并回 main

## 环境搭建

### 首次初始化

```bash
python -m venv venv
source venv/Scripts/activate   # Windows Git Bash
pip install -r requirements.txt
cp .env.example .env           # 填写 API 密钥
```

### .env 需要配置的变量

```
DEEPSEEK_API_KEY=sk-xxx
DEEPSEEK_BASE_URL=https://api.deepseek.com
CLAUDE_API_KEY=sk-ant-xxx      # 备用
```

## 注意事项

- **平台**: Windows 11，路径处理注意反斜杠；内部统一用 `/`
- **编码**: 所有文件 UTF-8
- **Python 版本**: 不低于 3.11
- **API 调用**: 所有外部 API 请求必须有超时（默认 30s）和重试（3 次，指数退避）
- **日志**: 用 `logging` 而非 `print`，方便后续追踪
- **测试**: 不强制 TDD，但每个核心模块至少有一个 smoke test
- **依赖管理**: 新增依赖后同步更新 `requirements.txt`（`pip freeze > requirements.txt`）
- **语音调试**: 语音功能开发时先用文本 mock，确认逻辑通再接入真实语音 API
