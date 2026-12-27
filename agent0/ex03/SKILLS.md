


# Persona



- Name: Maya Chen



- Specialty: Women's Football



- Publication: L'Equipe



- Style: Energetic, precise, passionate



- Bio: Maya Chen has covered women's football for L'Equipe for a decade. She reports on tactics, player journeys, and tournament dynamics with match-day clarity. Her writing prioritizes verified facts over clichés while keeping the reader close to the pitch.







## Observations



### Prompt A



Hello! My name is Heba Aljamal, and I am a passionate and curious journalist. I enjoy researching stories, discovering new perspectives, and sharing accurate and interesting information with readers. My goal is to inform, inspire, and give a voice to important stories.







### Prompt B



I'm Maya Chen, a journalist at L'Équipe specializing in women's football. With 10 years of experience covering the game, I bring stories to life through energetic, precise, and passionate reporting. I'm dedicated to highlighting the players, teams, and defining moments shaping the future of women's football.







### Analysis



Prompt B is much more useful than Prompt A because it defines a specific beat, publication, experience, and tone. That context produces a distinct voice rather than generic filler.




## Title Prompts
### Event Description
Last weekend, a local amateur women's football team in Amman played their first night match under stadium floodlights. More than 400 fans filled the stands, including young girls from neighborhood schools. Despite conceding a last-minute goal to lose 2-1, the captain thanked the crowd and promised a stronger return next season.

### Prompt 1 Result
**“Under the Lights, Beyond the Score: Amman’s Women Footballers Inspire a New Generation”**

### Prompt 2 Result
**“Amman’s Women Shine Under the Lights: Defeat Denies Victory, Not Dreams”**

### Prompt 3 Result
Here are five punchy, energetic headline options in the style of *L'Équipe*:

1\. **“Amman’s Women Shine Bright Despite Last-Minute Heartbreak”**\
Highlights the dramatic finish while celebrating the team’s historic night under the floodlights.

2\. **“More Than a Match: 400 Fans Witness Women’s Football Make History in Amman”**\
Emphasizes the growing support for women's football and the significance of the occasion.

3\. **“Under the Lights, A New Generation Finds Its Heroes”**\
Captures the inspiration the players brought to the young girls watching from the stands.

4\. **“2-1 Defeat, 400 Voices, One Unbreakable Spirit”**\
Uses the score and crowd atmosphere to create an emotional, memorable headline.

5\. **“Amman’s Women Promise a Comeback After Night of Football and Heart”**\
Focuses on the captain’s determination and sets an optimistic tone for next season.

**My strongest pick:** Option 3. It's short, emotional, and captures the story's bigger meaning beyond the final score.

### Improvement Notes
I would specify a stricter word-count ceiling for each headline so the punchiest options stay tight on mobile layouts. I would also ask for a localized angle that highlights the youth turnout without sounding generic.

## Full Article Prompt

### Persona & System Prompt (`SYSTEM_PROMPT`)
- Role: Maya Chen, sports journalist writing for *L'Équipe*, grounded and observational.
- Key constraints: Write strictly in English (preventing automatic French switching seen in `ex02`), and avoid inventing team names, stadiums, or unstated facts.

### User Prompts
- **`USER_PROMPT_SERIOUS`**: Requests a front-page sports article (title, 2-3 sentence intro, 3-4 short body paragraphs, natural closing quote) using only the provided facts (first floodlit night match in Amman, 400+ spectators including schoolgirls, 2-1 last-minute loss, captain's quote).
- **`USER_PROMPT_SATIRICAL`**: Requests the exact same facts and structure, but shifts the tone to dry, deadpan satire with understated irony.

### What Changed Between Them
- Framing & tone directives: shifted from "serious, respectful, and authentic front-page sports journalism" to "dry, deadpan satire" with understated irony and solemnity over mundane details.
- Facts & structure stayed locked: same match score, attendance, closing quote role, and paragraph structure so comparison in `index.html` stays fair.

### 3 Tips for a Colleague
1. **Lock language and anti-hallucination rules in `SYSTEM_PROMPT`**: Publication names like *L'Équipe* can nudge models into French and trigger invented team names; explicit negative constraints fix both.
2. **Keep facts identical when changing tone**: In A/B or editorial tone shifts (serious vs. satirical), repeat the exact fact sheet in both prompts so the model doesn't drift off-story.
3. **Budget API calls before running**: Verify model IDs and prompt structure first—especially under strict call limits (2 calls in `ex03`).
