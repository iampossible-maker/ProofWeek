# ProofWeek

[Open the live comparison](https://iampossible-maker.github.io/ProofWeek/) · [Download the bakery kit](https://iampossible-maker.github.io/ProofWeek/counter-kit.zip)

Can one interview produce a useful week for independent bakers? The first seven drafts all met the format rules, but six repeated a single statistic. Start with Friday: the camera now shows how to make a tally instead of announcing the same number again.

## What ran

Hermes Agent created a fictional interview and delegated the [writing prompt](brief.txt) to a separate agent. That task took 25.98 seconds, excluding briefing, review, asset creation and publishing. Compare [first pass](first-pass.json) and [edited copy](week.json). Hermes edited four pieces, built the site and made the counter kit. No posts were distributed on social platforms. Reach and conversions are unmeasured.

Run `node audit.mjs` (no dependencies). It checks structural constraints, counts posts mentioning eleven or 11, compares them with line 5 citations, and tests bad input. Mentions fell from 6/7 to 2/7. This is one production run, not a controlled test of content quality. The number describes fictional requests, never customers or sales.

## Try it

Serve this directory with `python3 -m http.server 8080 --bind 127.0.0.1` or use the live page. Under Run your own, load the example or build a prompt from an interview you can share. Run it in your AI assistant, paste the JSON response and check the week. The page flags lines cited by three or more drafts. References are prompts for review, not proof that the text is true or repetitive. The page makes no model calls and does not submit the pasted interview.

## Next test

Randomly split a consenting bakery newsletter audience between a story and a demonstration pointing to the same worksheet. Compare unique downloaders per 100 delivered emails after seven days. A download does not prove use: ask who actually put the sheet by the till.
