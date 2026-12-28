---
layout: single
title: "Measuring Unexpected Chord Changes in Jazz"
date: 2026-12-27
published: false
permalink: /blog/statistics/most-unexpected-chord-changes-in-jazz
categories: [Statistics]
tags: [bayesian, pymc, music, jazz, audio]
excerpt: "Scoring unexpected chord changes across 1,374 jazz standards, and measuring how soloists play across them."
header:
  teaser: /blogimages/jazz-surprise/fig2_hall_of_fame_counterfactuals.png
  og_image: /blogimages/jazz-surprise/fig2_hall_of_fame_counterfactuals.png
toc: true
toc_label: "Contents"
toc_sticky: true
---

One of my favorite moments in jazz is when a standard sets up a completely familiar chord progression and then goes somewhere unexpected. You hear two chords that almost always resolve one way, your ear fills in the third chord before it arrives, and the composer puts something completely different there instead.

That got me curious about two questions:

1. Across the jazz canon, which specific chord changes are actually the most unexpected?
2. When one of those chords shows up in the middle of a solo, what do horn players play over it?

To look into this, I pulled two open datasets: **1,374 jazz standard chord charts** (derived from the Real Book / iReal Pro corpus) and **126,699 transcribed horn notes** across 398 scored solos (out of 432 single-note horn solos) from the [Weimar Jazz Database](https://jazzomat.hfm-weimar.de/). I also built a small audio player below so you can hear what the model expected side by side with what the composer wrote.

## Measuring surprise in bits

Before looking at any plots, it helps to define the unit everything below is measured in: **bits**. Music researchers like [Marcus Pearce (2018)](https://doi.org/10.1111/nyas.13654) and [Cheung et al. (2019)](https://doi.org/10.1016/j.cub.2019.09.067) adapted Claude Shannon's bits framework from information theory to quantify how surprising a chord is to a listener.

If you haven't run into bits much, the easiest way to think about them is **coin flips**:

- **1 bit** is the surprise of calling a single fair coin flip correctly (1 in 2 odds, or 50%).
- **2 bits** is calling two coin flips in a row (1 in 4, or 25%).
- **10 bits** is calling ten in a row (about 1 in 1,000).
- **20 bits** is calling twenty in a row (roughly 1 in a million).

Every extra bit cuts the odds in half. Those coin-flip odds apply directly to **chord-to-chord surprise** ($I_t$): a routine chord change scores around **1 to 2 bits** (roughly a coin flip), while an unusual one scores **10 to 20+ bits**.

To score every chord change across all 1,374 standards, I track **two kinds of surprise**, both measured in bits:

1. **Chord-to-chord surprise:** Given the previous two chords, plus a short memory of what *this* song has already done, how unlikely was the chord that showed up next? Giving the model short-term memory matters a lot: if a tune loops a two-chord vamp like Herbie Hancock's *Chameleon* for thirty bars, a human ear gets used to it after two passes, and the model should too.
2. **Key-center shift:** Imagine keeping a running mental guess of what key a song is currently in. How sharply does one new chord force you to discard that guess and move to a new key? This catches a different kind of surprise. In John Coltrane's *Giant Steps*, almost every chord is an ordinary jazz chord, so chord-to-chord surprise is moderate compared to the biggest outliers, but the tune jumps into a distant key every bar or two.

To keep the rankings honest, every song is scored **out of sample** (the model never sees the song it is grading during training). Full model equations and cross-validation checks live in the collapsible [technical details](#technical-details) at the bottom.

If you don't know much music theory, the main thing to keep in mind for the charts below is that every chord in a key maps to a Roman numeral from 1 to 7, where **I** is home base (the key you're in, like `C` in the key of C major). Most pop songs live in **I–V–vi–IV** (or **I–IV–vi–V**); jazz is built around **ii–V–I**. Moving from **ii** to **V** to **I** steps down by fifths, building tension on the **V** chord that pulls strongly back to **I**, which is why breaking that sequence stands out so clearly to a listener's ear.

<details markdown="1">
<summary><strong>Quick music theory cheat sheet (for a deeper dive)</strong></summary>

Here is a rough sketch of the terms and chord functions that show up in this post:

- **I (tonic / root):** Home base, the tonal center of the song. Uppercase Roman numerals (`I`, `IV`, `V`) indicate major chords; lowercase (`ii`, `vi`) indicate minor chords.
- **ii (subdominant / setup):** Sets up the **V** chord by stepping down a fifth (for example, `Dm7 → G7` in C major). In minor keys, this slot is usually a **half-diminished chord (`ø7`)**, which adds extra tension heading into **V**.
- **V (dominant):** Creates what is called a **cadence**, with a strong pull back to **I**. A dominant 7th chord (like `G7`) contains an unstable interval called a **tritone** (half an octave, the farthest jump on the scale) between its 3rd and 7th (`B` and `F`), and both notes want to step by a single semitone into the 1st and 3rd of **I** (`C` and `E`).
- **7ths, 9ths, 13ths, and `#11`:** Basic chords stack three notes (the 1st, 3rd, and 5th of a scale). Jazz players stack higher scale notes on top for color: the 7th (`Cmaj7`, `G7`), 9th (`Am9`), 13th (`C13`), or altered tensions like `#11`. The main harmonic pull still comes from the 3rd and 7th.
- **A section and bridge (song form):** Most jazz standards follow a repeating 32-bar structure like **AABA**, with two statements of the main theme (**A**), a contrasting middle section called the **bridge** (**B**), and one final **A**.
- **Barlines and the "&" of 4:** Most jazz is counted in four beats per measure (`1, 2, 3, 4`), with swung eighth notes in between (`1, &, 2, &, 3, &, 4, &`). The vertical line between measures is the **barline**, where chords usually change.

</details>

{% include figure image_path="/blogimages/jazz-surprise/fig1_surprise_map.png" alt="Two dimensions of harmonic surprise across 49,271 non-pedal jazz chord transitions" caption="Chord-to-chord surprise vs. key-center shift across 49,271 held-out non-pedal transitions in 1,374 Real Book standards." %}

Ninety percent of all non-pedal chord changes in the Real Book fall inside the dashed 90% boundary in the bottom left. A textbook `Cm7 → F7 → Bbmaj7` (`ii–V–I`) resolution in *Autumn Leaves* scores **1.7 bits** total. Out along the upper-right edge, a lot of well-known standards show up on their own: *Giant Steps* sits at the top on key-center shift, *Stella by Starlight* breaks a 93% expectation with a mild key shift, and Benny Golson's *Along Came Betty* sits farthest to the right.

## Notable examples (and what the model expected)

A nice side effect of scoring chord changes with a probability model is that every surprise comes with a concrete **counterfactual**: the chord that jazz standards usually play next after the exact same two-chord setup. To rank the 12 examples below, I add chord-to-chord surprise ($I_t$) and key-center shift together into a single total score (keeping in mind that the coin-flip odds above apply specifically to the chord-to-chord component).

{% include figure image_path="/blogimages/jazz-surprise/fig2_hall_of_fame_counterfactuals.png" alt="Twelve notable unexpected jazz chord changes compared against what the model expected" caption="Twelve notable examples ranked by total surprise (chord-to-chord surprise plus key-center shift), with a routine Autumn Leaves resolution at the bottom for scale. The ø7 symbol denotes a half-diminished chord." %}

Across these 12 examples, a clear pattern stands out. Ten of the 12 rely on the two halves of a `ii–V–I` progression: either the composer builds up a dominant `V` chord and skips the expected `I` resolution, or they play a minor or half-diminished chord and skip the usual move down a fifth to `V`. That makes sense, because to get a high surprise score the setup has to be predictable first. The other two (*Passion Flower* and *Giant Steps*) do the opposite: they finish a standard `V–I` resolution and then jump straight into a distant key.

Reading chord symbols on a screen only gets you partway there. Pick any tune below and click **A/B Compare** to hear the model's **Expected** chord first, followed right away by the composer's **Actual** chord (synthesized in your browser):

{% include twist_counterfactual_player.html %}

Six of them are worth hearing on the original recordings too, along with where in the form the change happens:

***Along Came Betty* (Benny Golson, 22.3 bits, bar 29):** Earlier in the tune, `Bm7 → E7` resolves to `Amaj7`, matching the 47% Real Book expectation. Five bars into the final A section of its 34-bar form, Golson plays the same `Bm7 → E7` setup and lands on **C half-diminished (`Cø7`)** instead.

<details markdown="1">
<summary>Listen: Art Blakey &amp; the Jazz Messengers, <em>Along Came Betty</em></summary>
{% include video id="6lJeothOwCU" provider="youtube" %}
</details>

***Passion Flower* (Billy Strayhorn, 18.7 bits, bar 17):** After two bars on `G6/9` at the end of the A section, Strayhorn starts the bridge a tritone (the farthest jump on the scale) away on `Dbmaj7`.

<details markdown="1">
<summary>Listen: Johnny Hodges (with Duke Ellington), <em>Passion Flower</em></summary>
{% include video id="dbW9AcDz-u4" provider="youtube" %}
</details>

***Desafinado* (Antônio Carlos Jobim, 14.8 bits, bar 46):** Near the end of the bridge, `G7 → Gm7` sets up `C7` **86% of the time** across jazz standards. Jobim drops to `Ebm6` instead, which is a nice joke given that the title means *"Slightly Out of Tune."*

<details markdown="1">
<summary>Listen: Stan Getz &amp; João Gilberto, <em>Desafinado</em></summary>
{% include video id="fE4Ks8Aj934" provider="youtube" %}
</details>

***Goodbye Pork Pie Hat* (Charles Mingus, 13.4 bits, bar 7):** Midway through the opening 12-bar theme, right after a minor `ii–V` setup (**F half-diminished `Fø7` → `Bb7alt`**) that resolves to `Ebm7` 62% of the time in the Real Book, Mingus lands on `C13#11`.

<details markdown="1">
<summary>Listen: Charles Mingus, <em>Goodbye Pork Pie Hat</em></summary>
{% include video id="CWWO_VcdnHY" provider="youtube" %}
</details>

***Giant Steps* (John Coltrane, 10.7 bits total, 2.02 key-shift bits, bar 16):** Its chord-to-chord surprise is lower than *Along Came Betty* or *Goodbye Pork Pie Hat*, but it produces the largest key-center shift among iconic standards at the end of the 16-bar chorus, when `Fm7 → Bb7 → Ebmaj7` settles into Eb major and immediately jumps into `C#m7 → F#7` (B major).

<details markdown="1">
<summary>Listen: John Coltrane, <em>Giant Steps</em></summary>
{% include video id="KwIC6B_dvW4" provider="youtube" %}
</details>

***Stella by Starlight* (Victor Young, 10.0 bits, bar 15):** The strongest setup in the chart sits near the end of the first half. After `Fmaj7` moves to **E half-diminished (`Eø7`)**, jazz standards go to `A7` **93% of the time**, whereas the standard chart goes to `Ebmaj7#11`. Note that `Eø7 → Ebmaj7#11` is the widely played chromatic-bass iReal/Sher reharmonization (`F → E → Eb → D`); Miles Davis's 1958 recording below uses the traditional `Eø7 → A7 → Aø7` resolution instead.

<details markdown="1">
<summary>Listen: Miles Davis, <em>Stella by Starlight</em></summary>
{% include video id="XGx1HvLV_NQ" provider="youtube" %}
</details>

## How soloists handle an unexpected chord

The second question is what horn players actually do when one of these unexpected chords shows up mid-solo.

Using the Weimar Jazz Database (sticking to single-note horns like trumpet and sax so wide piano or guitar chords don't muddy the picture), I aligned **126,699 solo notes** across 398 scored solos to their underlying chord changes using the database's transcribed measure and beat grid, then scored every incoming chord with the Real Book model.

If you want to know whether a soloist is still playing the previous chord, locked onto the current chord, or already reaching ahead to the next chord, you might ask: *"Why not just count what percent of notes belong to each chord?"* The catch is that adjacent jazz chords overlap heavily, sharing about **1.5 of their 4 chord tones** on average. If you just count raw overlap, the shares add up past 130%, and even Beat 1 of a standard `ii–V–I` looks falsely like 40% anticipation purely from shared notes.

To separate them, I fit a **four-way mixture model** that estimates what mix of four chord profiles best explains the notes players actually hit. It works in two steps:

1. **Learn each chord's note "fingerprint."** From the middle of long, held chords across 417 single-note horn solos, I tally how often horn players hit each of the 12 intervals above the chord root. A `maj7` chord has one clear fingerprint (heavy on root, 3rd, 5th, 7th); a half-diminished chord has a different one (heavy on `b3`, `b5`, `b7`, almost no natural `5`).
2. **Unmix each slice of the measure.** For every eighth-note slot (1, &, 2, &, 3, &, 4, &), the model estimates what blend of four fingerprints (the previous chord, the current chord, the next chord, and a flat background for chromatic passing notes, meaning in-between connecting notes) best reproduces the notes horn players played.

Take a concrete bar of **`G7` moving to `Cmaj7`**. Both chords share **`G`** and **`B`**, and those two notes show up at almost the same rate in both fingerprints (about 14–16% for `G`, 10% for `B`), so playing them gives the model no reason to favor one chord over the other. What separates them are the notes whose rates diverge: **`F`** (the flat-7th of `G7`, played 11% of the time over `G7` vs. 6% over `Cmaj7`) versus **`C`** (14% over `Cmaj7` vs. 8% over `G7`) and **`E`** (the natural 13th on `G7`, still played about 9% of the time there, vs. 14% as the 3rd of `Cmaj7`). If horn players start leaning onto `C` and `E` while backing off `F` on the "&" of 4 while the band is still on `G7`, the model picks up that they have already moved ahead into `Cmaj7` before the barline arrives. The remaining gap below 100% across the three curves below is that fourth chromatic slice, which stays near 1% on routine changes but rises noticeably on fast unexpected chords.

So the beat labels on the plot are literal (no stretching half-bar chords or folding 3/4 waltzes onto a 4/4 grid, and zero next-bar Beat-1 bleed across the barline), the chart below looks strictly at **61,149 horn notes** played over **4/4 one-bar chords** starting on Beat 1.

{% include figure image_path="/blogimages/jazz-surprise/fig3_soloist_lookahead.png" alt="Soloist chord targeting across the beats of a 4/4 measure by harmonic surprise and tempo" caption="Estimated share of horn notes targeting the previous, current, or next chord across the eight eighth-note subdivisions of a 4/4 one-bar chord." %}

A few patterns stand out:

1. **On routine changes, soloists start the next chord early.** On Beat 1, horn players are locked onto the current chord (**95%**, with about 1% anticipation). They stay locked through Beat 3 (**94%**). Then on the final swung eighth note before the barline (the "&" of 4), **26%** of notes (94% credible interval [20%, 33%])[^ci-note] are already targeting the next bar's chord before the barline (and the bass's Beat-1 downbeat) arrives.
2. **Tempo changes how players handle unexpected chords.**
   - Below **180 BPM**, lookahead holds up: by the "&" of 4, **41%** of notes ([20%, 62%]) are already targeting the next chord, nearly matching the current chord itself (**44%**).
   - At **200 BPM and above**, carryover increases and lookahead drops. Previous-chord carryover climbs to **28%** on Beat 2 ([11%, 45%]), while anticipation on the "&" of 4 drops to **13%** (with a wide credible interval of [1%, 35%] given the smaller fast-tempo sample). At the same time, chromatic and outside passing notes climb to **29%** ([4%, 57%]) on the "&" of 4, compared to about 1% on routine bars. At brisk tempos, players aren't necessarily caught off guard; horizontal phrasing naturally carries a melodic line across a brief unexpected chord, bridging it with chromatic connecting notes instead of stopping to outline every change.
3. **The final-eighth-note pickup holds across meters and chord lengths.** Checking the rest of the 126,699-note corpus confirms this isn't just a 4/4 one-bar quirk: strict 3/4 one-bar waltzes (from Woody Shaw's *In a Capricornian Way*, Steve Coleman's *The Oracle*, and Cannonball Adderley's *This Here*) hit **49%** anticipation ([23%, 74%]) on the "&" of 3, two-bar 4/4 chords wait until bar 2's "&" of 4 (**29%**, [12%, 46%]), and half-bar routine chords hit **21%** ([15%, 26%]) on the "&" of 2. On fast (200+ BPM) half-bar unexpected chords, soloists carry the previous chord into Beat 1 (**39%**, [21%, 57%]) before moving on by the "&" of 2 (**32%** anticipation, [8%, 57%], alongside **24%** chromatic notes).
4. **Major section boundaries reset carryover.** When an unexpected chord marks the start of a new **bridge or chorus** rather than a mid-phrase change, Beat-1 carryover drops to **5%** ([0%, 15%]), with **78%** of notes targeting the new chord on the downbeat. Players know where a tune's form boundaries live and land them cleanly on Beat 1, while brief mid-phrase detours are more likely to be smoothed across at speed.

[^ci-note]: A 94% Bayesian credible interval is the range that holds 94% of the model's posterior probability for a parameter, given the data and priors (the default interval width in PyMC and ArviZ). The main text rounds estimates to whole percentages to match the figure callouts; 1-decimal estimates, priors, and convergence diagnostics live in the [technical details](#technical-details) below.

Both halves of this analysis end up pointing to the same thing: composers get their sharpest harmonic surprises by leaning on setups listeners know cold and stepping off them at the last beat, and soloists rely on those same expectations to lean across barlines until tempo makes it easier to play horizontally through the change.

## Caveats

**Lead sheets aren't live comping.** Real Book charts capture the written skeleton of a song, not what a pianist actually plays in real time. Players revoice chords, drop in substitutions, or stop playing changes altogether, and community charts occasionally simplify a composer's original voicings.
{: .notice--warning}

**WJazzD's scope.** The Weimar Jazz Database (v2.1) is a great dataset for 1925–2009 chord-based and early modal horn solos, but it doesn't include piano comping, drum interaction, or late-1960s free jazz without chord forms.
{: .notice--warning}

**Surprise isn't a quality score.** *Autumn Leaves* scores 1.7 bits on its opening cadence and is still one of the best melodies ever written. Bits measure broken expectation, not how good a song is.
{: .notice--warning}

## Technical details

<details markdown="1">
<summary><strong>Chord expectation model, key filter, and cross-validation</strong></summary>

Before modeling, all 1,382 charts from `JazzStandards.json` are cleaned to strip parenthetical alternate chords, expand section repeats and 1st/2nd endings into true performance order, track `A`/`B`/`C` section boundaries, and preserve slash-bass chords (flagging bass pedals so stationary pedal voicings like `Gmaj7 → Ebmaj7/G` aren't misread as root jumps). After filtering tunes with fewer than 6 chords, 1,374 standards remain (54,399 transitions total; 50,710 non-pedal transitions across 1,371 tunes used in cross-validation; 49,271 transitions across 1,370 tunes where neither the setup nor the target step is a pedal, plotted in Fig 1).

Chords are reduced to key-free relative root intervals and seven core functional families (`maj7`, `m7`, `7`, `7sus`, half-diminished `ø7`, `dim7`, `aug`). Chord-to-chord surprise mixes a 2nd-order Dirichlet-smoothed long-term distribution over $$(c_{t-2}, c_{t-1}) \to c_t$$ with two causal within-tune short-term memory caches: an exact-chord cache over moves already seen from $$c_{t-1}$$ earlier in the song, and a relative-interval cache over moves repeated at least twice earlier in the song. Every transition is scored with a strictly normalized convex mixture over the full move vocabulary (sum of probabilities verified within $$10^{-9}$$ of 1.0 on all 54,399 transitions):

$$P_{\text{list}}(m) = (1 - w_e - w_r)\,P_{\text{LTM}}(m \mid c_{t-2}, c_{t-1}) + w_e\,P_{\text{exact}}(m \mid c_{t-1}) + w_r\,P_{\text{rel}}(m \mid c_{1:t-1})$$

$$I_t = -\log_2 P_{\text{list}}(c_t)$$

Here $$w_e = \lambda_{\text{exact}}\,N_{\text{prev}} / (N_{\text{prev}} + 1)$$ and $$w_r = \lambda_{\text{rel}}\,N_{\text{rel}} / (N_{\text{rel}} + 2)$$, proportionally scaled if needed so $$w_e + w_r \le 0.95$$. Hyperparameters were tuned via 5-fold tune-clustered cross-validation over a wide grid with a clean U-shaped interior minimum on all three parameters (`alpha2 = 50.0`, `lam_exact = 0.88`, `lam_rel = 0.01`, with 1st-order smoothing `alpha1 = 0.5`), reducing held-out non-pedal cross-entropy from **3.14 bits/chord** (long-term model alone, 3.1409) to **2.47 bits/chord** (2.4652, or 1.60x lower perplexity). All reported scores come strictly from held-out CV folds.

Two modeling details worth flagging on the extreme tail: first, for the rarest 15 to 21+ bit changes (moves that occurred zero times after that two-chord setup in the training fold), exact surprisal magnitudes sit on the 2nd-order Dirichlet-backoff floor set by `alpha1 = 0.5` and `alpha2 = 50.0` (and scaled down by $$1 - w_e - w_r$$ when the setup chord has already resolved differently earlier in the tune). Changing smoothing strength nudges those extreme tail values slightly without changing their position in the tail. Second, Fig 2 and the audio player display the corpus-wide long-term counterfactual ($$P_{\text{LTM}}$$) so every tune's "Expected" chord reflects general Real Book convention after that two-chord setup, while chord-to-chord surprise ($$I_t$$) comes from the full adaptive listener ($$P_{\text{list}}$$).

Key-center shift runs an online Bayesian filter over the 12 major/relative-minor tonal centers, updating the key posterior $$P(K \mid c_{1:t})$$ causally from each chord's pitch classes with exponential decay (`gamma = 0.72`, temperature 2.2) over recent bars. The shift on chord $$c_t$$ is the KL divergence between the posterior after hearing $$c_t$$ and the prior before hearing it:

$$S_t = D_{\text{KL}}\Big(P(K \mid c_{1:t}) \;\Big\|\; P(K \mid c_{1:t-1})\Big) \quad [\text{bits}]$$

Because $$D_{\text{KL}}$$ only spikes when a sharp prior belief gets overturned by a single chord, it stays near zero during both routine cadences and already-ambiguous modal passages. Total surprise in Fig 2 sums $$I_t + S_t$$.

</details>

<details markdown="1">
<summary><strong>Beat-by-beat soloist mixture model (PyMC) and meter invariance checks</strong></summary>

This is a two-stage plug-in finite mixture fit. First, empirical 12-pitch-class templates $$P(x \mid c)$$ for each chord family are estimated from the middle half (25% to 75% relative duration) of held chords (at least 4 beats) across 417 of the 432 single-note horn solos (excluding piano, guitar, and vibraphone). Next, incoming chord surprise in WJazzD is scored using the full-corpus 2nd-order long-term model alone (`alpha2 = 50.0`, no within-tune short-term memory cache) because WJazzD solos span partial choruses and heterogeneous chord transcriptions. Of the 291 unique tune titles across the 432 horn solos, 147 overlap with the Real Book corpus (141 of the 268 scored titles across 398 scored solos).

Every note is assigned to its chord span and eighth-note slot (`1, 1&, 2, 2&, 3, 3&, 4, 4&`) strictly via WJazzD's expert-transcribed `(bar, beat, tatum, division)` grid (on-beat when `tatum == 1` or `(tatum - 1)/division < 0.45`, off-beat `&` otherwise), guaranteeing **0** cross-bar Beat-1 bleed notes into `4&` or any other slot. Across all 126,699 scored horn notes, 98.4% are in 4/4 (1.4% in 3/4, 0.2% in other meters), and 48.3% (61,149 notes) sit inside strict 4/4 one-bar chords starting on Beat 1. To separate clear routine harmony from clear surprises, Fig 3 defines routine changes as mid-section transitions below 3.5 bits (33,069 notes) and unexpected chords as mid-section transitions at or above 6.5 bits (5,868 notes total), split into slow/medium (below 180 BPM, 3,282 notes) and fast (200 BPM and above, 2,303 notes). Intermediate bars between 3.5 and 6.5 bits, unexpected chords between 180 and 200 BPM (283 notes), and routine section-seam bars are excluded from the three Fig 3 panels; section-boundary changes at or above 6.5 bits are fit separately in the bridge/chorus seam slice (925 notes).

Holding the high-N empirical templates fixed, for every note $$x_n$$ inside chord $$c_t$$ (between $$c_{t-1}$$ and $$c_{t+1}$$), we fit a 4-component simplex mixture with a flat $$\text{Dirichlet}(1, 1, 1, 1)$$ prior per eighth-note bin in PyMC using `nutpie` (4 chains × 1,000 post-warmup draws + 1,000 tune, `target_accept = 0.94`; 46 total fits, **0 divergences**, max $$\hat{R} = 1.01$$):

$$P(x_n \mid c_{t-1}, c_t, c_{t+1}) = w_{\text{lag}}\,P(x_n \mid c_{t-1}) + w_{\text{cur}}\,P(x_n \mid c_t) + w_{\text{ant}}\,P(x_n \mid c_{t+1}) + w_{\text{chrom}}\,\frac{1}{12}$$

Two statistical caveats apply to these intervals. First, templates are plugged in as fixed point estimates from Stage 1 and notes inside each bin are pooled as conditionally independent draws (rather than hierarchically clustered by soloist), so credible intervals capture note-level sampling uncertainty rather than across-soloist variance. Second, the flat $$\text{Dirichlet}(1, 1, 1, 1)$$ prior pulls small-sample boundary weights slightly away from zero: on the 105-note Beat-1 bridge/chorus seam slice, for example, the unconstrained maximum-likelihood estimate is 0.0% carryover and 99.0% current chord, whereas the posterior mean is 4.6% carryover and 77.7% current chord.

| Slice | Notes | Carryover (`lag`) | Current (`cur`) | Anticipation (`ant`) | Chromatic (`chrom`) |
|---|---:|---:|---:|---:|---:|
| 4/4 1-bar Routine, Beat 1 | 4,070 | 3.8% | 94.7% | 1.0% | 0.5% |
| 4/4 1-bar Routine, Beat 4& | 4,282 | 16.6% | 56.1% | **26.2%** [19.6, 33.0] | 1.1% |
| 4/4 1-bar Unexpected < 180 BPM, Beat 4& | 412 | 9.1% | 44.3% | **41.3%** [20.4, 62.3] | 5.4% |
| 4/4 1-bar Unexpected ≥ 200 BPM, Beat 2 | 266 | **27.7%** [10.5, 45.1] | 58.8% | 5.6% | 7.9% |
| 4/4 1-bar Unexpected ≥ 200 BPM, Beat 4& | 283 | 13.8% | 44.0% | **13.4%** [0.6, 35.4] | **28.8%** [3.8, 57.3] |
| 4/4 1-bar Bridge/Chorus Seam, Beat 1 | 105 | **4.6%** [0.1, 15.2] | 77.7% | 12.2% | 5.5% |
| 3/4 1-bar Waltzes, Beat 3& pickup | 168 | 5.1% | 38.7% | **48.5%** [22.6, 73.8] | 7.7% |
| 4/4 2-beat Routine, Beat 2& pickup | 5,676 | 17.6% | 60.5% | **20.6%** [15.2, 26.4] | 1.3% |
| 4/4 8-beat Routine, Bar 2 4& pickup | 703 | 17.4% | 47.9% | **28.7%** [11.8, 45.8] | 6.0% |
| 4/4 2-beat Unexpected ≥ 200 BPM, Beat 1 | 289 | **39.1%** [21.4, 56.7] | 37.7% | 14.9% | 8.3% |
| 4/4 2-beat Unexpected ≥ 200 BPM, Beat 2& | 323 | 11.4% | 32.5% | **32.2%** [8.3, 56.7] | **24.0%** [2.2, 52.1] |

</details>

## If you want to go deeper

If this was interesting, here is some of the existing research on musical expectation and jazz improvisation:

- **[Broze & Shanahan (2013)](https://doi.org/10.1525/mp.2013.31.1.32):** analyzed 1,086 digital fake-book standards (1924–1968) to track how jazz harmony drifted away from traditional tonal chord progressions over the century, pushing back on the myth of a sudden 1959 cliff.
- **[Marcus Pearce (2018)](https://doi.org/10.1111/nyas.13654)**, **[Abdallah & Plumbley (2009)](https://doi.org/10.1080/09540090902733756)**, and **[Cheung et al. (2019)](https://doi.org/10.1016/j.cub.2019.09.067):** built the information-theoretic expectation frameworks (blending long-term genre exposure with within-song short-term memory, plus Bayesian surprise) and connected chord uncertainty and surprise to musical pleasure across tens of thousands of pop chords.
- **[Dan Ford (2021)](https://doi.org/10.2979/jazzeducrese.2.1.04):** documented "harmonic anticipation" by hand across Charlie Parker's transcriptions, showing how Parker arrives at upcoming chords before the barline.
- **[Beaty, Frieler, Norgaard et al. (2022)](https://doi.org/10.1037/xge0001107):** used the Weimar Jazz Database to show that jazz improvisers manage real-time working memory using sequencing shortcuts ("easy first") also seen in everyday speech production.

## Acknowledgments and sources

- The [Weimar Jazz Database](https://jazzomat.hfm-weimar.de/) (v2.1, ODbL 1.0), built by Martin Pfleiderer, Klaus Frieler, and the Jazzomat Research Project.
- [mikeoliphant/JazzStandards](https://github.com/mikeoliphant/JazzStandards) for the community iReal Pro jazz standard charts (no formal upstream license; used strictly for analytical transformation).
- [PyMC](https://www.pymc.io/) and [`nutpie`](https://github.com/pymc-devs/nutpie) for fast posterior sampling.

