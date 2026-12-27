# 社区 PR 集成分支说明（community-integration）

本文档记录 fork 的 `community-integration` 分支内容。该分支基于上游快照 `a0435a7`，从上游 Pull Request 中筛选并合入了 **25 个 PR**，其余 **11 个 PR 未合入**。

合入的 PR 均保留了原作者和原始提交历史，通过独立 merge commit 逐个合入；这样可以按 PR 追溯来源，也方便后续向上游拆分提交。`community-integration` 不包含 PR #226（Wallpaper Engine 冲突修复），它单独位于 fork 的 `main` 分支。

## 已合入的 PR（25 个）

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

## 未合入的 PR（11 个）

| PR | 原作者 | 标题 | 未合入原因 |
|---|---|---|---|
| [#7](https://github.com/HloongDev/Lumedesktop/pull/7) | [@xjxjdnsnak-cell](https://github.com/xjxjdnsnak-cell) | 修复 Dock 和启动台打开应用时工作目录错误 | 上游基线已包含同类工作目录修复，重复合入没有收益 |
| [#114](https://github.com/HloongDev/Lumedesktop/pull/114) | [@Hr-byte-art](https://github.com/Hr-byte-art) | 设置用户数据目录「更改…」只响应一次且无反馈 | 上游基线已修复该设置交互问题，无需重复合入 |
| [#84](https://github.com/HloongDev/Lumedesktop/pull/84) | [@wwww-start](https://github.com/wwww-start) | 修复灵动岛下拉跟手延迟、展开白块闪烁与玻璃同步跳变 | 与同作者更大范围的 #87 重叠且已被 #87 包含；单独合入会与 #87 产生路径冲突 |
| [#87](https://github.com/HloongDev/Lumedesktop/pull/87) | [@wwww-start](https://github.com/wwww-start) | 灵动岛展开卡顿与材质闪烁、卡片拖拽排序、三材质系统托盘弹窗 | 改动范围大，涉及灵动岛与托盘多模块重构；与已合入的 #154、#206、#213 等存在重叠/冲突，整包合入风险过高，未纳入 |
| [#151](https://github.com/HloongDev/Lumedesktop/pull/151) | [@maple-pwn](https://github.com/maple-pwn) | 限制 WGC 失败重试，桌面捕获不可用时复用静态壁纸 | 改动集中在玻璃/桌面捕获失败降级链路，改动面较大，和已合入的 #32、#33 有重叠与冲突风险，未纳入 |
| [#22](https://github.com/HloongDev/Lumedesktop/pull/22) | [@yjitiu](https://github.com/yjitiu) | 帧预算、玻璃材质可见性、壁纸遮挡与灵动岛材质迁移 | 一次包含多个子系统的较大重构，与已合入的玻璃和灵动岛改动重叠且冲突较深，未纳入 |
| [#70](https://github.com/HloongDev/Lumedesktop/pull/70) | [@wynxing](https://github.com/wynxing) | 合并 LumeMusicHost 与 LumeIconHost 到 LumeShell 内进程 | 主机进程架构级重构，影响面大、验证成本高，且与当前分支多个组件改动冲突，未纳入 |
| [#169](https://github.com/HloongDev/Lumedesktop/pull/169) | [@wwww-start](https://github.com/wwww-start) | 多材质开始菜单与托盘、统一过渡动画及核显性能优化 | 跨开始菜单、托盘、动画和性能的大功能改造，与已合入的 #213、#199 及未合入的 #87 重叠，冲突面大，未纳入 |
| [#170](https://github.com/HloongDev/Lumedesktop/pull/170) | [@Nyctflora](https://github.com/Nyctflora) | Dock/图标收纳/Windows 拖拽打开、激活、稳定性与渲染优化 | 多模块大型修复与优化包，和已合入的 #115、#125、#144、#195 等冲突面很大，整包风险过高，未纳入 |
| [#175](https://github.com/HloongDev/Lumedesktop/pull/175) | [@xianshengyao180-gif](https://github.com/xianshengyao180-gif) | 3D Stage Manager、通用灵动岛通知、置顶玻璃同步与托盘激活修复 | 超大新功能合集，横跨 Stage Manager、灵动岛、玻璃和托盘；与已合入的 #154、#206 等重叠且冲突深，未纳入 |
| [#184](https://github.com/HloongDev/Lumedesktop/pull/184) | [@OceanCam](https://github.com/OceanCam) | 灵动岛边缘调节与 Agent 提醒、任务栏分场景样式及壁纸开关 | 多特性大 PR，横跨灵动岛、任务栏和壁纸，与已合入的 #206、#213 等存在重叠和冲突，未纳入 |

## 说明

- 合入原则：优先选择改动聚焦、彼此依赖少、可以在当前 Windows 环境验证的 PR；保留原作者提交历史。
- 未合入不等于质量差，主要是为避免在同一个集成分支里引入过大的重构、重复实现或难以人工消解的冲突；后续仍可按需单独评估这些 PR。
- 本分支的构建与验证信息见 [`BUILDING.md`](BUILDING.md)。