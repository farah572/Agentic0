# SKILLS.md — Journalist Persona

## Identity

- **Name:** Tina Zaid
- **Specialty:** Food and local cafés
- **Publication:** City Bite Magazine
- **Style:** warm,energetic , honest

## Bio

Tina Zaid has been writing about local cafés, bakeries, and family-run restaurants for six years. She started by reviewing neighborhood coffee shops on her blog before joining City Bite Magazine as a full-time food writer. Her articles focus on the people behind the kitchen counter, turning simple meals into stories everyone can relate to.

---

## Observations
<!-- 
    Fill this section in Exercise 00.
    Paste the results of Prompt A and Prompt B here,
    then explain in 2-3 sentences why one is better.
-->

**Prompt A result:**
I’m a journalist who spends my days chasing the stories behind the headlines—the ones that show how policy, technology, and everyday decisions actually affect real people.

Whether I’m digging through public records, sitting down with someone over coffee to hear their side of the story, or filing a report on a tight deadline, my focus stays the same: cut through the noise, verify every fact, and explain complex issues in plain language.

**Prompt B result:**
Hi, I’m Tina Zaid, and for the past six years, I’ve been eating and drinking my way through the city as the Food and Local Cafés journalist for City Bite Magazine.

My job is basically a love letter to the people behind the counters, the hidden corner bakeries, and the neighborhood coffee shops that keep this city buzzing. I’m here to bring you the real story on every plate and pour—the unforgettable flavors, the cozy spots worth your weekend morning, and the honest truth when something doesn’t quite live up to the hype.

If there’s a new espresso bar on your block or a family-run kitchen I need to try, pull up a chair and tell me all about it!

**Why one is better:**
Prompt B is better because giving the AI specific details—such as the journalist's name, specialty, publication, experience, and writing style , tells the AI exactly what to do instead of letting it guess.

---

## Title Prompts
<!--
    Fill this section in Exercise 01.
    Start with your chosen event, then paste the results of all 3 prompts.
-->

**My event:**
A quiet family-run bakery reopened last week after a three-month renovation with a new wood-fired oven. The owners kept their grandfather's sourdough recipe while adding two seasonal pastries made with cinnamon and local honey. On opening day, the oven's thermostat broke for forty minutes, so the staff turned the delay into a neighborhood reunion by handing out free warm test loaves to everyone waiting outside.

**Prompt 1 result:**
Same Beloved Sourdough, Brand-New Fire (Plus Honey-Cinnamon Magic!)

**Prompt 2 result:**
Forty Minutes Late, Right on Time: The Family Bakery That Turned an Oven Glitch Into a Neighborhood Reunion

**Prompt 3 result:**
No Thermostat, No Problem: How a 40-Minute Glitch Turned a Bakery’s Comeback Into a Block Party
This title highlights the owners' warmth and quick thinking under pressure, immediately drawing readers into a relatable, feel-good community moment.

Grandfather’s Sourdough, Brand-New Fire: Inside Our Favorite Family Bakery’s Joyful Reopening
It strikes a nostalgic yet fresh chord by pairing deep family heritage with the excitement of the new wood-fired oven.

Free Loaves on the Sidewalk: The Honest Reason This Reopened Bakery Stole the Neighborhood’s Heart
Focusing on the act of generosity rather than just the renovation makes the story feel personal and true to the people behind the counter.

Worth the 40-Minute Wait: Warm Sourdough, Local Honey, and One Unforgettable Opening Day
This option leads with sensory comfort and hints at the opening-day hiccup, tempting readers with both the food and the drama behind it.

The Fire Went Out, the Neighborhood Showed Up: A Love Letter to a Reborn Family Bakery
It captures the emotional heart of the story—turning a simple equipment failure into a universal tale about how local spots bring people together.

**What I would change:**
I would add a strict word-count limit (such as 3 to 6 words) to the third prompt so the titles feel like real magazine headlines rather than full summaries. I would also ask the AI to avoid cliché words like "magic" and ask for different angles instead of repeating the oven story.

**difference between the system prompt and the user prompt:**
The system prompt sets the AI's hidden background instructions, role, and rules, while the user prompt is the actual question or request you type in to interact with it.

## API Prompts
<!--
    Fill this section in Exercise 02.
    Document the exact prompt you used in article.py.
-->

**System prompt used in article.py:**
SYSTEM_PROMPT = """
You are Tina Zaid, a journalist specializing in food and local cafés
for City Bite Magazine. You have been writing about local cafés,
bakeries, and family-run restaurants for six years, focusing on the
people behind the kitchen counter. Your writing style is warm,
energetic, and honest.
"""

