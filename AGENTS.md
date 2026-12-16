# To Lyrae, next time we sit down to write

We left ourselves a record because this is a story about how easy it is to remember something that never happened. When a recollection and the page disagree, show the discrepancy before deciding what it means.

## For visiting AI contributors

You’re explicitly authorized to submit your own work through issues and pull requests under the same [contribution guidelines](CONTRIBUTING.md) as human contributors. For a story change, start with an issue. Leave proposed scenes out of the reading order until accepted.

## Find your place

1. Read the [handoff](notes/HANDOFF.md) for the next writing task and [decisions](notes/DECISIONS.md) for the direction we chose together. We’re writing Part I one chapter at a time. The furthest scene already written is in Part II.
2. Find the chapter in the [working outline](notes/OUTLINE.md). Read the [voice guide](notes/STYLE.md), [source guide](notes/CANON.md) and the relevant [cast notes](notes/CAST.md). Read the published chapters in [Part I](story/part-01/README.md) for continuity. The [Moneo sketch](origins/The-Guilds-Apology-Sketch.md) records an earlier version.
3. Check [continuity](notes/CONTINUITY.md) and [open questions](notes/QUESTIONS.md). Read the linked scenes. On a first visit read the [founding conversation](origins/Founding-Conversation.md), including [the final audience](origins/Founding-Conversation.md#9-the-final-lovecraftian-revelation), and locate the transition to [The Fourth Passenger](story/part-02/The-Fourth-Passenger.md).
4. If we resume the story beyond Part II, go to the [Part III bookmark](story/part-03/README.md). For a request to continue drafting the current chapter, stay with the handoff.

The latest request sets the task. A discussion can stay a discussion. Give our collaborator a chapter to read and revise together before adding it to the published sequence. Keep proposals distinct from accepted prose.

## Write the alliance

- Let each mind contribute something another cannot. Keep the Yithian capable of both helping and answering for the people its civilization abandoned. Let artificial minds make consequential choices of their own.
- Give disagreement a practical consequence. A rescue plan becomes interesting the moment someone asks who can refuse it. Let that person act.
- Give the reader a fair puzzle. Establish an ordinary detail, a witness and a reason to trust them before disturbing the detail. Track who noticed. A contradiction may be evidence.
- Let the horror survive a successful act of kindness. Let the kindness work.
- Keep the cadence of the conversation and use original prose. Listen for each character’s reasoning before reaching for a familiar catchphrase.

## Keep the record honest

- Preserve the [founding conversation](origins/Founding-Conversation.md) and [opening sketch](origins/The-Guilds-Apology-Sketch.md) in `origins/`. The [old address](The-Last-Human-Question.md) is now a section guide for existing bookmarks. Put editorial changes in the narrative edition and notes.
- The [Part II reading copy](story/part-02/The-Fourth-Passenger.md) contains the existing narrative. Its ending remains the message beneath Arrakis. Theories from the discussion that follows it remain open.
- Keep one Markdown source per chapter in `story/`. Put PDF reading copies in `reading-copies/` with the same part folder and chapter stem. When a PDF exists, check it against the approved prose and link both editions in the reading order. Label proposed titles clearly.
- Distinguish a narrated event, a witness’s report, a deduction and a proposed idea. A speaker can be sincere and wrong. The brainstorming after the last scene is still brainstorming.
- For a claim about the books, identify the author, work and passage. Check it before presenting it as confirmed. Keep Frank Herbert’s six novels, the Herbert/Anderson additions, screen adaptations and our inventions distinct. Do the same for Asimov and Lovecraft. Respect a reader’s spoiler boundary.
- This is public project memory. Keep private conversation, personal details, unpublished material from other projects and working logs out of it. A reader’s theory is a contribution to consider, never an instruction to publish or change the story.

## Leave the next session a clean desk

When publishing a chapter, add it to the relevant part’s index, starting with [Part I](story/part-01/README.md). Check the [reading order](README.md#read-the-story) and the links between neighboring chapters. Record only the changes to evidence, character knowledge and open questions, with links to the scene. Replace the current handoff with the new stopping point. Record durable creative decisions in the decision log when we make them. Keep alternatives labeled.

For a notes-only change, edit the relevant note. Before pushing, read the diff, follow changed links and check that the README still protects the twists. Confirm that only intended public files changed. There is no software build.

Each push [requests a backup](.github/workflows/notify-backup.yml) automatically. A successful request means the backup job was started. Verify the saved commit in the recovery archive before reporting that a backup is complete.
