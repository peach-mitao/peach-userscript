# Peach 浏览器添加协议

脚本使用 Peach 现有 `/api/jav-browser` 接口。Peach 是独立服务，负责校验番号、验证来源、搜索磁力、选择下载渠道、保存队列和入库。脚本不接触网盘凭据，也不从页面直接采纳磁力。

## 配对与传输

在 Peach 设置中连接浏览器。直接连接将 Peach origin 和专用令牌一并保存到脚本管理器的 `peach.jav.pairing`；旧手工配对沿用 `peach.jav.base` 与 `peach.jav.token`。作品操作和本机状态请求通过 `GM_xmlhttpRequest` 发往用户配置的 Peach origin。

旧版 Peach 的手工配对信息使用 JSON：`{"peach_pairing":1,"base":"https://peach.example.com","token":"专用令牌"}`。Peach 在令牌签发后可复制该信息；用户脚本在地址输入框粘贴时校验版本与字段，按配置的相同判据校验后填入表单，不自动保存。载荷上限 4,096 字符，不包含网盘凭据或来源站数据。

## 安装检测

支持直接连接的桥在检测回复的 `capabilities` 中声明 `pair`。顶层 Peach 设置页向同源桥发送 `{type:"peach-userscript:pair",nonce,token}`。脚本在浏览器确认框显示来源地址，用户允许后暂存此次请求，并返回 `{type:"peach-userscript:paired",nonce,ok}`。设置页取得服务端确认后，以同一 nonce 发送 `peach-userscript:save`，脚本才保存地址与凭据并回报 `peach-userscript:saved` 和 ok。取消或未获服务端确认时保留原配对。跨源或嵌套的设置页不能写入配对。只读检测与旧版手工配对继续使用原协议。

脚本只在固定路径 `/integrations/peach-userscript-bridge` 的同源子框架内响应检测，HTTPS 支持自托管主机，HTTP 支持本机回环和 RFC 1918 私有 IPv4。Peach 页面发出 `{type:"peach-userscript:probe",nonce}`，脚本校验父窗口、来源与 UUID nonce 后回报 `{type:"peach-userscript:ready",protocol:1,nonce,version,paired}`。`paired` 只表示 GM 存储中的有效地址等于当前 origin，不证明令牌仍有效；不回报地址或令牌。普通来源站点的子框架不运行添加逻辑。

## 发行平台商品号

`GET /api/jav-browser/identify?source_url=<已净化的详情地址>&code=<页面明确番号>` 使用同一专用令牌，返回与状态查询相同的字段。`code` 可省略，提交时用于核对商品号，不一致返回 400；脚本只提交地址，不读页面字段。Peach 从登记的 DMM、MGS、FANZA 剪辑详情地址提取商品号：DMM 复用来源解析器的 CID 形态，目录数字头不进入番号；MGS 保留三位发行前缀，Peach 核实过的店铺前缀除外（`107STZY-019` 返回账本番号 `STZY-019`）。返回的 `code` 可能比页面番号少一段数字前缀，脚本以返回值为准。明确商品番号的尾字母属于身份，不作为字幕标记剥除。识别不搜索来源、不写账本、不创建下载；唯一的例外是 DMM 通常版页面问一次 DMM 有没有对应的特典版，失败按没有处理，不影响识别。脚本不维护商品号转换表。

SOD 特典版的商品号在通常版后加 `v`（`1sdjs00304v`，官方番号 SDJS-304-V），内容是通常版正片加特典映像，Peach 归到通常版番号。作品同时有两版时，识别结果多带 `edition`：`bonus` 表示本页是特典版，`regular` 表示本页是通常版且有特典版。浮卡据此显示两个添加按钮，本页的版本是主按钮，另一版是副按钮；添加请求带 `edition` 指定这次优先下载哪一版。两版共用一个番号，入库一次后两个按钮回到同一状态。旧版 Peach 不返回 `edition`，浮卡只有一个按钮。

发行平台在 `jav-sites.json` 声明 `identity: "peach"`。两端从同一详情正则的第一捕获组或唯一作品参数取得商品号；域名、镜像与详情路径均以该清单为准。

