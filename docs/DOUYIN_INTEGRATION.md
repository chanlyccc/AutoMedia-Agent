# 抖音浏览与学习接入

2026-11-02。将抖音浏览能力加入现有AutoMedia Agent，保留原小红书工作流。
平台操作由项目Agent执行；开发协作者只研究、集成并查看验证结果。

## 三域链路补验（2026-11-02）

最新补充：研究Worker遇直播预览、播放器无法识别或工具受阻时强制结束；
同一次模型回复中的后续工具也不能继续。原始回执和工具执行前的终止事件都会影响任务
最终状态，模型“报告完成”不能覆盖受阻事实。真实单次翻页已执行，但前后播放器未变化，
结果为`not_ready / changed=false`，没有刷新或重复翻页，尚不能宣称推荐翻页通过。

当前DOM没有平台ID时，`player_key`保留真实currentSrc路径与可见标题，明确标为
`visible_player`，不拼造分享链接。CDN签名更新不改变该标识；降级翻页须路径与标题
同时改变，清晰度切换不算下一条。还支持从单播放器祖先的`data-video-id`读取实际ID。

三域媒体分析只允许本任务已经观察到的当前播放器源；不再从网络历史或框架私有状态中
猜选视频。Agent传`video_url="current"`引用最近一次成功观察，避免复述长签名地址时改坏字符；
没有成功观察或观察缺少视频源时拒绝该引用。`media_evidence`记录下载文件摘要、大小、时长、音轨以及模型实际使用的
上传文件/观察直链。文件无音轨时强制`visual_track_only`；含音轨仅说明输入具备声音，
不等于逐字转写准确。页面时长与文件不符时不调用模型。上传额度耗尽不重复上传，
只清理本次调用拥有的资源，不清除供应商历史文件。

修复后真实媒体分析已通过：完整下载约379.63秒、21.4MiB文件，容器确认视频和音频轨；
Files存储额度耗尽后由原始观察直链送入模型，取得时间点画面分析与一处声音听辨。
独立Talk核对通过；尚无独立ASR逐字转写，直链采样频率未知，不宣称逐帧或全口播核验。

本轮由项目Agent实际完成status、搜索两条、打开详情、feed和read。
推荐next仍因当前播放器缺少稳定ID而停止；新增播放器遮挡检查、祖先身份诊断、
直播预览类型与本任务前一次页面/视频校验，防止多任务切页后沿用旧观察。

三域核验工作流已完整通过：Thinking→GenericAgent观察→Talk引用回执→独立核对。
“报告已完成”不代表推荐翻页成功。此前画面分析曾因Files API存储额度耗尽/直链处理超时失败；
降级重试在取消后晚到视觉结果，证据保留，音轨与全片覆盖未因此获得验证。
本机记录见 `docs/_local/THREE_DOMAIN_VALIDATION_20261102.md`（不公开分发）。

## GitHub调查与取舍

以下为读取原始仓库README、源码和许可后的结论，不是上游可靠性背书。
固定commit而不是按收藏数或“最近被访问时间”判断代码新旧。

