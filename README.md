# AutoMedia Agent｜小红书 AI 调研与创作工作台

**在本地用 AI 搜小红书、读笔记、整理选题，再把结果做成内容。** 输入一个问题，就能看到 Agent 搜了什么、读了哪些笔记，以及结论依据哪些来源。

AutoMedia Agent is a local-first AI workspace for **Xiaohongshu (RedNote) research**, multimodal content creation, and controlled publishing. It uses Chrome to read real pages and keeps research evidence and task state on your machine.

[快速开始](#快速开始) · [试一个真实任务](#试一个真实任务) · [能力与范围](#能力与范围) · [English quick start](#english-quick-start) · [开发文档](docs/DOCUMENTATION_MAP.md)

## 试一个真实任务

```text
去小红书搜「短片拍摄」，找两篇分享具体制作流程的笔记。
读完正文后，按前期、现场、剪辑整理要点，附上原帖链接。只读浏览。
```

这个任务在 Chrome 桥接通路上实跑过。工作台找到了搜索结果，打开笔记并读取正文，最后按前期、现场和剪辑整理建议，列出两篇原帖。对话里可以展开执行过程，核对搜索词、工具结果和读取失败的位置。

## 能力与范围

| 你可以做什么 | 工作台会留下什么 |
| --- | --- |
| 搜索小红书，读笔记正文、已加载评论与可获取的媒体 | 原帖来源、读取范围、研究笔记和报告 |
| 浏览抖音推荐与搜索结果，读取当前视频页面 | 视频链接、页面证据，以及可用时的模型分析 |
| 改标题、脚本和正文，审图、生图、改图 | 文案、素材版本和修改依据 |
| 准备小红书图文、视频、长文或播客 | 表单预览、提交记录和结果回读 |
| 管理草稿、作品、定时与本地任务 | 账号绑定、任务状态和发帖间隔提示 |

平台写入需要核对已绑定账号和相应权限。提交发布前还会检查发帖间隔，默认可见性为「仅自己可见」。页面和登录状态会影响执行结果。[能力矩阵](docs/CAPABILITY_MATRIX.md)

## 快速开始

需要 Python **3.10–3.13**（推荐 3.12）。仅使用 Studio 和对话无需 Node.js。浏览小红书需要 Chrome，桌面通路主要在 macOS 验证。

### 1. 安装

```bash
git clone https://github.com/chanlyccc/AutoMedia-Agent.git
cd AutoMedia-Agent
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[desktop]"
```

只用文本工作台可安装 `-e .`。需要处理大视频时使用 `-e ".[desktop,media]"`。Windows 配置见[安装与排障](docs/installation_zh.md)。

### 2. 填一次 API Key

```bash
cp -n config.example.json config.json
```

在根目录的 `config.json` 填 `volc_apikey`。默认配置下，主对话、运营角色、视觉理解、生图和改图共用一把**火山方舟 API Key**。也可用环境变量 `VOLC_API_KEY` 配置。密钥保存在本机配置中，模型调用会将参与处理的文本和媒体发送给所配置的服务。

`models.llm`、`models.vlm`、`models.gen`、`models.edit` 分别指定文本、视觉、生图和改图模型 ID。每项都要在同一方舟账号下可调用。模型列表能读取代表密钥可被识别，推理还需要对应模型权限和可用余额。[方舟模型列表](https://docs.volcengine.com/docs/ark/model-list?lang=zh) · [配置细节](docs/installation_zh.md#配置)

### 3. 启动 Studio

```bash
python -m automedia.configuration init
python -m ga_cli studio
```

打开 <http://127.0.0.1:14168/>。可用 `BRIDGE_PORT=14169 python -m ga_cli studio` 更换端口，或用 `python -m ga_cli cli` 启动终端模式。

### 4. 连接 Chrome

- **macOS 桌面通路**需要标准版 Chrome、系统辅助功能权限和平台登录。
- **CDP 桥接通路**先启动 Studio，让它生成本机桥接配置。在 Chrome 扩展管理页开启「开发者模式」，选择「加载未打包的扩展程序」，选中项目里的 `assets/tmwd_cdp_bridge/` 文件夹。之后在 Chrome 打开小红书并登录。扩展声明了全站访问、Cookie 和调试权限。

先安排一次只读检查，例如「检查小红书登录状态，搜索短片拍摄，读两篇正文」。模型 Key 与浏览器账号是两套独立配置。[浏览器连接与排障](docs/installation_zh.md#浏览器)

## 开发与文档

`automedia/` 是业务实现，`frontends/` 提供 Studio，`tools/` 提供工具入口，`skills/registry.json` 管理工作流和工具依赖。[项目结构](docs/PROJECT_STRUCTURE.md) · [配置与验证](docs/RELEASE_VALIDATION.md) · [贡献指南](CONTRIBUTING.md)

```bash
python -m pip install -e ".[dev,media,desktop]"
python -m pytest -q
python scripts/check_skill_graph.py
python -m build
```

## English quick start

1. Clone this repository, create a Python virtual environment, and install with `python -m pip install -e ".[desktop]"`.
2. Copy `config.example.json` to `config.json`. Set `volc_apikey` once, or use `VOLC_API_KEY`. Use the model IDs your Volcano Ark account can access for chat, vision, image generation, and editing.
3. Run `python -m automedia.configuration init` and `python -m ga_cli studio`. Open <http://127.0.0.1:14168/>.
4. Connect your logged-in Chrome for Xiaohongshu / RedNote browser research. Start with a read-only search and request a source-linked summary.

## License

[MIT](LICENSE). Built on [GenericAgent](https://github.com/lsdefine/GenericAgent). Additional upstream acknowledgements are in [Project sources](docs/PROJECT_SOURCES.md).
