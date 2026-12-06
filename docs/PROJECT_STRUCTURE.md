# 目录与配置重构

状态：2026-11-03已实施。新目录放真实实现，旧入口转发到同一模块；运行数据位置不变。

## 日常只看两个入口

- `settings/character.json`：`profile.persona`是人设；`voice`和`appearance`保存描述与参考资产。
  从当前角色数据库导出，不覆盖已有角色；`base_revision`由程序维护，不随意手改。
- `settings/rules.json`：发帖间隔、Thinking判断指导、Talk表达指导、最多改写次数和三域模型路由。
  `models.<角色>.model`留空表示继承原连接里的模型，填写模型名即可独立选择。
  `connection`引用`mykey.py`适配器暴露的OpenAI兼容配置名，默认`native_oai_config`。
  密钥继续留在原`config.json`/环境变量；不要放进这两个文件。

首次安装初始化；已有工作区已执行：

```bash
.venv/bin/python -m automedia.configuration init
```

编辑后校验、应用：

```bash
.venv/bin/python -m automedia.configuration check
.venv/bin/python -m automedia.configuration apply
```

`check`只校验格式和连接配置是否存在，不调用模型或写数据库。`apply`通过原版本校验导入角色，
保留历史并更新文件版本。工作台保存角色会同步文件；文件有未应用修改时，工作台拒绝覆盖。
发现冲突时，先保留两份内容，以工作台当前版本为基准合并，再应用；不会自动选一份丢弃另一份。
启动时也会校验规则并应用角色文件。规则在新任务创建时冻结，文件变化使在途旧任务失效；
已完成稿件和历史记录不重放。文件删除或格式错误会阻断已初始化配置，不回退到较宽松默认值。

当前授权下发帖间隔至少600秒、可见性self；没有每日次数字段。规则不替代账号健康、
稳定身份、精确授权、防重与未知提交保护。修改运营指导不能扩大平台权限。

`settings/`已被Git和发行包排除；可分发的空白示例在`config/*.example.json`。
隔离数据库默认使用同目录下的`<数据库名>.settings/`，不读正式角色；
需要明确选择配置目录时可设置`AUTOMEDIA_SETTINGS`。

## 维护目标

日常运营主要修改 `settings/character.json`（角色）和 `settings/rules.json`（规则）。
模型和账号连接首次配置后复用。平台网页变更、接口变更、软件缺陷仍需要维护适配器；
不能承诺外部依赖永远不变或任何场景都无需维护。

采用模块化单体：一个进程内的明确模块边界和持久状态；保留GenericAgent作为受控执行内核。
Thinking是顶层大脑，包含情境理解、意图、规划、成稿审阅与复盘；Talk和Behavior承接意图。
可分别选择模型，但角色、事实记忆、授权和实际动作记录不归属于某个模型会话。

## 实际目录

```text
automedia/
  thinking/           顶层调度、注意力、目标、规划、成稿审阅
  talk/               contracts.py：表达/图文写作契约
  behavior/
    platforms/        小红书、抖音的受控平台适配
    media/            视频输入证据；独立媒体引导器仍在tools/image.py
    appearance.py     形象资产生成及版本
  application/        API、内容/消息用例、运行状态、手记读取
  infrastructure/     SQLite、模型网关、LLM会话、资源锁、浏览器、常驻监督
  configuration/      配置校验、角色导入导出、模型选择
  legacy/             原通用Agent执行循环和兼容实现
  paths.py            统一定位项目资源与工作区
settings/             本机私有人设和规则，不进入源码包
config/               可复制的通用配置示例
frontends/            工作台界面
skills/               运行时方法库和SOP，独立于人设
tests/                原有行为契约回归
docs/                 日常维护入口与实现边界
```

旧 `operations.*`、平台 `tools.*` 和根级`ga/agentmain/agent_loop/llmcore`入口保留兼容适配，
内部实现已迁入唯一位置。运维命令`python -m operations.resident start --port 14170`继续有效，
也可使用`python -m automedia.infrastructure.resident start --port 14170`。
兼容层必须转发到同一个模块对象，不能复制一套实现或让monkeypatch/全局锁形成两份状态。
`mykey.py`和可独立复制使用的`tools/image.py`有既有引导契约，保留兼容能力，不强行破坏独立导入。
动态工具目录的发现协议也保持兼容。
`tools/`还保留动态工具管理、任务目录、研究轨迹、收敛判断、技能注册及独立视觉引导等通用模块；
根目录的`TMWebDriver.py`、`simphtml.py`仍为原浏览器兼容资源，本轮不宣称所有旧文件已清空。

`memory/`、`tasks/`、`logs/`、`temp/`是运行数据，不是需要修改的业务代码。
本次保留其实际位置，避免破坏已生成媒体、账号绑定、任务引用和发帖防重证据。
不删除用户已有文件、旧稿、发布记录、密钥、私人技能或其他工作区成果。

## 配置边界

- 角色文件包含人设、声音与外貌引用，带基础版本；导入仍经过现有角色验证与版本检查。
- 工作台保存角色与配置入口须一致；检测文件/数据库冲突，不能静默覆盖另一侧的修改。
- 规则包含发帖间隔、表达/判断指导和模型角色路由。不存在每日次数额度。
- 规则格式错误明确失败，不偷偷采用更宽松默认值。
- 秘钥留在原连接配置或环境变量，角色与规则中不保存原始凭据。
- 已执行的事实、模型假设与角色设定仍分别存放。
- 普通用户调人设/规则不必打开内核代码；平台适配器仍由维护者更新。

## 当前决策链路与核验

`thinking/engine.py`形成意图，Talk生成实际草稿，`thinking/review.py`审阅事实、格式、
措辞、人设、语气和预期效果。返回`revise`时，原稿与逐条意见交回Talk，再由Thinking重审；
默认最多改写2次，每次均检查停止/角色/规则版本，达到上限仍不通过则blocked。
Talk和审稿各自独立请求，图文任务均收到实际图片，审稿事件记为thinking。

`infrastructure/models.py`负责Thinking/Talk角色路由；受控Behavior任务通过
`GenericAgent.configure_behavior`绑定冻结规则中的模型。默认三个角色继承已有连接，
没有擅自选取或购买新模型。普通聊天仍保留原GenericAgent会话/手动选模型入口，
不能声称普通Agent所有路径已改造成Thinking顶层自治。微信/QQ真实通道也未因此接通。

已完成：原有254回归及新增18项配置/审稿回归；旧新模块对象一致；隔离角色/工作台同步/并发冲突；
规则修改失效保护、非法与缺失配置阻断；Thinking改写后通过、次数耗尽与取消；
隔离wheel安装、真实源文件一致性及私人路径排除。真实图文模型任务经历两次Thinking退回、
两次Talk改写，第三次审阅通过；Behavior独立模型会话通过，全程没有平台工具调用。
独立Chrome验证角色入口可展开，角色内容与文件一致，“读取最新角色”可用，pageerror为0。
正式工作台已恢复。模型与工作台验收结果见本机
`docs/_local/STRUCTURE_*_20261103.*`。

迁移不发帖、不发消息、不开启旧后台队列。现有已发布内容不重放。
微信/QQ生产接入、系统登录自启动、后台浏览器焦点问题仍按已有证据单独处理。
