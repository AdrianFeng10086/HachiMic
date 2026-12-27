# 一起改进 HachiMic

**中文** · [English](#contributing-to-hachimic)

谢谢你来帮忙！哪怕只是一句「同一段话在别的浏览器里能听见，在 Safari 里没声音」，也能帮我们找到排查的方向。欢迎[开个 Issue](https://github.com/Hajimi0721owo/HachiMic/issues)聊聊。分享用法、补充实测结果或更正署名，提一个文档 PR 就好。

## 用两个 PR 分享代码方案

哈基麦在本机处理声音和文字。为了让大家用得安心，也让你的名字留在项目里，我们把代码方案和贡献记录分开处理。

请在自己的 fork 里，从本仓库最新的 `main` 分别建两个分支。两个 PR 的目标分支都选本仓库的 `main`。

1. **代码 PR，分享你的做法。** 说说你想解决什么、怎么改的、在哪些设备上试过。这份 PR 只供参考，不会合并。采纳后，我们会独立实现和测试，在[更新记录](CHANGELOG.md)里感谢你并附上原 PR 链接。
2. **贡献记录 PR，留下你的署名。** 在另一个分支里，只改 [CONTRIBUTORS.md](CONTRIBUTORS.md)。照着已有的例子加一行，写上你的 GitHub 用户名、贡献内容和代码 PR 链接。我们核对后会合并这份记录，保留你的提交署名。

开好第二个 PR 后，把链接贴回第一个 PR 的描述里，再看一眼第二个 PR 的 **Files changed**，里面应该只有 `CONTRIBUTORS.md`。

想让提交关联到你的 GitHub 账号，可以使用账号绑定的 `noreply` 邮箱。GitHub 的 Contributors 名单由平台另行统计。

如果你让 Agent 帮忙，可以把这句话交给它。

> 请读 CONTRIBUTING.md，按双 PR 流程准备两个独立分支。先给我看代码改动和署名草稿，确认后再提交，记得让两个 PR 互相链接。

## 分享测试结果

写上系统、浏览器、使用的模型和复现步骤就很有帮助。可以用随附音色和一句虚构台词来演示。请把私人录音、声纹、真实对话、访问令牌和本机路径留在自己的设备上。更多例子见[本地验收说明](docs/validation.md)。

---

## Contributing to HachiMic

Thanks for helping out! A short [issue](https://github.com/Hajimi0721owo/HachiMic/issues) describing what you heard and what you expected is a great start. For a tip, a test report or a credit correction, one documentation PR is enough.

HachiMic handles voice and text on your device. To protect that data and give you credit, we review code proposals and contributor entries separately. In your fork, start two independent branches from the latest upstream `main` and target this repository’s `main` with both PRs.

1. **Open the code PR first.** Describe the problem, your approach and what you tested. We use this PR for reference and won’t merge it. If we adopt your idea, we implement and test it ourselves and credit you in the [changelog](CHANGELOG.md) with a link to the original PR.
2. **Open a credit PR from the other branch.** Add one line to [CONTRIBUTORS.md](CONTRIBUTORS.md) with your GitHub username, a short description and a link to the code PR. Link back to the credit PR from the code PR description. We’ll review and merge the entry with your commit authorship intact.

Check that **Files changed** in the second PR shows only `CONTRIBUTORS.md`. You can use your GitHub `noreply` address to link your commit to your account. GitHub calculates its Contributors list separately.

For testing, share your OS, browser, model and steps to reproduce. Try the bundled voice with a made-up line. Keep private recordings, voiceprints, conversations, tokens and local paths off GitHub. See our [testing notes in Chinese](docs/validation.md).

If you use an agent, try this prompt.

> Read CONTRIBUTING.md and prepare the two PRs on independent branches. Show me the code changes and draft credit first. Wait for my approval before opening the PRs, then link them to each other.