| 原始项目与固定版本 | 源码实际方式 | 本次取舍 |
|---|---|---|
| [pazwusimple-netizen/douyin-mcp](https://github.com/pazwusimple-netizen/douyin-mcp/tree/ab9eb3b36cd47e9091e520f9a5faabf72f1f16e4) · MIT | browser_search.py通过搜索网页触发请求并监听结果；其余客户端依赖Cookie、本地签名和验证码重试 | 适配公开搜索路由与结果接口到本项目；新读取器仅取DOM。没有引入Cookie注入、签名、stealth或验证回退 |
| [yzfly/douyin-mcp-server](https://github.com/yzfly/douyin-mcp-server/tree/b0bb8b1fbe4f514bf28099b1471928ebb3716ad2) · Apache-2.0 | 从分享页路由数据解析视频，下载后接ASR；源码重写playwm地址 | 不承担刷推荐流。现有analyze_media已处理视频理解，不增加第二套ASR和下载服务 |
| [Kuhakucai/douyin-mcp](https://github.com/Kuhakucai/douyin-mcp/tree/53c888a5e1d83ea70978e71432ad8774707d69b7) · AGPL-3.0 | 专用Chrome、创作者数据和SQLite，按需音轨转写 | 适合作为后续数据复盘的独立服务候选；本次不复制代码、不整体嵌入MIT应用 |
| [Lozzi1910/Douyin-mcp](https://github.com/Lozzi1910/Douyin-mcp/tree/5d18ecca00063bf92e7ebb37afb79e7fbf739756) | 搜索用户、私信DOM读取与Draft.js发送，单独浏览器状态；README声明AGPL，树中未见独立LICENSE | 不符合本次刷视频的主任务，不接入私信与指纹脚本 |
| [hhy5562877/douyin_mcp](https://github.com/hhy5562877/douyin_mcp) | Python3.14、Cookie文件与a_bogus签名获取搜索/推荐流 | README许可声明与仓库许可识别不一致；不采用其运行时 |

实际融合是小模块适配，不是将第三方MCP服务整体安装到应用。
来源许可随包保留在 `DOUYIN_UPSTREAM_LICENSE.txt`。

## 可调用能力

`douyin_browse` 是内置工具，由注册表要求先读取独立的 `douyin_browse` Skill。

| action | 行为 |
|---|---|
| status | 读取已连接的抖音页、可见登录/验证状态 |
| search | 访问正常视频搜索页面，取最多20个已加载视频卡片 |
| feed | 打开当前抖音标签的首页推荐 |
| read | 读取当前页、活动播放器和已展开可识别评论，不刷新 |
| open | 打开实际来源中的官方视频详情或modal_id链接 |
| next | 在有明确视频ID或播放器连续性标识的首页推荐流按一次向下键，再核对改变；目前真实翻页仍未通过 |
| resume | 仅当出现“长时间无操作，已暂停播放”时点击唯一“继续播放”，回读同一视频恢复播放；不处理登录或验证 |

各结果带tab_id、来源URL、采集时间、缺失值、范围说明与任务证据文件。
视频currentSrc为blob时如实记录；已播放或页面可读不等于模型看懂。
status/read可用capture=true保存当前页截图用于诊断。截图已定位一次翻页无效时存在
长时间无操作暂停提示；恢复与翻页分别留回执，不把按键发出算作切换成功。
`resume`已真实验证同一播放器恢复播放、暂停提示消失和时间推进；
随后一次next仍未确认内容改变，因此暂停提示不能被当作翻页无效的唯一原因。
理解仍需Agent调用 `analyze_media`，成功后才用 `record_research_delta` 保存学习增量。

## 模块边界

- `tools/douyin.py`：动作白名单、严格域名/路径验证、固定标签绑定、导航后回读、
  expected_url变更检查、单次翻页与研究trace。
- `tools/douyin_dom.js`：固定DOM读取，不读Cookie、localStorage、React内部或私有API。
- `ga.py`：handler；沿用现有浏览器互斥与SOP门禁。
- `skills/registry.json`：Router和研究/运营工作流依赖抖音能力；小红书依赖保持独立。
- 不修改小红书generic_guard；抖音专用固定动作不接受任意JS或任意URL。
- 发布、私信和点赞收藏关注未加入此工具。当前小红书仅自己可见的要求继续生效。

没有抖音标签时先正常打开网站；多个标签必须指定tab_id。登录、验证或权限异常时停止，
不换账号、指纹或通路绕过。搜索空字段和页面未加载不能冒充零结果。

## 验证记录

- 183项离线回归通过，其中21项新增抖音契约参数用例；另用隔离Chromium验证DOM卡片、
  作者不串行、隐藏链接、伪装域名、未知统计、登录按钮与强制弹层的区别。
- 项目Agent真实调用新工具完成status、关键词“AI工具”搜索（返回4个真实视频链接）、
  打开 `https://www.douyin.com/video/7650719666691738907` 并读取活动播放器。
- 首次详情回读过早，仅导航链接出现就返回ok；已修订为必须目标video_id一致且播放器
  ready_state至少2。标题/作者从实际卡片文本分离，无法明确标记的点赞数仍保留null。
- 该视频使用blob播放源；现有analyze_media实际通过Files API上传并处理了视频轨，
  模型返回画面/字幕分析。最初模型自称完整音画理解，但底层证据没有音频轨，
  因此口播/音乐描述不算核实。已对抖音DASH画面轨新增 `media_scope=visual_track_only`
  和提示/返回范围约束；没有声称音频链路完成。
- 新增模块、DOM读取器、Skill及来源许可证已通过wheel打包检查。
- 最终真实复测时，抖音搜索页出现“登录后即可搜索更多精彩视频”。
  已修正内嵌登录页识别为login_required，停止后续真实操作；页面首页还会跳到
  `/jingxuan`，已加入明确浏览白名单。两处修订的离线DOM/契约回归通过。
- 推荐feed/next具备实现与离线验证，但本轮未取得实际“下一条ID变化”成功证据；
  登录后须由Agent补验。标题清洗和详情等待的最终版也尚未通过完整线上复测。
- 本轮没有抖音点赞、收藏、关注、评论、私信或发布。小红书之前的仅自己可见授权保持原样。

## 下一次使用

在当前Chrome正常登录抖音，然后在Studio对Agent说：

> 用douyin_browse搜索3条AI工具相关视频，选一条读取；只根据实际画面和字幕总结，
> 保留来源。若有音轨范围提示要明确说明。随后尝试一次推荐流翻页并核对视频ID。
> 不互动、不发布。

新工具通过标准发布包提供，不需要额外安装第三方MCP或提供另一份模型Key。
