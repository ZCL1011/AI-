# AI 智能会议助手

上传录音/视频自动转文字，AI 生成结构化会议纪要。

## 项目背景

会议结束后，整理纪要是最耗时的工作之一——回听录音、提取要点、梳理待办事项。本项目将语音识别（Whisper）与大语言模型（DeepSeek）结合，实现"上传录音 → 自动转文字 → AI 生成结构化纪要"的完整流程，大幅提升会议效率。

## 技术栈

| 层级 | 技术 |
|------|------|
| 后端框架 | FastAPI |
| 语音识别 | faster-whisper（Systran/faster-whisper-base） |
| 音频处理 | ffmpeg（转码为 16kHz 单声道 WAV） |
| 纪要生成 | DeepSeek API（deepseek-chat），JSON 结构化输出 |
| 前端 | 原生 HTML/CSS/JS（手写，无框架） |
| 模型下载 | HuggingFace Hub（国内镜像 hf-mirror.com） |
| 推理设备 | CPU（int8 量化） |

## 项目结构

```
meeting-assistant/
├── main.py             # FastAPI 应用（路由 + Whisper 加载 + 纪要生成）
├── run.bat             # 一键启动脚本（Windows）
├── static/
│   └── index.html      # 前端页面（上传、转写、模板选择、纪要展示）
└── README.md
```

## 如何运行

### 1. 环境准备

```bash
pip install fastapi uvicorn faster-whisper openai python-dotenv huggingface-hub imageio-ffmpeg
```

### 2. 配置 API Key

```bash
# 设置环境变量
set DEEPSEEK_API_KEY=sk-xxxxxxxx   # Windows
# export DEEPSEEK_API_KEY=sk-xxxxxxxx  # Mac/Linux
```

### 3. 启动应用

```bash
python main.py
# 或双击 run.bat（Windows）
```

首次运行会自动下载 Whisper 模型（base 版本，~150MB），从 hf-mirror.com 国内镜像下载。浏览器访问 `http://localhost:8001`。

### 4. 使用流程

1. **上传文件**：点击上传区域或拖拽音频/视频文件（支持 MP3/WAV/M4A/MP4 等 12 种格式，最大 200MB）
2. **等待转写**：Whisper 自动将语音转为文字，结果回填到文本框中
3. **选择模板**：通用会议 / 每日站会 / 项目复盘 / 客户沟通 / 头脑风暴
4. **填入 API Key** 并点击「生成会议纪要」
5. **查看结果**：会议标题、概要、核心要点、待办事项（含负责人/截止时间）、决策
6. **导出**：复制 Markdown / 下载 .md 文件 / 复制纯文本

## API 文档

### POST /api/transcribe

上传音视频文件并转写为文字。

**请求：** multipart/form-data

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| file | file | 是 | 音视频文件，支持以下格式 |

**支持格式：** MP3, WAV, M4A, OGG, FLAC, AAC, MP4, AVI, MOV, MKV, WEBM, WMA, WMV

**文件大小限制：** 200MB

**响应示例：**

```json
{
  "text": "今天我们讨论了下个季度的产品规划。首先由张三介绍了用户调研的结果..."
}
```

**错误响应：**

```json
{
  "error": "不支持的文件格式：.exe。支持：.mp3, .wav, ..."
}
```

---

### POST /api/summarize

根据会议记录文本生成结构化纪要。

**请求体 (JSON)：**

| 参数 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| content | string | 是 | - | 会议记录文本 |
| api_key | string | 是 | - | DeepSeek API Key |
| template | string | 否 | "" | 会议模板：standup/review/client/brainstorm |

**请求示例：**

```json
{
  "content": "今天我们讨论了下个季度的产品规划...",
  "api_key": "sk-xxxxxxxx",
  "template": "standup"
}
```

**响应示例：**

```json
{
  "title": "Q2产品规划讨论会",
  "summary": "本次会议讨论了下季度产品路线图，确定了三个核心功能方向，明确了各团队分工和时间节点。",
  "key_points": [
    "用户调研显示搜索功能是最急需改进的方向",
    "移动端适配需在5月底前完成",
    "AI 推荐功能被列为差异化竞争点"
  ],
  "action_items": [
    {
      "task": "完成搜索功能PRD",
      "assignee": "张三",
      "deadline": "下周三"
    },
    {
      "task": "移动端适配技术方案评审",
      "assignee": "李四",
      "deadline": "本周五"
    }
  ],
  "decisions": [
    "Q2 优先级：搜索 > 移动端 > 推荐功能",
    "预算审批下周一前完成"
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| title | string | 自动生成的会议标题（15字以内） |
| summary | string | 2-3 句话概括会议主要内容 |
| key_points | string[] | 核心讨论要点，至少 3 条 |
| action_items | object[] | 待办事项列表 |
| action_items[].task | string | 具体任务描述 |
| action_items[].assignee | string | 负责人（如原文无则为"待定"） |
| action_items[].deadline | string | 截止时间（如原文无则为"待定"） |
| decisions | string[] | 明确的会议决策 |

## 会议模板说明

| 模板 | 适用场景 | Prompt 侧重点 |
|------|----------|--------------|
| 通用会议 | 默认 | 全面提取 |
| 每日站会 (standup) | 敏捷开发团队 | 关注进展、计划、阻碍 |
| 项目复盘 (review) | 项目结束复盘 | 关注成果、问题、经验教训 |
| 客户沟通 (client) | 客户需求沟通 | 关注需求、反馈、待解决问题 |
| 头脑风暴 (brainstorm) | 创意讨论 | 关注创意、方向、可行性 |

## 技术细节

- **Whisper 模型**：使用 base 版本（更快，适合 CPU），int8 量化推理，中文优先检测
- **音频预处理**：所有音视频文件先通过 ffmpeg 转为 16kHz 单声道 WAV，再输入 Whisper
- **结构化输出**：使用 System Prompt 约束 DeepSeek 输出严格 JSON 格式，前端解析后分段展示
- **拖拽上传**：前端支持点击上传和拖拽上传两种方式

## 注意事项

- 首次运行自动下载 Whisper 模型（~150MB），从 hf-mirror.com 国内镜像
- 大型音视频文件（>100MB）转写可能需要几分钟
- 转写质量受音频清晰度影响，建议使用清晰的录音
