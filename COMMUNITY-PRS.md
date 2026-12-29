# 社区 PR 集成分支说明（community-integration）

本文档记录 fork 的 `community-integration` 分支内容。该分支基于上游快照 `a0435a7`，从上游 Pull Request 中筛选并合入了 **27 个 PR**，另有 **10 个 PR 未合入**；同时包含 **5 项基于上游 Issue 的社区补充修复**（覆盖 7 个 Issue），以及 **3 项本 fork 自主修复**（[PR #240](https://github.com/HloongDev/Lumedesktop/pull/240) 尚待上游合并，Windows 10 静态壁纸材质兜底，以及待办新建/编辑输入卡顿修复，已提交上游 [PR #280](https://github.com/HloongDev/Lumedesktop/pull/280)）。

合入的 PR 均保留了原作者和原始提交历史，通过独立 merge commit 逐个合入；这样可以按 PR 追溯来源，也方便后续向上游拆分提交。PR #226 以 cherry-pick 上游提交的方式合入；PR #151 的完整实现（含前置静态壁纸提交）也已合入，并附带一个 MSVC `/WX` 测试编译修正提交。

## 已合入的 PR（27 个）

| PR | 原作者 | 内容 | 合并提交 |
|---|---|---|---|
| [#225](https://github.com/HloongDev/Lumedesktop/pull/225) | [@Kevin-123680](https://github.com/Kevin-123680) | 桌面图标启动失败后保持重试 | `3c584ed` |
| [#204](https://github.com/HloongDev/Lumedesktop/pull/204) | [@Kevin-123680](https://github.com/Kevin-123680) | 预热 UI 完整性校验，加快管理器启动 | `eca162d` |
| [#23](https://github.com/HloongDev/Lumedesktop/pull/23) | [@jiale-hb](https://github.com/jiale-hb) | 支持 MSVC 14.51（VS 2026）与非标准 VS 安装路径 | `234f20a` |
| [#32](https://github.com/HloongDev/Lumedesktop/pull/32) | [@XIANetchan](https://github.com/XIANetchan) | 玻璃材质不再显示已经离开屏幕的窗口 | `8780aaf` |
| [#33](https://github.com/HloongDev/Lumedesktop/pull/33) | [@XIANetchan](https://github.com/XIANetchan) | 非打包构建也可使用无边框捕获，修复玻璃整片透明 | `5b87d79` |
| [#55](https://github.com/HloongDev/Lumedesktop/pull/55) | [@XIANetchan](https://github.com/XIANetchan) | Dock 收纳重命名时把键盘焦点交给输入框 | `cfc8e05` |
| [#56](https://github.com/HloongDev/Lumedesktop/pull/56) | [@XIANetchan](https://github.com/XIANetchan) | Dock 忽略偏好文件中当前版本不认识的键 | `7fe0faa` |
| [#59](https://github.com/HloongDev/Lumedesktop/pull/59) | [@XIANetchan](https://github.com/XIANetchan) | 预置每用户 UI 镜像，防止清理软件破坏界面 | `1661132` |
| [#102](https://github.com/HloongDev/Lumedesktop/pull/102) | [@YangSamT9](https://github.com/YangSamT9) | 平衡模式游戏时暂停组件玻璃材质，稳定另一屏幕帧率 | `ef50ab0` |
| [#103](https://github.com/HloongDev/Lumedesktop/pull/103) | [@YangSamT9](https://github.com/YangSamT9) | 修复 Windows PowerShell 5.1 下 minimize host 构建 | `fc7edc7` |
| [#115](https://github.com/HloongDev/Lumedesktop/pull/115) | [@Hr-byte-art](https://github.com/Hr-byte-art) | 图标收纳支持手动纠正自动归类：拖到哪个标签就留在哪 | `dac42b1` |
| [#125](https://github.com/HloongDev/Lumedesktop/pull/125) | [@Hr-byte-art](https://github.com/Hr-byte-art) | 从 Lume 内打开的文件夹窗口不再被桌面组件遮挡 | `7ae50bf` |
| [#136](https://github.com/HloongDev/Lumedesktop/pull/136) | [@XIANetchan](https://github.com/XIANetchan) | Dock 显示运行中的 UWP 应用并解析其打包图标 | `8f3e127` |
| [#141](https://github.com/HloongDev/Lumedesktop/pull/141) | [@XIANetchan](https://github.com/XIANetchan) | 对齐内置任务栏组件与 1.1.7 发布载荷 | `218d8ae` |
| [#144](https://github.com/HloongDev/Lumedesktop/pull/144) | [@XIANetchan](https://github.com/XIANetchan) | 为 Dock 图标增加按下反馈 | `6124475` |
| [#153](https://github.com/HloongDev/Lumedesktop/pull/153) | [@LDY666-char](https://github.com/LDY666-char) | 模块标签按文字宽度自适应 | `0b0096a` |
| [#154](https://github.com/HloongDev/Lumedesktop/pull/154) | [@LDY666-char](https://github.com/LDY666-char) | 灵动岛新增企业微信消息提醒 | `2ffc94a` |
| [#161](https://github.com/HloongDev/Lumedesktop/pull/161) | [@xiaosus001](https://github.com/xiaosus001) | 启动台 1:1 跟手横向滑动、惯性锁与更平滑的打开动画 | `ca92803` |
| [#164](https://github.com/HloongDev/Lumedesktop/pull/164) | [@xiaosus001](https://github.com/xiaosus001) | 解耦启动台材质与 Dock 材质设置 | `19a27ff` |
| [#192](https://github.com/HloongDev/Lumedesktop/pull/192) | [@RunXueJia](https://github.com/RunXueJia) | 全屏游戏时副屏音乐组件继续更新 | `67c228a` |
| [#194](https://github.com/HloongDev/Lumedesktop/pull/194) | [@Starfie1d1272](https://github.com/Starfie1d1272) | 任务栏部分隐藏失败时恢复原生任务栏 | `028081a` |
| [#195](https://github.com/HloongDev/Lumedesktop/pull/195) | [@Starfie1d1272](https://github.com/Starfie1d1272) | Dock 按 AppUserModelID 独立识别已安装的 Web 应用 | `fcd4683` |
| [#199](https://github.com/HloongDev/Lumedesktop/pull/199) | [@mingzijiaosha](https://github.com/mingzijiaosha) | 限制磨砂玻璃灵动岛重绘频率，降低展开时核显占用 | `8991071` |
| [#206](https://github.com/HloongDev/Lumedesktop/pull/206) | [@yingzecai](https://github.com/yingzecai) | 灵动岛新增通用本地 JSON 状态小组件 | `f1b66a4` |
| [#213](https://github.com/HloongDev/Lumedesktop/pull/213) | [@yingzecai](https://github.com/yingzecai) | 新增独立「隐藏 Windows 任务栏」开关 | `4e0454b` |
| [#226](https://github.com/HloongDev/Lumedesktop/pull/226) | [@Kevin-123680](https://github.com/Kevin-123680) | 修复与 Wallpaper Engine 冲突导致的开机黑屏问题（cherry-pick 上游提交 `926918f`） | `0d07144` |
| [#151](https://github.com/HloongDev/Lumedesktop/pull/151) | [@maple-pwn](https://github.com/maple-pwn) | 限制 WGC 失败重试，桌面捕获不可用时复用静态壁纸（含前置静态壁纸共享提交；测试编译修正见 `2180a13`） | `1734b13`、`31f5896` |

## 基于 Issue 的社区补充修复（5 项，覆盖 7 个 Issue）

以下改动直接在上游源码上实现，不来自已合并的 PR：

| Issue | 报告者 | 修复内容 | 提交 |
|---|---|---|---|
| [#45](https://github.com/HloongDev/Lumedesktop/issues/45)、[#131](https://github.com/HloongDev/Lumedesktop/issues/131) | [@kevin819931-lgtm](https://github.com/kevin819931-lgtm)、[@shijingjing4223-del](https://github.com/shijingjing4223-del) | 点击灵动岛通知时，允许枚举并恢复被隐藏到托盘的微信/QQ/企业微信主窗口（`SW_SHOW`/`SW_RESTORE`、前台激活与输入队列附加） | `5a9c327` |
| [#201](https://github.com/HloongDev/Lumedesktop/issues/201) | [@Martin2324-cloud](https://github.com/Martin2324-cloud) | 灵动岛启用时，番茄钟专注/休息阶段结束改为弹出灵动岛瞬时通知并写入历史；岛关闭时保持原有立即写入历史的行为 | `607ef6a` |
| [#97](https://github.com/HloongDev/Lumedesktop/issues/97) | [@15957175754-rgb](https://github.com/15957175754-rgb) | 封面 HTTP 响应校验接受 `image/jpg`、大小写与参数变体，修复网易云封面导致系统媒体会话不发布封面 | `1ab5a20` |
| [#43](https://github.com/HloongDev/Lumedesktop/issues/43)、[#98](https://github.com/HloongDev/Lumedesktop/issues/98) | [@wutianyu1949-dotcom](https://github.com/wutianyu1949-dotcom)、[@15957175754-rgb](https://github.com/15957175754-rgb) | 网易云歌词新旧接口请求显式携带 `lv=-1&kv=-1&tv=-1`，获取最新版本歌词，避免默认版本命中空记录 | `6cb6a1f` |
| [#200](https://github.com/HloongDev/Lumedesktop/issues/200) | [@gmlWere22](https://github.com/gmlWere22) | 修复第 1 项：收纳组弹出面板只缓存前 4 个图标的问题，改为预取收纳组全部成员；该 Issue 中的收藏组热加载与「文件夹自动成组」建议未包含在本修复中 | `d0e57fa` |

## 本 fork 自主修复（3 项）

| PR / 项目 | 作者 | 问题 | 修复内容 | 提交 |
|---|---|---|---|---|
| [#240](https://github.com/HloongDev/Lumedesktop/pull/240) | [@Kevin-123680](https://github.com/Kevin-123680) | 纯桌面焦点下点击 Dock 开始菜单无反应；原实现注入 Win 键，在 Win 键被锁或部分 Windows 11 场景下会静默失败（QQ 群反馈，对应录屏复现）；上游 Issue #119 也提到 Win 键被锁会导致 Dock 开始菜单点不出来 | Dock 开始菜单普通左键保持先发送 Win 键；若 150ms 内未检测到开始菜单出现，自动发送 `Ctrl+Esc` 兜底；点击前开始菜单已打开时保持 Win 键 toggle，不触发兜底；右键 `Win+X` 保持不变；补充按住 Esc 时的输入守卫并更新单元测试。上游 1.2.0 已移除 `apps/shell` 公开源码，PR 尚待维护者按 1.2.0 结构同步或合并 | `9037ef2`（PR 分支提交 `c8e30f2`） |
| Windows 10 材质兜底 | [@Kevin-123680](https://github.com/Kevin-123680) | Windows 10 缺少 `IsBorderRequired`，`LumeGlass` 初始化报 `CaptureBorderControlUnavailable hr=0x80070032`，液态/磨砂等材质全部走 `transparent-fallback`，界面看起来“换不了材质” | 引入上游 1.2.0 的静态壁纸读取与纹理缓存逻辑（`wallpaper_pixels.h`、`wallpaper_texture.h`），在 Win10 初始化遇到 `ERROR_NOT_SUPPORTED` 时降级为静态壁纸场景兜底，通过 `sceneBlitRect` 着色器把系统壁纸绘制进玻璃场景，液态与磨砂均能正常显示；Win11 原生捕获路径不变。兜底底图取 Windows 系统静态壁纸，动态壁纸场景下可能与视频画面不一致 | `3da9ad9` |
| 待办输入优化 | [@Kevin-123680](https://github.com/Kevin-123680) | 新建/编辑待办时在标题或备注框中输入文字（尤其是中文拼音组合）明显卡顿；每次按键触发整窗 `Print()` 重绘所有原生控件（约 40–50ms），且圆角 `PresentOpaque` 逐像素计算整窗 `hypot` | 待办窗口改为缓存不含当前编辑框的静态表单底图，输入/选择/IME 组合及光标闪烁时只恢复编辑框区域并单独重绘当前 `EDIT`，仅上传增量帧；同时移除 `WM_CHAR`/`WM_KEYDOWN`/`WM_KEYUP`/IME 事件对整窗重绘的触发，圆角像素只处理四角范围。实测单次输入从约 48–54ms 降至约 3–6ms（首字符切换保存按钮状态仍有一次整窗刷新），原生待办、日历待办窗口测试与拼音组合/删除输入检查通过 | `8fc346c` |

## 未合入的 PR（10 个）

| PR | 原作者 | 标题 | 未合入原因 |
|---|---|---|---|
| [#7](https://github.com/HloongDev/Lumedesktop/pull/7) | [@xjxjdnsnak-cell](https://github.com/xjxjdnsnak-cell) | 修复 Dock 和启动台打开应用时工作目录错误 | 上游基线已包含同类工作目录修复，重复合入没有收益 |
| [#114](https://github.com/HloongDev/Lumedesktop/pull/114) | [@Hr-byte-art](https://github.com/Hr-byte-art) | 设置用户数据目录「更改…」只响应一次且无反馈 | 上游基线已修复该设置交互问题，无需重复合入 |
| [#84](https://github.com/HloongDev/Lumedesktop/pull/84) | [@wwww-start](https://github.com/wwww-start) | 修复灵动岛下拉跟手延迟、展开白块闪烁与玻璃同步跳变 | 与同作者更大范围的 #87 重叠且已被 #87 包含；单独合入会与 #87 产生路径冲突 |
| [#87](https://github.com/HloongDev/Lumedesktop/pull/87) | [@wwww-start](https://github.com/wwww-start) | 灵动岛展开卡顿与材质闪烁、卡片拖拽排序、三材质系统托盘弹窗 | 改动范围大，涉及灵动岛与托盘多模块重构；与已合入的 #154、#206、#213 等存在重叠/冲突，整包合入风险过高，未纳入 |
| [#22](https://github.com/HloongDev/Lumedesktop/pull/22) | [@yjitiu](https://github.com/yjitiu) | 帧预算、玻璃材质可见性、壁纸遮挡与灵动岛材质迁移 | 一次包含多个子系统的较大重构，与已合入的玻璃和灵动岛改动重叠且冲突较深，未纳入 |
| [#70](https://github.com/HloongDev/Lumedesktop/pull/70) | [@wynxing](https://github.com/wynxing) | 合并 LumeMusicHost 与 LumeIconHost 到 LumeShell 内进程 | 主机进程架构级重构，影响面大、验证成本高，且与当前分支多个组件改动冲突，未纳入 |
| [#169](https://github.com/HloongDev/Lumedesktop/pull/169) | [@wwww-start](https://github.com/wwww-start) | 多材质开始菜单与托盘、统一过渡动画及核显性能优化 | 跨开始菜单、托盘、动画和性能的大功能改造，与已合入的 #213、#199 及未合入的 #87 重叠，冲突面大，未纳入 |
| [#170](https://github.com/HloongDev/Lumedesktop/pull/170) | [@Nyctflora](https://github.com/Nyctflora) | Dock/图标收纳/Windows 拖拽打开、激活、稳定性与渲染优化 | 多模块大型修复与优化包，和已合入的 #115、#125、#144、#195 等冲突面很大，整包风险过高，未纳入 |
| [#175](https://github.com/HloongDev/Lumedesktop/pull/175) | [@xianshengyao180-gif](https://github.com/xianshengyao180-gif) | 3D Stage Manager、通用灵动岛通知、置顶玻璃同步与托盘激活修复 | 超大新功能合集，横跨 Stage Manager、灵动岛、玻璃和托盘；与已合入的 #154、#206 等重叠且冲突深，未纳入 |
| [#184](https://github.com/HloongDev/Lumedesktop/pull/184) | [@OceanCam](https://github.com/OceanCam) | 灵动岛边缘调节与 Agent 提醒、任务栏分场景样式及壁纸开关 | 多特性大 PR，横跨灵动岛、任务栏和壁纸，与已合入的 #206、#213 等存在重叠和冲突，未纳入 |

## 说明

- 合入原则：优先选择改动聚焦、彼此依赖少、可以在当前 Windows 环境验证的 PR；保留原作者提交历史。
- Issue 补充修复（`#45/#131`、`#201`、`#97`、`#43/#98`、`#200`）为本 fork 在社区版中直接实现并验证的改动，不属于合并上游 PR；对应 Issue 的原始报告者见上表。PR #240（Dock 开始菜单 Win 键 + Ctrl+Esc 兜底）同样为本 fork 自主实现，已提交上游 PR，但尚未合并；上游 1.2.0 移除 `apps/shell` 公开源码，后续需按上游新结构同步或移植。Windows 10 静态壁纸材质兜底同样为本 fork 自主实现，已在本机 Windows 10 19045 上验证液态/磨砂显示正常；该兜底使用系统静态壁纸，不等同于 Win11 原生窗口捕获。待办输入优化为本 fork 自主实现，针对本机社区版实测的整窗重绘瓶颈，已通过输入延迟基准与界面渲染检查；上游 1.2.0 完整源码公开后，已按 1.2.0 的 `calendar_todo_ui.cpp` 重新移植（保留入场/退场动画），并提交上游 [PR #280](https://github.com/HloongDev/Lumedesktop/pull/280)（尚未合并），在上游 main 构建上实测连续输入约 5 ms/键。
- 未合入不等于质量差，主要是为避免在同一个集成分支里引入过大的重构、重复实现或难以人工消解的冲突；后续仍可按需单独评估这些 PR。
- 本分支的构建与验证信息见 [`BUILDING.md`](BUILDING.md)。