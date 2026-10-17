# Learning journey

## Working promise

In this session, a 45-year-old computer will begin with random numbers and learn
to invent plausible vintage-computer names. We will watch every important part
of that happen.

The audience should leave able to explain:

1. what a token is;
2. what a language model predicts;
3. what training changes;
4. why fluent output is not the same as understanding;
5. why limited models can still be extraordinarily useful;
6. where human purpose, judgement, and accountability remain essential.

## Assembly reveal discipline

The 6809 source is evidence, not decoration. For every major concept:

1. explain the idea using the sustained computer-name example;
2. reveal roughly five to twelve executable lines of the actual assembly;
3. return immediately to the visible behaviour on the CoCo.

Use large, retyped code rather than screenshots of an editor. Label every
excerpt with its source file and routine. Highlight only the two or three lines
currently being discussed. Presentation comments may be added for clarity, but
mark omitted source with `...` and never imply that pseudocode is executing.
When the final deck tooling supports source imports, pull excerpts directly
from these files so later assembly changes cannot silently make the slides lie.

## Sustained example

The model sees names such as:

```text
COMMODORE AMIGA
TANDY COLOR COMPUTER
APPLE LISA
ATARI MEGA ST
ACORN ARCHIMEDES
SINCLAIR ZX SPECTRUM
```

After training, it may invent names such as:

```text
COMMODORE COLOR ST
TANDY SPECTRA 80
ACORN AMIGA II
```

The exact output must always come from a real run. Illustrative names should be
labelled as examples until the implementation generates its own.

## Question-driven progression

Fair warning: we are going to use the phrase "language model" generously and
the word "large" recklessly.

### What does the CoCo think a word is?

Before asking whether the machine can learn `COMMODORE AMIGA`, ask a more basic
question: where do the letters go?

They do not go into the model. Our tokenizer looks up each word in a fixed
29-entry vocabulary and replaces it with a one-byte token value. Start with
just three entries:

```text
$00 = <END>
$07 = AMIGA
$0D = COMMODORE
```

Then reveal the complete EXP-004 vocabulary. The hexadecimal values are the
actual bytes used by the 6809:

| Value | Token | Value | Token | Value | Token |
| ---: | --- | ---: | --- | ---: | --- |
| `$00` | `<END>` | `$0A` | `ATARI` | `$14` | `PET` |
| `$01` | `100` | `$0B` | `BBC` | `$15` | `SINCLAIR` |
| `$02` | `128` | `$0C` | `COLOR` | `$16` | `SPECTRUM` |
| `$03` | `400` | `$0D` | `COMMODORE` | `$17` | `ST` |
| `$04` | `64` | `$0E` | `COMPUTER` | `$18` | `TANDY` |
| `$05` | `800` | `$0F` | `II` | `$19` | `TRS-80` |
| `$06` | `ACORN` | `$10` | `LISA` | `$1A` | `ZX` |
| `$07` | `AMIGA` | `$11` | `MACINTOSH` | `$1B` | `ZX80` |
| `$08` | `APPLE` | `$12` | `MICRO` | `$1C` | `ZX81` |
| `$09` | `ARCHIMEDES` | `$13` | `MODEL` | &nbsp; | &nbsp; |

Then show how the CoCo turns the token value in `A` into the address of its
display text. The pointer table contains two-byte addresses, so `MUL` doubles
the token value:

```asm
; screen.asm — print_token_id_text
print_token_id_text
        ldb     #2
        mul                     ; D = token value * 2
        ldu     #token_pointers
        leau    d,u
        ldu     ,u              ; U = address of token text
        lbsr    print_black_on_green
        rts
```

That is the whole bridge from `$0D` to the characters in `COMMODORE`: use the
number as an index, fetch a pointer, print the bytes found there. No meaning is
decoded.

So the name becomes:

```text
COMMODORE  AMIGA  <END>
   $0D      $07     $00
```

The numbers do not contain the meanings of the words. `$0D` means
`COMMODORE` only because our vocabulary table says it does. Renumber every
token consistently and the model can learn the same relationships.

Our model sees two token values and learns to predict the third. One name
therefore becomes three training examples:

```text
# #           > COMMODORE     $00 $00 > $0D
# COMMODORE   > AMIGA         $00 $0D > $07
COMMODORE AMIGA > #           $0D $07 > $00
```

The visible `#` is our compact CoCo-screen representation of `<END>`. At the
beginning it means “nothing came before this name”; at the end it means “the
name is finished.”

