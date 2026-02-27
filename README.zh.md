# ux-interaction-taste

[English](README.md)

一个专注于**交互体验**的结构化 UX 走查技能 — 关注"用起来怎么样"，而非"看起来怎么样"。评估交互完整性、反馈质量和用户体验健壮性，尤其适用于 AI 编程工具生成的 Web 应用。

与视觉设计技能（如 [design-taste-frontend](https://github.com/leonxlnx/taste-skill)）互补 — 本技能负责交互/UX，视觉美学交给 design-taste-frontend。

## 审查内容

三级递进评估框架：

| 层级 | 关注点 | 示例 |
|------|-------|------|
| **Foundation** | 能用吗？ | Loading/Empty/Error 状态覆盖、hover/focus 反馈、键盘可达性 |
| **Craft** | 好用吗？ | 反馈时机、表单体验、焦点管理、响应式、动效合理性 |
| **Polish** | 舒服吗？ | 微交互、错误恢复、流程意图感 |

同时检测 AI 生成代码中常见的交互反模式（缺失状态、吞没错误、键盘导航断裂等）。

## 安装

### 通过 skills.sh（推荐）

```bash
npx skills add psylch/ux-interaction-taste-skill -g -y
```

### 手动安装

```bash
git clone https://github.com/psylch/ux-interaction-taste-skill.git ~/.claude/skills/ux-interaction-taste
```

安装后需重启 agent。

## 前置条件

- 任何支持 [skills.sh](https://skills.sh/) 的 AI 编程 agent（Claude Code、Cursor、Windsurf 等）

## 使用方法

```
review the UX of this project
check interaction quality of src/components/
走查交互
检查用户体验
```

支持路径、URL 或当前项目。输出结构化报告和优先级排序的修复建议。

## 许可证

MIT
