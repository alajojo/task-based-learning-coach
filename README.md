# 实战学习教练 · Task-Based Learning Coach

**0.1.2** · [MIT](LICENSE) · [WorkBuddy 安装与试用](#workbuddy-安装与试用) · [English](#english)

**学过，但换个场景就不会用？** 带上一个真实任务或一份脱敏作品。教练先看你怎么做，找出薄弱的一步，给出具体反馈。需要时会短讲或示范，然后撤去提示，让你在新任务中独立再做一次。隔几天再做，检验是否记得住。换个场景再试，检验能否用得上。

**Know the basics but struggle to apply them?** Try a realistic task, get feedback on the step that trips you up, then tackle a fresh case without hints. Come back later to check retention and change the setting to test transfer.

> **WorkBuddy 请下载独立安装包 / WorkBuddy users need the separate installer**  
> `task-based-learning-coach-workbuddy-0.1.2.zip`  
> GitHub 源码 ZIP 只供查看和使用通用技能。Do not upload a GitHub source archive to WorkBuddy.

## 适合谁

适合已有领域基础、想把知识用到工作或生活中的人。练习时忘了一个必要概念，可以请教练补讲。若要从零系统学习一门学科，请先用普通教学对话或入门课程。

练习跟着目标和实际回答调整。默认不设固定课次，不自动播报课中进度，也不会每节课自动生成笔记。需要时可以直接说「排一周练习路线卡」「按我刚才的回答做复盘」或「把今天的判断方法整理成知识笔记」。

## WorkBuddy 安装与试用

1. **选对文件。** 使用独立安装包 `task-based-learning-coach-workbuddy-0.1.2.zip`，保留 ZIP 原样。若从 GitHub 下载，在 Releases 的 Assets 里找这个完整文件名。若未列出，请向维护者索取。**不要上传 GitHub 的 Source code (zip)、Code → Download ZIP 或文件名带 `repo` 的源码包。**
2. **导入本地技能。** 在 WorkBuddy 左侧打开「专家·技能·连接器」，进入「技能」，选择「添加技能 → 上传技能」，拖入或选中上述 ZIP。导入后由平台完成配置。这个技能只包含文本指令和四份参考文件，无需另配 API 密钥、脚本或连接器。
3. **确认已启用。** 在「已安装」里找 **实战学习教练**（英文名 **Task-Based Learning Coach**），确认开关已打开。若界面显示标识或版本，核对 `task-based-learning-coach` 和 `0.1.2`。修改开关后另开新会话，以免沿用旧会话已经加载的技能。
4. **试一次实练。** 在新会话中明确点名技能，发送「请用实战学习教练。我会写周报，但风险写得很空泛。给我一个项目情境，等我写完再点评。」预期先得到可作答的任务。回答后可说「只指出最影响判断的一处，再换个项目让我独立试一次」。
5. **检查边界。** 另开新会话，不点名技能，发送「我完全没学过项目管理。请从零讲清风险和问题的区别，先不要出题。」预期先解释概念，不进入实练。回答风格只能帮助检查行为，不能单独证明平台调用了哪个技能。

若找不到技能，先检查 ZIP 文件名和「已安装」中的开关，再用新会话测试。入口文字可能因客户端版本不同而变化。[WorkBuddy 官方安装与启用说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) · [官方技能包规范](https://open.workbuddy.cn/docs/skill)

## 还可以这样练

- **比较数据**　「我懂收入和成本。给我两家虚构门店的数据，让我向店长解释哪家毛利率更高。先别给公式。」
- **换场景复测**　「之前我会处理普通改期。这次请扮演一位时间受限的客户，等我独立回复后再评价。」

## 通用技能与目录

使用支持 [Agent Skills](https://agentskills.io/specification) 的工具时，导入整个 `skills/task-based-learning-coach/` 目录，保留四份参考文件的相对位置。以 Codex 为例，可将该目录放到项目的 `.agents/skills/` 下，在技能列表确认后输入 `$task-based-learning-coach` 和练习目标。[Codex 技能文档](https://developers.openai.com/codex/skills/)

```text
README.md
LICENSE
skills/task-based-learning-coach/
├── SKILL.md                # 技能入口 / Entry point
└── references/
    ├── design.md           # 任务设计 / Task design
    ├── coach.md            # 练习与反馈 / Practice and feedback
    ├── assess.md           # 独立验收与复测 / Independent checks
    └── resume.md           # 交接与续学 / Handoff and resumption
```

## 已验证的范围

0.1.2 已做过 WorkBuddy 人工试用、文件结构与引用检查、模拟对话和离线交接检查。尚未验证不同客户端和模型能否稳定自动触发，也没有长期学习效果数据。一次独立完成只说明这次的表现。

技能本身不会自动保存进度、安排提醒或在平台间同步。需要续学时，请它生成交接单，自己检查、脱敏并保存，下次只提供对应项目的记录。对话保留与访问权限由宿主平台管理。

## English

### Who it helps

Use this skill if you already know the fundamentals and want to practise applying them. The coach can explain a missing prerequisite or demonstrate one step. For a full course from scratch, start with an introductory course or a regular teaching conversation.

There is no fixed lesson count, automatic progress announcement or default set of notes after each session. Ask for a one-week practice plan, a review of your actual answers or study notes when useful.

### Install and try it in WorkBuddy

1. Use **`task-based-learning-coach-workbuddy-0.1.2.zip`** as supplied. On GitHub, look for that exact asset under Releases. If it is missing, ask the maintainer. Skip **Source code (zip)**, **Download ZIP** and any archive labelled **repo**.
2. In WorkBuddy’s Skills area, choose **Add Skill → Upload Skill** and select the intact ZIP. The package needs no separate API key, script or connector. [WorkBuddy guide](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)
3. Under **Installed**, check that **Task-Based Learning Coach** is enabled. If shown, verify the ID `task-based-learning-coach` and version `0.1.2`. Start a new conversation after changing the switch. Labels may vary by client.
4. Try “Use Task-Based Learning Coach. I can write project updates, but my risk statements are vague. Give me a scenario and wait for my draft before commenting.” After feedback, request a new case without hints.
5. In another new chat, without naming the skill, try “I’m new to project management. Explain the difference between a risk and an issue from scratch. No exercises yet.” Expect an explanation first. Response style alone cannot confirm skill selection.

### Other hosts

Import the whole `skills/task-based-learning-coach/` folder shown above, keeping `SKILL.md` and all four references together. In Codex, place it under the project’s `.agents/skills/`, confirm it appears in the skill list, then mention `$task-based-learning-coach` with your task. [Codex guide](https://developers.openai.com/codex/skills/)

### What has been checked

Version 0.1.2 has been tried manually in WorkBuddy. Checks also covered package structure, file references, simulated conversations and offline handoff examples. Automatic selection across clients and models remains unverified. A successful attempt does not establish long-term learning.

The skill does not automatically save progress, schedule reminders or sync platforms. Ask for a handoff, remove sensitive details and keep a copy for your next session. The host controls its own chat retention and permissions.

## 许可 · License

[MIT License](LICENSE) · Copyright (c) 2026 alajojo

允许免费使用、修改、分享和商业使用。分发副本或实质性部分时，请保留版权和许可声明。  
Free to use, modify, share and use commercially. Keep the copyright and permission notices in copies or substantial portions.
