# GitHub 展示和搜索发现

面向 `chanlyccc/AutoMedia-Agent` 的公开发布准备。仓库名用产品名，README 标题把用途写全，About 用一句话覆盖 Xiaohongshu、RedNote 和 AI content creation。对 GitHub 默认仓库搜索，名称、描述和 Topics 都是检索字段。需要搜 README 正文时可加 `in:readme`。[GitHub 仓库搜索](https://docs.github.com/en/search-github/searching-on-github/searching-for-repositories)

## 参考了哪些项目

| 项目 | 可借鉴的做法 | AutoMedia 的对应内容 |
| --- | --- | --- |
| [Browser Use](https://github.com/browser-use/browser-use) | 首屏说明是浏览器 Agent，紧接着展示任务和实际执行方式，提供文档入口 | 一句话讲清搜帖与读帖；给出真实任务、结果形态和安装入口 |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 产品名和 AI 开发关键词同时出现，并链接不同使用路径和技术文档 | 标题包含小红书 AI 工作台；把源码、配置、能力矩阵放在可点开的链接里 |
| [xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 仓库名明确写出目标平台和接口形式，README 集中展示平台能力与启动方法 | 同时使用小红书、Xiaohongshu、RedNote；把 Chrome 通路和只读示例前置 |

## 仓库元数据

| 字段 | 内容 |
| --- | --- |
| 仓库名 | `AutoMedia-Agent` |
| README 标题 | AutoMedia Agent｜小红书 AI 调研与创作工作台 |
| About | Local-first AI workspace for Xiaohongshu (RedNote) research, content creation, and controlled publishing. 小红书 AI 调研与创作工作台。 |
| Topics | `xiaohongshu`, `rednote`, `ai-agent`, `browser-automation`, `content-research`, `content-creation`, `local-first`, `multimodal`, `python`, `volcano-ark` |

首屏保留可索引的中英文项目简介、明确的使用条件和命令。`llms.txt` 提供简短的文档索引，供支持此约定的工具读取。Google 的生成式搜索指南说明 Google Search 不使用该文件作为专门的优化机制。公开页面能否被检索和引用取决于各搜索服务的发现、抓取与收录。[GitHub Topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) · [Google Search 生成式搜索指南](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