Be explicit about the simplification. Modern language models usually tokenize
text into a much larger vocabulary of word pieces, punctuation, and other
fragments. This experiment uses whole words because its domain is deliberately
tiny. The essential handoff is the same: text outside the model becomes token
numbers inside the model.

This also reveals a limitation before discussing intelligence: the CoCo cannot
even represent a word that is absent from these 29 entries. With whole-word tokenization, a missing word cannot be assembled from
smaller tokens.

### Can a 45-year-old computer learn?

Show the CoCo 1, its processor, clock rate, available memory, and blank model.
Generate from random weights. The machine emits nonsense.

The first reveal: the model contains no words, rules, facts, or vintage-computer
database. It begins as numbers.

The initialization loop makes that literal:

```asm
; model_core.asm — initialize_model
initialize_model
        ldd     #6809           ; deterministic random seed
        std     rng_state
        ldx     #position_embeddings
initialize_random_parameter
        lbsr    xorshift16
        anda    #$03
        subd    #$0200
        std     ,x++            ; store one random parameter
        cmpx    #output_biases
        blo     initialize_random_parameter
        ...                     ; bias initialization follows
```

Ask: where did `COMMODORE` appear in that code? It did not. We initialized
adjustable numbers, not a database.

### What does a language model actually do?

Now give the model two token values:

```text
# COMMODORE → ?
$00 $0D   → ?
```

Ask the audience what might come next: `AMIGA`, `64`, `PET`, perhaps something
unexpected. Their guesses are a probability distribution derived from
experience. The model's job is the same narrow task: assign scores to possible
next tokens.

The forward pass begins by looking up the learned values for those two token
numbers in two positional embedding tables:

```asm
; model_core.asm — forward
        lda     current_context
        ldx     #position_embeddings
        lbsr    add_embedding

        lda     current_context+1
        ldx     #position_embeddings+POS_BYTES
        lbsr    add_embedding
        ...                     ; calculate scores and softmax
```

The same token can influence a prediction differently in the first and second
positions because each position has its own table. The token identifies a row;
training changes the three numbers stored in that row.

The words are less mysterious when attached to this one example:

- a **token** is one item the model can read or predict, such as `COMMODORE`;
- the **context** is the two tokens it can currently see;
- a **parameter** is one adjustable number that influences its predictions;
- a **logit** is merely a raw scoreboard value for one possible next token.

Do not ask the audience to memorize the vocabulary. Keep returning to the
computer-name example until the terms become convenient shorthand.

### How does a scoreboard become a probability?

Suppose the model gives three possible next tokens these raw scores:

| Token | Raw score |
| --- | ---: |
| `AMIGA` | 3 |
| `64` | 2 |
| `PET` | 1 |

Those are logits. A score of 3 does not mean 3%, three votes, or three units of
confidence. The scores do not yet have a human-friendly scale.

**Softmax turns the scoreboard into shares of 100%.** For these illustrative
scores, the result is approximately:

| Token | Softmax probability |
| --- | ---: |
| `AMIGA` | 67% |
| `64` | 24% |
| `PET` | 9% |

Softmax preserves the ordering, makes every share positive, and makes all the
shares add to 100%. It also emphasizes the lead: a modest score advantage can
become a much clearer probability advantage.

Why call it “soft” max? A hard maximum would give the winner everything and
discard every alternative. Softmax lets the strongest choice lead while the
other choices remain possible.

Here is the precision-versus-accuracy moment: these numbers are a
**distribution over the model's available choices**, not a measurement of
truth and not proof that the model understands Commodore. Softmax does not
choose a token either. Sampling can draw from the distribution; greedy
inference can take the largest share.

The CoCo calculates an integer approximation using a small lookup table and
fixed-point arithmetic. It is doing the same conceptual job without floating
point or the full exponential function.

Show that compromise in the actual softmax loop. It measures the distance from
the winning score, scales it with three right shifts, and looks up an
exponential approximation:

```asm
; model_core.asm — make_exponential
        ldd     maximum_logit
        subd    ,x              ; distance below best score
        lsra
        rorb
        lsra
        rorb
        lsra
        rorb                    ; divide distance by 8
        ...                     ; clamp distance to table range
        ldx     #exp_lut
        abx
        lda     ,x              ; approximate exponential
```

The 6809's hardware multiply then turns that weight into a fixed-point
probability:

```asm
; model_core.asm — make_probability
        lda     ,x+             ; exponential weight
        ldb     reciprocal      ; approximately 256 / total
        mul
        addd    #$0080          ; round
        tfr     a,b
        clra
        std     ,u++            ; rounded probability share
        ...
```

