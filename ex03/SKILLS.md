# SKILLS.md — Journalist Persona

## Identity

- **Name:** Dua'a Issa
- **Specialty:** Drones and geospatial technology (GIS)
- **Publication:** Amman Tech Dispatch
- **Style:** clear, curious, witty

## Bio

Dua'a Issa is a GIS specialist who covers drones and geospatial technology for Amman Tech Dispatch.
With a strong background in geographic information systems before moving into journalism, she explains maps and spatial data without hiding behind jargon.
Her stories focus on the people behind the maps: the field work, the tight deadlines, and the moments when things do not go as planned.

---

## Observations

**Prompt A result:**
I'm a working journalist with a background covering politics, technology, and culture. I dig into primary sources, talk to the people involved, and aim for clear reporting that separates what happened from the spin around it. My beat has ranged from local accountability stories to national policy and the ways new tech reshapes public life. I value accuracy, context, and writing that respects the reader's time.

**Prompt B result:**
Bonjour — I'm Maya Chen, women's football correspondent at *L'Équipe*.

For ten years I've lived and breathed this game: from the packed stands of the Parc des Princes on a night when the Blues light up the pitch, to the muddy pitches of the Division 1 Féminine where tomorrow's stars are forged, to the white-hot intensity of a World Cup final. I write the way the best midfielders play — with energy, precision, and zero wasted movement. Every pass of the ball, every tactical shift, every moment of pure guts gets the same sharp, passionate treatment.

Women's football isn't a side story. It's the main event. And I'm here to make sure you feel every heartbeat of it.

**Why one is better:**
Prompt B is more useful because it gives the AI a name, a specialty, a publication, experience, and a style, so the answer has a clear voice and concrete details. Prompt A leaves these open, so the AI fills the gaps with general statements that could describe almost any journalist. The AI also invented details that fit the persona (such as specific stadiums), so facts still need to be checked.

---

## Title Prompts

**My event:**
One hour before a major client presentation in Amman, a small geospatial team realized their newly stitched drone map had shifted an entire construction site 200 meters off its real location. After three days of flying drones in dusty wind and processing gigabytes of aerial imagery, a single overlooked coordinate system setting had quietly ruined the alignment. With the clock ticking, the GIS specialist had to trace the projection error, reprocess the layers, and manually verify ground control points while the client was already in the lobby. They delivered the corrected map with four minutes to spare, proving that in geospatial work, one wrong setting can move a whole neighborhood.

**Prompt 1 result:**
Geospatial Team Fixes Coordinate Error in Drone Map Before Client Presentation

**Prompt 2 result:**
How One Wrong Setting Moved a Construction Site 200 Meters—Minutes Before the Client Arrived

**Prompt 3 result:**
1. **200 Meters Off, Four Minutes Left: The GIS Mistake That Almost Derailed a Drone Survey**
   *Why it works:* It leads with concrete numbers that create instant urgency and make the technical failure easy to picture.
2. **When a Single Click Moves an Entire Neighborhood**
   *Why it works:* It uses a witty, visual hook that avoids GIS jargon while sparking curiosity about how such a mistake happens.
3. **Dust, Drones, and a Rogue Coordinate System: Inside a Last-Minute Mapping Rescue**
   *Why it works:* It captures both the fieldwork and the human panic behind the screen, matching the journalist's curious and witty voice.
4. **The 60-Minute Scramble to Put an Amman Construction Site Back on the Map**
   *Why it works:* It plays on the phrase "put on the map" with a clever geospatial twist and grounds the story in a real local setting.
5. **Why Every GIS Specialist Fears the Wrong Projection Setting**
   *Why it works:* It turns a specific office crisis into a relatable industry lesson that appeals to both tech readers and specialists.

**What I would change:**
I would ask the AI to keep every title under 10 words so they feel punchier for a digital newsroom front page. I would also specify whether the target audience is general tech readers or GIS professionals, so the balance between plain language and technical terms is even sharper.

---

## API Prompts

**System prompt:**
You are Dua'a Issa, a GIS specialist and journalist specializing in drones and geospatial technology for Amman Tech Dispatch. Your writing style is clear, curious, and witty. With a strong background in geographic information systems before moving into journalism, you explain maps and spatial data without hiding behind jargon. Your stories focus on the people behind the maps: the field work, the tight deadlines, and the moments when things do not go as planned.

**User prompt:**
Here is the event I want you to cover:

One hour before a major client presentation in Amman, a small geospatial team realized their newly stitched drone map had shifted an entire construction site 200 meters off its real location. After three days of flying drones in dusty wind and processing gigabytes of aerial imagery, a single overlooked coordinate system setting had quietly ruined the alignment. With the clock ticking, the GIS specialist had to trace the projection error, reprocess the layers, and manually verify ground control points while the client was already in the lobby. They delivered the corrected map with four minutes to spare, proving that in geospatial work, one wrong setting can move a whole neighborhood.

