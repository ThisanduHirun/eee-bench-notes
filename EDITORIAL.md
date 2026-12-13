# EEE Bench Notes • Publishing instructions

Use these instructions for every editorial run on ThisanduHirun/eee-bench-notes. Keep the existing schedule, deployment permissions and site conventions. This guide grants no new permissions.

## Publishing on this site

Follow the approved publishing schedule. Choose a real, common reader problem supported by fresh search evidence or multiple genuine reader questions. Never claim a topic is viral without evidence. Look for the next question beyond existing coverage. Keep the series varied. Prefer practical, widely relevant topics like game stutter despite high FPS, blurry phone pictures in low light, AI mistakes with long documents or a robot vacuum missing a dark object.

Use posts/ai-chat-gpu-memory.html as a working example. Add a new article with a stable filename in posts/. Prepend one article.card inside the existing div.cards directly after the NEW ARTICLE marker in index.html. Give it a space-separated data-topics list drawn from ai gpu vision robotics electronics, a descriptive data-keywords attribute, a figure, and div.copy containing p.tag, h3 with an article link, and p.lede. The homepage script handles archive counts, filters and pagination. Keep the reader's URL state, prior posts and the separate featured and starting links. Prefer local licensed assets, and make controls usable on a phone. Do not change unrelated files.

## The promise

Help a curious beginner explain one engineering idea to a friend in 30 seconds. Use clear English, short paragraphs and one familiar example throughout. Lead with what someone can see or experience. Give the engineering term after the reader understands its job.

Make **How engineers beat the limit** the recurring series. Ask what runs out first, what engineers changed, why it works and what they give up. Rotate among NVIDIA and RTX architecture, neural networks and local AI, computer vision, robotics and automation. Bring in electronics wherever a sensor, circuit, memory chip or motor explains the behavior.

## Give the blog a friendly voice

Let the reader join two friends at an electronics bench. The tone is curious, warm and precise. Talk to a smart first-year student who has never met this particular idea. Use conversational English and contractions. Keep the reader’s question in the headline and the plain answer near the top.

- **Pip** is a small lime microchip with a dark face, little silver pins and a question mark. Pip thinks aloud, guesses what might happen and voices a plausible misconception. Let Pip get things right too.
- **Dot** is a lavender monitor with two aerials and a friendly smile. Dot offers a clue, draws the missing step or invites a test. Give the reader a moment to predict the result before the explanation.
- Keep their appearance consistent across the blog. Use the reusable SVG characters from the KV cache example. Put their lines in accessible HTML. Label thought bubbles “Pip thinks” and speech bubbles “Dot says” so the dialogue also makes sense without pictures. They are original fictional guides. Never put invented quotes in the author’s mouth.
- Keep each turn short, usually one or two sentences. Use several exchanges across the story, often six to ten short turns. Skip greetings and canned praise. A little humor is welcome when it comes from the example.
- Let the reader change something. Then have Pip or Dot explain the result in everyday language. Make clear which part of an analogy carries over to the actual engineering.

### Example exchange for a vision story

**Pip thinks** — “My desk fan looks like a banana in this photo. Are the blades bending?”

**Dot says** — “Let’s slow down how the camera reads the picture. Watch the top row, then the bottom one. Where’s the blade each time?”

**Try it** — Freeze the fan at one angle, then switch on rotation. Animate the rows being sampled. Show the captured image beside the rotating fan. Keep exposure time fixed.

**Pip says** — “Oh! Every row caught a straight blade at a slightly different moment.”

**Dot says** — “Exactly. That’s rolling shutter. Now try a longer exposure. See how the edges blur too?”

### Choose examples a reader can picture

| Question | Everyday example | Diagram or animation | What to change |
| --- | --- | --- | --- |
| Why can a longer AI chat take more memory? | Turning two lectures into a quiz | Show a fixed textbook and a growing stack of notes, then connect them to model weights and cache | Double the token count |
| Why can high FPS still feel slow? | Move a mouse and wait for the cursor | Animate input, game update, rendered frame and display on two timelines | Add generated frames while keeping game updates fixed |
| How does a neural network recognize edges? | A dark mug against a white wall | Step a small filter across a pixel grid and show its result | Change the contrast |
| Why does a robot overshoot? | A toy rover trying to stop at tape | Mark the sensor reading, command and final position | Change the delay at fixed speed and braking |
| Why does an AI chip spend time waiting? | A busy kitchen with one pantry door | Trace a data block from memory to a compute unit | Change the transfer rate at fixed work per block |