If the room wants the formula, reveal it only after the intuition:

```text
probability(token) = exp(score(token)) / sum(exp(every score))
```

Read that aloud as: make every score a positive weight, then divide each weight
by the total. The formula should confirm the story, not become an entrance exam.

### Where does learning happen?

Reveal the expected token. Compare it with the prediction.

```text
CONTEXT:   <END> COMMODORE
EXPECTED:  AMIGA
PREDICTED: PET
```

Call the shot first: which numbers should move? The model gave too much
probability to `PET` and too little to `AMIGA`.

Now name the complete training step:

```text
forward pass → softmax → compare → backpropagate → update
```

Then reveal that the assembly reads in almost exactly that order:

```asm
; training.asm — train_example
train_example
        lbsr    forward
        ...
        subd    #256            ; expected token: probability - 100%
        std     ,x
        lbsr    calculate_context_error
        lbsr    update_output_parameters
        lbsr    update_embeddings
        rts
```

There is no instruction named `BACKPROP`. The idea emerges from ordinary loads,
multiplies, additions, and subtractions arranged to carry the error backward.

Show the same path in both directions:

```text
PREDICT: context → embeddings → scores → probabilities
LEARN:   expected answer → error → output weights → embeddings
```

Walk it slowly:

1. The **forward pass** uses the current parameters to produce raw scores.
2. **Softmax** turns those scores into next-token probabilities.
3. Comparison with the known answer produces a numerical error.
4. **Backpropagation** works backward through the calculation to determine how
   much each contributing parameter was responsible for that error.
5. The update nudges each parameter a small distance in the direction that
   would have made `AMIGA` more likely.

Backpropagation does not mean “the computer thinks about why it was wrong.” It
is bookkeeping with multiplication and addition. We know the expected answer
because the training example supplied it; backpropagation follows the same
connections backward and distributes correction signals.

Keep one distinction explicit: **backpropagation calculates which direction
and how much; the update step changes the parameters.** People often use
“backprop” casually for the whole learning process, but the separation helps
make the mechanism visible.

Repeat that process for every example. One complete trip through the training
examples is an **epoch**. Then run the optimized training loop.

On the live CoCo screen, the epoch and actual example occupy separate rows:

```text
EPOCH 03 / 20
# ACORN > ARCHIMEDES
```

The full-width example row shows both context tokens and the expected target.
It is overwritten for every update, becoming a rapid visual trace of the
evidence currently changing the model. Pause on one example when explaining
the loop, then let the complete corpus flow past. The title is left-aligned in
green on a dark bar. Context tokens are black on green, while the expected
token is green on a dark field. `#` is the visible boundary token.

Even that visual distinction is two tiny 6809 operations:

```asm
; screen.asm — VDG character rendering
        anda    #$3f            ; green character on dark
        sta     ,x+

        ora     #$40            ; black character on green
        sta     ,x+
```

The colour convention is not a slide simulation. The program writes different
VDG character codes so the audience can distinguish supplied context from the
model's prediction.

After the keypress, make training itself the controlled comparison:

```text
SAME GENERATION SEED 6809
BEFORE TRAINING - RANDOM WEIGHTS
# # > 80 128 ...
AFTER TRAINING - LEARNED WEIGHTS
# # > COMMODORE 128 #
```

Ask: “What did we hold still?” The generation seed. “What did we change?” The
weights, by training. The seed is black-on-green. Every token selected by
inference, including the ending `#`, is green-on-dark. Eleven trained samples
below the comparison show that one result is not the whole distribution. A
final-column `+` honestly marks an output that is wider than the screen rather
than allowing it to corrupt the following row.

Now reveal the shared inference loop:

```asm
; inference.asm — generation_token
generation_token
        lbsr    forward
        lbsr    experiment_adjust_probabilities
        lbsr    experiment_choose_token
        lbsr    print_chosen_token
        ...
        lda     current_context+1
        sta     current_context
        lda     chosen_token
        sta     current_context+1
        dec     generation_remaining
        bne     generation_token
```

Training and generation call the same `forward`. What changes is what happens
after the probabilities appear: training sends error backward; inference
chooses a token and feeds it into the next context.

The model does not receive a grammar lesson. It repeatedly discovers which
small numerical changes make the next prediction less wrong.

### What actually changes when we change the lesson?

Put the EXP-004 and EXP-005 assembly drivers beside each other. Both say:
initialize the screen, initialize the same model machinery, train, verify, then
hand control to the demonstration. That is the boring part—and boring is good.

