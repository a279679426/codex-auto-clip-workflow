# Codex 自动剪辑工作流

**简体中文** · [English](README.en.md) · [项目详情](https://a279679426.github.io/codex-auto-clip-workflow.html)

## 怎么让 Codex 按分镜从自有素材中选片并准备剪映草稿？

把短视频剪辑写成可重复的制作步骤。先标出镜头长度，再从自己的素材库中挑选画面，衔接字幕、配音与剪映草稿。

```mermaid
flowchart LR
  A["镜头时间表"] --> B["素材匹配"] --> C["字幕与配音"] --> D["草稿验收"]
```

## 快速开始

用支持 Skill 的客户端打开 `SKILL.md`，把素材目录、输出格式和验收条件填进项目配置模板。

第一轮可以这样提要求「只用我提供的三段产品素材，写出 15 秒竖屏版的镜头表。逐镜标明起止时间和素材名，先等我审核。」

## 使用说明

核对了 SKILL.md 中的名称、描述和两份参考模板。未运行剪辑或导入剪映。

仓库提供编辑指令、模板和示例提示。实际切片、配音和草稿导出依赖本地 FFmpeg、配音服务及兼容的编辑器。

## 相关文件

[SKILL.md](SKILL.md) · [references/agents-md-template.md](references/agents-md-template.md) · [references/prompts.md](references/prompts.md) · [署名](NOTICE.txt)
