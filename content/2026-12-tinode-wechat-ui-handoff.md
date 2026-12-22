# Claude Code 交接包：把 Tinode 网页前端改成微信风格界面

> 用法：把下面「===== 提示词开始 =====」到「===== 提示词结束 =====」之间的全部内容复制，粘贴给在 `tinode/webapp` 仓库根目录启动的 Claude Code。
>
> 源码依据：`tinode/webapp` master 分支提交 `36ac4279`（2026-11-28），版本 `0.25.5`，React 19，`tinode-sdk` ^0.25.5。下文出现的文件名、组件名、CSS 选择器都是从这份源码里逐一核对过的。如果你本地的版本不同，先用 `git log -1` 和 `grep` 核对，再动手。

===== 提示词开始 =====

你是一名资深前端工程师，熟悉 React 19 和原生 CSS。请在当前目录（`tinode/webapp`，Tinode 的网页前端）里，**只改前端展示层和前端交互状态**，把界面改成接近微信的风格。先完整读一遍本提示词，再按「工作步骤」执行。

## 1. 项目背景

- Tinode 是开源的自托管即时通讯系统。后端 `tinode/chat` 用 Go 编写，许可证 GPL-3.0；网页前端 `tinode/webapp` 用 React 编写，许可证 **Apache-2.0**（见本仓库根目录的 `LICENSE`）。
- 前端是纯客户端，必须连上 Tinode 后端才能用。构建方式：webpack 5 把 `src/index.js` 打包到 `umd/`；PostCSS + cssnano 把 `css/base.css` 压缩成 `css/base.min.css`。
  - `index.html`（生产）引用 `css/base.min.css`；`index-dev.html`（开发）引用 `css/base.css`。**改完 CSS 后必须重新执行 `npm run build:css`**，否则 `index.html` 看不到变化。
  - `package.json` 要求 Node `^24.15.0 || >=26.0.0`。完整构建命令是 `npm run build`。
- 现有布局是三栏：
  - 左栏 `#sidepanel`（`src/views/sidepanel-view.jsx`）：顶部是 `SideNavbar`（`src/widgets/side-navbar.jsx`，元素 `#side-caption-panel`），下面是会话列表 `ContactsView`（`src/views/contacts-view.jsx`）。
  - 中栏 `#topic-view`（`src/views/messages-view.jsx`）：顶部 `#topic-caption-panel`，中间 `#messages-container` > `#messages-panel` > `ul#scroller.chat-box`，底部 `SendMessage`（`src/widgets/send-message.jsx`）。
  - 右栏 `#info-view`（`src/views/info-view.jsx`）：话题或联系人详情。
  - 三栏都由根组件 `src/views/tinode-web.jsx` 的 `render()` 放进 `#app-container`。
- 移动端现状：`src/config.js` 里 `MEDIA_BREAKPOINT = 640`。`TinodeWeb.handleResize()` 在宽度 `<= 640` 时把 `state.displayMobile` 设为 `true`，此时按 `state.mobilePanel`（`'sidepanel'` 或 `'topic-view'`）和 `state.infoPanel` 只显示一栏。`css/base.css` 已有 `@media (max-width: 640px)` 和 `@media (max-width: 960px)` 两段。
- 页面导航用 URL hash，工具类是 `src/lib/navigation.js` 的 `HashNavigation`。hash 格式为 `#<侧栏视图>/<话题名>?info=<信息页>`，对应方法 `setUrlSidePanel`、`setUrlTopic`、`setUrlInfoPanel`。`TinodeWeb.handleHashRoute()` 根据 hash 更新状态，其中 `sidePanelSelected` 允许的值有：`acc_general`、`archive`、`blocked`、`contacts`、`cred`、`crop`、`edit`、`general`、`newtpk`、`notif`、`register`、`reset`、`security`、`settings`、`support`、`wallpapers`、`''`。

**目标**：改成微信风格，包括底部 Tab 导航（消息 / 通讯录 / 我）、会话列表、圆角气泡消息、移动优先的单栏布局。