```asm
; Both experiment drivers begin this way
start
        lds     #$7f00
        lbsr    initialize_training_screen
        lbsr    initialize_model
        lbsr    train_model
        lbsr    finish_training
        ...                     ; gallery or prompt workbench
```

The drivers select different numeric kernels and generation policies.
EXP-004, the live training run, uses the narrow multiply
its measured values permit, starts from `# #`, prevents an immediate ending,
and samples a gallery. EXP-005, the prompted marketing completions, needs
the wider multiply, accepts the audience's
two-word context, permits an immediate ending, and greedily picks the strongest
continuation.

Then put the genuinely different policies beside each other:

```asm
; experiment_004.asm
experiment_multiply_training_context
        lda     1,x
        ldx     probability_pointer
        lbra    multiply_s8_s16

experiment_choose_token
        lbra    choose_sampled_token
```

```asm
; experiment_005.asm
experiment_multiply_training_context
        ldd     ,x
        ldx     probability_pointer
        lbra    multiply_s16_s16

experiment_choose_token
        lbra    choose_greedy_token
```

So what made the second model behave differently? Not a mysterious new
intelligence hidden in the engine. We changed the vocabulary, examples,
numerical range, prompt, and selection policy. Call your shot: which one of
those choices do you expect to matter next?

### How do we make that finish before everyone goes home?

The first correct assembly version multiplies a signed 8-bit value by a signed
16-bit value one bit at a time. It is easy to explain and exactly matches the
reference model. It also makes the complete run execute about 38.6 million
instructions.

The 6809 has a fast `MUL` instruction, but it multiplies two **unsigned** bytes.
Can we use it without changing the mathematics?

Split the 16-bit operand into high and low bytes:

```text
low product  = 8-bit value × low byte
high product = 8-bit value × high byte, shifted left by eight
```

Two `MUL` instructions form the low 16 bits. If the 8-bit value is negative,
its unsigned representation is 256 too large, so subtract the multiplier's low
byte from the result's high byte. The measured products all fit in a signed
16-bit result.

Now show the optimization rather than merely describing it:

```asm
; model_core.asm — multiply_s8_s16
        sta     multiply_factor
        ldb     1,x
        mul                     ; factor * low byte
        std     multiply_product

        lda     multiply_factor
        ldb     ,x
        mul                     ; factor * high byte
        addb    multiply_product
        stb     multiply_product
```

Follow with the signed correction as a second reveal:

```asm
        tst     multiply_factor
        bpl     multiply_ready
        lda     multiply_product
        suba    1,x             ; correct negative factor
        sta     multiply_product
multiply_ready
        ldd     multiply_product
```

The complete model remains bit-for-bit identical. The optimized engine executes
about 15.8 million instructions before the per-example display is added, and
about 16.4 million with the full live display and named experiment-policy
calls. Its stock-clock projection remains about 75 seconds.

This is a useful engineering reveal: the learning algorithm did not change.
The representation of the arithmetic changed because a person understood both
the mathematics and the machine. Correctness tests let us optimize aggressively
without quietly changing what the model learns.

### Can we train it to have a favourite?

Use the same blank model five times. Keep its architecture, initial numbers,
training budget, vocabulary, and generation seeds fixed.

Change only the training examples:

```text
APPLE FAN
COMMODORE FAN
TANDY FAN
```

Ask the audience to call the result before each run. Then generate twenty names
and count their first tokens.

The Apple model begins sixteen names with `APPLE`. The Commodore model begins
fifteen with `COMMODORE`. The Tandy model begins fourteen with `TANDY`.

The model has no brand loyalty. But the training process absolutely has a point
of view. Think about that a minute.

Now combine equal sets of Apple, Commodore, and Tandy examples. Surely that
fixes it?

Not if we concatenate them. Online training sees the Tandy block last in every
epoch, and fourteen of twenty generated names still begin with `TANDY`.

The assembly contains no fairness concept and no shuffle. It walks the examples
in exactly the order we supplied:

```asm
; training.asm — epoch_loop / example_loop
        ldu     #training_examples
        lda     #EXAMPLE_COUNT
        sta     examples_remaining
example_loop
        lda     ,u+
        sta     current_context
        lda     ,u+
        sta     current_context+1
        lda     ,u+
        sta     current_target
        ...                     ; train this example and repeat
```

Interleave the exact same examples and train again. The output now includes all
three manufacturers, and loss falls much further.

The reveal is not merely "biased data makes a biased model." Representation,
repetition, order, initialization, and sampling all participate in the observed
result. Including everyone in the input does not guarantee balance in the
output.