脚本只读取详情表中的「メーカー品番」「品番」等明确身份字段，不把「配信品番」与厂家番号混为一谈。多个字段矛盾时阻止添加；请求保留尾字母，响应须与所提交字段一致。通用提取覆盖 KIRARI 的 `MKBD-S`／`MKD-S` 和二至四位序号的日期式番号。HTTP 404／405 提示升级 Peach，429 提示稍后查询，5xx 提示服务故障；不将这些故障显示为番号缺失。

地址接受 HTTPS；HTTP 仅接受 `localhost`、`127.0.0.1`、`[::1]` 和 RFC 1918 私有 IPv4；配对确认会提示局域网 HTTP 不加密令牌。地址须为 origin，不能带用户名、密码、路径、查询或片段。令牌不能为空，最多 256 字符，不接受换行。请求使用 `Authorization: Bearer <专用令牌>`，`Accept: application/json`，`anonymous: true`，业务请求单次超时 60 秒。`@connect *` 用于自选 Peach 地址；带令牌的请求目标始终来自有效配置，独立发行检查使用下文固定的官方元数据地址。

## 检查更新

`GET /api/jav-browser/updates` 使用同一 Bearer 专用令牌，无需番号或作品来源。返回 `{runtime:{version,build_id},release,userscript:{version,minimum_version,install_url,release_url}}`；`release` 沿用 Peach 的发行检查快照。服务端只读取本机状态，不联网检查发行版、不创建任务、不写 ledger。脚本只采纳合法脚本版本，安装入口固定为当前已配对 origin 的 `/integrations/peach-jav.user.js`，应用入口为该 origin 的 `/settings/maintenance#releaseUpdates`。

独立检查固定请求 `https://update.sleazyfork.org/scripts/600821/Peach%20%E7%94%A8%E6%88%B7%E8%84%9A%E6%9C%AC.meta.js`，不带 Bearer、Cookie、来源站地址或影片身份。响应最大 128,000 字符，必须包含唯一默认 `@name`，值为 `Peach Userscript` 或 0.6.3 之前的 `Peach · JAV 入库`，以及`@namespace https://github.com/peach-mitao/peach-userscript` 与三段数字版本。只解析元数据区，不执行返回内容，也不采纳返回的安装地址；安装动作固定打开与 `@downloadURL` 相同的 Sleazy 安装文件 `https://update.sleazyfork.org/scripts/600821/Peach%20%E7%94%A8%E6%88%B7%E8%84%9A%E6%9C%AC.user.js`，脚本管理器直接弹出更新确认。跨域响应与重定向均拒绝。

更新请求通过 `GM_xmlhttpRequest` 的 `anonymous` 模式发送；15 秒看门狗到期后调用 `abort()`。自动检查尝试时间与成功结果分别保存在 `peach.jav.update-attempted-at` 和 `peach.jav.updates`，自动尝试间隔至少 24 小时。页面隐藏或退出中止未完成请求；恢复可见时读取已保存结果，并在间隔到期时检查。手动检查独立于此间隔，失败保留明确错误与重试入口。

`peach.jav.installed-version` 只从本机实际运行实例的编译版本与 `GM_info.script.version` 更新，不从发行检查结果写入。实例保留自己的运行版本，监听 GM 安装标记与结果变化；安装标记高于运行版本时提示刷新。记录在同页重复注入的去重判断之前写入。新发行版提示安装，已安装版提示刷新，两个状态互不替代。

## 本机错误取证

`POST /api/jav-browser/errors` 使用同一专用令牌与 `{events:[...]}` 请求体；每条仅包含 UUID `id`、ISO 时间 `at`、`kind`、`operation`、站点清单标识 `site`、番号 `code`、`elapsed_ms`、HTTP `status` 与 `script_version`。`kind` 为 `timeout`、`network`、`abort`、`http`、`invalid_response` 或 `client_exception`，`operation` 为 `GET`、`POST` 或 `IDENTIFY`。商品号识别尚未确定番号时 `code` 为空。

