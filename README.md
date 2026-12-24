# gemini-batch

一个给 AI 智能体用的技能：把批量机械活交给 Gemini API，把高质量判断活留给主智能体。

An agent skill that delegates batch work to the Gemini API while keeping high-judgment work with the main agent.

## 解决什么问题 / Why

主智能体额度贵、上下文贵。批量初稿、改写、翻译、生图、配音、转录、摘要这类量大重复的活，交给 Gemini 更便宜。但选题、核信源、审稿、发布决策这类决定成败的活不能外包。这个技能把分工、模型选择、省钱手法和失败处理写成可执行规范。

Main-agent quota and context are expensive. Batch drafting, rewriting, translation, image generation, TTS, transcription and summarization are cheaper on Gemini. Topic selection, source verification, review and publishing decisions decide outcomes and stay with the main agent. This skill turns that division of labor, model selection, cost controls and failure handling into executable rules.

## 核心规则 / Core rules

- Gemini 只做批量机械活，产出必须过主智能体质检才能发布
- Gemini 返回 503 过载：整批停，不重试、不换模型硬撑
- 付费生成先算成本、先确认
- API Key 只走安全存储，不进文件、环境变量和聊天

- Gemini handles batch work only; output passes main-agent review before publishing
- On Gemini 503 overload: stop the whole batch, no retries, no model switching
- Estimate cost and confirm before any paid generation
- API keys live in secure storage only, never in files, env vars or chat

## 安装 / Install

把 `skills/gemini-batch/` 放进你的智能体技能目录，或用 skills CLI：

Copy `skills/gemini-batch/` into your agent skills directory, or use the skills CLI:

```sh
npx skills add xiahway9-ctrl/gemini-batch-skill
```

## 来源 / Sources

基于 Google 官方 gemini-skills 与 gemini-api-cli 的公开文档整理改造，模型名与价格以官方文档为准，调用前请复核。

Adapted from Google's official gemini-skills and gemini-api-cli documentation. Model names and pricing change; verify against official docs before calling.

## License

MIT