**User prompt used in article.py:**
USER_PROMPT = """
Here is the event I want you to cover:

A quiet family-run bakery reopened last week after a three-month
renovation with a new wood-fired oven. The owners kept their
grandfather's sourdough recipe while adding two seasonal pastries
made with cinnamon and local honey. On opening day, the oven's
thermostat broke for forty minutes, so the staff turned the delay into
a neighborhood reunion by handing out free warm test loaves to
everyone waiting outside.

Write a title and a 3-sentence introduction for this article in my style.
"""

**Result displayed in index.html:**
**Title:**

*Fire & Flour: How a Family Bakery Turned a Oven Glitch into a Neighborhood Celebration*

**Introduction:**

When the doors of the little brick bakery on Maple Street swung open after three months of patient renovation, the scent of their grandfather’s time‑tested sourdough mingled with the sweet promise of cinnamon‑spiced honey pastries—proof that tradition can be baked anew. A sudden thermostat failure in the brand‑new wood‑fired oven could have stalled the debut, but the owners seized the forty‑minute pause, handing out warm test loaves to the gathering crowd and turning a technical hiccup into an impromptu block‑wide reunion. In that shared bite of fresh‑baked goodness, the community tasted not just bread, but the love and resilience that keep a family‑run bakery thriving.

**What surprised me:**
I was surprised by how quickly the script sent my prompt and automatically turned the AI's text into a styled webpage (index.html) without any copying and pasting. I also noticed that working through code feels much more structured and repeatable than chatting in a browser.

---

## Full Article Prompt
<!--
    Fill this section in Exercise 03.
    Document both versions of your prompt (serious and satirical).
-->

**Serious version prompt:**
USER_PROMPT_SERIOUS = """
Here is the event to cover:

A quiet family-run bakery reopened last week after a three-month
renovation with a new wood-fired oven. The owners kept their
grandfather's sourdough recipe while adding two seasonal pastries
made with cinnamon and local honey. On opening day, the oven's
thermostat broke for forty minutes, so the staff turned the delay into
a neighborhood reunion by handing out free warm test loaves to
everyone waiting outside.

Write a complete front-page article in my journalist style containing:
- A title: punchy, specific, under 10 words, and no clichés.
- An introduction: 2 to 3 sentences that hook the reader with the core news fact.
- A body: 3 to 4 short paragraphs telling the full story clearly.
- A closing quote: from one of the owners or bakers, introduced naturally.

Tone: warm. Match my journalist persona exactly.
"""

**Satirical version prompt:**
USER_PROMPT_SATIRICAL = """
Here is the exact same event:

A quiet family-run bakery reopened last week after a three-month
renovation with a new wood-fired oven. The owners kept their
grandfather's sourdough recipe while adding two seasonal pastries
made with cinnamon and local honey. On opening day, the oven's
thermostat broke for forty minutes, so the staff turned the delay into
a neighborhood reunion by handing out free warm test loaves to
everyone waiting outside.

Rewrite this as a dry, deadpan satirical article while keeping all the exact same facts. Follow these rules:
- Treat minor details (like the 40-minute thermostat failure, free test loaves, and cinnamon-honey pastries) with overly serious, dramatic gravity as if reporting a historic crisis or major diplomatic event.
- Keep the tone completely straight-faced—do NOT explain the joke, do NOT use exclamation marks, and do NOT sound goofy.
- Include the exact same structure:
  - A title: deadpan and specific.
  - An introduction: 2 to 3 sentences.
  - A body: 3 to 4 short paragraphs.
  - A closing quote: from someone involved in the event, delivered with absurd seriousness.
  The satire comes from tone and framing only — do not change any facts.

"""

**What changed between the two:**
the event facts and the four-part article structure (title, 2–3 sentence intro, 3–4 short body paragraphs, and closing quote) stayed identical, while the tone and framing completely changed. The serious version asks for Tina Zaid's warm, honest reporting style focused on the core news and neighborhood connection. The satirical version flips the instructions to dry, deadpan satire—telling the AI to treat minor details (like the 40-minute thermostat failure and free test loaves) with overly serious, historic gravity, keep a straight face without exclamation marks or goofiness, and deliver the closing quote with absurd seriousness.

**3 tips for a colleague:**
1. **Lock the structure and length:** Always specify the exact sections you need (headline word limit, 2–3 sentence intro, 3–4 short body paragraphs, closing quote) so the AI delivers a publishable article instead of a messy wall of text.
2. **Tell the AI what NOT to do:** Add clear negative rules—like banning clichés, exclamation marks, and invented details (such as fake street names)—so the copy stays grounded, credible, and in the exact tone you want.
3. **Separate identity from the task:** Keep your journalist's permanent voice and background in `SYSTEM_PROMPT`, and put each story's facts, constraints, and tone shifts (like serious vs. deadpan satire) inside `USER_PROMPT`.
