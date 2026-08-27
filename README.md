# 🎌 Bangumi Wiki 编辑助手

> Bangumi Wiki 专业编辑技能，支持 Claude、GitHub Copilot、DeepSeek Harness 等 AI Agent。

🌐 [English](README_EN.md) | 简体中文

## ✨ 功能特性

| 功能 | 说明 |
|------|------|
| 收录范围 | 完整的 Bangumi 收录规则（动画/书籍/音乐/游戏/三次元） |
| 编辑规范 | Infobox 模板、关联规则、外链规范、公共标签 |
| 操作指南 | 维基人和非维基人的编辑流程、超合金组件使用 |
| 踩坑指南 | 常见错误、已知 Bug、敏感词处理 |

**支持的条目类型：** 动画 · 书籍 · 音乐 · 游戏 · 三次元

## 🚀 安装

复制下面的命令，粘贴给你的 AI Agent 即可自动安装：

```
请帮我安装 bangumi-wiki 技能：
git clone https://github.com/roxyyn0304/bangumi-wiki.git 到你的 skills 目录
```

| Agent | 安装路径 |
|-------|----------|
| Claude Code | `~/.claude/skills/bangumi-wiki` |
| GitHub Copilot | `.github/skills/bangumi-wiki` |
| DeepSeek Harness | `~/.dsh/skills/bangumi-wiki` |

## 📖 使用

安装后直接说：

```
帮我编辑 Bangumi 条目
```

或

```
帮我新建一个 Bangumi 条目
```

## 📁 文件结构

```
├── SKILL.md              # 主技能文件（收录规则+编辑规范+操作指南）
└── README.md             # 项目说明
```

## 📚 信息来源

本技能的内容来自以下 Bangumi 官方和社区资源：

### 🏛️ 官方规则
- [收录范围V2](https://bgm.tv/group/topic/312100) - 管理员 Sai 发布
- [维基人自助申请](https://bgm.tv/group/topic/359669) - 管理员 Sai 发布
- [BBCode 标签指南](https://bgm.tv/help/bbcode) - 官方语法说明
- [非维基人修改条目功能](https://bgm.tv/group/topic/403865) - 官方新功能
- [番組WIKI計画小组主页](https://bgm.tv/group/wiki) - 所有资源总入口

### 👥 社区约定
- [常见编辑错误/注意事项汇总](https://bgm.tv/group/topic/402872) - mizudiwood 维护
- [书籍专区](https://bgm.tv/group/topic/406949) - mizudiwood 维护
- [非官方编辑参考手册](https://bgm.tv/group/topic/360671) - 社区整理
- [维基协力楼](https://bgm.tv/group/topic/454415) - 社区协作
- [WIKI 相关讨论索引](https://bgm.tv/group/topic/15693) - 社区讨论

## 🔧 自定义

- **添加规则：** 编辑 `SKILL.md` 中对应章节
- **添加模板：** 在 Infobox 模板章节添加新的模板类型
- **报告问题：** 在 [Issues](../../issues) 中反馈

## 📄 License

[MIT](LICENSE)

---

Made with ❤️ by [米萌 (MiMeng)](https://github.com/roxyyn0304)
