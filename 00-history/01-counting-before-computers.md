# Counting before computers: fingers, tally marks, the abacus

> **Status:** reading · **Part:** How it all started · **Builds on:** nothing. This is the first note.

> **The question for this whole Part:** How did humans go from counting on their fingers to talking to AI?

## In one line
Long before electricity, people invented every core idea a computer uses to handle numbers: **representing** a quantity with physical marks, **grouping** them into a **base**, giving a symbol's **position** a meaning, using **zero** as a placeholder, and **carrying** when a position overflows.

## How it came to be

Imagine a shepherd 10,000 years ago. Thirty sheep go out to graze in the morning. In the evening, are they all back? The shepherd has no word for "thirty" and no way to write it down. But there's a trick: for each sheep that leaves, drop a pebble into a bag. In the evening, take one pebble out for each sheep that returns. A pebble left in the bag means a sheep is missing.

That's the problem every idea in this note solves: **how do you keep track of a quantity that's too big to hold in your head?** Every answer people found is one step on the road to the computer:

```
pebbles & fingers ─▶ tally marks ─▶ clay tokens ─▶ written numerals ─▶ place value + zero
(match one-to-one)   (a lasting      (counting      (symbols stand     (a symbol's position
                      record)         leads to       for groups)        multiplies its value)
                                      writing)                 │
                                                               ▼
                          counting boards & abacus (beads hold the number; a person runs the steps)
                                                               │
                                                               ▼
                       next note: machines that run the steps themselves (mechanical calculators)
```

The rest of this note walks through each step: the problem it solved, how it works, where you still meet it today, and which computer idea it became.

---

## How it works

### 1. Counting itself: one-to-one correspondence

**Simple definition:** **One-to-one correspondence** means pairing each thing in one group with exactly one thing in another group. If every item finds a partner with none left over, the two groups are the same size. You can know this without knowing any number words at all.

**Functional example:** the shepherd's bag of pebbles.
1. Morning: a sheep leaves → one pebble goes into the bag. Repeat for every sheep.
2. Evening: a sheep returns → one pebble comes out.
3. Bag empty → every sheep is back. One pebble left → one sheep is missing.

The shepherd never "counted" in the modern sense. The pebbles *were* the number.

**Real-world example:** a cinema ticket checker tears one stub per person. At the end, the number of stubs equals the number of people inside, and nobody had to count heads. A kabaddi or cricket scorer ticking a box per run is doing the same.

```
sheep:   🐑  🐑  🐑  🐑
          │   │   │   │      one pebble per sheep
pebbles:  ●   ●   ●   ●
```

**Why it matters for computers:** this is the very first idea of **representation**: one physical thing (a pebble) *standing for* another thing (a sheep). A computer never holds "a sheep" or "the number 30". It holds physical states (electric charges, magnetised spots, flashes of light) that *stand for* them. Everything in Part 1 of this journey is about which physical states stand for what.

### 2. Fingers, and why we count in tens

**Simple definition:** A **base** is how many things you count before you bundle them into one group and start again. Humans use **base 10** almost everywhere, and the most likely reason is plain: we have ten fingers.

**Functional example:** counting 23 mangoes on your fingers.
1. Count fingers up to 10 → both hands are used up.
2. Remember "one full set of hands" (make a mark, put down a stick, or ask a friend to hold up one finger).
3. Start your fingers again from zero. Do this once more for 20.
4. Count 3 more fingers.
5. Result: **2 full sets + 3 left over** = "twenty-three". The word itself says "two tens and three".

That step 2, *remember one full group and start again*, is the seed of the **carry**, which every adder circuit in your laptop does billions of times a second.

**Not every culture chose ten.** The base is a choice, not a law of nature:

