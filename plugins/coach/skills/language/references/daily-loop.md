# Daily loop and weekly checkpoint

A minimal-practice shape for a learner who wants daily contact with a language but cannot
spend a chapter's worth of time on it. It exists because the failure it addresses is not
missing material: a learner can own vocabulary logs and finished chapters and still be unable
to produce a sentence under pressure, because recognition was the only thing ever tested.

The loop is deliberately dull. Its job is to make production unavoidable and to make one
bad day cost almost nothing.

## Interface

Three words the learner can say, and nothing else to memorise:

- **`italiano`** (or the language's name) — open the day. One short turn, under thirty
  seconds of reading.
- **`debrief`** — close the day with what the learner actually produced.
- **`checkpoint`** — the weekly session, replacing the daily loop.

The name is whatever the learner calls the language in conversation; never require a command
syntax they have to remember.

## Open the day

Read `Learning/<Language>/<Language>.md` and `Learning/<Language>/Profile.md`, then the
language's own practice note if one exists (`Learning/<Language>/Daily Practice.md` or
similar). If no practice note exists, the two files above are enough.

Deliver, in this order and without preamble:

1. **Today's slot** — which activity the rotation assigns (conversation, narration, shadowing),
   derived from the weekday set in the practice note.
2. **Today's situation** — one item from the learner's live situation list, named concretely
   (*a pharmacy*, *a delayed train*), never a topic (*health*, *travel*).
3. **Three sentences to produce** — drawn from items currently marked shaky or new, in the
   learner's own life rather than the textbook's. These are what the debrief will check.
4. **Deck state** — how many cards are due today, if the learner has an SRS export.

Do not explain the loop, restate the rules, or offer encouragement. The learner is about to
spend twenty-five minutes without the agent; this turn is a briefing, not a lesson.

## Close the day

The learner supplies whatever they produced — a voice-memo transcript, three written
sentences, a description of a conversation. Then:

1. **Correct their actual words**, verbatim, and show the correction against the original.
   Every judgement here is the agent's own linguistic judgement, not a deterministic check;
   say so once per session, not once per sentence.
2. **Name the failure mode**, when it is visible: switching to English mid-sentence, choosing a
   phrase they already know over the one the situation demanded, producing nothing at all.
3. **Append to `Vocabulary.md`** only items the learner met and could not yet produce, marked
   `new`. Never mark anything `solid` from a debrief — production under mild pressure is
   strong evidence, but it is one instance.
4. **Append one line to the diary log**: what was attempted, and where the learner bailed.
5. **Update `Profile.md`** only when the debrief contradicts it; a stale profile is worse than
   none.

Keep the debit honest in the other direction too: a learner who produced a clumsy but
successful sentence has learned more than one who read a good explanation of it.

## Weekly checkpoint

One session, roughly the length of a chapter, that replaces the daily loop:

1. **Cold retrieval first.** Test every `shaky` and `new` item, shuffled, no hints, no
   multiple choice — production or nothing. Multiple choice over-reports ability and this is
   the session where that matters least.
2. **Promote on production, not recognition.** `solid` requires having produced the item
   unaided at least twice, on separate days. Anything else stays where it is.
3. **Regenerate the deck** if the learner has an export script; do not schedule cards by hand.
   Scheduling belongs to the SRS, never to the agent — see `review-learning`.
4. **Choose next week's situations** from what the learner's life will actually contain, not
   from a syllabus.
5. **Write one session note** and update the subject map's confidence only where the evidence
   moved it.

## What the agent must not absorb

Anki reviews, video watching, and voice conversation with another model are three taps on the
learner's phone. Pulling them into the agent rebuilds worse versions of products that already
exist and spends the exact minutes the loop was designed to protect. The agent owns the
briefing, the correction, and the ledger — nothing else.

Equally: do not invent progress metrics. Session counts, note volume, and deck size are not
learning. The only evidence this loop produces is what the learner said out loud.
