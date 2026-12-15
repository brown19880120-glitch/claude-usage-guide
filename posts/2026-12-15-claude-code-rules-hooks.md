# 规则写进 CLAUDE.md 还是被忽略？别加粗了，把它搬对地方

> 每日一条 · 2026-12-15
> 选题参考：最近海外开发者社区吵得很热的一件事，就是“规则明明写进 CLAUDE.md 和技能文件了，Claude 还是照样犯”。这篇不站队，只讲新手能直接照做的处理办法：先分清这条规则该放在哪。

很多人遇到 Claude 不守规矩，第一反应是把那句话改得更凶：加粗、加“必须”、加三个感叹号。

说实话，这招用处不大。原因很简单：CLAUDE.md 里的话，是写给模型看的“建议”，模型每次都会自己判断这条建议适不适用于当前情况。官方文档说得很直白——它不是强制配置。写得再凶，也还是建议。

真正管用的做法，是先给每条规则分个类，再搬到对应的地方去。

## 先问 4 个问题，规则该放哪一目了然

**问题 1：这条规则能不能有例外？**

不能有例外的，比如“不许读 .env”“不许改 migrations 目录”“改完必须跑格式化”，就不要只写在 CLAUDE.md 里。这类规则要交给 Claude Code 本身去强制执行，靠的是钩子（hooks）和权限的拒绝规则（deny）。它们不看模型的心情，每次都执行。

能有例外的，比如“优先用具名导出”“变量名尽量写全”，就老老实实留在 CLAUDE.md 里。模型能结合眼前的代码判断，比死规则更聪明。

**问题 2：这条规则是每个任务都用得上吗？**

CLAUDE.md 每次开会话都会被完整读一遍，里面的每一行都在占用注意力。只在某类任务才用得上的长流程（比如发布检查清单、写周报的格式），搬到技能（skill）里更合适：平时只占一小段说明，用到时才加载全文。

只对某个目录有效的规则，可以放进 `.claude/rules/` 并写上路径范围，Claude 动到那个目录的文件时才加载。

**问题 3：这条规则，Claude 自己看代码能不能看出来？**

能看出来的就删掉。文件结构、用的什么框架、测试怎么跑，这些它自己翻一遍就知道，写进 CLAUDE.md 纯属占地方。官方建议单个 CLAUDE.md 控制在 200 行以内，太长了重要规则反而容易被淹没、被忽略。

**问题 4：这条规则是不是已经和别的规则打架了？**

全局一份、项目一份、本地又一份，几处说法不一致时，Claude 可能随便挑一条执行，看起来就像“不听话”。这时候先别加新规则，先清理旧的。

## 照做：3 个能直接抄的例子

**例子 1：不许读敏感文件，用拒绝规则**

在项目的 `.claude/settings.json` 里加：

```json
{
  "permissions": {
    "deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
  }
}
```

拒绝规则在所有权限模式下都生效。加完可以验证一下：让 Claude 打开 .env，它应该被直接拦下。注意它拦的是工具调用，你自己写的脚本去读这个文件，它管不着。

**例子 2：改完自动格式化，用钩子**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\"" }
        ]
      }
    ]
  }
}
```

这样每次编辑或写入文件后，格式化命令自动跑，不依赖 Claude 记不记得。用 `/hooks` 可以查看当前生效的钩子。把 `npx prettier` 换成你项目自己的格式化命令即可。

**例子 3：偶尔才用的流程，做成技能**

把“发布前检查”这类多步骤流程写成 `.claude/skills/` 下一个带 `SKILL.md` 的文件夹，平时不占上下文，需要时用 `/技能名` 调用，或者让 Claude 按任务自动匹配。

## 一个提醒：别把所有规则都上“硬手段”

钩子和拒绝规则每一条都要维护，偶尔还会误拦。官方的建议是让强制执行的集合保持小而精：如果攒到几十条，大部分其实只是偏好，交回给模型判断就好。

判断标准就一句话：**“几乎每次都遵守”够不够？** 够，就写建议；不够，必须每次都做到，就上钩子或拒绝规则。

## 今天就能照做的清单

- [ ] 打开你的 CLAUDE.md，把每条规则过一遍上面 4 个问题
- [ ] 挑出 1 条“绝对不能违反”的，改成拒绝规则或钩子，并实际验证它能拦住
- [ ] 把只在某类任务用到的长流程搬到技能里，CLAUDE.md 尽量压到 200 行以内
- [ ] 输入 `/context all` 确认 CLAUDE.md 确实被加载了
- [ ] 输入 `/doctor prompt-audit`，让它帮你查过时或互相矛盾的指令

## 参考来源

- [Claude Code 官方文档：Best practices for Claude Code](https://code.claude.com/docs/en/best-practices.md)
- [Why Claude Code Ignores Your Skills and CLAUDE.md (and How to Actually Fix It)](https://dev.to/alanwest/why-claude-code-ignores-your-skills-and-claudemd-and-how-to-actually-fix-it-2073)
- [Claude Code hooks vs skills vs subagents (and where MCP fits)](https://learnwithshobhan.com/blog/claude-code-hooks-vs-skills-vs-subagents)

本文为原创整理，选题来自公开社区讨论，事实以官方文档为准，内容经重新组织，不复制原文。功能更新较快，如与你的版本界面不一致，以官方文档为准。

---

一对一使用指导咨询：微信 m510537938（备注“Claude 咨询”）
只做使用指导，不卖账号，不代过验证，不提供代充服务。