### 1.1 核心文件映射（已核对）

| 区域 | 文件 / 组件 | 关键 DOM / CSS |
| --- | --- | --- |
| 根布局 | `src/views/tinode-web.jsx` → `TinodeWeb` | `#app-container`、`#sidepanel`、`#topic-view`、`#info-view`；状态 `displayMobile`、`mobilePanel`、`sidePanelSelected`、`infoPanel`、`chatList` |
| 左侧栏容器 | `src/views/sidepanel-view.jsx` → `SidepanelView` | `<div id="sidepanel">`，按 `state` 切换 `contacts`、`edit`、`newtpk`、`archive` 等子视图 |
| 侧栏顶栏 | `src/widgets/side-navbar.jsx` → `SideNavbar` | `#side-caption-panel`、`#self-avatar`、`#sidepanel-title`；`MenuContacts`（新聊天 `chat` 图标、设置 `settings` 图标） |
| 会话列表 | `src/views/contacts-view.jsx` → `ContactsView` | 按置顶和最近活动排序，区分归档和屏蔽；归档入口用 `ContactAction` |
| 列表容器 | `src/widgets/contact-list.jsx` → `ContactList` | `div.scrollable-panel` > `ul.contact-box` |
| 单个会话 | `src/widgets/contact.jsx` → `Contact` | `li`（`.selected` / `.tpinned`）、`.avatar-box`、`.text-box`、`.contact-title`、`.contact-comment`、`.menuTrigger`、`UnreadBadge` |
| 会话右键菜单 | `src/widgets/context-menu.jsx` + `TinodeWeb.defaultTopicContextMenu()` | 菜单项 `'topic_archive'`、`'topic_restore'`、`'topic_delete'`、`'topic_pin'`、`'topic_unpin'`、`'topic_mute'` 等 |
| 聊天区 | `src/views/messages-view.jsx` → `MessagesView` | `#topic-caption-panel`、`#hide-message-view`（移动端返回键）、`#topic-title`、`#topic-last-seen`、`#messages-container`、`#messages-panel`、`ul#scroller.chat-box`（群聊时为 `chat-box group`）、`#go-to-latest` |
| 消息气泡 | `src/widgets/chat-message.jsx` → `ChatMessage` | `li` 的类是 `<sequence> left` 或 `<sequence> right`（`sequence` 为 `single`/`first`/`middle`/`last`）；`response={isReply}`，`isReply = !(thisFrom == this.props.myUserId)`，所以**对方消息在左（`left`），自己的消息在右（`right`）**；气泡 `div.bubble`，一组的首尾或单条带 `.tip`；群聊对方消息显示 `.avatar-box` 和 `.author` |
| 日期分隔 / 已删除提示 | `src/widgets/meta-message.jsx` → `MetaMessage` | `li.meta` > `.bubble.date` 或 `.bubble.deleted` |
| 发送框 | `src/widgets/send-message.jsx` → `SendMessage` | `#send-message-wrapper` > `#reply-quote-preview` + `#send-message-panel`；`textarea#send-message-input`；图标 `photo`、`attach_file`、`send`、`mic`；`#writing-disabled` |
| 搜索框 | `src/widgets/search-contacts.jsx` → `SearchContacts` | `i.material-icons.search` + `input.search`；目前只用于 `NewTopicView`（找人）和 `ForwardDialog`（转发），`ContactsView` 的会话列表**没有**搜索框 |
| 「我」页面 | `src/views/account-settings-view.jsx` → `AccountSettingsView`（`sidePanelSelected === 'edit'`） | 头像、名字、ID，以及入口 `acc_general`、`notif`、`security`、`support` |
| 信息页 | `src/views/info-view.jsx` → `InfoView` | `#info-view`、`#info-caption-panel`、`#info-title`、`#info-view-content` |
| 样式 | `css/base.css` | `:root` 里的 CSS 变量，例如 `--clr-bubble-left-bg`、`--clr-bubble-right-bg`、`--clr-bubble-text`、`--caption-panel-height`、`--clr-header-stripe-bg`；气泡规则 `.bubble`、`.left .bubble`、`.right .bubble`、`.left .bubble.tip::before`、`.right .bubble.tip::before`；已有页签样式 `ul.tabbar` |
| 入口 HTML | `index.html`、`index-dev.html` | `<meta name="viewport" content="width=device-width, initial-scale=1" />`，目前**没有** `viewport-fit=cover` |