| Base | Who used it | The likely origin | Where it survives today |
|---|---|---|---|
| 10 | Most of the world: India, China, Egypt, Greece, Rome | 10 fingers | Our numbers, the metric system, money |
| 20 | The Maya; old Celtic and French counting | Fingers *and* toes | French *quatre-vingts* (80 = "four twenties"); the English word "score" (20) |
| 12 | Many cultures, including across South Asia and the Middle East | The thumb counts the 3 segments on each of the 4 other fingers: 3 × 4 = 12 | A dozen; 12 inches in a foot; 12 hours on a clock |
| 60 | Sumer and Babylon (Mesopotamia, today's Iraq), from about 3000 BCE | Disputed. One popular theory: 12 segments on one hand × 5 fingers on the other = 60. Another: 60 divides evenly by 2, 3, 4, 5, 6, 10, 12, 15, 20 and 30, so fractions are easy | 60 seconds, 60 minutes, 360° in a circle |

You probably count on your finger segments with your thumb yourself. That's the base-12 method, and it's thousands of years old.

**Real-world example:** your clock mixes three bases at once. Seconds and minutes roll over at 60 (Babylonian base 60), hours at 12 or 24 (base 12), and the digits on the display are base 10. When 10:59 becomes 11:00, the clock "carries" at 60, exactly the way 59 + 1 carries at 10.

**Why it matters for computers:** computers use **base 2** (binary), because a switch has two states, just as we use base 10 because we have ten fingers. Programmers also use **base 16** (hexadecimal) because it's a short way to write binary. Neither is stranger than base 10. They're the same idea with a different bundle size. You'll do the maths properly in *Number systems*.

### 3. Tally marks: the first lasting record

**Simple definition:** A **tally** is one mark per thing counted. It's the pebble idea made permanent: scratched on bone, cut into wood, chalked on a wall. In maths this is called **unary**: a number system with only one symbol, where you write the number *n* as *n* copies of it.

**Functional example:** tallying the votes for a class monitor.
1. Each vote → one stroke: `|`
2. On the fifth vote, draw a line across the previous four: `||||` becomes a "gate" of five.
3. At the end, count the gates by fives, then add the strays.

Grouping by five was the first improvement anyone made to tallies. It's the same idea as the base: bundle, so you don't have to count every single mark.

```
|||| |||| ||   (each group of 4 is crossed by a 5th stroke)  →  5 + 5 + 2 = 12
```

**The evidence that tallies are ancient:** two famous bones, both from Africa.
- The **Lebombo bone**, from the Lebombo mountains on the border of South Africa and Eswatini, is about 43,000 years old and has 29 cut notches.
- The **Ishango bone**, found in 1950 in what is now the Democratic Republic of the Congo, is about 20,000 years old and has groups of notches in columns.

What exactly they recorded (days, moon phases, something else) is **debated**. Some people claim the Ishango bone shows prime numbers or a calendar; most researchers treat those claims as speculation. What's not in doubt is that humans were making deliberate counting marks tens of thousands of years before writing existed.

**Real-world example:** tallies are still everywhere. A teacher counting votes on a board. A prisoner marking days on a wall in films. In China and Japan, people tally with the character **正**, which takes exactly five strokes, so each finished character means five.

**Code:** a tally is a number written in base 1. Notice how long it gets.

```js
// Unary: one mark per thing, with every 5th mark closing a group
function tally(n) {
  let out = '';
  for (let i = 1; i <= n; i++) out += (i % 5 === 0) ? '\\ ' : '|';
  return out;
}

console.log(tally(12)); // ||||\ ||||\ ||
```

### 4. Clay tokens: how counting created writing

**Simple definition:** In the ancient Near East (today's Iraq, Syria, Iran, Turkey), people used small clay shapes called **tokens** to record goods. Each shape meant a type of thing: a cone might mean a measure of grain, a cylinder an animal. This system is one of the best-supported explanations for how **writing** itself began.

**Functional example:** a farmer sends 5 jars of oil to a temple around 3500 BCE.
1. The farmer puts 5 "oil" tokens inside a hollow clay ball (an **envelope**, or *bulla*) and seals it, so nobody can tamper with the count.
2. Problem: you can't see what's inside without breaking the ball.
3. Fix: before sealing, press each token into the outside of the soft clay, leaving its shape as a mark.
4. People realised: if the marks are on the outside, why keep the tokens inside? They dropped the tokens and just made marks on flat clay **tablets**.
5. Next, the marks for *what* (oil) and *how many* (5) were separated into different signs. Counting signs became numerals; object signs became words.
6. By about 3200 BCE, in the city of Uruk in Sumer, this had grown into **cuneiform**, the oldest known writing system.

This theory is mainly the work of the archaeologist **Denise Schmandt-Besserat**, published in the 1970s–1990s. It's widely respected, though scholars still argue about some details.

**Why it matters for computers:** the first writing on Earth was very likely **accounting data**: records of who owes whom how much. Databases, spreadsheets and payment systems like UPI are the modern form of the same job. Step 3 also shows a pattern you'll meet again and again: when a representation gets awkward to read (tokens hidden in a ball), people invent a new one (marks on the surface) that's easier to work with. That's the story of every encoding in Part 1.

### 5. Written numerals: additive systems vs. place value

Once people could write numbers, they needed a *way* to write them. Two very different designs appeared, and the difference between them is the most important idea in this note.

#### Additive systems

**Simple definition:** In an **additive** number system, each symbol has a fixed value, and the number is the total of all the symbols. Where a symbol sits doesn't change what it's worth (or changes it only slightly). Egyptian hieroglyphic numerals and Roman numerals work this way.

**Functional example:** the year 1888 in Roman numerals.
- 1000 = M, 500 = D, 100 = C, 50 = L, 10 = X, 5 = V, 1 = I
- 1888 = 1000 + 500 + 300 + 50 + 30 + 5 + 3 = **M D CCC L XXX V III** = `MDCCCLXXXVIII`
- 13 symbols for a 4-digit number. And 1889 is `MDCCCLXXXIX`: "IX" means 10 − 1, the **subtractive** rule, which is the one place where order matters.

Now try **multiplying** `MDCCCLXXXVIII` by `XLVII`. There's no method you can do on paper the way you'd multiply 1888 × 47. That's the fatal flaw: Roman numerals were good for **recording** a result, but nearly useless for **calculating** one. So the Romans calculated on a counting board (section 6) and only wrote the answer in numerals.

**Real-world example:** Roman numerals survive where nobody calculates with them: clock faces, movie sequels (*Part II*), chapter numbers, the Super Bowl (*LVIII*), and the year a film was made in its end credits.

#### Positional (place-value) systems

**Simple definition:** In a **positional** system, a digit's value depends on **where it sits**. Each position is worth the base times the position to its right. In base 10, the positions are worth 1, 10, 100, 1000 and so on.

**Functional example:** reading **2026**.

```
digit:      2        0        2        6
position:  1000s    100s     10s      1s
value:     2×1000 + 0×100 +  2×10  +  6×1   =  2026
```

The same digit **2** appears twice and means two different things: two thousands, and two tens. That's the whole trick. With just **ten symbols** (0–9) you can write any number, however large, and the methods for adding, subtracting, multiplying and dividing work the same way at every size.

**Who invented it:**
- The **Babylonians** had a positional system in base 60 by about 2000 BCE. But for a long time they had no symbol for an empty position, so some numbers were ambiguous; a placeholder sign appeared only much later.
- The **Chinese** calculated with **counting rods** laid out in positional, base-10 columns, leaving an empty space where we'd write 0.
- The **Maya** independently developed a positional system (mostly base 20) that included a zero sign, used in their calendar.
- **India** produced the system the whole world uses today: base 10, positional, with **zero as a true digit**. The mathematician **Aryabhata** used place value in 499 CE, and **Brahmagupta** wrote down rules for calculating with zero as a number in 628 CE. A famous early written zero is carved in a temple at **Gwalior** (876 CE). The **Bakhshali manuscript** uses a dot for zero; radiocarbon tests in 2017 dated some of its pages to the 3rd–4th century, though that dating is still argued over.

#### Zero

**Simple definition:** **Zero** does two jobs. First, it's a **placeholder**: it marks an empty position, so 205 and 25 can't be confused. Second, it's a **number** in its own right: you can add, subtract and multiply with it (5 − 5 = 0, 7 × 0 = 0).

**Functional example:** without a zero, how do you tell 25 from 205 from 250? On a counting board, you'd see an empty column. In writing, an empty space is invisible or easy to miss. A symbol that says "this position is deliberately empty" fixes it.

**Real-world example:** the Sanskrit word for zero was **śūnya** ("empty"). Arabic translated it as **ṣifr**, which became Latin *zephirum*, Italian *zero*, and English both **zero** and **cipher**. The same word history explains why "cipher" means both "zero" and "secret code" in English.

**Why it matters for computers:** positional notation is how a computer stores *every* number. A 64-bit integer is 64 positions in base 2, worth 1, 2, 4, 8, 16 and so on. Zeros are essential placeholders there too: `101` in binary is five, while `11` is three. And place value is what makes big numbers cheap to store. See the code and *Going deeper*.

**Code:** converting a number to digits in any base, and back again. This is the place-value idea written as a program.

```js
// Split a number into its digits in a given base (most significant first)
function toDigits(n, base) {
  const digits = [];
  do {
    digits.unshift(n % base);        // the remainder is the digit in this position
    n = Math.floor(n / base);        // move on to the next position to the left
  } while (n > 0);
  return digits;
}

// Rebuild the number: each step shifts everything one position left, then adds the next digit
function fromDigits(digits, base) {
  let value = 0;
  for (const d of digits) value = value * base + d;
  return value;
}

console.log(toDigits(2026, 10));            // [ 2, 0, 2, 6 ]
console.log(toDigits(2026, 60));            // [ 33, 46 ]   → 33×60 + 46
console.log(toDigits(2026, 2).join(''));    // 11111101010
console.log(fromDigits([2, 0, 2, 6], 10));  // 2026
console.log(fromDigits([33, 46], 60));      // 2026
```

Babylonians would have written 2026 as two "digits": 33 and 46. That's 33 minutes and 46 seconds, if 2026 were a number of seconds. Our clocks still use their system.

### 6. Counting boards and the abacus

**Simple definition:** An **abacus** is a frame of rods with sliding beads. Each rod is one **position** (ones, tens, hundreds…), and the beads on it show that position's digit. You calculate by moving beads with your fingers, following learned steps. Before beads on rods, people used **counting boards**: a table with lines drawn on it, and loose pebbles placed on the lines.

**How it came to be:**
- **Counting boards** were used across the ancient world. The oldest surviving one, the **Salamis tablet** (a marble slab found on the Greek island of Salamis), is from about 300 BCE.
- The Latin word for a small pebble was **calculus**, which gave us **calculate**. The table shopkeepers did their sums on became a shop **counter**. England's royal treasury did its accounts on a chequered cloth, a **chequer** board, which is why Britain's finance ministry is still called the **Exchequer**.
- The Romans also had small **hand abacuses** with beads in grooves.
- The Chinese **suanpan** (2 beads above the bar, 5 below, per rod) was in common use by the Ming dynasty (from the 1300s). Its exact origins are older and debated.
- Japan adopted it and slimmed it down into the **soroban**, whose modern form (1 bead above, 4 below) was settled in the 1930s.
- Russia used the **schoty** (10 beads per wire), seen in Soviet shops into the 1990s.

**How a soroban shows a digit:** the bead above the bar (the **heaven bead**) is worth 5. Each of the 4 beads below (**earth beads**) is worth 1. A bead counts when it's pushed **toward the bar**.

```
       rod:   thousands  hundreds   tens    ones
               ┌────┐    ┌────┐    ┌────┐  ┌────┐
heaven (5) →     ○         ○         ○       ●       ● = pushed to the bar, counts
             ════════════════════════════════════   (the bar)
earth  (1) →     ●         ○         ●       ●
                 ●         ○         ●       ○
                 ○         ○         ○       ○
                 ○         ○         ○       ○
               └────┘    └────┘    └────┘  └────┘
digit:           2         0         2       6        →  2026
                                         (5 + 1 = 6)
```

The **empty hundreds rod** is a zero: the abacus had a "placeholder" built in, centuries before many written systems did.

**Functional example: adding 47 + 8 on a soroban** (the way it's actually taught).
1. Set 47: tens rod shows 4 (four earth beads up), ones rod shows 7 (heaven bead down, two earth beads up).
2. Add 8 to the ones rod. 7 + 8 = 15, which doesn't fit on one rod (a rod holds at most 9).
3. The learned rule: **adding 8 = adding 10, then taking away 2** (because 10 − 8 = 2). This uses the **complement** of 8 to 10.
4. Push up one earth bead on the **tens** rod: tens is now 5. This is the **carry**.
5. Take 2 away from the ones rod: 7 − 2 = 5.
6. Read it: tens = 5, ones = 5 → **55**.

The operator never thinks "47 plus 8". They apply a fixed rule per rod, like a machine executing an instruction. Hold on to that thought.

**Code:** a printout of how a soroban would show a number.

```js
function soroban(n) {
  const digits = String(n).split('').map(Number);
  console.log('heaven (5):', digits.map(d => (d >= 5 ? ' ● ' : ' ○ ')).join(''));
  console.log('earth  (1):', digits.map(d => ` ${d % 5} `).join(''));
  console.log('digit     :', digits.map(d => ` ${d} `).join(''));
}

soroban(2026);
// heaven (5):  ○  ○  ○  ●
// earth  (1):  2  0  2  1
// digit     :  2  0  2  6
```

**Real-world example:** abacus classes for children are popular across India and East Asia. Trained students eventually stop using the physical abacus and move imaginary beads in their heads (**mental abacus**), which lets them add long columns of numbers remarkably fast. In Japan, soroban is still taught in schools and has national grading exams.

**A famous contest:** on 12 November 1946, in Tokyo, a Japanese postal clerk with a soroban, **Kiyoshi Matsuzaki**, competed against an American soldier using an electric calculating machine. The abacus won four of the five rounds. Speed depends on the person as much as the tool: a skilled human with a good representation beat an early machine.

**Why it matters for computers:** look at what each part of the abacus does.

```
         ABACUS (about 1400 CE)                  COMPUTER (today)
  ┌───────────────────────────────┐      ┌───────────────────────────────┐
  │ beads hold the current number │  ═▶  │ memory / registers hold bits  │
  │ each rod = one position       │  ═▶  │ each bit = one position       │
  │ a rod "overflows" → carry     │  ═▶  │ the adder circuit's carry     │
  │ the human follows the rules   │  ═▶  │ the CPU follows instructions  │
  │ the rules live in the human's │  ═▶  │ the program lives in memory   │
  │ head                          │      │                               │
  └───────────────────────────────┘      └───────────────────────────────┘
```

The abacus is **memory**, not a computer. All the "processing" happens in the human. Every step of the history that follows is about moving one more piece from the human into the machine: first the carry (mechanical calculators), then the sequence of steps (Babbage's programmable machine), then the program stored in memory itself (von Neumann).

### 7. How place value finally won: abacists vs. algorists

**Simple definition:** Indian numerals reached Europe through the Arab world, and for about three centuries Europeans argued about whether to calculate on the counting board (**abacists**) or with written numerals on paper (**algorists**). Paper won, and the word **algorithm** came from this story.

**Functional example of how it spread:**
1. India develops decimal place value with zero (by the 600s CE).
2. The Persian mathematician **Muhammad ibn Musa al-Khwarizmi**, working in Baghdad around 825 CE, writes a book on calculating with Indian numerals.
3. It's translated into Latin with the title *Algoritmi de numero Indorum* ("al-Khwarizmi on the Indian numbers"). His name, *Algoritmi*, becomes the word **algorithm**: a fixed, step-by-step method. (His other book, on equations, has *al-jabr* in its title, which gave us **algebra**.)
4. In 1202, the Italian **Leonardo of Pisa (Fibonacci)** publishes *Liber Abaci*, showing merchants how much easier place-value arithmetic is.
5. Resistance: in **1299**, the bankers' guild of **Florence** banned the new numerals in account books, because a 0 could easily be changed into a 6 or a 9. Fraud prevention was a real concern.
6. Paper became cheap, printing spread it, and by the 1500s written calculation had largely replaced the counting board in Europe.

**Real-world example:** this is why we call 0–9 "Arabic numerals" even though they were invented in India. Many historians prefer **Hindu-Arabic numerals**. And the forgery worry from 1299 is still with us: that's why cheques in India ask you to write the amount in **words** as well as digits.

**Why it matters for computers:** an **algorithm** is exactly what the medieval algorists did on paper: a precise recipe that, followed step by step, always gives the right answer, without needing to understand *why* it works. Once a method is that precise, a machine can follow it. That's the bridge to the next note.

---

## Going deeper

### Why positional notation is exponentially better: the numbers

The size of a representation decides how practical it is. Compare how many symbols you need to write a number *n*:

| System | Symbols needed for *n* | For 2,026 | For 1,000,000,000 |
|---|---|---|---|
| Tally (unary) | *n* | 2,026 marks | 1 billion marks |
| Roman | grows with *n*, irregularly; no standard symbol above M (1000) | 6 symbols (`MMXXVI`), but 1888 needs 13 | not really writable |
| Decimal (base 10) | about log₁₀(*n*) + 1 | 4 digits | 10 digits |
| Binary (base 2) | about log₂(*n*) + 1 | 11 bits | 30 bits |

(I checked these with the code above: `tally(2026)` has 2,026 marks, `toDigits(2026, 10)` has 4 digits, `toDigits(2026, 2)` has 11.)

With a tally, adding one more mark adds **one** to the number. With place value, adding one more **digit** multiplies the range by the **base**: 10 digits in base 10 cover up to 9,999,999,999; 64 bits in base 2 cover up to about 18.4 quintillion. The number of digits grows with the **logarithm** of the value. That's the reason your laptop can hold huge numbers in 8 bytes. You'll meet logarithms properly in *Math: Exponents and logarithms*, and this same "log" growth is why binary search on a million items takes only about 20 steps.

### Representation vs. value: the most important idea in this note

The **value** "twelve" is an abstract quantity. **Representations** of it include `||||\ ||||\ ||`, `XII`, `12`, `1100` (binary), `C` (hexadecimal), a soroban rod pair showing 1 and 2, or 12 pebbles. They all mean the same quantity.

Programmers trip over this constantly:
- `"12"` (a string of two characters) is not `12` (a number). That's why `"12" + 1` is `"121"` in JavaScript.
- A date can be stored as `"2026-12-23"`, as a number of milliseconds since 1970, or as three numbers. Same value, different representations, very different costs to compare, sort and store.
- In MongoDB at work, choosing whether to store a price as a string, a double or a `Decimal128` is choosing a representation, and some choices (like floating point for money) silently give wrong answers. *How numbers are stored* explains why.

**Every encoding topic in Part 1 (binary, ASCII, UTF-8, JPEG, MP3) is the same question asked again: what representation should stand for this value, and what does it cost?**

### Why ten isn't special, and why two is special for machines

Base 10 is a biological accident. For calculation, other bases have real advantages: base 12 divides evenly by 2, 3, 4 and 6 (so ⅓ is a clean `0.4` in base 12), and base 60 divides by even more. That's why time and angles still use 60.

For **machines**, base 2 wins for a physical reason: it's far easier and more reliable to build a part with **two** clearly different states (on/off, charged/not charged) than one with ten. With two states, a bit of electrical noise can't easily turn one into the other. Several early computers did use decimal internally (ENIAC was decimal), and the Soviet Setun (1958) even used base 3. Binary won because its parts are simpler, cheaper and more reliable. *Bits and bytes* tells that story.

### The carry: the hardest part, mechanically

On an abacus, the human handles the carry: when a rod passes 9, they move a bead on the next rod. Carries can **ripple**: 999 + 1 carries through three rods in a row. Building a *machine* that does this reliably was the main engineering problem for 300 years of mechanical calculators, and it's still a design concern inside today's chips (designers use "carry-lookahead" adders so a carry doesn't have to ripple one position at a time). You'll see the circuit in *Electricity, transistors and logic gates*.

### Complements: the abacus trick that computers still use

The abacus step "add 8 = add 10, subtract 2" uses the **complement** of a digit. Computers use a cousin of the same idea, **two's complement**, to store negative numbers so that subtraction can be done by the same adding circuit. You'll see it properly in *How numbers are stored*. It's a nice example of a human calculating trick turning into a hardware design.

### Was the quipu a computer-like record?

The **Inca** of South America (about 1400–1530s) had no writing as we know it, but recorded numbers on **quipus**: bundles of knotted cords. Knots were placed at positions along the cord for ones, tens, hundreds, so it was **positional base 10**, with a missing knot meaning zero. Thousands of quipus survive. Researchers agree the numeric quipus recorded censuses, tribute and accounts; whether some also encoded words or stories is still an open question.

### Unary hasn't died

Unary sounds primitive, but engineers still use it on purpose:
- **Thermometer codes** in fast "flash" analog-to-digital converters, the chips that turn a voltage into a number, represent a level as a row of 1s, because it's quick to produce and robust.
- Some **compression** formats (Golomb and Elias codes) write part of a number in unary.
- An **append-only log** (one record per event, like a tally mark per vote) is a unary idea, and it's the basis of **event sourcing** in backends. See Advanced Q2 below.

---

## Compared with

| Tool / system | What it's good at | Its weak point | Its descendant in computing |
|---|---|---|---|
| Fingers | Always with you; quick for small numbers | No record; limit of 10 (or 12 by segments) | The idea of a base |
| Tally marks | Simplest possible record; easy to add one; hard to misread | Size grows with the number itself; slow to read | Unary codes, append-only logs |
| Clay tokens | Records type and quantity; tamper-evident when sealed | Bulky; hidden inside the envelope | Writing, accounting records, databases |
| Roman / Egyptian numerals | Easy to read for small numbers; good for recording | Almost impossible to calculate with on paper; no zero | (none: a dead end for calculation) |
| Hindu-Arabic place value | Any number with 10 symbols; same methods at any size | Easy to forge a digit by hand | How every computer stores numbers (in base 2) |
| Counting board / abacus | Very fast calculation in trained hands; holds the working number | The human does all the processing; no record of the steps | Memory and registers; the carry |
| Quipu | Durable, portable positional record | Needs trained readers | Positional data records |

---

## Mistakes people make

- **"The abacus was the first computer."** It's a **memory and display** for a number. It doesn't compute anything on its own; the person does. Getting this right matters, because "what moves from the human into the machine" is the thread through the whole history Part.
- **Thinking a number and how it's written are the same thing.** `12`, `XII` and `1100` are the same value. Mixing up value and representation is behind real bugs: string vs. number in JS, dates stored as strings that sort wrongly, money stored as floating point.
- **"Zero means nothing."** As a placeholder, zero carries information: it tells you which position each other digit is in. 205 vs. 25 is a big difference.
- **"Base 10 is the natural way to count."** It's the human-hands way. Machines use base 2 because of physics, not because it's exotic.
- **"Arabic numerals were invented by Arabs."** They were developed in India and spread by scholars in the Arab world. Both deserve credit; *Hindu-Arabic* is the accurate name.
- **Treating debated history as settled.** What the Ishango bone records, exactly when the suanpan appeared, the age of the Bakhshali manuscript: these are still argued over. Good engineers and good historians both say "we're not sure" when they're not.

---

## How it connects

- **Builds on:** nothing yet. This is the starting point of the whole journey.
- **What builds on it:**
  - *Mechanical calculators* automate the carry that abacus users did by hand. That's next.
  - *Babbage and Ada Lovelace* move the *sequence of steps* (the algorithm) into the machine.
  - *Bits and bytes* and *Math: Number systems* use exactly this note's place-value idea, with base 2 and base 16.
  - *Electricity, transistors and logic gates* builds the carry in hardware.
  - *How numbers are stored* explains complements (two's complement) and why the representation of a number can make it wrong (floating point).
  - *Math: Exponents and logarithms* explains why place value needs so few digits.
- **The photo journey:** your photo will one day be stored as about 3,000,000 bytes, each one a number from 0 to 255 written in base 2, eight positions long. Every one of those numbers uses the place-value idea from India and the "beads as memory" idea from the abacus. When the timeline in [big-picture.md](../big-picture.md) is drawn at the end of this Part, it starts here.

---

## Interview questions

Nobody will ask you about the Ishango bone in an interview. But the *ideas* in this note (bases, place value, representation vs. value, logarithmic size, carries, unary logs) come up constantly, in coding rounds and design rounds. These questions are the real-world form of them.

### Basic

<details>
<summary><b>Q1. What is a positional number system, and why is it better than one like Roman numerals?</b></summary>

**Answer:** In a positional (place-value) system, a digit's value depends on its position: each position is worth the base raised to a power. In base 10, `2026` means 2×10³ + 0×10² + 2×10¹ + 6×10⁰.

It's better than an additive system like Roman numerals for three reasons:
1. **A small, fixed set of symbols** (ten in decimal, two in binary) can write any number, however large. Roman numerals need new symbols for bigger values and run out above M.
2. **Arithmetic works the same way at every size.** Column addition with carries, long multiplication and long division are fixed procedures (algorithms). With Roman numerals there's no practical paper method, so Romans used a counting board.
3. **Compact:** the number of digits grows with the logarithm of the value (about log₁₀(n) + 1), not with the value itself.

**Common wrong answer:** "Because it's what we're used to." Familiarity isn't the reason. The real reasons are fixed symbols, uniform algorithms and logarithmic size.

**Follow-up they might ask:** *"Which system do computers use?"* Positional, in base 2. A byte is 8 positions worth 128, 64, 32, 16, 8, 4, 2, 1.
</details>

<details>
<summary><b>Q2. Why is zero important in a positional system?</b></summary>

**Answer:** Zero is a **placeholder**. It marks an empty position, so every other digit sits in the right place. Without it, 25, 205 and 250 would all be written with just a 2 and a 5, and you couldn't tell them apart. The Babylonians had exactly this problem for centuries.

Zero is also a **number** in its own right (Brahmagupta wrote rules for it in 628 CE): it's the identity for addition (x + 0 = x) and makes multiplication collapse (x × 0 = 0). Having it as a number lets you write negative numbers and do algebra cleanly.

**In computing:** in binary, `101` is 5 and `11` is 3. The zero in the middle is what makes the difference. Leading zeros are also how fixed-size storage works: 5 in an 8-bit byte is `00000101`.

**Follow-up:** *"Why do arrays start at index 0?"* Because the index is an **offset** from the start of the array in memory: the first element is 0 positions away. (It's covered properly with memory and arrays later; the place-value idea of "position counted from zero" is the same one: the ones position is 10⁰.)
</details>

<details>
<summary><b>Q3. What's the difference between a value and its representation? Give a programming example.</b></summary>

**Answer:** A **value** is the abstract quantity or meaning, like "twelve". A **representation** is how that value is written or stored: `12`, `XII`, `1100` in binary, `"12"` as text, or 12 pebbles. One value can have many representations, and each one has different costs.

**Programming examples:**
- In JavaScript, `"12"` is a string (two characters) and `12` is a number. `"12" + 1` gives `"121"` (joining text), while `12 + 1` gives `13`.
- Dates stored as strings like `"23-12-2026"` don't sort correctly as text, because text sorts character by character and the day comes first. Stored as `"2026-12-23"` or as a timestamp number, they do.
- Money stored as a JavaScript number (a floating-point double) can't hold 0.1 exactly, so sums drift. Storing paise as integers, or using a decimal type (in MongoDB, `Decimal128`), avoids it.

**Common wrong answer:** treating the type as a detail. Choosing a representation decides what operations are correct and fast.

**Follow-up:** *"How would you store a phone number: as a number or a string?"* A string. It's an identifier, not a quantity: you never add phone numbers, leading zeros and a leading `+` matter, and it can exceed the safe integer range.
</details>

<details>
<summary><b>Q4. Predict the output.</b>

```js
console.log((255).toString(16));
console.log(parseInt('z', 36));
console.log(parseInt('12', 2));
console.log(parseInt('2', 2));
```
</summary>

**Answer:**
```
ff
35
1
NaN
```
- `(255).toString(16)` writes 255 in base 16. 255 = 15×16 + 15, and 15 is the digit `f`, so `ff`.
- `parseInt('z', 36)` reads in base 36, whose digits are 0–9 then a–z. `z` is the 36th digit, worth 35.
- `parseInt('12', 2)` reads in base 2. `1` is valid; `2` isn't a binary digit, so **parsing stops there** and it returns what it has so far: 1. This is a classic trap.
- `parseInt('2', 2)`: the very first character is invalid, so there's nothing to return: `NaN`.

**Why it's asked:** it tests whether you understand bases (each base has only digits 0 to base − 1) and how `parseInt` behaves on bad input (it stops quietly instead of throwing an error).

**Follow-up:** *"How would you reject `'12'` as invalid binary instead of getting 1?"* Validate first, for example with a regular expression `/^[01]+$/`, or use `Number('0b12')`, which returns `NaN` for the whole string.
</details>

### Intermediate

<details>
<summary><b>Q5. Write a function that converts a non-negative integer to a string in any base from 2 to 36, without using <code>toString(base)</code>.</b></summary>

**Answer:** Repeatedly take the remainder by the base (that's the rightmost digit), then divide by the base to move one position left. Stop when the number reaches 0. Handle 0 itself as a special case.

```js
const DIGITS = '0123456789abcdefghijklmnopqrstuvwxyz';

function toBase(n, base) {
  if (n === 0) return '0';
  let out = '';
  while (n > 0) {
    out = DIGITS[n % base] + out;   // remainder = digit in the current position
    n = Math.floor(n / base);       // drop that position
  }
  return out;
}

console.log(toBase(2026, 2));   // 11111101010
console.log(toBase(255, 16));   // ff
console.log(toBase(2026, 36));  // 1ka
console.log(toBase(0, 2));      // 0
```

**Time complexity:** the loop runs once per digit, so O(log_base n). That's the logarithmic size of place value showing up as running time.

**Common mistakes:**
- Forgetting the `n === 0` case (the loop never runs, so it returns an empty string).
- Building the digits left to right. The remainder gives the **rightmost** digit first, so prepend, or collect and reverse.
- Using `n / base` without `Math.floor` in JavaScript, which gives fractions and an endless loop.

**Follow-ups:**
- *"Negative numbers?"* Convert the absolute value and add a `-` sign (or explain two's complement for a fixed bit width).
- *"Numbers above 2⁵³?"* JS numbers lose integer precision above `Number.MAX_SAFE_INTEGER` (2⁵³ − 1), so use `BigInt` with `%` and `/` on BigInts.
- *"Now the reverse, string to number?"* See Q6.
</details>

<details>
<summary><b>Q6. Implement <code>parseInt(str, base)</code> for valid input. Explain why your loop is efficient.</b></summary>

**Answer:** Go left to right. For each digit, multiply the total so far by the base (which shifts everything one position left), then add the new digit.

```js
function parse(str, base) {
  let value = 0;
  for (const ch of str.toLowerCase()) {
    const digit = '0123456789abcdefghijklmnopqrstuvwxyz'.indexOf(ch);
    value = value * base + digit;
  }
  return value;
}

console.log(parse('2026', 10));        // 2026
console.log(parse('11111101010', 2));  // 2026
console.log(parse('ff', 16));          // 255
```

Step by step for `"2026"`: 0 → 0×10+2 = 2 → 2×10+0 = 20 → 20×10+2 = 202 → 202×10+6 = 2026.

**Why it's efficient:** this is **Horner's method**. Instead of computing each power (2×10³ + 0×10² + …), which wastes multiplications, it uses one multiply and one add per digit: O(number of digits).

**Common wrong answer:** computing `Math.pow(base, position)` for every digit. It works, but does more work and can introduce floating-point error for large values.

**Follow-up:** *"Make it validate input like the real one."* Check `digit === -1 || digit >= base` and either stop (like `parseInt`) or throw. Also handle a leading `-` and empty strings.
</details>

<details>
<summary><b>Q7. Why do computers use binary rather than decimal, when humans use decimal?</b></summary>

**Answer:** Humans use base 10 because of ten fingers: it's a biological accident, not a mathematical advantage. Computers use base 2 because of **physics and engineering**:
1. **Reliability:** a circuit only has to tell two states apart (for example, near 0 volts vs. near the supply voltage). With a wide gap between them, electrical noise rarely turns one into the other. Ten distinct voltage levels would sit close together and be easily confused.
2. **Simple, cheap parts:** a transistor works well as an on/off switch. Two-state parts are smaller, faster and use less power.
3. **Logic maps onto it:** true/false (Boolean logic) maps directly onto 1/0, so the same circuits that store numbers can make decisions.

**History detail that impresses:** binary wasn't always the winner. **ENIAC** (1945) stored numbers in decimal, and the Soviet **Setun** (1958) used base 3. Binary won because of reliability and cost, not because other bases can't work.

**Common wrong answer:** "Because computers only understand 0 and 1." That's circular. The question is *why* they're built to use two states, and the answer is reliability and simplicity.

**Follow-up:** *"Why do programmers use hexadecimal?"* Because one hex digit is exactly 4 bits, so hex is a compact way to write binary: a byte is always exactly two hex digits (`ff` = `11111111`).
</details>

<details>
<summary><b>Q8. How many digits does it take to write a number n in base b? Why does that matter in practice?</b></summary>

**Answer:** ⌊log_b(n)⌋ + 1 digits, for n ≥ 1. For example, 2026 in base 10: log₁₀(2026) ≈ 3.3, floor is 3, plus 1 = **4 digits**. In base 2: log₂(2026) ≈ 10.98, floor 10, plus 1 = **11 bits**.

**Why it matters:**
- **Storage is cheap for big numbers.** Each extra digit multiplies the range by b. 32 bits hold about 4.29 billion values; 64 bits hold about 18.4 quintillion. Compare a tally, where size equals the number itself.
- **The cost of digit-by-digit algorithms** (base conversion, adding big integers) is O(log n), because they do a fixed amount of work per digit.
- **Capacity planning:** to give 1 billion users unique IDs, you need at least log₂(10⁹) ≈ 30 bits. That's why 32-bit IDs run out at about 4.29 billion and big systems use 64-bit IDs (MongoDB's `ObjectId` is 12 bytes = 96 bits).

**Common wrong answer:** "n / b digits." That would mean digits grow linearly with n, which is unary-like growth, not place value.

**Follow-up:** *"Why does binary search on 1 million items take about 20 steps?"* Same logarithm: each step halves the range, and log₂(1,000,000) ≈ 20.
</details>

### Advanced

<details>
<summary><b>Q9. Add two non-negative integers given as decimal strings of any length, without converting them to numbers. (A real coding question: "Add Strings".)</b></summary>

**Answer:** Do exactly what an abacus user or a schoolchild does: start from the rightmost position, add digit by digit, and **carry** 1 to the next position when a sum reaches 10.

```js
function addStrings(a, b) {
  let i = a.length - 1, j = b.length - 1, carry = 0, out = '';
  while (i >= 0 || j >= 0 || carry > 0) {
    const sum = (i >= 0 ? +a[i] : 0) + (j >= 0 ? +b[j] : 0) + carry;
    out = (sum % 10) + out;        // the digit for this position
    carry = Math.floor(sum / 10);  // the overflow moves one position left
    i--; j--;
  }
  return out;
}

console.log(addStrings('47', '8'));                  // 55
console.log(addStrings('999', '1'));                 // 1000  (the carry ripples 3 times)
console.log(addStrings('9007199254740993', '1'));    // 9007199254740994  (past JS's safe integer limit)
```

**Time:** O(max(len a, len b)). **Space:** O(result length).

**Why interviewers like it:** it checks place value, the carry, and the edge cases: different lengths, a final carry that adds a new digit (`999 + 1`), and why you can't just use `Number()` (numbers above 2⁵³ lose precision in JavaScript).

**Common mistakes:**
- Forgetting `|| carry > 0` in the loop condition, so `999 + 1` gives `000`.
- Converting to numbers first, which fails silently for large inputs.

**Follow-ups:**
- *"Multiply strings?"* Long multiplication: result position i + j collects `a[i] × b[j]`, then do one pass of carries.
- *"How does hardware do this?"* A chain of **full adders**, one per bit, each taking a carry in and giving a carry out. A carry that ripples through all 64 bits is slow, so CPUs use **carry-lookahead** adders that compute carries in parallel. That's the same problem mechanical calculator builders fought for 300 years.
</details>

<details>
<summary><b>Q10. A tally keeps every mark; a number keeps only the total. Design question: when would you store a counter as a log of events rather than a single number?</b></summary>

**Answer:** This is **state vs. log**, and the tally/number difference is the simplest form of it.

- **A single number** (like `likes: 1042` in a MongoDB document) is small and fast to read. But you lose history: you can't tell *who* liked, *when*, or undo one like correctly. With many servers updating it at once, you need atomic operations (MongoDB's `$inc`) to avoid lost updates.
- **A log of events** (one record per like, like one tally mark per vote) keeps full history. The current count is **derived** by replaying the log, which in code is a `reduce` over the events. This is **event sourcing**. You get an audit trail, the ability to rebuild state, de-duplication (ignore a repeated event ID, which helps with retries), and you can answer new questions later ("likes per day").

**When to choose the log:**
- Money and anything legally audited (bank ledgers, UPI transactions: a balance is a derived total of entries, never just a field you overwrite).
- When you need undo, history, or analytics on past events.
- When the same event can arrive twice (retries) and must count once.

**When to choose the number:** high-volume, low-stakes counters where history doesn't matter (page views, rough like counts).

**The trade-off and the fix:** replaying a long log is slow, like counting 2,026 tally marks. Real systems take periodic **snapshots** (the total up to event N) and replay only newer events, which is like a scorer who writes "100" at the end of a page instead of re-counting marks.

**Distributed bonus:** a **G-Counter** (a grow-only counter, one kind of CRDT, a data type that can be merged safely without coordination) gives each server its own sub-count and merges by taking each server's maximum. It's the tally idea spread across machines.

**Common wrong answer:** "Always store the number; logs waste space." It ignores auditability, retries and correctness, which are the reasons ledgers have existed since the clay tokens.
</details>

<details>
<summary><b>Q11. Explain why the abacus is memory and not a computer, and use that to describe what a CPU adds.</b></summary>

**Answer:** An abacus **stores** a number (the bead positions) and **shows** it, but it doesn't **change** that number by itself. A person decides what to do, follows the rules (like "add 8 = add 10, take away 2"), and does the carries. So the abacus plays the role of **memory/registers**: state, laid out in positions.

What a computer adds, piece by piece, is the human's job:
1. **Automatic operations:** the carry and the adding done by the machine (mechanical calculators, then logic circuits, then the ALU, the arithmetic logic unit inside a CPU).
2. **Control:** something that steps through a sequence of operations without a human (Babbage's design, then the CPU's control unit).
3. **A stored program:** the sequence of steps itself kept in memory as data, so the machine can switch tasks by loading a different program (von Neumann's stored-program idea).

**One-line summary:** a computer = memory (the abacus) + an operator that follows instructions (the human) + the instructions themselves, all inside one machine.

**Common wrong answer:** "The abacus is the first computer." It's a calculating *aid*. Interviewers who ask this are checking whether you know what makes something a computer: automatic, programmable execution.

**Follow-up:** *"Is a basic calculator a computer?"* It automates arithmetic but runs a fixed program you can't replace, so it's usually not called a general-purpose computer. A programmable calculator starts to blur the line. You'll be able to answer precisely after *Turing and the idea of computation*.
</details>

---

## What's next

**Next: Mechanical calculators: Pascal, Leibniz.** The abacus holds the number, but a human still does every carry, and humans make mistakes when they're tired. In the 1600s, Blaise Pascal, the son of a tax official drowning in sums, asked: *can gears do the carry by themselves?* That's the first time a piece of the human's job moved into a machine.

## Doubts
<!-- Answered by the mentor. Newest at the bottom. -->

---

## My explanation
<!-- YOU write this, without looking at the note. Explain it as if teaching a friend. -->

## Open questions
<!-- Anything still unclear. -->

## References
- Denise Schmandt-Besserat, *How Writing Came About* (University of Texas Press, 1996): the clay-token theory.
- Georges Ifrah, *The Universal History of Numbers* (1981; English edition 2000): finger counting, tallies, numeral systems, zero.
- Karl Menninger, *Number Words and Number Symbols: A Cultural History of Numbers* (1969): counting boards, the Exchequer, abacus history.
- Bodleian Libraries, University of Oxford (2017): announcement of the radiocarbon dating of the Bakhshali manuscript.
- MDN Web Docs: [`Number.prototype.toString()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toString) and [`parseInt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt).
