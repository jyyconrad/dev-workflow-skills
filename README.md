# 开发者工作流 Agent Skills

不是提示词模板——是模型自己搞不定的硬核开发工作流。

## 为什么这些 Skill 有价值

模型能写周报、能回邮件、能总结文章——那些不需要 Skill。模型搞不定的是：
- 审查代码时记住 4 个维度的检查清单，且永不遗漏
- 调试 bug 时按"假设→验证→收敛"流程走，而非试错改代码
- Playwright 测试用例必须用 data-testid 定位、每个 test 独立运行
- 前端设计不在 AI 垃圾风（紫色渐变+圆角卡片+Inter 字体）

## 7 个 Skill

| Skill | 核心价值 |
|-------|---------|
| [code-review-cn](skills/code-review-cn.md) | 安全/逻辑/性能/可维护四维度审查，问题必须定位到行号 |
| [debugging-cn](skills/debugging-cn.md) | 假设→验证→收敛的侦查流程，禁止试错式改代码 |
| [webapp-testing-cn](skills/webapp-testing-cn.md) | Playwright 自动化测试 + 微信登录/小程序适配 |
| [frontend-design-cn](skills/frontend-design-cn.md) | 反 AI slop 设计规范，中文字体适配，小程序/H5 适配 |
| [internal-comms-cn](skills/internal-comms-cn.md) | 立项/复盘/变更通知/全员邮件四大模板 |
| [skill-creator-cn](skills/skill-creator-cn.md) | 把你自己的经验封装成可复用 Skill |
| [dev-code-review](skills/dev-code-review.md) | 旧版代码审查 SOP |

## 格式

所有 Skill 遵循 Agent Skills 标准（兼容 Claude Code、OpenClaw、Cursor）：
```yaml
---
name: skill-name
description: 触发条件
---
# 指令
```

## License

MIT