## Mix real photos, diagrams and animated illustrations

1. **Show the real thing.** Choose a real, identifiable photograph of the relevant board, die, sensor or machine. Point out the specific detail that explains the story. Verify its source and reuse terms. Credit the creator, link the source and license, and note any modifications. Prefer an authorized local copy with meaningful alt text and dimensions. Never present a generated picture as a photograph. If a suitable photo is unavailable, use a labeled original illustration and flag the gap.
2. **Reveal the invisible mechanism.** Draw the signal path, timing or movement the photo cannot show. A flowchart works for a process. Use short action labels and three to five steps. Put branches only where the system actually makes a choice. Stack steps vertically on narrow screens and turn the arrows with them.
3. **Animate a meaningful change.** Move one token, pixel, electron-flow indicator or data block through the diagram. Synchronize the highlight and explanation. Prefer lightweight inline SVG and CSS. Let readers play, pause and replay. Give reduced-motion users a manual step control and keep the full lesson legible with scripts disabled.
4. **Invite one experiment.** Ask a question before the control. Offer two labeled presets and a slider when useful. Change one variable, preserve the baseline and include units. Explain the outcome with a sentence a reader can repeat to a friend.
5. **Check the experience.** Verify the character dialogue, photo credit, arrow direction, playback, touch targets, keyboard control, reduced-motion setting and a narrow phone layout. Avoid decorative motion that competes with reading. Keep each visual next to the claim it explains.

## Pick a story before writing

1. Read the latest homepage and closely related articles. Find a beginner question the archive still leaves open. If a new announcement merely changes one figure, update the existing article at its original URL.
2. Consider three candidates. Prefer the one with a visible puzzle, a verified mechanism, an original example and a useful next question. Use a real search query or reader comment when available. Otherwise describe the question internally as an idea.
3. For news, open the primary announcement and technical documentation. Confirm the exact product, version, date and availability. Distinguish an announcement, a research demonstration, a preview and a shipping feature. If there is no strong news, teach a lasting concept or improve an old post. Skip a run when there is nothing useful to add.
4. Write a private sentence before drafting. “Because ___ runs out, engineers changed ___, which helps by ___ but costs ___.” If the sentence is vague, research the mechanism again.

## Build the article

Use this sequence as a guide. Write headings that describe the actual story. Keep the main idea visible in the first screen. Aim for a satisfying four to six minute read with multiple experiments, examples and properly credited real photos and put optional math under a disclosure.

| Part | What to give the reader |
| --- | --- |
| Question | A recognizable problem with a specific technology. Example — “Why can a longer AI chat use more GPU memory?” |
| Direct answer | Explain the cause in one or two sentences. Skip introductions about the industry. |
| Physical or computational limit | Show what the old approach does and exactly where time, power, heat, light, data or memory becomes a problem. |
| Engineering change | Trace one frame, token, signal or command through the system. For a release, compare the old and new paths under the same conditions. |
| One prediction | Ask the reader to guess what changes when one variable doubles. Reveal the result in a labeled diagram, small calculation or interactive control. |
| Cost and boundary | Give a concrete case where the benefit shrinks, disappears or causes a new problem. |
| Practical ending | Tell readers what to check in a spec sheet, experiment or demo. Link to one existing article that answers their next question. |

**Example of the voice.** “Your chatbot has already read the lecture. Why make it redo the same math for every word it writes? Keeping some of that work saves time, but it also takes up space on your graphics card.”

**For an RTX launch.** Start with the effect a player sees. Separate game simulation, rendering, reconstruction and displayed frames. Check supported hardware and software. Compare like settings, resolution and workload. Label manufacturer figures. Seek a reproducible independent test for performance conclusions. If only a vendor demo exists, explain the mechanism and leave real-world performance open.

