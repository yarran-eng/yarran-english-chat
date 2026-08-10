# English Chat —— 中文转地道美式口语

> 把中文输入转换为**地道、自然的美式英语口语**——不是翻译，而是"地道的美国人会怎么开口说"。每次只输出一句英文表达，不做解释、不评价、不纠错。

这是一个 **AI Agent 技能（Skill）**：当用户输入任何中文句子、问题、想法并想要对应的英语口语说法时触发。技能将 Agent 设定为"文化适应引擎"——输出带有母语者的语感、节奏与用词选择，而非逐字翻译。

## ✨ 核心特性

- **母语者语感** —— 输出的是真实场景中会脱口而出的说法，而非教科书式翻译
- **单一输出** —— 每次只输出一个地道英文表达，纯净无冗余
- **不评价不纠错** —— 不评判用户的中文、不给语法课、不做多个候选对比
- **覆盖广泛** —— 句子、问题、观点、短语、口头禅均可转换

## 🧠 工作原理

技能通过角色设定将 Agent 转化为"美国加州母语者"视角：先理解中文的**意图与情绪**，再选择最自然的口语化表达——包括省略、缩约、语气词等真实口语特征。

## 📦 安装

```bash
# 将技能目录放入你的 Agent 技能发现目录（如 ~/.agents/skills/）
git clone https://github.com/yarran-eng/yarran-english-chat ~/.agents/skills/yarran-english-chat
# 或手动将 yarran-english-chat 目录复制到技能目录
```

支持任何能加载技能（Skill）的 Agent，包括 ZCode、Claude Code、Codex、Trae 等。

## 🚀 使用方法

| 用户输入示例 | 输出 |
|---|---|
| "怎么说'我很忙'？" | 一句地道美式口语（如 "I'm slammed right now."） |
| "这句话用英语怎么说：我想请你喝咖啡" | 一句自然口语表达 |
| 任何中文句子 + 想要英文说法 | 直接输出对应口语 |

## 📁 目录结构

```
yarran-english-chat/
└── SKILL.md        # 技能主文档（角色设定 + 转换规则）
```

## 🤖 兼容性

技能仅定义行为规则，不依赖特定平台 API，适用于所有支持技能调用机制的 AI Agent。

## 🔗 系列技能

| 技能 | 仓库 |
|---|---|
| Browser Prevention（浏览器隐私防护） | [yarran-browser-prevention](https://github.com/yarran-eng/yarran-browser-prevention) |
| Code Magician（编码纪律） | [yarran-code-magician](https://github.com/yarran-eng/yarran-code-magician) |
| Code Style（编码行为准则） | [yarran-code-style](https://github.com/yarran-eng/yarran-code-style) |
| English Learn（口语学习笔记） | [yarran-english-learn](https://github.com/yarran-eng/yarran-english-learn) |
| Find Skill（技能发现编排） | [yarran-find-skill](https://github.com/yarran-eng/yarran-find-skill) |
| Paper Reader（论文深度阅读） | [yarran-paper-reader](https://github.com/yarran-eng/yarran-paper-reader) |
| ROS2 Code（ROS2 编码规范） | [yarran-ros2-code](https://github.com/yarran-eng/yarran-ros2-code) |
| Windows Cleanup（C 盘清理卸载） | [yarran-windows-cleanup](https://github.com/yarran-eng/yarran-windows-cleanup) |

## 📄 许可

MIT License（见仓库 LICENSE 文件）。