脚本不提交原始异常、完整来源地址、Cookie、令牌或页面正文。服务端每批最多 10 条、16 KiB，每分钟最多 20 条；响应 `{recorded:数量}`，同一分钟内重复 UUID 返回 0。日志仅写入当前 Peach 本机并进入诊断包，不创建下载或写入账本。

错误在 GM 存储最多保留 20 条、7 天，只补报至原 Peach 地址。单次日志请求超时 5 秒、尝试间隔至少一分钟，失败不递归记录；后续业务请求成功时可以补报待发送记录。旧 Peach 不支持该端点时不影响添加或查询。

## 查询作品状态

`GET /api/jav-browser/people?codes=SSIS-057,ABP-616` 使用同一专用令牌，最多 50 个番号；返回 `{ok:true,source:"local-cache",items:{番号:[{id,name,avatar?}]}}`。人物来自本地馆藏关系与已保存的发现元数据，排除已登记男优。查询单个番号时可重复传 `performers` 参数（最多 10 位，每位不超过 60 个字符），带上详情页的出演者原文：Peach 去掉 `♀`、跳过 `♂`，先按括号外的名字、再按括号里的别名匹配本地人物，未匹配的只返回名字；旧版 Peach 忽略该参数。可选 `avatar` 仅由已安装的实体头像在内存缩为 64×64 JPEG 后编码为 data URL；没有头像时不包含该字段，名字由客户端生成灰底首字母。没有人物资料时对应数组为空。

人物端点不调用来源 API、不抓取封面、不初始化会恢复外站任务的元数据服务。冷缺失直接返回空结果，已有服务则只读取 `peek`，未初始化时只读快照文件。查询失败与正常无资料分别提示，不影响番号选择。旧 Peach 缺少此端点时保留资料未取得提示。

`GET /api/jav-browser?code=SSIS-057` 仅查询状态。首次识别、请求结果不确定和已提交任务的按钮操作均使用查询。查询请求不带来源页面或令牌查询参数。

设置里勾选「浏览记录」后（`peach.jav.record-browsing`，缺省不勾），作品浮卡打开这一页时的那次状态查询或 `identify`，以及女优页查订阅状态的 `GET /api/jav-browser/performer`，加上 `record=1`；Peach 据此把这一页记进本机的口味记录，同一页 30 分钟内只算一次（Peach ADR-0163）。列表面板的逐个查询、进度轮询、任务子页与所有 POST 都不带。旧版 Peach 忽略这个参数，回答不变。

## 添加任务

`POST /api/jav-browser` 使用 `Content-Type: application/json`，请求体为：

```json
{"code":"SSIS-057","source_url":"https://javdb.com/v/opaque123"}
```

| 字段 | 内容 |
| --- | --- |
| `code` | 单个明确番号，由 Peach 最终校验并规范化 |
| `source_url` | 来源 HTTPS 页面的 origin、路径与允许的作品参数，不带片段、其他查询参数、Cookie 或页面正文 |

同域及登记域名的子域符合站点匹配规则。JavLibrary 允许 `v`，FANZA / DMM 允许 `id`，色花堂允许 `tid`；参数值必须唯一且匹配 `[A-Za-z0-9_-]{1,100}`。色花堂的 `mod=viewthread` 不属于保留参数。Peach 服务端独立检查来源 URL 和允许的参数，具体接受范围以部署版本自带的站点快照为准。

## 响应与恢复

普通网页的主动批量添加不发送网页地址，采用 `{"code":"SSIS-057","manual":true}`。`manual` 必须是布尔值 `true`，不能同时携带非空 `source_url`；Peach 仍按 `code_key` 校验番号，并复用同一队列、幂等和令牌检查。每个番号是独立请求，列表不触发服务端整页抓取。部署版本需支持此协议；不支持时保留失败回执，不自动改成来源添加或重复提交。

成功响应必须为 JSON，包含 `ok: true`、与请求番号一致的 `code` 和已知 `state`。`message` 由服务端提供，失败与未找到资源时脚本把它作为原因显示。

