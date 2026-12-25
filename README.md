# unslop-ui

一个 Agent Skill：排查并去掉界面里常见的「AI 生成感」。

- 英文版：[SKILL.md](./SKILL.md)
- 中文版：[SKILL.zh.md](./SKILL.zh.md)

## 安装

### 方式一：发提示词让 AI 装

把下面这段发给 Claude Code、Cursor 或 Codex：

```
请从 https://github.com/lthero-big/unslop-ui 安装 unslop-ui 这个 skill，放到当前工具读取 skills 的目录。默认使用英文版 SKILL.md。如果我要中文版，请改用 SKILL.zh.md，并把它作为 SKILL.md 安装。
```

### 方式二：手动安装

```bash
git clone https://github.com/lthero-big/unslop-ui.git ~/.claude/skills/unslop-ui
```

改用中文版：

```bash
cp ~/.claude/skills/unslop-ui/SKILL.zh.md ~/.claude/skills/unslop-ui/SKILL.md
```

## 内容概览

### 1. 去掉彩色左边框（No colored left borders）

去掉卡片左侧的彩色竖边，改用留白或细横线。

![去掉彩色左边框](assets/01-no-colored-left-borders.png)

### 2. 删掉多余解释文案（Delete extra text）

删掉标题、字段和按钮下面重复说明的小字。

![删掉多余解释文案](assets/02-delete-extra-text.png)

### 3. 不要弹窗套弹窗（Never nest modals）

把多层弹窗收成一层，附属选择放回当前表单。

![不要弹窗套弹窗](assets/03-never-nest-modals.png)

### 4. 写直白文案（Write plain copy）

把拟人、抖机灵的句子改回功能名词。

![写直白文案](assets/04-write-plain-copy.png)

### 5. 审完再多删一轮（Critique it, then delete more）

去掉欢迎语和装饰性统计卡，直接进入列表。

![审完再多删一轮](assets/05-critique-and-delete-more.png)

### 6. 徽章只留给异常状态（Badges are for exceptions）

正常状态用纯文本，只有异常保留彩色徽章。

![徽章只留给异常状态](assets/06-badges-are-for-exceptions.png)

### 7. 不要出现布局跳动（No layout shift）

说明放在按钮上方，主按钮固定在底部。

![不要出现布局跳动](assets/07-no-layout-shift.png)

### 8. 让整行都能点击（Make the full row clickable）

去掉单独的 View 按钮，整行可点，行尾用箭头。

![让整行都能点击](assets/08-make-full-row-clickable.png)

### 9. 研究真实应用（Study real apps）

字段分组，把总价和下单按钮放进底部固定栏。

![研究真实应用](assets/09-study-real-apps.png)

### 10. 只用一种通用骨架屏（Use one skeleton）

加载态用统一的横向灰条，不用拟合布局的大色块。

![只用一种通用骨架屏](assets/10-use-one-skeleton.png)

## 来源

- gokhan（[@gkurttech](https://x.com/gkurttech)），[How to unslop your UI, part 1](https://x.com/gkurttech/status/2136014514784989589)

## License

MIT-NC，即 MIT + NO CLAUDE License（MITNC-1.0），见 [LICENSE](./LICENSE)。除 Anthropic, PBC 及其关联方、代表其行事的人员和由其运营的系统外，其他人按 MIT 式条款使用、复制、修改、分发和销售。原文见 [the-shop/mitnc](https://github.com/the-shop/mitnc/blob/v1.0/LICENSE)。