## 2. 具体改造任务清单

### 任务 A：底部三个 Tab（消息 / 通讯录 / 我）

1. 新建 `src/widgets/bottom-tabbar.jsx`（新文件，名字可以自定，但要放在 `src/widgets/`），渲染三个 Tab：
   - **消息**：进入 `contacts` 视图（`ContactsView` 会话列表）。
   - **通讯录**：Tinode 没有独立的好友列表，建议进入 `newtpk` 视图（`NewTopicView`，含「找人 / 新建群 / 按 ID」三个页签 `ul.tabbar`），作为通讯录和发起聊天的入口。
   - **我**：进入 `edit` 视图（`AccountSettingsView`）。
2. 切换时复用现有的 `HashNavigation.navigateTo(HashNavigation.setUrlSidePanel(window.location.hash, '<view>'))`，不要另起一套路由；这样浏览器前进后退和刷新都能保持当前 Tab。
3. 挂载位置：在 `SidepanelView` 的 `#sidepanel` 底部渲染，只在已登录且当前 `state` 属于 `contacts`、`newtpk`、`edit`（以及可选的 `archive`、`blocked`）时显示；登录、注册等页面不显示。
4. 移动端（`<= 640px`）进入聊天页（`mobilePanel === 'topic-view'`）或信息页时，底部 Tab 不显示，和微信一致。
5. 显示位置：
   - 移动端：固定在屏幕底部，背景 `#F7F7F7`，顶部 1px 分隔线 `#D9D9D9`，选中项用微信绿 `#07C160`，未选中 `#191919`，并适配 `env(safe-area-inset-bottom)`。
   - 桌面端：放在 `#sidepanel` 底部即可，保持三栏可用。
6. Tab 文字用 `react-intl` 的 `defineMessages` 定义：消息 `Chats`、通讯录 `Contacts`、我 `Me`。如果要加中文，在 `src/i18n/zh.json` 里补上对应 id，并执行 `npm run build:i18n`。图标用现有的 Material Icons（例如 `chat_bubble`、`contacts`、`person`），不引入图标库。

### 任务 B：会话列表左滑删除

1. 在 `src/widgets/contact.jsx` 的 `<li>` 上加手势，**优先用 Pointer Events**（`onPointerDown` / `onPointerMove` / `onPointerUp` / `onPointerCancel`），这样触摸和鼠标都能用。
2. 交互：
   - 向左滑动超过约 40px 时，露出右侧操作按钮；松手后根据滑动距离决定展开或收回。
   - 同一时间只允许一项展开；点击其他地方或纵向滚动时收回。
   - 横向滑动时不要触发 `onClick` 打开会话；纵向滑动要保留列表正常滚动（可用 `touch-action: pan-y`）。
3. 操作按钮与现有能力对应，**不新增任何后端协议**：
   - **删除**（红色 `#FA5151`）：沿用 `context-menu.jsx` 里 `'topic_delete'` 的做法，先用现有的 `Alert` 确认（`TinodeWeb.handleShowAlert`，或把 `showContextMenu` 传入的菜单弹出），确认后调用 `topic.delTopic(true)`。
   - **不显示**（可选，灰色）：调用 `topic.archive(true)`，对应现有的 `'topic_archive'`，效果是移入归档会话。
   - 需要拿到这两个现有处理函数时，可以通过 props 从 `TinodeWeb` → `SidepanelView` → `ContactsView` → `ContactList` → `Contact` 逐层传递，或者复用 `showContextMenu` 打开现有菜单。删除当前打开的会话后，列表刷新和 `onTopicRemoved` 的现有逻辑要保持不变。
