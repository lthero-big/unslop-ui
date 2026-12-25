# unslop-ui

一个 Agent Skill：把「让界面显得像 AI 生成的 10 个细节」和对应改法，变成编写、重构或评审 UI 时可以直接套用的规则。

编写、重构或评审网页和应用 UI 时，用来快速排查并消除常见的「AI 生成感」：彩色左边框、多余解释文案、弹窗套弹窗、拟人文案、装饰性统计卡、满屏状态徽章、布局跳动、整行不可点、机械堆叠的页面、过度拟合的骨架屏。规则全文见 [SKILL.md](./SKILL.md)。

## 内容概览

| # | 规则 | 典型 AI 味 | 改法 |
| --- | --- | --- | --- |
| 1 | 去掉彩色左边框（No colored left borders） | 卡片或列表项左侧一条粗的彩色竖边框 | 去掉左边框，用留白或极细的浅色横线区分 |
| 2 | 删掉多余解释文案（Delete extra text） | 标题、字段、按钮下都有一句小号说明 | 只保留必要的标签和主操作 |
| 3 | 不要弹窗套弹窗（Never nest modals） | 弹窗里再开弹窗，层层嵌套 | 拍平成单层，附属选择放回当前表单 |
| 4 | 写直白文案（Write plain copy） | 「Your files, finally free」这类拟人文案 | 改回 Files、Storage、Backups 这类功能名词 |
| 5 | 审完再多删一轮（Critique it, then delete more） | 欢迎语和占掉半屏的统计卡压住真正的列表 | 删掉装饰，直接从导航和列表开始 |
| 6 | 徽章只留给异常状态（Badges are for exceptions） | 每一行都有彩色状态徽章 | 正常状态用纯文本，只给异常保留徽章 |
| 7 | 不要出现布局跳动（No layout shift） | 展开交互时把主按钮往下顶 | 说明放在按钮上方，主按钮固定在底部 |
| 8 | 让整行都能点击（Make the full row clickable） | 只能点行尾小小的 View | 整行可点，行尾改成右箭头 |
| 9 | 研究真实应用（Study real apps） | 结账页把 Total、表单、按钮从上到下堆叠 | 字段分组，Total 和主按钮放进底部固定栏 |
| 10 | 只用一种通用骨架屏（Use one skeleton） | 用几个大矩形拟合复杂布局 | 统一用简洁的横向灰条骨架 |

另有 10 条可勾选的交付前自检，见 [SKILL.md](./SKILL.md)。

## 安装

把本仓库克隆到你的 Agent 的 skills 目录即可。以 Claude Code 为例：

```bash
git clone https://github.com/lthero-big/unslop-ui.git ~/.claude/skills/unslop-ui
```

其他兼容 Agent Skills 规范的工具同理：把 `unslop-ui` 文件夹（含 `SKILL.md`）放进它读取 skills 的目录。

## 使用

装好后无需配置：在编写、重构或评审网页和应用 UI 时，Agent 会按 skill 描述自动触发；也可以在对话里直接点名，例如「用 unslop-ui 检查一下这个界面有没有 AI 生成感」。

## 参考

- 原视频与帖子：gokhan（[@gkurttech](https://x.com/gkurttech)），[How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589)
- 推荐帖：Una（[@Una](https://x.com/Una)），[Solid suggestions here](https://x.com/Una/status/2136208344377434403)

## License

MIT，见 [LICENSE](./LICENSE)。
