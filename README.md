# 🌟 TreeHoleApp — 公益 AI 树洞 + 心理医生

> **ModelScope 创空间体验链接**: [温暖心语](https://modelscope.cn/studios/ABC134/treehole)

本项目是一款基于 **Multi-Modal AI** 与 **Gradio 4** 开发的全栈心理支持应用。它集成了情绪分析、异步记忆系统与危机干预机制，旨在为用户提供一个零门槛、隐私安全的"温暖客厅"式倾诉空间。

---

## 🚀 核心技术亮点 (Technical Highlights)

- **三级级联情感分析引擎**: 结合正则表达式提取内联标签、关键词匹配及 LLM 深度分析，将情绪量化为 Valence-Arousal (VA) 模型并进行实时轨迹可视化。
- **非阻塞异步记忆系统**: 采用 `ThreadPoolExecutor` 实现后台记忆摘要生成，支持长对话历史压缩与上下文保持，确保响应延迟不随对话轮数增加。
- **两级危机信号干预**: 内置高危/中危关键词扫描机制，在检测到风险信号时自动触发心理援助热线推送，筑牢 AI 伦理安全底线。
- **人群自适应 Prompt 工程**: 针对青少年、职场人、中老年及通用人群定制差异化共情策略，通过动态 System Prompt 实现个性化支持。

---

## 🛠️ 系统架构 (Architecture)

项目采用单文件全栈架构，后端深度集成阿里云 **DashScope (Qwen-turbo)**。

```mermaid
graph TD
    subgraph Frontend_UI[表现层 - Gradio 4]
        UI[温暖客厅风格 UI] --> CSS[自定义 CSS/JS 动效]
    end

    subgraph Logic_Layer[业务逻辑层 - Python]
        EA[情感分析引擎] --> VA[VA 模型量化]
        Mem[异步记忆系统] --> Thread[ThreadPoolExecutor]
        Crisis[危机检测] --> Guard[安全防护体系]
    end

    subgraph Model_Provider[模型层 - DashScope]
        Qwen[Qwen-turbo LLM]
        TTS[Sambert 语音合成]
    end

    UI --> Logic_Layer
    Logic_Layer --> Model_Provider
```

---

## 🌿 功能模块 (Modules)

### 🛋️ 随便聊聊
支持四种人群模式，提供实时情感分析时间线与可选 TTS 语音回复。

### 📮 寄给风 (匿名树洞)
模拟手写信纸交互，配合火漆印封信动画，提供仪式感的情绪出口。

### 🌿 心灵补给站

**白噪音混音器**: 5 声道独立控制的自然环境音（篝火、雨声、森林、海浪、溪流）。

**呼吸引导**: 支持箱式呼吸（4-4-4-4）与 4-7-8 深度入眠模式。

**正念冥想**: AI 实时生成引导词并配合语音朗读。

---

## 💻 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/你的用户名/TreeHoleApp.git
cd TreeHoleApp

# 2. 安装依赖
pip install -r requirements.txt

# 3. 配置 API Key
export DASHSCOPE_API_KEY="你的密钥"

# 4. 运行
python app.py
```

浏览器打开 `http://127.0.0.1:7860` 即可使用。

---

## 📋 环境要求

- **Python**: 3.10+ (推荐 3.10.x 或 3.11.x，避免使用 3.14 等过新版本)
- **FFmpeg**: 系统级安装并加入 PATH
- **DashScope API Key**: 前往 [DashScope 控制台](https://dashscope.console.aliyun.com/apiKey) 免费获取

---

## 📦 项目结构

```
TreeHoleApp/
├── app.py                 # 主程序（UI + 后端逻辑，单文件全栈）
├── requirements.txt       # Python 依赖（严格锁定版本）
├── .gitignore            # Git 忽略配置
├── assets/               # 白噪音音频文件
│   ├── fire.mp3          # 篝火
│   ├── rain.mp3          # 雨声
│   ├── forest.mp3        # 森林
│   ├── wave.mp3          # 海浪
│   └── stream.mp3        # 溪流
└── README.md
```

---

## 🔧 技术栈

| 组件 | 版本 | 用途 |
|---|---|---|
| Gradio | 4.44.1 | 前端框架 |
| DashScope | 1.20.0 | AI 对话 / 情感分析 / 冥想生成 |
| python-dotenv | 1.0.1 | 环境变量管理 |
| FFmpy | 0.3.2 | 音频处理封装 |
| FastAPI | 0.112.2 | 后端服务（Gradio 底层依赖） |
| Starlette | 0.37.2 | ASGI 框架 |
| Pydantic | 2.9.2 | 数据校验 |

> 版本严格锁定，请勿随意升级，避免底层兼容性问题。

---

## 🔐 安全与隐私

- **零数据存储**: 所有对话记录仅保留在当前浏览器会话中，关闭页面即消失。
- **API Key 保护**: 使用环境变量管理密钥，代码中通过 `os.getenv()` 获取，避免硬编码泄露。
- **危机干预机制**: 自动检测高危关键词并推送心理援助热线，筑牢伦理安全底线。

---

## 🚀 部署到 ModelScope 创空间

1. 登录 [ModelScope 创空间](https://modelscope.cn/studios)
2. 创建新空间，选择 Gradio 应用类型
3. 在"设置"中添加环境变量 `DASHSCOPE_API_KEY`
4. 上传项目文件或关联 GitHub 仓库实现自动同步

---

## 📜 开源协议与免责声明

本项目采用 MIT 协议开源，为公益性质，不收集任何个人隐私数据。

**重要提示**: 本应用不能替代专业心理咨询或医疗服务。如果您正在经历严重的心理困扰，请拨打 24 小时心理援助热线：

- 全国热线：**400-161-9995**
- 生命热线：**400-821-1215**
- 北京危机干预：**010-82951332**

---

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！在提交代码前，请确保：

1. 代码通过基本测试
2. 遵循项目现有的代码风格
3. 更新相关文档

---

## 📧 联系方式

如有问题或建议，欢迎通过 GitHub Issues 联系。

---

**Made with ❤️ for mental health support**