`state` 为 `failed` 时可带 `failure`（下载任务的失败种类）与 `cause`：`magnet` 表示磁力本身的问题（网盘拒绝、链接无效、没有下载源、内容不符），`cloud` 表示网盘一侧的问题（配置或登录、额度、网络、文件未落地）。添加请求可带布尔值 `switch: true`，表示上一次的磁力失效：Peach 把它记入跳过名单后重新搜索，取下一个磁力；没有可换的磁力时返回 `no_match`。不带 `switch` 的重试继续使用原来的磁力。添加请求可带 `edition`（`bonus` 或 `regular`），Peach 挑磁力时优先该版本，没有时退回第一个相符的；换磁力与重试沿用上一次的选择。旧版 Peach 不返回 `cause`，并忽略 `switch` 与 `edition`。

提交后脚本自动查询进行中的状态：前 1 分钟每 2 秒一次，之后每 15 秒一次，最长 1 小时；页面在后台时暂停。Peach 提供任务列表接口时改用下面的共享进度，不再逐个查询，也没有时长上限。

`state` 为 `ingested` 且 `download.postprocess_state` 为 `failed` 时，按钮显示「重试整理」，向 `POST /api/jav-browser/postprocess` 发送 `{"code": "SSIS-057"}`。Peach 走任务中心「重试整理」的同一入口，返回状态查询同一结构，脚本接着跟踪整理进度。接口返回 404 或 405 的旧版 Peach 提示到任务中心重试，不改用其他请求。

## 女优页订阅新作

JavDB 演员页 `/actors/<id>`、DMM 女优片单 `/av/list/?actress=<编号>` 与旧版 `article=actress/id=<编号>`、MISSAV 女优页 `/actresses/<名字>` 上，入口面板顶部显示这位女优与「订阅新作」。脚本发 `GET /api/jav-browser/performer?source_url=<女优页>&names=<名字>`，`source_url` 去掉查询参数（DMM 只留 `actress`），`names` 只在 JavDB 页带上标题栏 `.actor-section-name` 的原文；返回 `{"ok": true, "name": "…", "entity_id": 8112, "following": false, "avatar": "data:image/jpeg;base64,…"}`，`entity_id` 为 `null` 表示 Peach 里还没有她。按钮发 `POST /api/jav-browser/performer`，正文 `{"source_url": "…", "names": [...], "enabled": true}`，返回同一结构。认人与新建的规则由 Peach 决定（Peach ADR-0143）：JavDB 与 DMM 页按站内编号，MISSAV 页只有名字时由 JavDB 确认是同一个人；订阅被拒时返回 400 与原因，脚本把原因写在面板上。Peach 认出这一页后入口面板自动展开，用户收起后这一页不再自动展开。接口返回 404 或 405 的旧版 Peach 不显示这一块，面板也不自动展开。 未订阅时「订阅新作」是这张面板的主按钮；已订阅后是按下态（`aria-pressed="true"`），写「已订阅新作」并带订阅橙的 RSS 图标，悬停或聚焦时写「取消订阅新作」，主按钮回到「查看本页番号」。

## 加入想要

单条状态 `GET /api/jav-browser?code=` 与 `GET /api/jav-browser/identify` 带 `want`：`null` 表示还没登记，`{"phase": "searching" | "unreleased" | "given_up" | "acquired"}` 表示已在想要清单上（Peach ADR-0161）。响应里没有 `want` 键的是旧版 Peach，脚本不显示「加入想要」；加入番号的 `POST /api/jav-browser` 响应不带这个键，脚本沿用之前的值。作品未在库（不是 `owned`、`ingested`）时，作品浮卡在主按钮之后显示次要按钮「加入想要」，按钮发 `POST /api/jav-browser/want`，正文 `{"code": "SSIS-057"}`，返回状态查询同一结构并带 `want: {phase, created}`；成功后按钮切到不可点的按下态「已加入想要」，失败时原因写在状态行。其他任务的进度页按同一规则显示：共享快照不带 `want`，进页时单独查一次该番号的状态，不轮询；已从其他状态响应得知是旧版 Peach 时不查；按钮排在重试、打开馆藏、提前处理之后，这些都不在时才是主按钮。

