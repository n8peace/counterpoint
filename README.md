# Counterpoint

**A free Chrome extension that shows you the best argument against whatever you're reading.** On a page that says "buy this", it gives you the best case for not buying. On one that says "X will win", it gives you the strongest case that they won't.

For anyone about to buy, believe, or decide something. No strawmen and no snark, just the case a smart person on the other side would make.

**[Add it to Chrome](https://chromewebstore.google.com/detail/pmdniabenkibdhapcapofjplbfaopmfk)** · [Use it in Claude Code or another agent](#use-it-in-your-ai-agent)

<img src="store/assets/screenshot-1-ring.png" alt="A product page for a $349 sleep ring, with the Counterpoint panel beside it. The panel says what the page claims, then the other side: most people sleep no better a year after buying a tracker." width="760">

*Illustration with a made-up product.*

## Start in a minute

1. [Add Counterpoint from the Chrome Web Store](https://chromewebstore.google.com/detail/pmdniabenkibdhapcapofjplbfaopmfk).
2. Open any article or product page and click the Counterpoint button, or press Alt+Shift+C.
3. Pick a model. Chrome's built-in AI is free and needs no key, if your computer supports it (the panel tells you). Otherwise, add your own key from Anthropic, OpenAI, or Google.

You can also highlight one sentence, right-click, and choose **Counterpoint this**. In the panel, **Say more** adds details, including what would settle the question, and you can ask follow-up questions.

## Use it in your AI agent

The same rules come as a skill for Claude Code, Codex, and other agents that read `SKILL.md` files. You need [Node.js](https://nodejs.org). From your project folder:

```sh
npx skills add n8peace/counterpoint
```

Then type a normal message, such as "counterpoint: we should rewrite our app in Rust". The skill is one file: [skills/counterpoint/SKILL.md](skills/counterpoint/SKILL.md).

## How it's different

- **Any page, not just news.** Product pages, forecasts, pitches, op-eds, threads. It names the page's stance first, then argues the other side.
- **A real steelman (the strongest version of an argument), not a balanced summary.** It commits to the opposite case and makes it as strong as an honest expert would.
- **No server, no account, no subscription.** Free on-device AI, or your own key from Anthropic, OpenAI, or Google.
- **Same brain, two places.** The browser extension and the agent skill share one set of rules, so you get the same counterpoint in Chrome or in your agent.

## Bring your own model

The extension is free. Chrome's built-in AI is free too. With your own key, you pay that provider for what you use. Pick one:

| Option | Cost | Notes |
| --- | --- | --- |
| Chrome built-in AI | Free | Runs on your device. Needs a recent Chrome on a capable machine. Shorter pages only. |
| Claude | Your Anthropic API key | Best quality. Default model `claude-opus-5-5`; set `claude-sonnet-5-5` in settings for cheaper runs. |
| OpenAI | Your OpenAI API key | Model name is editable in settings. |
| Gemini | Your Google AI key | Model name is editable in settings. |

Keys stay in your browser (`chrome.storage.local`) and go only to that provider.

## Install from source (developer mode)

1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Download or clone this repository, click **Load unpacked**, and pick its folder.
4. Pin Counterpoint, open any article, and click it.

## Privacy

Counterpoint reads a page when you ask it to. If "Run on its own when I switch pages" is on in the panel's settings and you've given Chrome permission to read pages, it also reads the pages you switch to. That setting starts on for Chrome's built-in AI and off for the models that use your own key. The page text goes to the model you picked, and nowhere else. With Chrome's built-in AI, it stays on your computer. Full policy: [PRIVACY.md](PRIVACY.md).

Something unclear or broken? [Open an issue](https://github.com/n8peace/counterpoint/issues).

## License

MIT
