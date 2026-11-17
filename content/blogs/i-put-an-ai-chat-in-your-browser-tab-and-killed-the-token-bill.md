<img src="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/moochy-head.png" />

## I PUT AN AI CHAT IN YOUR BROWSER TAB AND KILLED THE TOKEN BILL
`2026-11-17 10:15AM` • 6 min read • **#got4** **#moochy** **#webgpu** **#wasm** **#llm** **#ai**

---

<div id="toc-container"></div>

---

Sooo... this one started as a side quest inside another project, and somehow it ended up eating most of my evenings.

You know how every message you type into ChatGPT, Gemini, Claude or Perplexity ends up on a GPU sitting in someone else's data center? I kept wondering what it would take to do that work on the machine already in front of you, the one with the browser open. Quite a lot of hand-written code, it turns out (more on that later). But it works now, and I'm calling it moochy chat.

If you'd rather watch than read, here's the film we made for it:

<video style="width: 100%;" controls preload="metadata" poster="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/got4-moochy-poster.png">
  <source src="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/got4-moochy.mp4" type="video/mp4">
</video>

The idea is simple enough. You open a page, a small open model downloads once, and after that it answers from inside your tab. There's no sign-up, no API key to paste anywhere, and nobody sends you a bill per token. And it's live: you can try it right now at [chat.moochy.dev](https://chat.moochy.dev).

![The start page: the model runs in this browser](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/01-home.png)

### WHY I BUILT IT (BLAME MOOCHY, MOSTLY)

Some context first, because the name probably means nothing to you yet.

Moochy is the thing I've been building for the past two months: a way for people to donate AI compute. A donor's machine serves the requests, the relay in the middle passes them along without reading them, and every answer comes back with a receipt signed by the donor (Ed25519, if you care about that kind of thing), which anyone can check with `moochy verify`.

That works when someone is donating. The rest of the time, I wanted the model to just... live where people already are, which these days is a browser tab. So we wrote got4 at moochy.dev, the engine running underneath moochy chat, and that's mostly what this post is about.

### THE PART THAT SURPRISED ME (IT'S TINY)

A first visit downloads 135 KB. I tried it on a slow phone profile, with the CPU four times slower and 1.6 Mbit/s of network, and the page was usable after about 2.4 seconds. Coming back later costs around 26 KB.

Then there's the speed. Once the 1B model is in, a short answer starts in roughly a tenth of a second on my MacBook Air's CPU and keeps going at 60 to 90 tokens a second. On the same laptop's GPU, Qwen3 1.7B writes 54 to 61 tokens a second, which is faster than I can read anyway.

![An answer with a table, written by MiniCPM5 2B in the tab](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/02-answer.png)

### WHAT YOU CAN DO WITH IT (MORE THAN I PLANNED, LOL)

I wanted it to feel like the chats people already use, so most of what you'd expect is there: chats you can search, projects that keep their own instructions and files, web search that asks before it goes online and lists its sources (Perplexity-style), and a command palette (⌘K) for everything.

But a few things are my own favourites, and I'd like to show them properly.

**Comment on any passage.** Select a few words in an answer and two buttons show up, Comment and Quote. Comment opens a side thread about just that passage, so you can dig into one sentence without derailing the whole conversation, and the passage stays marked in the chat.

![Selecting a passage shows Comment and Quote](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/03-select.png)

![A comment thread about one sentence, beside the chat](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/04-comment.png)

**Live previews of the code it writes.** Ask for a small web page and press Preview: it runs right next to the chat, and you can switch between phone, tablet and desktop widths, edit it, or go full screen. Diagrams get drawn too.

![The page the model wrote, running in the preview](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/05-preview.png)

**Thousands of tools, all in the tab.** Right now there are 3,985 of them in 31 areas, and 3,038 are on by default: dates, units and money, maths and statistics, documents and spreadsheets, photo and video editing, sound, charts, maps, science, OCR... They run in the page itself, and the few that need the network ask you first. The plan is about 5,000, and the rest are on their way.

![The tools area: 3,985 tools in 31 areas](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/06-tools.png)

And then there's a long tail of small things I keep catching myself using. You can tap any word of an answer and see how sure the model was about it. Answers can be read aloud by an 18 MB voice model, and the microphone transcribes what you say right in the tab. You can attach a photo and ask about it, turn an answer into a Word file, a slide deck or a PDF, or run one prompt over a whole folder of files. Charts and tables come out drawn, not as text. Copy works on everything, and a chat can be shared as a link that carries it.

### IT SETS ITSELF UP (IT'S SMART LIKE THAT)

You don't have to tune anything, which I think matters more than any single feature. got4 is intelligent about the machine it lands on. It reads what your browser reports (threads, memory, the GPU), suggests the model that fits, and if you press "Check this computer" it measures for real and remembers. Then it picks the engine and the threads, sizes the context window and the thinking budget for the model you load, and explains each choice in Settings in plain words. Anything you change by hand stays yours for that model.

![Settings that explain themselves](https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/07-settings.png)

On a phone, it offers the 1B, keeps the screen awake while a model loads, and if your connection drops halfway through a download, it picks up from the exact byte where it stopped.

<img src="https://cdn.jsdelivr.net/gh/sanix-darker/sanixdk.xyz@master/content/assets/i-put-an-ai-chat-in-your-browser-tab-and-killed-the-token-bill/08-phone-dark.png" alt="The 1B answering on a phone, dark look" width="320" />

### HOW IT COMPARES (NO BILL, FOR STARTERS)

I'm not going to pretend this is a scientific comparison, but here's roughly how I see it against the big web chats:

| | ChatGPT, Gemini, Claude, Perplexity, DeepSeek | moochy chat |
|---|---|---|
| Where the model runs | their servers | your browser tab |
| Who reads your prompt | the provider | no model provider |
| What a token costs you | what the provider charges | $0 |
| How much you can use it | what the provider allows | as much as your device can run |

And if one question really does need a giant model, you're not stuck. Run got4 yourself and you can send just that question to Claude, GPT, Gemini or DeepSeek through OpenRouter, in the same chat, with the page telling you where the text is going before it leaves.

### AND THE OTHER IN-BROWSER RUNTIMES (GOT4 IS THE LIGHTEST)

This part I did measure properly, on the same MacBook Air, in Chrome 157, on the GPU and at temperature 0 for every runtime.

| Runtime | Code before the weights | Qwen3 1.7B, tokens/s |
|---|---|---|
| got4 | 0.37 MB, the whole chat app | 54 to 61 |
| WebLLM | 8.2 MB | 46 to 50 |
| Transformers.js | 5.9 MB | did not load |
| wllama | 2.5 MB | 26 to 37 |

So the entire got4 app, chat included, weighs less than any of the other runtimes on their own, and it writes tokens faster too. IMHO that mostly comes down to doing things the slow way. The CPU engine is WebAssembly I wrote by hand in WAT, the GPU engine is a pile of WGSL shaders, and there's no framework or bundler anywhere in between. On Qwen3 0.6B it even reads a 1,100-token prompt ahead of WebLLM, 0.97 s against 1.22 s, which honestly made my week.

### THE MODELS (PICK ONE, OR LET THE PAGE PICK)

Right now you can load MiniCPM5 1B and 2B, Qwen3 0.6B, 1.7B and 4B, Llama 3.2 1B and 3B, Qwen2.5 1.5B, SmolLM3 3B, Jan v1 4B, DeepSeek R1 Distill 1.5B, Ministral 3 3B from Mistral AI, and InternVL3.5 1B for photos. None of them shows up in the list until its output has been checked against llama.cpp's.

### WHAT'S NEXT (AND I KIND OF NEED YOUR VOTE)

The next step is plugging donated Moochy tokens in as one more model source, in the same chat, with the receipt showing up right in the answer.

After that, I'm torn. Moochy already has a command line (`moochy run`, `moochy verify`), so maybe `moochy chat` should be an agent you run in your terminal with these same models? Or maybe a browser extension that keeps a model loaded across all your tabs makes more sense... I really don't know yet. Tell me which one you'd actually install, and what you'd want it to do on day one, and that's probably the one I'll build first.

---

*The film's narration is a Kokoro-82M voice (Apache-2.0), generated on our own machine. Its sound effects: "Whoosh_Swish_03" by www.bonson.ca (CC BY 3.0), "whoosh.soft" by junggle (CC BY 4.0), "Keyboard Typing Sounds" by crz1990 (CC BY 3.0) and "2 Impact Wet" by original_sound (CC BY 3.0), all from Freesound; the rest are CC0 or under the Pixabay licence.*

---