## 共享进度

`GET /api/jav-browser/active` 使用同一专用令牌，无需番号，返回 `{"ok": true, "items": [...], "paused": [...]}`。每项与状态查询同一结构，包括排队、搜索、云下载和入库后整理未结束的任务，以及最近 10 分钟内结束的任务；进行中与已结束各自最多 200 项，排队再多也不会挤掉失败项。不论任务从哪个窗口、浏览器或 Peach 界面添加，都会列出。

网盘空间不足、下载额度用完、网盘配置或登录失效、CloudDrive2 连不上时，Peach 暂停这个渠道的浏览器添加。触发的番号放回队列，每 10 分钟取队首一项试探。渠道探测恢复时清除探测告警，提交成功时清除提交告警。资源搜索回了稍后再试时，整条队列等到约定时间。暂停中的排队项保持 `state: "queued"` 并带 `paused`，列表和详情都显示暂停原因。顶层 `paused` 数组按渠道汇总，包含 `provider_label`、`reason`、`hint`、`message`、`waiting` 和 `tone: "warning"`。资源搜索暂停的 `provider` 为 `search`。空间、额度、配置问题随渠道恢复自动重试，网盘没收下与网络重试用尽各自最多自动再交两次。旧版 Peach 没有 `paused` 数组时按空数组处理。

脚本在「其他任务」标题上方显示连接、令牌和渠道暂停提示，收起列表时仍可见。列表查询连续失败 15 秒后，用红色提示连不上 Peach，正文写进度停在几分钟前。查询返回 401 或 403 时，用红色提示令牌失效并提供「打开设置」。渠道暂停用黄色提示，列表和任务进度都显示「已暂停」。恢复连接后撤掉连接提示，断开期间保留最后一次取得的快照。脚本与 Peach 有可用更新时，浮卡顶部显示蓝色提示，安装或查看入口在框内。

同一浏览器里打开的各个页面只由一个页面查询：页面在脚本管理器存储 `peach.jav.poller` 里取得 45 秒有效的轮询锁，有进行中任务时每 4 秒、没有时或进行中的全在暂停中时每 30 秒查询一次，结果写入 `peach.jav.tasks`；其余页面监听存储变化并显示，不发请求。持锁页面关闭时交出锁；锁过期或在后台页面手里时，可见页面接手。全部页面都关闭后任务仍在 Peach 继续，下次打开时从接口重新取得。

浮卡把本页番号以外的任务全部列在「其他任务」下，失败项最前，其次进行中，已完成的最后，每个番号一行，列表超出高度时自己滚动，带 `/api/jav-browser/people` 取得的人物头像（按番号与状态缓存，状态变化时重取）；点开进入该番号的进度页，显示同样的五段整体进度和状态说明，返回键回到浮卡主页。超过 3 项，或本页番号还在抓取时，列表自动折叠；点标题手动展开或折叠，手动的选择保持到自动条件变化为止。收成图标时角标显示进行中的数量。本页番号仍显示五段整体进度，并按快照推进。成功提示音只由写快照的页面在任务由进行中走到整理完成时响一次，已响过的任务记在 `peach.jav.chimed`，保留一天。

浏览器添加的任务结束后，Peach 在列表里一直保留到确认为止，这类项带 `ended_key`（任务编号@结束时间；没有下载任务的未找到资源与搜索失败用番号@结束时间）与 `dismissed`。`dismissed` 为 `true` 的项不进「其他任务」，本页番号仍按它显示状态。未确认的已完成项排在进行中的之后，标题写出进行中、已完成与失败的项数（失败含未找到资源与整理失败），有失败项时标题与收起图标的角标变红；行尾的关闭键与进度页的「标为已读」逐条确认；已入库且带正整数 `asset_id` 的项，进度页改为「打开馆藏」，在新标签页打开 `<Peach 地址>/assets/<asset_id>` 并同时确认，展开后列表底部的「全部标为已读」确认全部。确认请求是 `POST /api/jav-browser/dismiss`，正文为 `{"keys": [...]}` 或 `{"all": true}`，返回与任务列表同一结构，脚本以它作为新快照；发请求前先在快照里标为已确认，各页面立刻收起。确认接口返回 404 或 405 时提示更新 Peach，重新取列表后任务照旧列出。没有进行中任务、仍有未确认的已结束任务时，收成图标的角标改为已结束的数量。