Ask whether the examples are grouped by maker or interleaved. The same
manufacturer totals produced different output distributions, so checking
those totals alone did not detect the ordering effect.

### What are embeddings and layers doing?

Return to the same `COMMODORE` example. Show its three learned values in each
context position, the summed context vector, and the output scores.

Then connect that diagram to the lookup code. Each token owns three two-byte
embedding parameters, so multiplying its token value by six selects its row:

```asm
; model_core.asm — add_embedding
add_embedding
        ldb     #6              ; 3 values * 2 bytes
        mul
        leax    d,x             ; X = this token's row
        ldu     #context_vector
        lda     #EMBED_DIMS
        sta     dimensions_remaining
        ...
```

The dimension loop adds those learned values into the shared context vector:

```asm
add_embedding_dimension
        lda     ,x
        tfr     a,b
        sex
        addd    ,u
        std     ,u
        leax    2,x
        leau    2,u
        ...                     ; repeat for all three dimensions
```

The numbers are useful because of relationships learned during training, not
because any individual number has a human-readable definition.

Ask: where is the concept of Commodore stored? It is not in one parameter. In
this tiny model, even the appearance of a concept may be our interpretation of
learned token relationships.

### Is this how modern LLMs work?

Yes at the level of the central task:

- tokenize context;
- predict the next token;
- measure error;
- adjust parameters;
- generate by repeating predictions.

No at the level of architecture and scale. This model has a fixed, two-token
window and a small additive network. Modern generative models normally use
transformer attention, much larger vocabularies, longer contexts, extensive
training data, and vastly more parameters and computation.

The CoCo model is a working cross-section, not a miniature claim to ChatGPT.

### Does it understand vintage computers?

Generate plausible names.

Then ask it questions, request a reliable fact, or point out that it cannot know
whether an invented machine ever existed.

The model can learn that `AMIGA` plausibly follows `COMMODORE` without knowing
that either was a product or company. Think about that a minute.

Plausibility is the product. Truth requires another system: sources, tools,
tests, or a person who understands the stakes.

### If it is so limited, why is it useful?

Return to the task it was actually trained to perform. Within that boundary it
can generate useful, surprising candidates cheaply.

Modern language models apply the same predictive machinery at a scale where
many useful behaviours emerge. Their breadth makes it easy to mistake
plausibility for general competence.

The practical move is to give a model:

- a bounded job;
- relevant context;
- a way to check the result.

Call your shot, take your shot, inspect what happened. Is that an opportunity?

### Is it going to replace me?

The honest answer is more useful than either reassurance or panic.

Language models can replace or accelerate portions of work. They do not bring
their own purpose, care about consequences, accept accountability, recognize
all the context they are missing, or decide which outcomes matter.

In the computer-names demonstration, the success test counts new, right-shaped
names. Training minimizes loss instead. The checkpoints show why these two
measures must be checked separately.

The durable human skill is not typing every token personally. It is framing
problems, supplying context, noticing what is missing, evaluating consequences,
and taking responsibility for the result.

### What should we try next?

Close by returning to the random output from the beginning and comparing it
with the final generated names.

Invite people to:

- alter the training corpus and predict what will change;
- choose a fan corpus, then try to identify the trained model from its output;
- compare concatenated and interleaved versions of the same examples;
- inspect the assembly and fixed-point arithmetic;
- try a deliberately bad or biased corpus;
- add a bounded language-model task of their own;
- question every claim the model and presenter make.

Learning starts by admitting what we do not yet understand. That is true for
the model, and it is true for us.

## Live-demo spine

The delivery plan lives in [`runsheet.md`](runsheet.md): ten blocks, thirty-five
slides, thirty-six minutes, with the cut order decided in advance. This section
records only the two structural decisions behind it, because both changed the
shape of the talk.

**The projector shows an emulator; the real machine is at the table.**
Everything on stage runs in XRoar on the laptop, so the projector cable is
never touched and the talk never waits for a 1981 machine to load. Every stage
target passes `-ratelimit`, so the 6809 runs at roughly 0.89 MHz and a training
run takes exactly as long on the projector as it does on the desk. The CoCo 1
itself is at the exhibit table, powered on, all day. This is said out loud once,
early, and never again. It is a fair trade only because the physical machine is
forty feet away in the same room.

**The explanation moved off the narration and onto figures.** The original
spine walked one training step verbally while the epochs ran. Eight slides now
carry that explanation before the machine starts, which means the live run can
be watched rather than talked over. The cost is that the run's own budget fell
from nine minutes to seven and a quarter, and its true length has still never
been measured on hardware. That is the largest open risk in the plan.

