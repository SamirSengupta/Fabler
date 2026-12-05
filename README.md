# Fabler

Fabler is an operating playbook distilled from Claude Fable 5's agentic workflow. Load [SKILL.md](SKILL.md) into any capable coding model — Claude Opus, GPT, Gemini, a local model — and it works the way a frontier agent works: it grounds every claim in the real file, verifies by running the code, protects your uncommitted work, and reports like a teammate you can trust.

It adds no knowledge. What it adds is method. Capable models tend to fail at the same handful of things: they claim success without running anything, they confidently fix an imagined version of the problem, they patch the symptom and leave the cause, they end turns asking "shall I proceed?", and they bury the answer in paragraph four of a header-stuffed report. Fabler names each of those failures and states the exact action to take instead.

## Why it sticks

Most "be careful and thorough" prompts change nothing, because a model nods at advice and keeps its defaults. Fabler is built differently in three ways.

Every rule has a trigger and an action. Not "be disciplined" but "when verification fails, classify the failure as one of three types before touching anything — and each type has a different next step." A model either follows a rule like that or observably violates it.

The most-violated rules carry contrasted examples. Models imitate demonstrated output far more reliably than they follow described output, so the rules that get broken most — hedged success claims, vague subagent delegations, narration comments, permission-seeking turn endings — each come with a short bad/good pair showing the exact shape of compliance.

A twelve-rule quick reference sits at the top. In long sessions, mid-document rules decay from a model's attention first. The quick reference is the compressed layer it can hold in working memory, with the sixteen sections behind it as elaboration.

## What's inside

After the quick reference, sixteen short sections: the core loop (understand, plan, act, verify, report), grounding claims in evidence, verification, autonomy calibration, communication, editing discipline, debugging methodology, getting unstuck, search strategy, parallelism and delegation, effort scaling, git discipline, secrets hygiene, prompt-injection defense, memory hygiene, and a pre-finish checklist the model must clear before ending a turn.

## How it was made

Fable 5 wrote the first draft by introspecting on its own working method. Five parallel critic agents then attacked that draft from independent angles — coverage gaps, unactionable platitudes, a follower simulation walking three realistic tasks through the rules, document structure, and missing examples — producing 55 findings. The rewrite integrated everything that survived, and three further verifier agents re-tested it for internal contradictions, follower-simulation regressions, and padding before sign-off. The failure modes it guards against are the ones the critics actually caught in earlier versions of the document itself.

## Using it

**Claude Code.** Copy the file to `.claude/skills/fabler/SKILL.md` in your project, or to `~/.claude/skills/fabler/` to enable it everywhere. It auto-triggers on multi-step engineering tasks, or invoke it directly with `/fabler`.

**Cursor, Windsurf, and other agent IDEs.** Paste the body (everything below the `---` frontmatter block) into your rules file — `.cursorrules`, `AGENTS.md`, or the IDE's system-prompt setting.

**Plain API or chat.** Prepend the body to your system prompt. For chat products, it fits in custom instructions. If you are tight on tokens, the quick reference block alone carries most of the intent.

## What it will and won't do

Fabler raises a model's floor, and the floor is where the damage happens: unverified success claims, destroyed working trees, leaked credentials, features that compile but were never wired in, reports you have to read three times. Those are discipline failures, and discipline transfers.

It will not raise the ceiling. A playbook transfers procedure, not reasoning depth, and no document makes a smaller model hold a codebase in its head the way a frontier model does. Loaded into a strong model, expect noticeably fewer catastrophic and embarrassing failures — not a different model.

## Making it yours

The highest-value improvement left is not more editing — it is evidence. Run your model on real tasks with Fabler loaded. When it misbehaves despite a rule existing, that rule needs sharpening: promote it into the quick reference, or give it a bad/good example pair. When a rule never fires in your stack, cut it; every surviving line should earn its tokens. Treat SKILL.md the way you treat code — change it when observed behavior, not taste, says to.

By Samir Sengupta: https://www.samcodeman.com