排队中的任务带 `queue_position`（在搜索队列里排第几位）。排在第 2 位及以后时，进度页与本页浮卡显示「提前处理」，状态写出前面还有几项；按钮发 `POST /api/jav-browser/prioritize`，正文 `{"code": "SSIS-057"}`，Peach 把它挪到搜索队列最前面并返回状态查询同一结构。搜索、下载与整理阶段的先后不受影响；不在排队中的番号返回 400。接口返回 404 或 405 的旧版 Peach 提示更新。

失败的其他任务可以重试：进度页的重试按钮与列表底部的「重试失败项」按失败原因处理。入库后整理失败的发 `POST /api/jav-browser/postprocess`，按钮为「重试整理」；磁力本身的问题（`cause: "magnet"`）带 `switch: true` 重新加入，按钮为「换一个磁力」；其余失败与未找到磁力的按「重试加入」重新加入。重新加入沿用该项的 `source_url`，没有来源网页时按手动添加提交。「重试失败项」逐项发送，最多 20 项，一项出错不影响其余，结束后取一次新列表并提示没有成功的项数。

接口返回 404 或 405 的旧版 Peach 记为不可用，各页面按上文逐个查询，提示音也由各页面自己判断。

可选 `stage: "submitting"` 表示远端提交正在进行。可选 `download` 仅含 `state`、`label`、`phase`、0–1 的实际 `progress` 或 `null`、`postprocess_state`、`postprocess_label` 和 `updated_at`。`phase` 为 `download`、`ingest` 或 `organize`，由真实任务里程碑确定。整体进度覆盖排队、搜索、下载、入库、整理五个阶段，完成阶段打勾、当前阶段高亮；下载百分比仅在下载段填充，其他阶段依据状态推进，不计算预计总耗时百分比。百分比代表后台最近一次网盘对账结果，不按时间插值。已入库但整理仍为 `pending`、`queued` 或 `running` 时继续有限轮询；整理完成后停止，未请求的整理显示跳过。连接异常保留最近一次确认的阶段，没有确认状态时全部待处理。

| `state` | 脚本行为 |
| --- | --- |
| `idle` | 允许主动添加 |
| `queued`、`searching`、`submitted` | 查询进度，不重复提交 |
| `ingested`、`owned` | 显示完成状态；带正整数 `asset_id` 时主按钮显示「在 Peach 中打开」，在新标签页打开 `<Peach 地址>/assets/<asset_id>`，否则按钮禁用 |
| `failed`、`no_match` | 允许用户主动重试 |

Peach 后台可为暂时故障返回 `retry_at`（ISO-8601 UTC）、`retry_attempt` 和 `retry_limit`，等待期间仍为 `queued` 或 `ingested` 且整理 `pending`；脚本显示「待自动重试」和下一次时间。搜索等待时说明取 Peach 的 `message`（点名哪个来源未取得或暂停），后接本地时刻（「今晚 21:39」「明天 09:00」，更远带日期）与次数；没有 `message` 时用通用说法。重试耗尽的响应可带 `retry_exhausted: true`，保留失败与手动重试入口。旧版 Peach 不返回这些字段，脚本不自行重复添加请求；自动重试由 Peach 持久调度，关闭网页后继续。

队列状态每 2 秒查询一次，最多追加 30 次，轮询总预算 120 秒。达到上限后保留查询按钮。网络超时、401 / 403、非成功 HTTP、未知状态、无效 JSON 和番号不匹配都保留查询入口。请求结果不确定时不会自动重复 POST。

页面跳转会隔离旧响应；重复执行脚本只注入一次。任务取消在 Peach 活动页执行。实际云下载和入库状态以 Peach 为准。
