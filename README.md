# yuanbao-chat

OpenClaw skill for chatting with Tencent Yuanbao AI (元宝).

一个用于与腾讯元宝 AI 对话的 OpenClaw 技能。

## 特性

- 🤖 自动化浏览器与元宝对话
- 💬 支持多轮对话
- 🔄 复用浏览器会话
- 📝 简洁的对话格式输出

## 安装

将此 skill 复制到你的 OpenClaw workspace：

```bash
# 方法1: 直接复制
cp -r . ~/.openclaw/workspace/skills/yuanbao-chat/

# 方法2: 使用 git clone
cd ~/.openclaw/workspace/skills/
git clone https://github.com/YOUR_USERNAME/yuanbao-chat.git
```

## 使用方法

在你的 OpenClaw 对话中说：

```
和元宝聊聊今天天气怎么样
```

或者：

```
用元宝问一下如何学习 Python
```

## 前置要求

- OpenClaw Gateway 运行中
- 浏览器工具已启用（`browser.enabled: true`）
- 已登录元宝账号（首次使用需要扫码）

## 技术原理

此技能使用 OpenClaw 的 `browser` 工具自动化操作：

1. 打开 `yuanbao.tencent.com/chat/`
2. 通过 Playwright CDP 协议控制浏览器
3. 获取页面快照定位输入框
4. 发送消息并等待回复

## 文件结构

```
yuanbao-chat/
├── SKILL.md          # 技能定义文件
├── README.md         # 说明文档
└── LICENSE           # MIT 许可证
```

## 自定义

你可以扩展这个技能：

- 添加 `prompts/` 目录存放预设提示词模板
- 添加 `scripts/` 目录存放辅助脚本
- 在 `SKILL.md` 中添加更多工作流程

## 许可证

MIT License