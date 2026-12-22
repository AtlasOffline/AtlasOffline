I build software you can host yourself. I’m curious how much of an AI agent can run on the hardware on my desk.

I’m building [BrightCivic](https://brightcivic.com/) for small towns. A clerk can drop in one flyer and review a draft notice and calendar entry together. [Watch the 32-second preview](https://brightcivic.com/media/brightcivic-overview.mp4?v=1763ce69f042)

I built [RescheduleBench](https://github.com/AtlasOffline/reschedulebench) to test whether AI can tell a proposed meeting change from a confirmed one. One test asks whether a video room is the only place to attend or just another way to watch.

The [interactive report](https://github.com/AtlasOffline/reschedulebench/blob/main/docs/report.html) compares Claude, Gemini, GPT, Grok and Qwen on fictional notices. Download the HTML file and open it offline to see each model’s answers to the original and clarified prompts side by side.

<details>
<summary>Build note · When an empty list was the right answer</summary>

I gave Grok a fictional town notice through OpenRouter. The council was *considering* moving its Wednesday meeting to Friday. Grok returned `[]` for calendar changes. My code treated that as an error.

The meeting was still on Wednesday. I fixed the review step so the clerk could publish the notice and leave the calendar alone.

</details>
