I build software you can host yourself. I’m curious how much of an AI agent can run on the hardware on my desk.

I’m building [BrightCivic](https://brightcivic.com/) for small towns. A clerk can drop in one flyer and review a draft notice and calendar entry together. [Watch the 32-second preview](https://brightcivic.com/media/brightcivic-overview.mp4?v=1763ce69f042)

## Try two live demos

**[RescheduleBench](https://github.com/AtlasOffline/reschedulebench)** · Can an AI tell when a meeting has actually moved? Compare Claude, Gemini, GPT, Grok and Qwen on fictional notices. Try **Original → vm-06** to see how each model handled a hearing that moved online. The report shows both prompts’ answers side by side.

[Explore the report](https://atlasoffline.github.io/reschedulebench/report.html) · [Score your own extractor](https://github.com/AtlasOffline/reschedulebench#try-your-extractor)

**Community Noticeboard** · I built a searchable notice board and calendar for groups that already have a website. Browse the fictional town of Alderwick, then change a notice and preview the result. Your edits stay in your browser.

[Browse Alderwick](https://atlasoffline.github.io/AtlasOffline/community-noticeboard/) · [Try the editor](https://atlasoffline.github.io/AtlasOffline/community-noticeboard/editor.html)

<details>
<summary>RescheduleBench build note · When an empty list was the right answer</summary>

I gave Grok a fictional town notice through OpenRouter. The council was *considering* moving its Wednesday meeting to Friday. Grok returned `[]` for calendar changes. My code treated that as an error.

The meeting was still on Wednesday. I fixed the review step so the clerk could publish the notice and leave the calendar alone.

</details>
