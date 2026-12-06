<h1 align="center">AutoMedia Agent</h1>

<p align="center"><strong>把小红书上的参考帖，变成下一条能拍的内容。</strong></p>

<p align="center">一个在你电脑上运行的 AI 创作工作台。给它一个选题，它会在 Chrome 里搜帖、读正文，再把发现和原帖链接一起带回来。</p>

<p align="center"><a href="#快速开始"><strong>开始使用 →</strong></a> &nbsp;·&nbsp; <a href="#试一次">看一轮调研</a> &nbsp;·&nbsp; <a href="docs/installation_zh.md">安装与排障</a></p>

<p align="center"><img src="docs/assets/studio-research.webp" alt="AutoMedia Studio 的短片调研回放，展示任务输入、小片场和笔记阅读进展" width="960"></p>

<p align="center"><sub>AutoMedia Studio 实际界面 · 短片调研回放，文字经摘编</sub></p>

## 试一次

> 去小红书看看别人怎么拍短片。找两篇讲实拍流程的笔记，给我一份带链接的开机清单。全程只读。

这轮实测里，「短片拍摄」搜到 **22 条结果**，读到 **2 篇正文**，整理成一份能拿去开工的清单。

- **勘景** · 按实际拍摄时段去，确认光线、噪声、机位和话筒位置。
- **现场** · 先排每场必拍镜头，保住关键动作、人物反应和结尾。
- **剪辑** · 收工后先搭粗剪框架，找出还缺哪些交代信息的镜头。

结论可以回到[学生短片拍摄笔记](https://www.xiaohongshu.com/explore/6ae09e420000000035032bac)和[编导练习笔记](https://www.xiaohongshu.com/explore/6aa68c26000000002601eb41)核对。Studio 里能展开每一步执行记录，看它搜了什么、打开了哪篇，以及哪里没有读到。

## 接着能做什么

- **找方向** · 从小红书帖子提炼选题，从抖音已加载的页面和视频找表达参考。
- **做一版** · 在同一个工作台写标题、脚本和正文，审图、生图、改图，保留素材版本。
- **准备发布** · 把图文、视频、长文或播客填进小红书发布表单，回读字段后确认。默认可见性为「仅自己可见」。[能力与验证范围](docs/CAPABILITY_MATRIX.md)

## 快速开始

需要 **Python 3.10–3.13**（推荐 3.12）和一把**火山方舟 API Key**。小红书浏览需要 Chrome，桌面通路主要在 macOS 验证。

```bash
git clone https://github.com/chanlyccc/AutoMedia-Agent.git
cd AutoMedia-Agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[desktop]"
cp -n config.example.json config.json
```

在 `config.json` 填一次 `volc_apikey`，然后填入账号已开通的文本、视觉和图像模型 ID。也可以设置 `VOLC_API_KEY`。主对话和媒体工具默认共用这把 Key。[模型配置与排障](docs/installation_zh.md#配置)

```bash
python -m automedia.configuration init
python -m ga_cli studio
```

打开 [本机 Studio · 127.0.0.1:14168](http://127.0.0.1:14168/)。用标准版 Chrome 和 macOS 辅助功能，或加载项目自带的 CDP 扩展，然后在 Chrome 登录小红书。第一次可以直接试上面的只读任务。[连接 Chrome](docs/installation_zh.md#浏览器)

<details>
<summary>更多配置和开发入口</summary>

- 只用文本工作台可安装 `python -m pip install -e .`。大视频工作流可安装 `python -m pip install -e ".[desktop,media]"`。
- 任务与素材记录在本机。模型请求会把参与处理的文本和媒体发给配置的模型服务。CDP 扩展声明了全站访问、Cookie 和调试权限。
- [启动速查](HOW_TO_RUN.md) · [项目结构](docs/PROJECT_STRUCTURE.md) · [贡献指南](CONTRIBUTING.md) · [验证记录](docs/RELEASE_VALIDATION.md)

</details>

**English** · AutoMedia Agent is a local-first AI workspace for Xiaohongshu (RedNote) research and content creation. It reads posts through Chrome, returns source-linked findings, and helps turn them into scripts, drafts, and media. [Quick start](#快速开始) · [Capability matrix](docs/CAPABILITY_MATRIX.md)

[MIT](LICENSE) · Built on [GenericAgent](https://github.com/lsdefine/GenericAgent) · [Project sources](docs/PROJECT_SOURCES.md)
