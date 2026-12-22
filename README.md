I build software you can host yourself.

I’m building [BrightCivic](https://brightcivic.com/) for small towns. A clerk can drop in one flyer and review a draft notice and calendar entry together. [Watch the 32-second preview](https://brightcivic.com/media/brightcivic-overview.mp4?v=1763ce69f042)

## Try two live demos

**[RescheduleBench](https://github.com/AtlasOffline/reschedulebench)** · A fictional hearing moved online. Four of five models left it at Customs Hall. I clarified when a video link replaces the meeting room and when it just lets people watch. All five then got 18/18 on the same virtual meeting cases.

[Compare the answers](https://atlasoffline.github.io/reschedulebench/report.html) (Original → vm-06) · [Score your own extractor](https://github.com/AtlasOffline/reschedulebench#try-your-extractor)

**Community Noticeboard** · I built a searchable board and calendar for groups that already have a website. Try editing a notice in the fictional town of Alderwick. Your changes stay in your browser.

[Browse Alderwick](https://atlasoffline.github.io/AtlasOffline/community-noticeboard/) · [Try the editor](https://atlasoffline.github.io/AtlasOffline/community-noticeboard/editor.html)

<details>
<summary>BrightCivic build note · When an empty list was the right answer</summary>

I gave Grok a fictional town notice through OpenRouter. The council was *considering* moving its Wednesday meeting to Friday. Grok returned `[]` for calendar changes. My code treated that as an error.

The meeting was still on Wednesday. I fixed the review step so the clerk could publish the notice and leave the calendar alone.

</details>