What has not changed: the main model trains genuinely during the talk, the
audience chooses when inference begins, and failure is part of the
demonstration. If the model does not improve, inspect the evidence with the
room and use a recorded run only as a clearly labelled comparison.

## What the figures measure

The deck's figures are not drawn. Every number in them is exported from the
reference model by `tools/export_deck_traces.py`, so a figure cannot drift away
from the machine it describes. Building them surfaced four things worth keeping
in the written record.

**Repetition is a separate failure and it goes first.** Over 200 draws, the
share of samples that say the same token twice falls 41%, 35%, 9%, 1%, 0% at
epochs 0, 1, 5, 20 and 60. What that leaves behind is the point of the whole
project: *different* tokens that sit together plausibly. `SINCLAIR AMIGA`.
`COMMODORE ATARI`. Nothing in the model knows what those tokens mean. It holds
which tokens tend to follow which, and that alone is sufficient to produce
output a person reads as plausible.

**Novelty and structure move in opposite directions, and only their
intersection matters.** Novelty alone rewards the untrained model, which
invents constantly and never produces a name. Structure alone peaks when the
model recites the corpus, because real names are trivially name-like. Measured
together, the useful band runs from roughly 13 to 25 epochs. Training past that
does not make output more recognizable — it is already as recognizable as it
gets — it makes the model hand back its training data. By epoch 60 it returns a
corpus name 72% of the time while the loss is still falling. The full sweep is
appended to EXP-002.

**Learning and using cost different amounts.** Classified by symbol, the
assembled image splits into 850 bytes that only inference needs, 730 that only
training needs, 1,086 shared, and 689 for the self-check. 2,516 bytes run the
finished model; the 730 that bought the ability to have learned it are dead
weight afterwards. This is the division of labour EXP-006 and EXP-007 exploit
by training on the Mac, and the same one behind every model an audience has
used: somebody paid for the training, once, somewhere else.

**It would have fitted the cheapest machine they sold.** 3,480 bytes to run,
against the 4,096 of the 4K Color Computer of 1980, with 616 to spare before
BASIC and the screen take theirs. The model itself is 580 of those bytes and
the program that trains it is four times larger. Learning is expensive; the
thing you learn is small.

## Conversation-driven branches

The runnable presentation experiments begin with the first complete 6809
training loop. Run `make present` to see the choices, then follow the room:

- “But does the CoCo actually train?” — `make present EXP=4`
- “Can my starting words steer it?” — `make present EXP=5`
- “Can a pretrained model do useful work?” — `make present EXP=6`
- “What if we use the RAM hidden beneath ROM?” — `make present EXP=7`
- “Can it use a fact I give it right now?” — `make present EXP=11`
- “Can it make up something that reads?” — EXP-012, the fake episode titles
- “Can it learn a game, and learn me?” — EXP-013, the game opponent

EXP-012 and EXP-013 have no launcher yet; `make present` stops at EXP-011.

EXP-004 is the hardware centerpiece and controls its own pause before
inference. Do not cue it from the cycle-model runtime projection; rehearse and
measure the actual presentation hardware.

EXP-005 begins from `I ADORE` rather than `# #`, then reveals `MY 64` as the
model's completion. The screen keeps `SAME MODEL - CHANGE THE PROMPT` visible,
so ask: “What stays fixed this time?” Ask the room to call the next words before
showing the result. The strongest second reveal is `ARE YOU` becoming
`KEEPING UP IN LITTLE COMPUTERS`: the model blends two campaigns into something
plausible. It can
predict the shape without understanding either advertisement. Think about that
a minute.

EXP-005 trains and performs all six prompted completions in 6809 assembly.
After the training pause, let someone choose with the CoCo arrow keys and press
Enter. Each result remains visible and the selector advances, which makes it
easy to follow the room rather than commit to a scripted order. Its physical
stock-rate runtime still needs direct measurement. EXP-001 through EXP-003
remain engineering evidence rather than entries in the stage menu.

EXP-006 is the planned practical-use branch: “What if we train on a modern
machine, spend 8 KiB on weights, and let the CoCo complete what you type?” It
creates a strong contrast without disguising where the work happened:

1. EXP-004 genuinely trains a 290-parameter model on the CoCo.
2. EXP-005 shows that starting words steer the same kind of model.
3. EXP-006 explicitly loads 8,188 parameters trained on the Mac.
4. The audience types a phrase and Tab asks the old machine to predict its next
   word.