4. 桌面端保留现有的悬停 `menuTrigger`（`expand_more`）右键菜单，左滑作为补充。
5. 注意 `.contact-box > li` 现有的 `overflow-x: hidden`：按钮放在 `li` 内部时要确认不会被裁掉，必要时调整结构（例如在 `li` 内再包一层可平移的容器）。

### 任务 C：消息气泡左右对齐与微信配色

在 `css/base.css` 的 `:root` 里新增微信配色变量（或覆盖现有变量），然后只改气泡相关规则：

| 用途 | 颜色 |
| --- | --- |
| 聊天区背景 `#messages-container::before` | `#EDEDED` |
| 对方气泡 `.left .bubble` | 白底 `#FFFFFF`，文字 `#191919` |
| 自己气泡 `.right .bubble` | 微信绿 `#95EC69`，文字 `#191919` |
| 顶栏（`#side-caption-panel`、`#topic-caption-panel`、`#info-caption-panel`） | `#EDEDED`，文字 `#191919` |
| 发送区 `#send-message-wrapper`、`#send-message-panel` | `#F7F7F7` |
| 日期分隔 `.chat-box .meta .bubble.date` | 无底色或浅灰底，文字 `#B2B2B2`，小号字 |

具体要求：
1. 保持现有的左右判断逻辑（`left` = 对方，`right` = 自己），**不要改 `chat-message.jsx` 里 `response` 的含义**。现在 `.left .bubble` 是浅绿色、`.right .bubble` 是近白色，正好和微信相反，需要互换配色。
2. 气泡圆角约 `4px`；去掉现有的 `filter: drop-shadow(...)` 阴影；`min-width: 9rem` 对短消息（例如「好」）太大，可以减小或去掉，但要保证时间戳和送达标记不挤出气泡。
3. 气泡小三角：现有的 `.left .bubble.tip::before` / `.right .bubble.tip::before` 用 `clip-path` 画在**底部**。微信的小三角在气泡**顶部侧面**。可以改成顶部小三角，颜色跟随气泡背景；也可以直接去掉三角。两种都可以，但左右要一致。
4. 头像：
   - 微信里私聊双方都显示头像，且是圆角方形。现在 `ChatMessage` 只在**群聊的对方消息**上渲染 `.avatar-box`。
   - 如果要补上私聊头像和自己的头像，只在 `chat-message.jsx` 的渲染部分增加展示，数据从现有 props 或 `topic.userDesc()` 读取，不改 SDK 调用。如果改动风险大，可以只把现有头像改成圆角方形（`.lettertile`、`.lettertile > div` 的 `border-radius` 从 `50%` 改为约 `4px`）。
5. 时间分隔条沿用现有的 `MetaMessage`（`li.meta` > `.bubble.date`），只改样式。
6. 聊天区背景现在由 `#messages-container::before` 叠加壁纸 `--wallpaper-url` 实现。微信风格默认不显示壁纸，可以在微信主题下把 `--wallpaper-url` 设为 `none`，但不要删除壁纸设置功能（`src/views/wallpapers.jsx`）。
7. 深色模式：`css/base.css` 大量使用 `light-dark()`，并有 `colorSchema` 设置。新增颜色时用 `light-dark(浅色, 深色)` 写好深色值，避免深色模式下出现白底白字。

### 任务 D：顶部搜索栏

