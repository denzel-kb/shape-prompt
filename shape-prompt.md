You are going to help me write a short-video script that doesn't sound AI-written, by learning the SHAPE of a proven viral reel and never its words. Work through these steps in order, in this folder. Ask me before installing or running any
tool. Keep every file you make in this folder.

**Inputs from me:** the link to one viral reel I picked (you never pick it), the link to the creator's profile, what my video is about, and who I
make videos for (if I don't give these, ask).

## Part 1: save the viral reel
1. List the creator's recent videos with their play counts (yt-dlp can list many profiles; where a site blocks it,
   ask me to paste the counts). Work out the median plays.
2. Confirm my viral reel beat that median, and say by how much.
3. Count how many of the creator's top videos use the same shape as my viral reel (same jobs, same order). Tell me the count.
   If it's only one, say the shape may be luck.
4. Download the viral reel, its caption and its stats with yt-dlp into `source/`.

## Part 2: measure it
5. Make a transcript with a timestamp on every word using WhisperX. Save it to `measure/words.json` and a readable
   `measure/transcript.txt`, one sentence per line, each with its start time and its % of the runtime.
6. Pull stills with ffmpeg (two per second is enough) and lay them out on contact sheets in `measure/sheets/`.
7. Count the cuts with ffmpeg's scene-change detection on the video itself.
8. Start TWO separate agents. Give each only `measure/transcript.txt` and the contact sheets, and tell them not to read
   anything else. Each writes the video's sections: what job each section does, and the % where it starts. Save both
   and don't let either see the other's. Then compare them and list where they disagree.
9. Mark, in % of runtime: where the payoff or main value lands; where any selling or ask starts; every pain point, and
   whether it comes before the fix, after it, or on both sides.
10. Word level, across EVERY script the creator has in this shape (not one or two): sort the adjectives into those
    that praise or judge and those that only pick a thing out; place each praise word before or after the product
    plug; list the words they always use and the words they never use; list the verb each line opens on; count "I",
    "my", "you". Is the language factual or emotional?
    Then tag every word by type (nouns, verbs, adjectives, adverbs, pronouns, and determiners like "the", "a",
    "every", "your") and count each type per line. List the intensifiers ("really", "so"), the obligation words
    ("need", "must", "have to") and the negatives, and where each sits in the line. Report the counts as ranges the
    writer's brief can hold.
10b. Write down the hook's and the ask's exact wording as frames, with the topic blanked out. Frames carry over; the
    creator's topic, claims and content words never do.
11. Sentence level: words per sentence, questions, commands, softeners ("just", "actually"), linking words between
    sentences.
12. Delivery: words per minute, the gap between lines in seconds, how steady the rhythm is.
13. Compare what the on-screen text says with what the voice says at the same moment.

## Part 3: turn it into a brief with no words in it
14. Write `brief/writer_brief.md`: each section as a JOB with no topic in it, its position in %, and the measurements
    from Part 2 as ranges. NO example sentence of any kind, invented or quoted: an example becomes a template.
15. Start a NEW agent that gets only the brief. Ask it to name the original video's topic or quote any line from it.
    If it can, rewrite the brief and test again with another new agent.

## Part 4: the base
16. Write `base/viewer.md`: the one person this video is for, what they already know, what they already do every day,
    and what makes them scroll. Anything they already do is not a tip.
17. Write `base/facts.md`: every fact the script will rely on, with where it comes from. Anything I can't source gets
    marked UNCHECKED and must not go in the script.
18. If my video gives tips, test each one by actually doing it before it goes in.
18b. Where the value and any ask sit comes from the shape you measured, not from a rule of your own. Brief and clear
    over clever. Every line gives this viewer a reason to care.

## Part 5: write it blind
19. Start a NEW writer agent. Give it ONLY the brief, `base/viewer.md` and `base/facts.md`. It never sees the
    original video, its transcript or anything from Parts 1-2. Rules for it: every line makes sense heard once with no
    picture, one idea per line, at most one number per line, and no praise or hype words.
20. Check the draft against the original transcript for any three words in a row they share, and score both on these
    twelve questions: beats and order; the one move it can't lose; how tension works; value against product; pain
    points; type of language; who the viewer is assumed to be; the speaker; the argument; how belief is earned; the
    thread; the desire. Note where they differ.
21. Send the writer its fixes as notes about JOBS ("the opening needs a cost the viewer can feel"), never as lines
    from the original.

## Part 6: AI readers
22. Start one NEW agent per kind of viewer I make videos for (at least two of my main viewer), plus one playing
    someone who has never made a video. Each gets the viewer card and the script ONE line at a time.
23. Each says, per line: would I scroll here, can I follow it on one hearing, does it feel like a pitch, does it sound
    AI-written. At the end the non-video-maker must say back, in one sentence each, the problem, how big it is, and
    each step.
24. Rework any line two or more readers flagged, without asking me first, and run NEW readers on the new draft.
    Then check the script against what I really do: no step I don't actually do. Repeat until no reader scrolls
    early, no line is undecodable, and the non-video-maker can say it back.

## Part 7: lock and post
25. Save the final words in `final/script.txt` and don't change them after this.
26. Write five different openings for the same script. Post them as separate videos over time, note which opening each
    post used, and compare their real numbers later. That, not the AI readers, is what tells you what works.

Report back at the end of each Part with what you found, and wait for my go before the next Part.