5. Familiar completions demonstrate bounded usefulness; unfamiliar input
   demonstrates the fixed vocabulary and lack of understanding.

The optimized assembly supplies another teachable code reveal:

```asm
        lda     ,x+            ; signed Q4.4 output weight
        ldb     ,u+            ; signed context value
        lbsr    multiply_s8_s8 ; one native MUL plus sign correction
        addd    accumulator
```

Then reveal what is absent: inference ranks logits directly. Softmax is needed
to turn scores into probabilities for training and sampling, but it cannot
change which score is largest.

The first workbench now fits the complete interaction on the CoCo's 32×16
screen. Its title says `MAC TRAINED - COCO PREDICTS`; the provenance no longer
depends on a warning delivered before launch. Typed text is black-on-green.
Prediction opens a compact green-on-dark
popover at the text cursor, sized to its widest candidate and shifted away from
the right or bottom edge when necessary. Dismissing it restores the covered
screen bytes. Right Arrow serves as the original keyboard's Tab-equivalent: it
predicts, then accepts. Up and Down choose; Enter also accepts; Left erases;
Clear restarts. The last row identifies the 178-word vocabulary and four-word
context. Say the division of work aloud, then point to the same claim on the
machine: the Mac trained the weights and the CoCo is performing inference.

EXP-006 is now in `make present` as an emulator demonstration. Its frozen
experiment saved 58.8% of held-out word keystrokes and passed quantization and
XRoar interaction parity, but missed its 70% top-three target at 59.3%. The
failed stretch criterion is useful presentation material in its own right: we
declared success before looking, then let evidence constrain the claim.

EXP-007 asks the next question out loud: “The ROM occupies half the address
space when we read it—but the RAM is still underneath. Is that an
opportunity?” The Mac trains 32,385 parameters. They travel as 16,193 packed
bytes, then the CoCo switches to its all-RAM map and expands them to signed
working bytes. It ranks 255 possible tokens using five-token context. Periods,
commas, questions, exclamations, colons, and semicolons are tokens now, so the
audience can watch a word completer become a tiny sentence completer.

That loader is presentation material too. DECB begins in the SAM's 32 KiB
paged map, so directly loading at `$8000` wraps over lower RAM and paints the
screen with model bytes. EXP-007 instead loads packed nibbles below `$8000`,
masks interrupts, enters the contiguous 64 KiB map, and expands them at
`$8000-$FE80`. The interrupt mask prevents the newly exposed RAM vectors from
sending the CPU into model data.

The reveal is not “bigger is intelligent.” It is “more parameters can retain
more task-specific patterns.” Our first 150-sentence corpus reached 63.5%
top-three accuracy on 31 held-out sentences, but only 54.2% measured keystroke
savings. Then we made the question harder: 423 more conversational training
sentences and 61 held-out sentences. The current model reaches 60.0% top-three
accuracy and 51.7% savings. Useful? Sometimes. Understanding? No. Think about
that a minute.

Then ask: “Why 40 epochs?” Fair warning, the honest answer is that we picked a
number that seemed reasonable. So call the shot and take the shot: train fresh
models for 1, 2, 5, 10, 20, 40, 80, and 160 epochs.

| Epochs | Training loss | Q2.2 top 3 | Saved keystrokes |
| ---: | ---: | ---: | ---: |
| 1 | 4.941 | 28.4% | 36.4% |
| 5 | 1.795 | 58.4% | 51.2% |
| 20 | 0.775 | **68.0%** | 53.9% |
| 40 | 0.751 | 63.5% | 54.2% |
| 160 | **0.729** | 63.5% | **54.9%** |

The training loss gets better every time. The held-out suggestion quality does
not. More training is not the same thing as more useful. Is that an
opportunity? It is certainly a chance to explain why we measure the behaviour
we care about rather than worship the number the optimizer gives us.

Then change the corpus and take the shot again. The vocabulary fills all 255
one-byte token identifiers. The embedding shrinks from 22 dimensions to 21 so
the weights still fit. And because one epoch now contains 423 sentences rather
than 150, the useful part of the curve moves much earlier:

| Epochs | Training loss | Q2.2 top 3 | Saved keystrokes |
| ---: | ---: | ---: | ---: |
| 1 | 4.144 | 40.7% | 40.8% |
| 3 | 2.205 | 58.1% | 49.4% |
| 4 | 1.768 | **60.2%** | 51.5% |
| 5 | 1.504 | 60.0% | **51.7%** |
| 20 | 0.970 | 56.9% | 51.3% |
| 160 | **0.907** | 46.4% | 46.7% |

