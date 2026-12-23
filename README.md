# English Standup Rehearsal · MirrorSay 像话口语

Turn rough notes into a short English stand-up, say it out loud and handle one awkward follow-up. Keep the difference between “I’ll update you on Friday” and “We’ll ship on Friday” clear.

**[Practise in your browser · 直接练三句](https://mirrorsay.com/standup/?via=github)** · [Sample TXT](examples/standup.txt) · [Bilingual practice cards · 中英跟练图卡](https://mirrorsay.com/standup/standup-cards-zh.zip) · [30-second demo · 视频示范](https://mirrorsay.com/standup/standup-demo.mp4) · [Read the skill](skills/english-standup-rehearsal/SKILL.md)

## Try it

> Help me rehearse tomorrow’s English stand-up. I fixed the export bug. We’re waiting on regression tests. I'll have an update on Friday, but there's no launch date yet. Put me on the spot.

> 帮我彩排英文晨会。昨天修好了导出问题，还在等回归测试。周五我会同步进展，上线日期还没定。请追问我一句。

Try answering “Can I tell the client we're going live on Friday?” without looking at your notes. The assistant checks whether your answer changes the promise. Ask for a bilingual TXT if you want to practise on your phone.

## Install on a project

With the [skills CLI](https://github.com/vercel-labs/skills), pick your assistant when prompted.

```sh
npx skills add klarm/mirrorsay-skills --skill english-standup-rehearsal
```

For OpenClaw, use the [ClawHub listing](https://clawhub.ai/hayden-xiong/skills/english-standup-rehearsal) or the ClawHub CLI.

```sh
clawhub install @hayden-xiong/english-standup-rehearsal
```

In Claude Code you can alternatively add this marketplace, then install the plugin.

```text
/plugin marketplace add klarm/mirrorsay-skills
/plugin install mirrorsay@mirrorsay-skills
```

For manual installation, extract the [skill ZIP](https://mirrorsay.com/standup/english-standup-rehearsal.zip) into the skills directory your assistant reads. For example, use `.agents/skills/` for a Codex project or `.claude/skills/` for a Claude Code project. Keep the folder containing `SKILL.md`. Use just one install method.

## 使用方法

选一种安装方式即可。没有安装 Skill 的助手也可以参考上面的提示词。用中文提供去敏后的工作要点，先试着脱稿说一遍，再回答同事的追问。要回听时，复制中英对照的几行到[网页练习](https://mirrorsay.com/standup/?via=github#paste)，或在像话口语里选「导入材料 → 文字」。

## Privacy and scope

This text-only skill runs in your assistant. It has no scripts, external calls, API keys or background access. Your assistant's own data policy still applies. Leave names, credentials and private details out of notes. The optional practice page starts with a local preview. Uploading a line for phone practice or sending audio for speech recognition requires a separate action. Read the notice on the page before using either feature.

The skill instructions and examples are available under [MIT-0](https://spdx.org/licenses/MIT-0.html). The MirrorSay name, icon, video, cards and hosted service are excluded.

[MirrorSay · 像话口语](https://mirrorsay.com/)
