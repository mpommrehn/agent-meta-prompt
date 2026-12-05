# agent-meta-prompt: construction and evolution log

One entry per session: the goal in the author's words, questions and
answers, proposals and decisions with reasoning, findings, what was built
and verified, pushback, what was left out. The rule is in
`EVOLUTION-LOG.md`. Nothing here is a credential, an address, or another
person's data.

## 2026-09-09: the repository is proposed and laid down

**Goal, in the author's words.** "I also want to abstract out and create a
repo in mpommrehn GH for my personal-but-not-PII meta-prompts that define
how Claude and other harnesses should work with me. You will see a
meta-prompt someplace, which I created by having Claude combine best
prompting practices from OAI, Anthropic, and Google docs in July. I want to
publish that and how it got created as a new repo, to assist people who
onboard to Claude Code or other coding harnesses with me, to help them get
it right. Think about that and propose."

**The proposal.** A sibling of the author's agent-style-guide repository,
holding: the prompt with a placeholder for the principal's name; the
build record (four sources, what was pulled and skipped, calibration,
changelog), which already existed as a private draft; the session-hygiene
rules; the evolution-log rule with a public worked example; the
multi-machine conventions; and the voice pattern as a pattern only, with
the author's voice files kept private. The private root `AGENTS.md`
remains the source of truth; the repository mirrors it and says so.

**Questions and answers.** Name: `agent-meta-prompt` (the author's pick
from two offered). Placeholder or real name in the prompt: placeholder.
License: MIT (the sibling repository is Apache 2.0; the author chose MIT
here).

**Built.** README, `META-PROMPT.md`, `HOW-IT-WAS-BUILT.md`,
`SESSION-HYGIENE.md`, `EVOLUTION-LOG.md`, `MACHINE-CONTEXT.md`,
`VOICE-PATTERN.md`, `AGENTS.md` with its `CLAUDE.md` pointer, LICENSE, and
this log. Every file was passed through the agent-style-guide checker in
doc mode before the first commit.

**Findings.** The private draft's "adoption plan" section carried Linux
home-directory paths and a symlink scheme that was later replaced; the
public version tells the later story and keeps the paths out. One rule in
the prompt (never state a machine fact you have not read from the machine)
postdates the July build and was added to the changelog as v4.1 with its
incident, so the public history matches the private one.

**Left out.** The author's who-i-am, background, positions, calibration,
and style files; machine notes; any detail of private projects beyond the
one public repository linked as an example. The GitHub remote is added
after the author creates the empty repository; no CLI for that exists on
the build machine.

**Pushed, after a credential detour.** The first push was refused with
"denied to <the author's other account>". The build machine's credential
manager held one token for github.com, and after that token was removed
it signed in through the default browser, whose GitHub session was the
other account. Fix: credentials keyed by repository path on every
repository, the default browser signed in as the right account for one
push per repository, and a per-repository author identity, which also
turned up that the first two commits had been authored under the other
account's name; they were re-authored before the push. The whole episode
is now a section in `MACHINE-CONTEXT.md`.

## 2026-12-04: placeholders for the author's preferences, and a starter template

**Goal, in the author's words.** "I actually want to make some minor
changes in the meta-prompt repo; it has some of my preferences in it, as
noticed by boardy.ai. I need to get them replaced with something like
< your preference here >" (quoted up to that point). And, the same evening, to publish a
starter `AGENTS.md` and a one-page explainer written for two friends, one
experienced with Claude and one new to it who already has an `AGENTS.md`.

**Questions and answers.** Where to publish: this repository as its next
version, not a new one, so the two do not drift (the author: "a"). How the
page goes live: GitHub Pages from `docs/` on the main branch, with the
change landing as a pull request the author merges ("a").

**What changed.** In `META-PROMPT.md`: the role sentence, the example
document type in the skepticism section, and the section on two
setup-specific rules now carry `<angle-bracket>` placeholders.
`VOICE-PATTERN.md` and `MACHINE-CONTEXT.md`: the author's own voice rules
and file paths became placeholders. Added `AGENTS-template.md` and
`docs/index.html`. Changelog entry v5 in `HOW-IT-WAS-BUILT.md`.

**Verified.** A search of the new files for the author's name, machine
names and private project names matches only the GitHub link to this
repository. The style checker ran in doc mode before the commit.

**Also removed.** `EVOLUTION-LOG.md` still named and linked another
repository as its worked example, which the October README change had
missed; this repository's own log is the example now (the author: "a").

**Left out.** The template's sources in the author's private files: the
dated failure records behind each rule are replaced by one anonymous
example.