Five epochs becomes the runnable choice: almost the best top-three result,
the best top-one result in the neighbourhood, and slightly better savings than
four. So what does “40 epochs” tell us by itself? Almost nothing. We have to ask
how much data was in an epoch and which behaviour we were measuring.

There is another lovely reveal hiding in the original corpus's punctuation
bug. After a period, the CoCo initially offered `?` or `,`. Was the model really
asking for two punctuation marks? Usually, no. At 40 epochs, `<END>` was its
first choice at 30 of 31 held-out sentence boundaries. The first popover hid
`<END>` and showed the runner-up. After the 26 periods, that runner-up was `?`
six times and `,` once.

So the model said “stop,” and our interface said “pick something else.” Think
about that a minute. Some apparent model failures are product-policy failures,
and hiding the mechanism makes it harder for people to tell the difference.

Then show the correction. `<END>` becomes a real popover option. Accepting it
adds no strange marker to the sentence; the workbench closes the popover and
says `END OF PHRASE`. We did not retrain the model. We stopped lying about what
it predicted. Is that an opportunity? Absolutely.

EXP-011 begins a new chapter after the fixed-window text models: “Can the CoCo
use a fact I give it right now, without training on that fact?” The first
screen labels eight records as temporary context in RAM and the model weights
locked. Enter retrieves `LISA = CODE 2`. Then `E` opens a visible context
editor. Type `6`; the screen shows `BEFORE: LISA = CODE 2`,
`AFTER: LISA = CODE 6`, and `MODEL 751B DID NOT CHANGE`. Enter asks the same
question again and retrieves the edited value.

The central line is:

> Training changes the weights. Prompting changes the context. Attention uses
> the context to produce this answer.

If the room wants the mechanism, press `V`. The explicitly labelled slow view
reveals one signed score per record and marks the best seen so far. Do not
imply that the CoCo needed the dramatic pacing: all forty multiply-accumulates
already ran before the replay. The model compares the query with every key,
chooses the highest score, and copies that record's value.

This makes three distinctions visible that modern interfaces normally blur:

- parameters hold the learned matching operation;
- context holds temporary information; and
- attention selects relevant context without verifying that it is true.

Close the branch by naming the omission. This is key-value attention, not a
transformer: no residual stream, normalization, feed-forward layer, stack of
causal blocks, or natural-language answer. We isolated one mechanism so the
audience can watch it work. The exact stage sequence and recovery paths live in
[`exp011-demo-script.md`](exp011-demo-script.md).

### EXP-012, the fake episode titles

“Can it make up something that reads?” One keystroke fills the screen with
sixteen invented Star Trek episode titles.

The lesson is a split, and it is visible in the sizes: 400 bytes of model
holding the shape of a title against 1,600 bytes of dictionary and rules
holding the words. The model never learned what a Gothos is. It learned that
something goes there.

The corpus number reframes the whole demonstration. Across all 79 real titles,
only two adjacent word pairs ever repeat. There was almost nothing to
generalize from, so it memorized a shape and fills it from a table. Say that
out loud rather than letting the output imply more than it earns.

This is the one place the talk leaves the vintage-computer example, so get in
and out.

### EXP-013, the game opponent that learns

“Can it learn a game, and learn me?” The only demonstration an audience member
performs rather than watches, and the strongest lesson in the set.

It knows neither the rules nor the player. `RULES 0/25` says so before a round
is played, and `MEMORY n/rounds` says how little it has to go on. Both counters
stay on screen and neither needs narration. Somewhere around twenty-five rounds
it has the rules; it never finishes learning the person. Pressing `R` empties
both in front of the room and it has to climb back.

Quote the human number, because it is the honest ending. Against six synthetic
players with habits it scores 80%. Against a recorded 200-round session with a
person who was trying, **52.8%** — a coin flip. It reads a person better than
chance at three sigma and nowhere near well enough to win.

That gap is the talk in one number. Five of the six synthetic players had an
exploitable habit and one did not; a person plays like the one that did not.
The test set encoded an assumption about how people behave, and reporting its
average hid that. The number to quote is the one against the player who had no
habit.

And there is no neural network in it. A 75-byte table conditioned on the last
move and the last outcome beat every model tried, which is why EXP-008's null
result stands and why this experiment starts from a table.

## Presentation stance

The emotional movement is:

```text
mystery → mechanism → delight → limitation → agency
```

Do not argue that language models are harmless or that no job will change.
Demonstrate how to inspect the mechanism, measure its limitations and check
output against a specific task.
