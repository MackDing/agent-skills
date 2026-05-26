# Agent Skills 中文版

> 本仓库是 `agent-skills` 的中文入口与双语说明。英文原文会继续保留在 [README.md](README.md) 中，技能源码、CLI、MCP 和安全校验逻辑不做语义改写。

## 项目简介

Agent Skills 是一个面向专业 AI 编码代理的安全技能注册表和工具链。它把可复用的工作流、提示词规范、参考资料和模板打包成标准化的 `SKILL.md`，让 Claude Code、Cursor、Codex、Gemini CLI、Windsurf、OpenCode 等代理按需加载能力。

这个中文版本的目标是：

- 让中文用户更容易理解技能仓库的定位、安装方式和安全边界。
- 保留英文原文，避免破坏上游术语、命令、包名、API 名称和安全声明。
- 在中文说明中同步强调安全审查、渐进式披露和最小权限使用。

## 什么是 Skills

Skills 是给 AI 代理使用的能力包。一个技能通常包含：

- `SKILL.md`：主说明文件，描述什么时候使用、如何使用、注意事项。
- `references/`：按需加载的参考资料。
- `templates/`：可复用模板。
- 脚本、示例或配置文件：用于自动化安装、验证或生成内容。

典型目录结构：

```text
packages/skills-catalog/skills/
  (category-name)/
    skill/
      SKILL.md
      templates/
      references/
```

## 安全与信任

本仓库把安全作为核心目标。相比开放市场中未经审查的技能集合，`agent-skills` 强调：

- 源码开放，不发布二进制能力包。
- CI/CD 中进行静态分析和安全扫描。
- 通过 lockfile、内容哈希和审计日志提高供应链可追踪性。
- CLI 在安装时使用路径隔离、符号链接防护和原子写入。
- 技能发布前会经过人工整理和安全扫描。

完整威胁模型和漏洞上报方式见英文原文：[SECURITY.md](SECURITY.md)。

## 快速开始

在项目中安装并选择技能：

```bash
npx @tech-leads-club/agent-skills
```

向导会引导你完成：

1. 选择操作：安装技能或更新已安装技能。
2. 浏览和筛选技能：按分类或关键词搜索。
3. 选择目标代理：例如 Cursor、Claude Code、Codex 等。
4. 选择安装方式：复制或符号链接。
5. 选择安装范围：全局用户目录或当前项目。

常用命令：

```bash
agent-skills list
agent-skills install -s tlc-spec-driven
agent-skills install -s aws-advisor nx-workspace -a cursor claude-code
agent-skills update
agent-skills remove -s my-skill
agent-skills audit
agent-skills --help
```

## MCP Server

仓库包含官方 MCP，用于让代理通过渐进式披露访问技能目录：

1. 搜索技能目录。
2. 加载规范的 `SKILL.md`。
3. 只在需要时读取经过验证的参考资料。

这种方式能减少上下文浪费，并降低无关文件进入代理上下文的风险。

## 汉化原则

本仓库采用“中文入口 + 英文保留”的双语策略：

- 安装命令、包名、路径、API、许可证和安全声明保留英文。
- 中文说明优先解释使用场景、操作步骤、风险边界和常见误区。
- 对 `SKILL.md` 的正文翻译应分批进行，避免一次性机械翻译造成术语漂移。
- 如果中文翻译与英文原文冲突，以英文原文和代码行为为准。

## 贡献

欢迎提交中文说明、术语表、安装教程和技能说明翻译。建议每次 PR 控制在一个主题或一组技能内，并保留英文原文，便于后续与上游同步。

## License and Attribution

许可证、作者署名和上游归属以英文原文为准。参见 [LICENSE](LICENSE)、[README.md](README.md) 和相关包内说明。
