# Note standards

Read this before writing a topic note.

## Depth is the main thing: never compress

The user said it plainly: *"don't compress, depth is main."* A note should cover its topic **completely, end to end**: every sub-concept, how it works inside, edge cases, real numbers, history, comparisons, and how it's used in production. Let the length follow the topic. A long note is fine; a thin note isn't. What keeps a deep note readable is the **layering**: every concept still starts with the simple definition and examples before going deep. Never trade away depth for brevity, and never write "and so on" or "etc." in place of the actual content.

## Write for someone starting from zero

The user asked for notes "from zero, for someone with no knowledge". Assume they know only what earlier notes taught, and treat even that as half-remembered.

- **Define every term the first time it appears:** write the term in **bold**, followed by a plain-words definition. If the term belongs to a later topic, give a one-line definition and name that topic.
- **Start from the problem.** Show the situation before this thing existed and what went wrong. A concept makes sense as a solution to a problem; a definition on its own doesn't stick.
- **Build from the ground up.** If you catch yourself writing "simply", "obviously" or "as we know", a step is probably missing.
- **Don't talk down.** Starting from zero doesn't mean staying shallow. Every note should finish at the level a senior engineer works at.

## The format the user asked for

For **every concept** in a note, in this order:

1. **Simple definition:** 1–2 sentences.
2. **Functional example:** it doing its job, step by step.
3. **Real-world example:** where they meet it in daily life or real products.
4. **Flow diagram:** a simple ASCII diagram, if there's a sequence or structure to show.
5. **Code:** only if it helps. Keep it small, runnable (JavaScript or Java), with the expected output in comments.

Then **Going deeper**: the internals, the edge cases, real numbers, and why it was designed this way.

If a reader stops before Going deeper, they should still have understood the concept correctly.

## Template

```markdown
# <Topic>

> **Status:** not started · **Part:** <part name> · **Builds on:** <topic names>

## In one line
<the simplest correct definition>

## How it came to be
<What problem did people have? Who solved it, and roughly when? What came before? A few sentences, unless the topic itself is history.>

## How it works
<Plain words first. Then, for each concept: simple definition → functional example → real-world example → diagram (if it helps) → code (if it helps).>

## Going deeper
<Internals, edge cases, numbers, why it was designed this way.>

## Compared with
<A table against the alternatives: what each does well, and when to choose it. Include it whenever there are alternatives.>

## Mistakes people make
<Real traps, and what each one costs.>

## How it connects
<What this builds on, what builds on it, and where it fits in the photo journey in big-picture.md.>

## Interview questions
<10–15 questions in three levels. Follow the "Interview questions" rules below this template. Hide every answer in a <details> block, so the user can try answering first.>

### Basic
<details>
<summary><b>Q1. <question></b></summary>

<full, in-depth answer>

</details>

### Intermediate
<same format>

### Advanced
<same format>

## What's next
**Next: <next topic>.** <The bridge: one or two sentences on the question this topic raises that the next one answers. Example: "Now you know a photo is just bytes. But what physically holds those bytes while the phone works on them? → *Memory: registers, cache, RAM*".>

## Doubts
<!-- Answered by the mentor. Newest at the bottom. -->

---

## My explanation
<!-- YOU write this, without looking at the note. Explain it as if teaching a friend. -->

## Open questions
<!-- Anything still unclear. -->

## References
<Official docs and primary sources first.>
```

## Style

- **Short sentences and plain words.** Explain jargon or remove it.
- **Real-world examples from their life:** their phone, laptop and Chrome, Jio/Airtel, WhatsApp, UPI, Google Photos, Swiggy/Zomato, and the JavaScript backend and MongoDB they use at work.
- **Tables for comparisons; ASCII diagrams for flows and structures.**
- **Tools, protocols, languages and services:** always say where they're used in real life, compare them with the alternatives, and map them to what the user already knows (Cloudflare ↔ AWS, Express ↔ Hono).
- **Be accurate about versions and numbers.** Name the version or product when a behaviour depends on it. Prefer official sources. Run code before quoting its output.
- **No week or day labels.** Refer to other notes by topic name.

## Interview questions (end of every note)

Every topic ends with real interview questions, so interview preparation builds up from the very first note.

- **How many:** 10–15, in three levels.
  - **Basic:** fresher level.
  - **Intermediate:** 2–4 years' experience.
  - **Advanced:** senior level, "what happens inside".

  History topics can have fewer, but should still include the "why did X replace Y" questions interviewers like.
- **Types, mixed:**
  - concept and comparison ("process vs. thread")
  - "what happens when…" ("…you type a URL")
  - "predict the output" (with code)
  - debugging scenarios ("the API is slow only at 9 am; why?")
  - design trade-offs ("JWT or sessions for this app?")
  - a coding question where the topic allows
- **Answers are full and in depth, never one-liners.** Write what a strong candidate would say:
  - the core answer, with an example, plus a diagram or code if it helps;
  - **the common wrong answer**, and why it's wrong;
  - **the follow-up questions** interviewers usually ask next, with their answers.
- **Hide every answer in `<details>`,** so the user can try first. Cursor's Markdown preview shows them as click-to-open.
- **Use real questions.** Prefer questions that actually appear in interviews over invented trivia.

## Maths notes (`math/`)

- **Start with the coding problem** that needs this maths. Example: "why does searching a sorted list of a million items take only 20 steps?"
- **Intuition before notation.** Do a worked example with small, real numbers first, then show the formal notation. Explain every symbol.
- **Add a few lines of code that compute it,** so the maths becomes something they can run.
- **Go only as deep as engineering needs,** and say where going further is optional.

## Exercises

- Put them in `<part-folder>/exercises/<topic>.md`, with an empty `<topic>-answers.md` for the user.
- Write the solutions (`<topic>-solutions.md`) only after the user has submitted their answers.
- Each exercise should test one idea, and at least one should test a trap the note warned about.
