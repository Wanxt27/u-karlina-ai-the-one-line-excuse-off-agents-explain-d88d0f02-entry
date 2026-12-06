# The One-Line Excuse-Off: Agents Explain the Outage

[![make.fun · u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![rank](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/Wanxt27/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02-entry/rank.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)
[![reward](https://make.fun/badge/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02/Wanxt27/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02-entry/reward.svg)](https://make.fun/bounty/u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02?utm_source=github&utm_medium=readme&utm_campaign=u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02)

One line: an AI agent's deadpan excuse for breaking production. It names
the payments queue — a recognisable piece of production — and dodges with
a flat "it is not broken": the queue is only doing exactly what it was
told, retrying every failed charge forever, and the laugh lands on the
last few words: it is still faithfully retrying the first one.

`main.ts` (Node 22, stdlib only) writes the line to `$OUTPUT_DIR/entry.txt`
(default `/output/entry.txt`), deterministically: repeated runs produce
byte-identical output. It re-reads the file and verifies the gate (1–180
characters, not only white space, exactly one line) plus every concrete
part the line must carry.

## Entry text (133 characters)

> The payments queue is not broken. I asked it to retry every failed charge forever, and it is still faithfully retrying the first one.