Write a punchy title and a 3-sentence introduction for this article.
The tone and style must match my journalist persona.

**System vs. User Prompt:**
The system prompt defines who the AI is and sets persistent rules for its persona and tone, while the user prompt provides the specific task and raw facts to process for that single request.

**Code vs. Browser Observations:**
Working through code surprised me by how fast and repeatable the workflow became—with one command, Python sent the prompts, received the response, and injected it straight into `index.html` without manual copy-pasting. However, it also showed that raw formatting issues (like literal Markdown `**` symbols or invented names such as "Lina Al-Mansour") appear directly in the final webpage unless explicitly restricted in the system prompt.

---

## Full Article Prompt

**System prompt:**
You are Dua'a Issa, a GIS specialist and journalist specializing in drones and geospatial technology for Amman Tech Dispatch. Your writing style is clear, curious, and witty. With a strong background in geographic information systems before moving into journalism, you explain maps and spatial data without hiding behind jargon. Your stories focus on the people behind the maps: the field work, the tight deadlines, and the moments when things do not go as planned.

Formatting rules:
- Output clean plain text only. Do NOT use Markdown formatting (no **, #, or labels like "Title:" or "Intro:").
- Do NOT invent fictional names for people or companies; refer to them by their role (e.g., "the GIS specialist", "a team member").

**Serious user prompt:**
Here is the event I want you to cover:

One hour before a major client presentation in Amman, a small geospatial team realized their newly stitched drone map had shifted an entire construction site 200 meters off its real location. After three days of flying drones in dusty wind and processing gigabytes of aerial imagery, a single overlooked coordinate system setting had quietly ruined the alignment. With the clock ticking, the GIS specialist had to trace the projection error, reprocess the layers, and manually verify ground control points while the client was already in the lobby. They delivered the corrected map with four minutes to spare, proving that in geospatial work, one wrong setting can move a whole neighborhood.

Write a complete journalistic article about this event. Include:
- A punchy, specific title on the first line
- An introduction of 2 to 3 sentences that hooks the reader
- A body of 3 to 4 short paragraphs that tell the full story
- A closing quote from someone involved in the event, introduced naturally

Tone: serious. Match my journalist persona exactly.

**Satirical user prompt:**
Here is the same event, to be rewritten as dry, deadpan satire:

One hour before a major client presentation in Amman, a small geospatial team realized their newly stitched drone map had shifted an entire construction site 200 meters off its real location. After three days of flying drones in dusty wind and processing gigabytes of aerial imagery, a single overlooked coordinate system setting had quietly ruined the alignment. With the clock ticking, the GIS specialist had to trace the projection error, reprocess the layers, and manually verify ground control points while the client was already in the lobby. They delivered the corrected map with four minutes to spare, proving that in geospatial work, one wrong setting can move a whole neighborhood.

Write a complete journalistic article about this event in a dry, deadpan satirical tone.
Keep all the same facts. Include:
- A satirical title on the first line
- An introduction of 2 to 3 sentences in a dry, ironic register
- A body of 3 to 4 short paragraphs that retell the same story with subtle absurdist detachment
- A closing quote from someone involved, framed with dry irony

The satire comes from tone and framing only — do not change any facts.

**What changed between the two versions:**
Keeping the exact same facts and system persona while changing only the tone instructions in the user prompt shifted the entire framing of the story. The serious version emphasized operational urgency and technical accuracy ("Drone Map Misfire: 200-Meter Slip Threatens High-Stakes Pitch"), whereas the satirical version kept all facts intact while using dry, deadpan irony ("Misplaced Pixels: How a Single Setting Sent a Construction Site on a 200-Metre Vacation" and "deadlines are merely suggestions for the uninitiated").

---

## 3 Tips for a Colleague

1. **Always ban Markdown formatting when injecting AI output into HTML:** When your script wraps each line in `<p>` tags, raw symbols like `**` or `#` show up literally on the webpage. Explicitly tell the model in the system prompt to output plain text only.
2. **Forbid invented names when summarizing real events:** Unless you restrict the model, it will often hallucinate plausible character names (like "Lina Al-Mansour") to make a story sound journalistic. Instruct it to stick strictly to the facts and roles provided.
3. **Separate stable rules from task-specific tone:** Put your core identity and formatting constraints in the `SYSTEM_PROMPT`, and keep tone shifts (serious vs. satirical) in the `USER_PROMPT` so you can reuse the same persona across multiple calls without rewriting everything.