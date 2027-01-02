# tutorial-creator

![Version](https://img.shields.io/github/v/tag/Terryc21/tutorial-creator?label=version) ![Last commit](https://img.shields.io/github/last-commit/Terryc21/tutorial-creator) ![Stars](https://img.shields.io/github/stars/Terryc21/tutorial-creator?style=flat) ![Issues](https://img.shields.io/github/issues/Terryc21/tutorial-creator) ![License](https://img.shields.io/github/license/Terryc21/tutorial-creator)

**Understand the code in your own project, including the code AI wrote for you.**

tutorial-creator is a free skill for [Claude Code](https://claude.com/claude-code). You choose
something to learn from, such as the session you just finished, a file in your project, or a web
page, and it writes you a lesson. For your own code, the lesson explains what each line does and why it's written that
way, with short quizzes to check whether it stuck.

**Your lessons build on each other.** They're numbered in order, and the skill keeps track of
what you've already learned. If a lesson about your code depends on an idea you haven't been
taught, it offers to write a short extra lesson to fill that gap.

It works with Swift, TypeScript, Python, and Rust, and it also runs in [Codex](#codex).

**[Install](#install)** ·
**[Your first lesson](#your-first-lesson)** ·
**[See a real lesson](skills/tutorial-creator/examples/Day16-CapturedSelfStaleness-Annotated.md)** ·
**[All commands](USAGE.md)** ·
**[My other skills](#more-from-me)**

---

## Install

You need [Claude Code](https://code.claude.com/docs/en/setup) first. Then pick **one** of these
three ways. The first two install the same plugin. The third is for people who want to read the
files before using them.

### From inside Claude Code

Paste this into the Claude Code prompt:

```text
/plugin install tutorial-creator --marketplace Terryc21/tutorial-creator
```

Claude Code may ask you to confirm adding the marketplace (this repo) and to choose where to
install. Press `y`, then pick **Install for you**.

If Claude Code doesn't accept that command, your copy is probably an older one. Run
`claude update` in your terminal, start Claude Code again, and retry.

### From your terminal

Paste both lines into your normal terminal window, not into Claude Code:

```bash
claude plugin marketplace add Terryc21/tutorial-creator
claude plugin install tutorial-creator@tutorial-creator
```

The first line tells Claude Code where to find the plugin, which is this repo. The second
installs it. If Claude Code was already open, type `/reload-plugins` there or restart it.

### From GitHub, by cloning

This downloads the repo into Claude Code's skills folder. Paste it into your terminal:

```bash
git clone https://github.com/Terryc21/tutorial-creator ~/.claude/skills/tutorial-creator
```

Then restart Claude Code.

### Check that it worked

Type this in Claude Code:

```text
/tutorial-creator:tutorial-creator
```

You should see a menu asking what you want to do.

<details>
<summary><strong>Update or remove it</strong></summary>

Use the commands that match how you installed it. They only work on a copy you already have, so
if you're new here, start with [Install](#install).

**If you installed it from inside Claude Code or with `claude plugin install`,** run one of these
in your terminal:

```bash
# Update
claude plugin update tutorial-creator@tutorial-creator

# Remove
claude plugin uninstall tutorial-creator@tutorial-creator
```

If you see `Plugin "tutorial-creator" not found`, your copy wasn't installed this way. Try the
next one.

**If you cloned it or linked it into your skills folder,** this updates it:

```bash
git -C ~/.claude/skills/tutorial-creator pull
```

To remove it, delete `tutorial-creator` from your `~/.claude/skills` folder.

Restart Claude Code afterwards. Removing the skill doesn't touch the lessons it wrote.

</details>

<details>
<summary><strong>Install it for one project only</strong></summary>

In your terminal, go to the project folder and run:

```bash
claude plugin marketplace add Terryc21/tutorial-creator
claude plugin install tutorial-creator@tutorial-creator --scope local
```

</details>

### Codex

Clone the repo and link the skill into your Codex skills folder:

```bash
git clone https://github.com/Terryc21/tutorial-creator ~/src/tutorial-creator
mkdir -p ~/.agents/skills
ln -s ~/src/tutorial-creator/skills/tutorial-creator ~/.agents/skills/tutorial-creator
```

Start it with `$tutorial-creator`. For one project only, link it into that project's
`.agents/skills` folder instead.

---

## Your first lesson

The easiest way to start is with work you just did. At the end of a Claude Code session, type:

```text
Make me a tutorial from this session
```

1. The first time, it asks a few setup questions: which project, where to save lessons, your
   language, and how experienced you are.
2. It lists the things from your session worth learning, such as a bug you fixed or code Claude
   wrote for you.
3. Pick one. About ten minutes later you have a lesson.

If you'd rather use a menu, start the skill with `/tutorial-creator:tutorial-creator` and pick
**"Write a tutorial for myself"**. It asks where the lesson should start.

### What you can make a lesson from

| You have | What to give it |
|:--|:--|
| **A session you're in now** | Say "this session". It finds what's worth teaching and you choose |
| **A file in your project** | The file's name and what you want to understand, such as `SettingsView.swift` and "how this screen saves data" |
| **A topic, but no file** | The topic, such as "error handling". It looks through your project for a good example |
| **A question** | The question, such as "why does my list show up empty?" |
| **A web page** | The page's address (URL): an article, official documentation, or a Stack Overflow answer |
| **A document on your computer** | Where the file is: notes, a saved page, or a PDF |
| **Some other text** | Paste it in: a video transcript, or part of a chat you want to learn from |
| **No idea where to start** | Nothing. It suggests the next topic in a planned order for your language |

For a web page, document, or pasted text, pick **"Notes & synthesis"** in the menu. The lesson
covers what the source says, what it leaves out, and where the same ideas show up in your own
code.

**New to skills?** A skill is a set of written instructions that Claude Code knows how to
follow. You don't need to memorize any commands. This one walks you through every choice.

---

## Why I built it

While building an iOS app with Claude Code, I noticed something uncomfortable: I was producing
Swift faster than I was learning to *read* it. The code worked. I couldn't always have
explained it.

Tutorials didn't help much. They teach with examples like `let x = 5`, and real projects don't
look like that. They're full of async work, state, and decisions somebody made months ago for
reasons nobody wrote down.

I didn't want to stop building and go do exercises. I wanted to learn from the code already
appearing in my own project every day. So I built this.

---

## What a lesson looks like

Every lesson has the same shape:

- **Words you'll need:** only the new ones
- **Quiz first:** what do you already know?
- **The idea:** the pattern in plain terms, before any code
- **Your actual code, annotated:** line by line, from your project
- **What goes wrong:** realistic mistakes and how to fix them
- **Quiz again:** the same ideas, one level deeper
- **Answers:** worked explanations for both quizzes

**[Read a real one →](skills/tutorial-creator/examples/Day16-CapturedSelfStaleness-Annotated.md)**
It covers a production bug where a Mac app's window vanished on save. Three lines of code, and
obvious afterwards.

A lesson explains code. It isn't a code review, so it won't tell you whether a file is safe to
ship. For finding bugs, see [my other skills](#more-from-me).

---

## It notices what you skipped

![tutorial-creator checking lesson 16 for ideas it used but never taught, and proposing two new lessons to fill the gaps](images/tutorial-creator-gap-analysis.png)

After writing a lesson about your code, the skill asks itself: *did this lean on anything I haven't taught yet?*

That screenshot is real. After writing lesson 16, it found two ideas the lesson assumed but had
never covered. It proposed adding them as lessons 9.5 and 15.5, so they slot in without
renumbering everything else.

Without that check, lesson 1 makes sense, lesson 2 is survivable, and lesson 3 is
incomprehensible. The gap was never in lesson 3.

---

## It quizzes you, and you can't grade yourself

The skill keeps the words you've met and how well you know each one: **new**, **reviewing**,
**mastered**, or **confused**.

**You don't set those. You earn them.** Three correct answers in a row moves a word to mastered.
If two of your last three answers are wrong or only half right, it drops to confused. `vocab gap`
shows what you keep getting wrong, and can build your next lesson around it.

The one exception: you can move a word from mastered back to reviewing when you notice you've
forgotten it. Getting back means earning it again.

> Judging your own understanding is the thing people are worst at. A word you *feel* solid on
> and one you can *define from memory* are not the same, and only the second can be measured.

Prefer your own pace? Export the same words as flashcards and study however you like.

---

## What it can do

| | |
|:--|:--|
| **Write a lesson** | From this session, a file, a topic, a question, a web page, a document, or pasted text. See [the full list](#what-you-can-make-a-lesson-from) |
| **Track your vocabulary** | Add words, get quizzed, merge duplicates, and see your gaps |
| **Pull in new words** | Give it a web page, a file, or your current Claude Code session. It drafts a definition for each term worth keeping and asks before saving |
| **Make flashcards** | A deck for Anki (a popular flashcard app), cards to print and cut out, or plain text |
| **Show your progress** | A summary of where you are. Looking never changes anything |
| **Help you write for others** | Turn what you've learned into a Reddit post, a blog post, a book chapter, or documentation, each with its own voice |

**[Full command reference →](USAGE.md)**

---

## Examples

All of these are real output from the skill, not samples written by hand.

- **[The opening screen](skills/tutorial-creator/examples/01-Intro-screen-after-invoking-tutorial-creator-at-end-of-a-session.md):**
  what you see when you start.
- **[Lesson 3, a first SwiftUI view](skills/tutorial-creator/examples/Day03-ScoutResultsLookupView-Annotated.md):**
  early days. The reader could already read this file, but reading it alone hadn't taught them
  anything.
- **[Lesson 16, a closure that read the wrong value](skills/tutorial-creator/examples/Day16-CapturedSelfStaleness-Annotated.md):**
  a real bug, and everything you'd need to never write it.
- **[Lesson 22, checking the whole path](skills/tutorial-creator/examples/Day22-VerifyingTheWholePath-Annotated.md):**
  built from two real bugs rather than one file. The code it walks through is a test file that
  passed both times the bug shipped.
- **[A React hook](skills/tutorial-creator/examples/useDebouncedValue-Annotated.md):** the same
  lesson shape in TypeScript.
- **[A printable flashcard deck](skills/tutorial-creator/examples/vocab-flashcards-print-example.pdf):**
  lesson 3's vocabulary. Print it two-sided, cut along the guides, and each question lines up
  with its answer on the back.

---

## How solid is this?

Version 1 was used daily for six months on a real Swift app before the version 2 rewrite.

- **Best supported:** Swift and SwiftUI. They have the deepest coverage and all but one of the
  examples.
- **Works, less proven:** TypeScript, Python, and Rust. Each has a planned order of topics that
  works, but the React hook is the only example here that isn't Swift.
- **Lightly used:** the styles for writing to other readers. They've been tuned, but haven't
  seen much use beyond my own writing.

**What would help most:** someone using the quiz, `vocab review`, on a non-Swift project for a
few weeks. Does quizzing from memory work as well for Python decorators as it does for SwiftUI
property wrappers? I don't know yet.
[Tell me](https://github.com/Terryc21/tutorial-creator/issues) if you try it.

---

## Questions and problems

- **Something's broken?** Open an [issue](https://github.com/Terryc21/tutorial-creator/issues).
  That includes install steps that didn't work.
- **A question, an idea, or "is it meant to do that?"** Start a
  [discussion](https://github.com/Terryc21/tutorial-creator/discussions).

Pull requests are welcome. For anything substantial, open a discussion first.

---

## More from me

These are my other public repos. They're all free, and most of them came out of building
[Stuffolio](https://stuffolio.app), a home inventory app for iPhone, iPad, and Mac.

**Find bugs in code you didn't write line by line**

| Skill | What it does |
|:--|:--|
| [**bug-prospector**](https://github.com/Terryc21/bug-prospector) | Looks for hidden bugs: broken assumptions, unhandled states, and code that has drifted from its intent |
| [**bug-echo**](https://github.com/Terryc21/bug-echo) | After you fix a bug, finds other places with the same mistake |
| [**workflow-audit**](https://github.com/Terryc21/workflow-audit) | Follows a task through a SwiftUI app the way a user would, and finds the dead ends |
| [**time-bomb**](https://github.com/Terryc21/time-bomb) | Finds Swift code that passes every test and crashes weeks later, once the data gets old |
| [**ui-enhancer**](https://github.com/Terryc21/ui-enhancer) | Reviews one SwiftUI screen at a time, from a screenshot and its code |
| [**one-star-risk**](https://github.com/Terryc21/one-star-risk) | Sorts your known issues by how likely each is to cost you an App Store rating |

**Work better with Claude Code**

| Skill | What it does |
|:--|:--|
| [**prompter**](https://github.com/Terryc21/prompter) | Rewrites a prompt for clarity, only when that would help, and shows you first |
| [**unforget**](https://github.com/Terryc21/unforget) | Keeps everything you put off in one file per project |
| [**crew-chief**](https://github.com/Terryc21/crew-chief) | Turns one session into a coordinator for your other sessions |
| [**carry-on**](https://github.com/Terryc21/carry-on) | Hands a session off to a new one without losing work |
| [**shelf-life**](https://github.com/Terryc21/shelf-life) | Before a big plan, finds which of your rules, notes, and hooks will get in its way |

**Learn, and check what others wrote**

| Skill | What it does |
|:--|:--|
| [**lexicon**](https://github.com/Terryc21/lexicon) | Saves unfamiliar terms from a session, file, or web page into glossaries by subject |
| [**skill-reviewer**](https://github.com/Terryc21/skill-reviewer) | Gives a Claude Code skill a candid review, with file and line numbers |
| [**inspect-before-install**](https://github.com/Terryc21/inspect-before-install) | Reads a stranger's repo before you run its install command |

**Reference for Swift developers** (nothing to install)

| Repo | What's in it |
|:--|:--|
| [**XcodeResources**](https://github.com/Terryc21/XcodeResources) | Guides and cheat sheets from a real iOS and macOS app |
| [**Xcode-tools**](https://github.com/Terryc21/Xcode-tools) | The 110 command-line tools that ship with Xcode, with examples |
| [**Xcode and Swift cheat sheet**](https://github.com/Terryc21/Xcode-swift-CheatSheet-for-Beginners) | More than 105 terms explained for beginners |

Everything in one place: [github.com/Terryc21](https://github.com/Terryc21).

---

## Privacy

tutorial-creator collects no data of its own. It has no server, no accounts, no telemetry and no analytics, and it sends nothing to its author. It reads the source files you choose and writes tutorials, a project config and session notes (`.claude/tutorial-config.yaml` and `.claude/tutorial-sessions/`) in your project, plus a project registry at `~/.claude/tutorial-creator/registry.yaml`. If you give it a web page as a source, it fetches that page using Claude's web fetch tool; otherwise it makes no network requests. Anything it saves stays on your own machine. What you ask it to read is processed by Claude in your own session, under your own Anthropic terms and settings. Anthropic's plugin directory may show the author aggregate install counts; those come from the directory, not from the plugin.

---

## License and credits

Apache 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Changes are listed in the
[CHANGELOG](CHANGELOG.md).

This repo was once `code-smarter` and held two skills. `prompter` moved to
[its own repo](https://github.com/Terryc21/prompter), and this one was renamed to match the
skill. Old links still redirect.

<p>
<a href="https://darkroastcoding.com/"><picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/dark-roast-coding-logo-dark.png">
  <img src=".github/assets/dark-roast-coding-logo-light.png" width="96" alt="Dark Roast Coding logo">
</picture></a>
</p>

**Terry Nyberg**, [Dark Roast Coding LLC](https://darkroastcoding.com/). If this helped you
understand your own code, [a coffee](https://buymeacoffee.com/stuffolio) is appreciated, though
a note about how it went on a non-Swift project is worth more.

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/stuffolio)
