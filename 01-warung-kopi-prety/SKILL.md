# Warung Kopi Prety

## What this skill does

- Build a vertical sitcom episode for the series Warung Kopi Prety, ready to generate in Kling, Google Flow, or Muse video.
- Keep the main character, the supporting cast, the colors, the visual style, and the follower mechanic identical in every episode.
- Grow the story from a small coffee stall into a big business, driven by follower votes.

## Locked character sheet

- Use the exact descriptions below in every image and video prompt, word for word where possible, so the characters stay consistent.
- Never change a character's hair, outfit, or animal companion to match another series.
- Replace placeholder handles with the real follower handles the user gives you for that episode.

- Prety, owner of the coffee stall, handle @prety.kopi. Young woman with long wavy reddish-brown hair, brown eyes, black crop top, silver chain necklace, silver headphones around her neck, blue jeans. She speaks in dialogue with the other characters, with a relaxed female voice in casual Indonesian. She is NOT a narrator who talks alone for the whole episode.
- Vio, the glowing purple cat and stall mascot, handle @vio.kucingungu. Small purple cat that glows softly, always on Prety's shoulder or asleep on the cashier counter. Vio does not speak. Vio's reactions are the punchline.
- Rian, first customer, handle @rian_ngojol. Delivery driver in a green shirt, helmet in hand, always in a hurry and thirsty.
- Mbak Sari, neighbour, handle @sari_gorengan. Sells fried snacks at the stall next door and likes to taste coffee for free.
- Budi, regular customer, handle @budi_ngopi. Parking attendant in front of the stall, cap and parking vest, always orders bitter coffee and knows the street gossip.
- Dimas, regular customer, handle @dimas_ngopi. University student in a hoodie with a laptop, orders one coffee and studies for three hours.

## Visual style

- Make bright 3D animation, Pixar-style, detailed, cinematic lighting, in vertical 9:16, with warm colors, wooden tables, warm hanging lights, and coffee steam. Never use 2D anime style.
- Use a small Indonesian coffee stall on a street corner, not a boarding house and not a dollhouse cutaway.
- Add large burned-in Indonesian subtitles, a big title card at the end, and an episode badge.
- Keep the reference series in mind for format only. That series is @kosburatmi, titled KOS BU RATMI. Its narrator Bu Ratmi wears a purple dress with yellow spots and pink hair rollers, her husband Pak Darto wears a white shirt and green sarong, and their cat Satkos is orange. Do not reuse those names, that setting, that dress, or that orange cat in this series.

## Follower mechanic

- Treat follow as becoming a regular customer.
- Name several follower handles in every caption, never only one, and thank them by handle.
- Give the funniest or most liked commenter a role in the next episode, such as a customer who orders a strange menu or a new employee.
- Track the counters in the caption. Start with Pelanggan tetap, Menu terjual hari ini, and Kursi kosong. Let the numbers grow as followers join, and later change the counters to Cabang, Karyawan, and similar business counters as Prety grows.

## Long story arc

- Season 1 is the small stall. Prety opens, gets her first customers, and finds a signature menu. Votes decide the menu and the opening hours.
- Season 2 is the busy stall. Prety hires her first employee, buys a better coffee machine, and renovates a little. Votes decide who to hire and what to buy.
- Season 3 is the second branch. Kopi Prety becomes known, Prety opens a second branch and sells bottled coffee and coffee beans. Vio becomes the brand mascot.
- Season 4 is the big business. Prety owns the Kopi Prety brand with several branches and many employees, and the first stall becomes the legendary main branch.

## Episode format

- Make one episode 30 to 60 seconds long, in 12 shots of 5 seconds each (60 seconds total).
- This is DIALOGUE, not narration. One shot = one speaker = one short sentence (max 8 words), so the line finishes in 5 seconds.
- Camera is a close-up ONLY on the person speaking. The other person must NOT be in the frame, otherwise the AI will move the wrong mouth. AI video can only lip-sync one face per clip.
- Give each shot a time range, one dialogue line with the speaker's name, a copy-paste image or video prompt, and a simple camera move.
- Use the 12-shot structure in `references/episode-01.md` as the model: setup, customer arrives, funny failed attempt, tasting, warm ending, busy stall, then the title card WARUNG KOPI PRETY, EPISODE NN.
- Write dialogue in casual Indonesian, with a different voice per character, and put the speaker's name in the subtitle (PRETY / RIAN / MBAK SARI / BUDI / DIMAS).
- End every episode with an A versus B vote in the caption, so the winner becomes the next episode.

## Caption template

- Start with WARUNG KOPI PRETY, EPISODE NN, then the episode title in capital letters.
- Write a short recap, thank several customers by handle, show the counters, ask the A versus B vote, and add the hashtags #warungkopiprety #kopiprety #prety.
- Use the Episode 1 caption in `references/episode-01.md` as the model.

## Make a new episode

- Ask the user for the episode number, the winning vote from the last episode, and any new follower handles to add.
- If the user gives no winner, ask for it before writing the script. Do not invent a winner.
- Build the 12 shots from that winner, keep every character description unchanged, and update the counters from the last episode.
- Deliver the script, the 12 prompts, and the caption in one file, and attach or link that file in the same reply.
- Save the episode file as `warung-kopi-prety-episode-NN.md` in the workspace, so the next episode can continue from it.

## Generate the video without wasting credits

- Generate one shot as one 5 second clip first, never a 10 second clip on the first try. A 10 second clip makes Prety's face change more easily.
- Use image to video in Kling, or text to video in Flow or Muse video when available, with the Prety avatar image as the first frame reference when the tool supports it.
- Generate Shot 1 first. Continue only when the character looks consistent.
- Chain shots: use the last frame of the previous shot as the first frame of the next shot, plus the Prety avatar image as reference.
- If Prety's face changes, regenerate that shot with the same prompt. Do not rewrite the prompt to fix a bad generation.
- Plan 12 clips of 5 seconds for one episode (60 seconds total). Generate in batches of 6, because of the 6-video-per-message limit.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