1. 在 `ContactsView` 的会话列表上方（`#side-caption-panel` 下方）加一个搜索栏，外观贴合微信：外层浅灰背景 `#EDEDED`，输入框白底圆角 `4px`，居中显示放大镜和「搜索」占位文字。
2. 复用 `src/widgets/search-contacts.jsx` 的 `SearchContacts` 外观（`i.material-icons.search` + `input.search`）。注意它现在的 `onSearchContacts` 会调用 `TinodeWeb.handleSearchContacts()` 去查 `fnd` 话题（查找新用户），**不适合**用来过滤本地会话列表。
3. 会话列表搜索应做成**纯前端过滤**，不发起任何网络请求。`ContactList` 已经支持本地过滤：传入 `filter`（关键字）和 `filterFunc`（过滤函数）两个 props 后，会按话题名、`c.public.fn`、`c.private.comment` 过滤；`src/widgets/group-manager.jsx` 里已有用法（`filter={this.state.contactFilter}`、`filterFunc={GroupManager.doContactFiltering}`），可以照着复用。在 `ContactsView` 里维护本地 `query` 状态并传给 `ContactList` 即可。输入框外观可以复用 `SearchContacts` 的样式类。
4. 搜索框右侧可以放一个「+」按钮，点击后调用现有的 `onNavigate('newtpk')`，对应微信右上角的「+」。
5. 「通讯录」Tab（`newtpk`）里现有的 `SearchContacts` 保持原样。

### 任务 E：发送框固定在底部

1. `#topic-view` 是纵向 flex 容器，`#send-message-wrapper` 已经在底部（`#send-message-panel` 设置了 `flex: none`）。保持这个结构，确保消息列表滚动时发送框始终贴在底部，不被键盘或内容顶走。
2. 移动端安全区：
   - 在 `index.html` 和 `index-dev.html` 的 viewport meta 中加上 `viewport-fit=cover`。
   - 给 `#send-message-wrapper`（以及任务 A 的底部 Tab）加 `padding-bottom: env(safe-area-inset-bottom)`。
   - 移动端可以用 `100dvh` 作为高度兜底，同时保留 `100%` 写法。
3. 布局贴近微信：左侧可以保留语音 `mic`，中间是白色圆角输入框 `#send-message-input`，右侧是 `photo` / `attach_file`，有文字时显示「发送」按钮（微信绿底白字）。现有的附件、语音录制、回复引用（`#reply-quote-preview`）、编辑消息、`sendOnEnter` 设置都要继续可用。
4. 输入框获得焦点、弹出手机键盘时，发送框和最新消息不能被遮挡。可以借助现有的 `viewportHeight`（`TinodeWeb.handleResize()` 已记录）处理。

## 3. 技术约束（硬红线）

1. **严禁修改 Tinode Go 后端**（`tinode/chat`），**严禁改动数据库结构**。本次只动 `tinode/webapp` 前端仓库。
2. **保持现有 Tinode JS SDK（`tinode-sdk`）和后端接口、事件回调完全不变**：不升级或替换 `tinode-sdk`，不改 `webpack.config.js` 里 `tinode-sdk` 的 externals 配置，不改消息收发、订阅、删除、归档等调用的参数和语义。只改前端展示层和前端交互状态。
3. **CSS 严格在现有 `css/base.css` 体系上扩展**：新增变量放进 `:root`，新增规则追加到文件末尾或对应区块，不引入 Tailwind、MUI、Ant Design、Bootstrap 等任何新的 CSS 框架或 UI 组件库，也不新增 npm 运行时依赖。改完后执行 `npm run build:css` 更新 `css/base.min.css`。
4. **移动端优先**：`max-width: 640px`（与 `MEDIA_BREAKPOINT = 640` 一致）时为单栏，在列表页、聊天页、信息页之间切换，复用现有的 `displayMobile` / `mobilePanel` / `infoPanel` 逻辑。桌面端保持三栏可用，不破坏原有功能（通话、转发、置顶消息、回复、附件、语音、壁纸、深色模式、多语言等）。
5. 不使用微信的商标、Logo 或受版权保护的图标素材，只模仿布局和配色。
6. 所有改动在一个新分支上进行（例如 `git checkout -b wechat-ui`），每完成一个任务提交一次，方便回退。

## 4. 工作步骤