## Make the picture teach

- Use the site’s dark background, lime for what stays constant and pink for what changes. Label both directly. Include a text explanation so color is optional.
- Choose the visual to suit the question. Use a timeline for latency, a cross-section for cooling, a grid for pixels and a memory bar for model size. Give each graphic a caption stating what to notice.
- For interactive pieces, change one input at a time. Show units, assumptions, a useful default and a static result without JavaScript. Check the minimum, midpoint and maximum. Keep controls keyboard accessible.
- Use original SVG or HTML for precise diagrams. Avoid decorative stock images, charts without units and copied marketing graphics.

## Before publishing

Treat every unchecked item as a reason to fix the draft or hold it. A publication target never overrides these checks.

- [ ] Pip and Dot help the reader investigate a real question. The example, diagram, flowchart and animation agree with each other. Any photograph is real, relevant and credited.
- [ ] The first two sentences answer the headline. A beginner can explain what the new design does and why.
- [ ] Every important number and release claim is supported by a source actually opened. Check units, date, baseline, model and test conditions. Recalculate worked examples.
- [ ] A reader can tell a vendor claim, a published measurement, an illustrative calculation and a proposed experiment apart. Never invent Thisandu’s experience, endorsement, testing or review. Retain accurate AI disclosure.
- [ ] The post adds at least one original teaching contribution. Remove any section that could appear unchanged in a different article.
- [ ] A second pass challenges the strongest claim. Identify the most likely misconception and correct it. If credible sources conflict, describe the uncertainty or hold the claim for review.
- [ ] The page has one descriptive H1, a unique title and description, a stable URL, an accurate date, direct source links and a relevant next read. Add a link from a related older page if authorized.
- [ ] Test the post and homepage links under the /eee-bench-notes/ project path. Check phone and desktop widths, labels, contrast, formulas, keyboard use, image descriptions and any interactive controls.
- [ ] Review the change list. Preserve unrelated work. Follow existing publishing permissions. Verify the deployed URL before saying it is live. If verification fails, report the actual state.

End each run with a short private report giving the action taken, URL or draft path, original contribution, sources checked, tests run and any unresolved issue.

## Keep the archive useful

Group the homepage into **Start here**, **How engineers beat the limit** and **Latest updates**. Make topic labels real links to useful collections. Keep the existing visual identity. Use this as a proposed roadmap when site edits are authorized.

| Reading path | Existing starting point | Next original lesson | What the reader can try |
| --- | --- | --- | --- |
| GPU and RTX | How RTX makes more frames | Why can 120 FPS still feel slow? | Compare two timelines with the same displayed frame count and different input timing. |
| Local AI | How can a smaller AI model fit on your laptop? | Why can a longer AI chat use more GPU memory? | Double the token count and watch the cache change. |
| Computer vision | Why does a straight part look bent on camera? | Why can a global shutter still take a blurry photo? | Slide exposure time while a conveyor moves at a fixed speed. |
| Robotics | How does a robot map a stair it can’t fully see? | What happens when a depth camera misses a step? | Hide sample depth points and label what is measured, inferred and unknown. |
| Automation | Why does the stopwatch ghost? | Why can one button press count twice? | Compare a noisy switch trace with the events the firmware accepts. |
| Neural networks | What if a camera only told you what changed? | How can a neural network spot an edge in a photo? | Move a 3 × 3 filter across a brightness grid. Explain that this is a separate operation from event sensing. |

**Weekly review.** Look at real search queries and reader questions when available. Pick one article with a confusing opening, missing next step or stale fact. Fix it. Log substantive corrections with the date and the reason. Keep the original publication date.

**Monthly review.** Compare similar articles over equal time windows. Track which questions bring readers in, which topics lead to another article if measured, and which explanations readers can repeat correctly. Ask one beginner to explain a favorite post without looking back. Use their first mistake to improve the diagram. Never fabricate metrics.

## Reference guidance

- [Google Search Central on helpful content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content)
- [Google Search Central on generative AI content](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content)
