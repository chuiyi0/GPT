# GPT 个人工作台

每个项目独占一个子目录。新对话可以直接说「在 projects/photo-tool 继续开发，先阅读项目说明」。

| 位置 | 用途 |
| --- | --- |
| [projects](projects/) | 长期维护的项目 |
| [experiments](experiments/) | 原型和临时实验 |
| [skills](skills/) | 自定义技能源文件 |
| [scripts](scripts/) | 跨项目脚本 |
| [assets](assets/) | 共享图片、字体及素材模板 |
| [docs](docs/) | 文档和笔记 |
| [archive](archive/) | 停止维护的项目 |
| [templates/project](templates/project/) | 新项目骨架 |

## 新建项目

在仓库根目录运行以下示例。目录已存在时命令会停止，避免覆盖。

```bash
mkdir projects/photo-tool && cp -R templates/project/. projects/photo-tool/
```

填写项目 README，并在下方添加链接和一句用途说明。实验可将 projects 换成 experiments。
各项目独立安装依赖和运行测试，根目录无需启动服务。

## 正式项目索引

<!-- 每行一个项目，格式为 - [项目名](projects/目录名/) — 用途 -->

## 多个对话协作

并行任务使用不同分支。提交前检查 git status 和 git diff --cached。
新对话从 main 接续时，先确认之前的成果已推送并合并。目录间共享仓库访问权限，敏感信息请放在云环境 Secrets 中。