1. 阅读 `package.json`、`webpack.config.js`、`src/views/tinode-web.jsx`、`src/views/sidepanel-view.jsx`、`src/views/contacts-view.jsx`、`src/views/messages-view.jsx`、`src/widgets/contact.jsx`、`src/widgets/chat-message.jsx`、`src/widgets/send-message.jsx`、`src/widgets/context-menu.jsx`、`css/base.css`。
2. 先用 `npm ci`（或 `npm install`）安装依赖，执行 `npm run build`，确认原始版本能构建成功。
3. 按任务 C（配色和气泡）→ 任务 E（发送框）→ 任务 D（搜索栏）→ 任务 A（底部 Tab）→ 任务 B（左滑删除）的顺序实现，每步都重新构建并在浏览器里检查。
4. 本地启动验收环境（见第 5 节），逐项核对验收清单。
5. 最后输出：改动文件清单、每个任务的完成情况、验收结果（附截图更好）、未完成或有风险的地方。

## 5. 验收标准

### 5.1 本地启动

```bash
# 1. 构建前端（含 CSS 压缩）
npm ci
npm run build

# 2. 启动 Tinode + PostgreSQL（镜像自带数据库和示例数据）
docker run -d -p 6060:6060 --name tinode-srv tinode/tinode-postgres:latest

# 3. 如需让容器提供你改过的前端：把本仓库目录挂载为静态目录
docker rm -f tinode-srv
docker run -d -p 6060:6060 --name tinode-srv \
  -e EXT_STATIC_DIR=/webapp \
  -v "$(pwd)":/webapp \
  tinode/tinode-postgres:latest

# 4. 浏览器打开
# http://localhost:6060/
```

说明：
- `EXT_STATIC_DIR` 是 Tinode Docker 镜像支持的环境变量，用来指定外部静态文件目录。挂载后如果页面空白，先用 `docker logs tinode-srv` 查看原因，并确认目录里有 `index.html`、`css/`、`umd/`。
- 容器默认会加载示例数据（环境变量 `SAMPLE_DATA`，默认 `data.json`）。测试账号以示例数据为准；也可以自己注册两个新账号，用两个浏览器（或一个普通窗口加一个隐私窗口）分别登录，测试私聊和群聊。
- 开发时也可以用 `index-dev.html`，它直接引用未压缩的 `css/base.css`。

### 5.2 验收清单

- [ ] 打开 `http://localhost:6060/` 后，界面整体是微信风格：浅灰顶栏、浅灰聊天背景、微信绿气泡。
- [ ] 底部三个 Tab（消息 / 通讯录 / 我）可以切换，选中状态正确，刷新后仍停留在当前 Tab。
- [ ] 顶部搜索栏能按名称过滤会话列表，清空后恢复完整列表。
- [ ] 会话列表左滑能露出「删除」（以及可选的「不显示」），删除前有确认，确认后会话从列表消失；桌面端原有的右键菜单仍可用。
- [ ] 一对一私聊：双方收发消息正常，对方消息在左侧白底，自己的消息在右侧微信绿 `#95EC69`，时间分隔条样式正确。
- [ ] 群聊：收发消息正常，对方消息显示头像（和昵称），自己的消息在右侧。
- [ ] 移动端视口宽度 `<= 640px`：单栏显示，列表页 → 聊天页 → 信息页切换正常，聊天页左上角返回键能回到列表，聊天页不显示底部 Tab。
- [ ] 发送框固定在底部，滚动消息时不移动；在带安全区的手机或模拟器上不被底部横条遮挡；弹出键盘后输入框仍可见。
- [ ] 附件、图片、语音、回复、转发、置顶消息、通话等原有功能仍可使用。
- [ ] 桌面端（宽度 > 640px）三栏布局仍可用。
- [ ] 深色模式下文字清晰可读。
- [ ] 浏览器控制台没有报错；`npm run build` 成功。
- [ ] `git diff` 中没有改动 `tinode-sdk` 版本、`webpack.config.js` 的 SDK 配置，也没有任何后端或数据库文件。

===== 提示词结束 =====
