---
layout: harmonia-home
header_variant: harmonia
title: "PortusSophia™"
description: "PortusSophia™ is an independent research programme asking how the tools we make, the questions we inherit and the people we learn from shape what we can see."
permalink: /
---

<!--
REVIEW CANDIDATE — NOT DEPLOYED
Source: PortusSophia_Main_Site_Candidate_v0_6_Harmonia_Mockup.html (2026-12-30).
The nine content bands and all wording are carried without alteration.
The shared Jekyll shell supplies the existing Harmonia identity, anchor navigation,
canonical styles and two-row footer. Existing site navigation/footer data remain unchanged.
Local CSS carries only the candidate's content composition, typography and swatches.
Embedded HTML retains the section/ARIA structure and authorial punctuation exactly.
-->

<style>
.ps-main-candidate {
  --ps-navy: #0D1B2A;
  --ps-navy-deep: #031522;
  --ps-navy-surface: #132538;
  --ps-navy-border: #28405B;
  --ps-gold: #F0B53F;
  --ps-gold-harmonia: #E9B84E;
  --ps-dark: #1A1A2E;
  --ps-soft: #555555;
  --ps-grey: #CCCCCC;
  --ps-mgrey: #888888;
  --ps-link: #1A61AD;
  --ps-link-dark: #7CB9FF;
  --ps-parchment: #FAF8F5;
  --ps-paper: #F1ECE3;
  --ps-paper-rule: #DDD4C6;
  --ps-copper: #8F6B4D;
  --ps-white: #FFFFFF;
  --ps-text-light: #E7EEF5;
  --ps-muted-light: #B8C3D1;
  --font-serif: Georgia, "Times New Roman", serif;
  --font-sans: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
  --measure: 44rem;
  --shell-max: 76rem;
}

.ps-main-candidate, .ps-main-candidate *, .ps-main-candidate *::before, .ps-main-candidate *::after { box-sizing: border-box; }

.ps-main-candidate {
      margin: 0;
      padding: 0;
      background-color: var(--ps-parchment);
      color: var(--ps-dark);
      font-family: var(--font-serif);
      font-size: clamp(1.03rem, 0.98rem + 0.25vw, 1.15rem);
      line-height: 1.78;
      -webkit-font-smoothing: antialiased;
    }

.ps-main-candidate a:focus-visible,
.ps-main-candidate summary:focus-visible {
      outline: 2px solid var(--ps-gold);
      outline-offset: 3px;
      border-radius: 3px;
    }

.ps-main-candidate .band {
      padding: clamp(2.6rem, 5vw, 4.25rem) clamp(1.25rem, 4vw, 2.5rem);
    }

.ps-main-candidate .band-inner {
      max-width: var(--measure);
      margin: 0 auto;
    }

.ps-main-candidate .band--light {
      background-color: var(--ps-parchment);
      color: var(--ps-dark);
    }

.ps-main-candidate .band--dark {
      background-color: var(--ps-navy);
      background-image: var(--ps-sailcloth-navy);
      background-repeat: repeat;
      background-size: 6px 6px;
      color: var(--ps-text-light);
      border-top: 1px solid rgba(240, 181, 63, 0.35);
      border-bottom: 1px solid rgba(240, 181, 63, 0.35);
    }

.ps-main-candidate .programme-frame--light {
      border-left: 3px solid var(--ps-navy);
      padding-left: clamp(1.1rem, 3vw, 1.75rem);
    }

.ps-main-candidate .programme-frame--dark {
      border-left: 3px solid var(--ps-gold);
      padding-left: clamp(1.1rem, 3vw, 1.75rem);
    }

.ps-main-candidate .strand-label {
      display: inline-block;
      margin: 0 0 0.85rem;
      font-family: var(--font-sans);
      font-size: 0.74rem;
      font-weight: 600;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

.ps-main-candidate .band--light .strand-label {
      color: var(--ps-copper);
    }

.ps-main-candidate .band--dark .strand-label {
      color: var(--ps-gold);
    }

.ps-main-candidate .narrative-divider {
      border: 0;
      border-top: 1px solid var(--ps-paper-rule);
      margin: 2.5rem 0;
    }

.ps-main-candidate h1,
.ps-main-candidate h2,
.ps-main-candidate h3 {
      font-family: var(--font-serif);
      font-weight: 700;
      line-height: 1.28;
      margin-top: 0;
    }

.ps-main-candidate .band--light h1,
.ps-main-candidate .band--light h2,
.ps-main-candidate .band--light h3 {
      color: var(--ps-navy);
    }

.ps-main-candidate .band--dark h2,
.ps-main-candidate .band--dark h3 {
      color: var(--ps-gold);
    }

.ps-main-candidate h1 {
      font-size: clamp(1.85rem, 1.5rem + 1.5vw, 2.45rem);
      margin-bottom: 1.25rem;
    }

.ps-main-candidate h2 {
      font-size: clamp(1.45rem, 1.25rem + 0.9vw, 1.9rem);
      margin-bottom: 1.1rem;
    }

.ps-main-candidate h3 {
      font-size: clamp(1.32rem, 1.16rem + 0.65vw, 1.65rem);
      margin-bottom: 1rem;
    }

.ps-main-candidate p {
      margin: 0 0 1.2rem;
    }

.ps-main-candidate p:last-child {
      margin-bottom: 0;
    }

.ps-main-candidate .opening-questions p {
      font-size: clamp(1.12rem, 1.04rem + 0.4vw, 1.32rem);
      line-height: 1.65;
    }

.ps-main-candidate .band--light .programme-lead {
      font-size: clamp(1.06rem, 1.01rem + 0.28vw, 1.18rem);
      color: var(--ps-dark);
    }

.ps-main-candidate .band--dark .programme-lead {
      font-size: clamp(1.06rem, 1.01rem + 0.28vw, 1.18rem);
      color: var(--ps-white);
    }

.ps-main-candidate .programme-question {
      font-size: clamp(1.15rem, 1.06rem + 0.45vw, 1.34rem);
      color: var(--ps-navy);
      font-style: italic;
      line-height: 1.55;
    }

.ps-main-candidate .rod-inline {
      color: var(--ps-gold);
      font-weight: 700;
    }

.ps-main-candidate .band--dark strong {
      color: var(--ps-white);
    }

.ps-main-candidate .triad {
      margin: 1.6rem 0 0.85rem;
      font-family: var(--font-sans);
      font-size: 0.95rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      color: var(--ps-gold);
    }

.ps-main-candidate .lineage-list {
      list-style: none;
      padding: 0;
      margin: 1.4rem 0 1.6rem;
    }

.ps-main-candidate .lineage-list li {
      padding: 0.85rem 0 0.85rem 1.15rem;
      border-left: 2px solid var(--ps-gold);
      margin-bottom: 0.9rem;
    }

.ps-main-candidate .lineage-list li:last-child {
      margin-bottom: 0;
    }

.ps-main-candidate .epigraph {
      margin: 2rem 0 0;
      padding: 1.15rem 1.4rem;
      border-left: 3px solid var(--ps-gold);
      background: var(--ps-navy-surface);
      color: var(--ps-text-light);
    }

.ps-main-candidate .epigraph footer {
      margin-top: 0.5rem;
      font-family: var(--font-sans);
      font-size: 0.85rem;
      color: var(--ps-muted-light);
    }

.ps-main-candidate .closing-signature {
      background-color: var(--ps-paper);
      color: var(--ps-dark);
      border-top: 3px solid var(--ps-gold);
      text-align: center;
      padding: clamp(2.4rem, 5vw, 3.6rem) clamp(1.25rem, 4vw, 2.5rem);
    }

.ps-main-candidate .closing-refrain {
      font-style: italic;
      color: var(--ps-navy);
      font-size: clamp(1.04rem, 0.98rem + 0.3vw, 1.18rem);
      overflow-wrap: anywhere;
    }

/* Local content integration: keep the mockup's measure under the shared shell. */
.ps-main-candidate h1,
.ps-main-candidate h2,
.ps-main-candidate h3 { max-width: none; letter-spacing: normal; }
.ps-main-candidate p,
.ps-main-candidate ul,
.ps-main-candidate ol,
.ps-main-candidate blockquote { max-width: none; }
.ps-main-candidate .band--light a { color: var(--ps-link); text-decoration: underline; }
.ps-main-candidate .band--dark a { color: var(--ps-link-dark); text-decoration: underline; }
.ps-main-candidate .band--dark a:hover { color: var(--ps-gold); }
@media print {
  .ps-main-candidate .band--dark { background-image: none; }
}
</style>

<div class="ps-main-candidate" markdown="0">
<!-- 1. PROGRAMME INTRODUCTION (Warm Parchment + Navy Rail) -->
    <section class="band band--light" id="programme" aria-labelledby="heading-programme">
      <div class="band-inner">
        <div class="programme-frame--light">
          <span class="strand-label">Independent Research Programme</span>
          <h1 id="heading-programme">PortusSophia™ — A harbor for inquiry and fellowship</h1>
          <p class="programme-lead">PortusSophia™ is an independent research programme asking how the tools we make, the questions we inherit and the people we learn from shape what we can see.</p>
          <p class="programme-question">Many are asking for solutions. PortusSophia™ helps to ask better questions.</p>
        </div>
      </div>
    </section>

    <!-- 2. LINEAGE: We did not arrive alone (Navy Sailcloth) -->
    <section class="band band--dark" id="lineage" aria-labelledby="heading-lineage">
      <div class="band-inner">
        <span class="strand-label">Craft &amp; Inheritance</span>
        <h2 id="heading-lineage">We did not arrive alone.</h2>
        <p>Before there was a finished painting, someone learned to hold a brush. Perhaps someone else held their hand.</p>

        <ul class="lineage-list">
          <li><strong>1853 — John Ruskin · <em>The Nature of Gothic</em></strong> — In <em>The Stones of Venice</em>, volume II, chapter VI, §12, Ruskin asks what happens to the maker when we ask a human hand for the precision of a machine.</li>
          <li><strong>1882 — William Morris · <em>Art, a Serious Thing</em></strong> — On the occasion of a school prize distribution in Leek, Morris spoke of "joy in labour, in creation."</li>
          <li><strong>1883 — William Morris · <em>Art under Plutocracy</em></strong> — At Oxford, Morris spoke of art as "man’s expression of his joy in labour," crediting Ruskin’s teaching. University College records that Ruskin was in the room.</li>
          <li><strong>1892 — William Morris · <em>Preface to The Nature of Gothic</em></strong> — Morris returned to Ruskin’s chapter and wrote the preface for the Kelmscott Press edition.</li>
        </ul>

        <p>The history of an idea can also be a history of hands.</p>
        <p class="triad">Arts ≅ Fellowship ≅ Crafts</p>

        <blockquote class="epigraph">
          <p>«Close enough doors in a universe of windows and the hinge will be revealed.»</p>
          <footer>— James Roy Dennis</footer>
        </blockquote>
      </div>
    </section>

    <!-- 3. GAP-IN-THE-RECORD + TEACHER'S ROOM (Warm Parchment) -->
    <section class="band band--light" id="gap-in-the-record" aria-labelledby="heading-gap">
      <div class="band-inner">
        <div class="opening-questions">
          <span class="strand-label">Gap-in-the-Record</span>
          <h2 id="heading-gap">We have developed extraordinary capacities to measure more.</h2>
          <p>More what?</p>
          <p>How many breaths might we take?</p>
          <p>How might we account for that which takes our breath away?</p>
          <p>The bounded volume and infinite surface of Here≅and≅Now! where what we attend to matters.</p>
          <p>For thousands of years mankind has found new solutions carrying two phrases. "Life can be hard." "We are all human." And as we have busied ourselves to arrive to the next lottery waiting seeking, yearning answers, we sometimes forget the one who asked the right question.</p>
        </div>

        <hr class="narrative-divider">

        <div id="teachers-room">
          <span class="strand-label">Lived Provenance</span>
          <h3 id="heading-teachers-room">Teacher's Room</h3>
          <p>I might have been a sophomore. I was a lower-classman twice as I moved from one district to the other.</p>
          <p>Life was confusing and hard. I had hungered many nights as my troubled mother could only attend to me within her capacity. She taught me how-to-care.</p>
          <p>She remains in my heart.</p>
          <p>Teacher stands in-the-middle of the room front-and-center and asks, "What's the secret of success?"</p>
          <p>His voice commands the room as he is fit and confident.</p>
          <p>He grabs my attention as I am reaching for security.</p>
          <p>He turns-around to face the chalkboard, his wide frame covering his inscriptioning, writes something down and with two horizontal strikes across the surface still not visible to me…</p>
          <p>He turns-around, stepping-aside from the chalkboard and it read <strong>Education…underlined twice.</strong></p>
          <p>He changed my life and he was younger than I am today.</p>
          <p>I don't agree with him in totality Here and Now! but I still appreciate his intent. He cared.</p>
        </div>
      </div>
    </section>

    <!-- 4. PROGRAMME CUT-AWAY 1 — PortusStructura™ (Navy Sailcloth + Gold Rail) -->
    <section class="band band--dark" id="portus-structura" aria-labelledby="heading-structura">
      <div class="band-inner">
        <div class="programme-frame--dark">
          <span class="strand-label">Constellatory Programme</span>
          <h2 id="heading-structura">PortusStructura™</h2>
          <p class="programme-lead">PortusStructura™ explores the relational conditions through which structure becomes legible. Differentiated patterns, relations and transformations afford appreciation of what persists, changes and becomes available through changing conditions.</p>
        </div>
      </div>
    </section>

    <!-- 5. 11:11 (Warm Parchment) -->
    <section class="band band--light" id="eleven-eleven" aria-labelledby="heading-1111">
      <div class="band-inner">
        <span class="strand-label">Lived Provenance</span>
        <h2 id="heading-1111">11:11</h2>
        <p>First day of senior year, 1989. Lean and fit from a summer in Army boot camp, no hair while the other boys sported their mullets, sitting in the back seat, farthest from the entrance, trying not to be noticed.</p>
        <p>She crosses the threshold. Bell rings. Not the school bell, my bell.</p>
        <p>She walks past the first row, the second, the third, arrives at the fourth—my row—passes four desks and sits directly in front of me, turns-around and vibrantly says, "Hi!"</p>
        <p>The long-waiting, wondering, should-I, will-she...the tap, the turn, the phone number. 7 digits in-length to be rotary-dialed later.</p>
        <p>I would come to learn we had lived just a few blocks apart for years, separated by a seam—Troy Ave between school districts. Each day I opened her car door, and as I walked around to my side, she would reach across the wide seat and pull my driver-side lever, as if to say, "I see your effort, I appreciate you, thank you."</p>
        <p>She taught me to make a silent wish every time the clock showed 11:11. And at 1990 senior prom, to Luther Vandross's "Here and Now," a sweetheart, a dance, a song, and a kiss met in a single instance—revealing a reality never to be un-done.</p>
        <p>Thirty-five years of miles, service, loss, and separate lives followed. Each time 11:11 appeared, I made my wish and remembered—never praying for her to return specifically but holding appreciation without obsession. When we finally spoke again decades later, she still had the letters I wrote at eighteen kept carefully in a time box.</p>
        <p>Her faith from above made this possible. My faith Here and Now! sustains. We are towns-apart, not states. We do not embrace, we sometimes occasion to phone at-length and it is good. Caring for each-other best not-beside.</p>
      </div>
    </section>

    <!-- 6. PROGRAMME CUT-AWAY 2 — PortusEthica™ (Navy Sailcloth + Gold Rail)
         Note: Single occurrence of Restraint ≅ Orientation ≅ Discipline on this page -->
    <section class="band band--dark" id="portus-ethica" aria-labelledby="heading-ethica">
      <div class="band-inner">
        <div class="programme-frame--dark">
          <span class="strand-label">Constellatory Programme</span>
          <h2 id="heading-ethica">PortusEthica™</h2>
          <p class="programme-lead">PortusEthica™ explores the relational conditions through which ethical discernment becomes available in fellowship. <span class="rod-inline">Restraint ≅ Orientation ≅ Discipline</span> affords inquiry in which differentiated relations, contributions and consequences may become appreciable without presuming prohibition, resolution or closure.</p>
        </div>
      </div>
    </section>

    <!-- 7. THE WISE-OLD MAN (Warm Parchment) -->
    <section class="band band--light" id="wise-old-man" aria-labelledby="heading-wise-old-man">
      <div class="band-inner">
        <span class="strand-label">Lived Provenance</span>
        <h2 id="heading-wise-old-man">The Wise-Old Man</h2>
        <p>How long does it take to ask a question?</p>
        <p>I was 18 years-old, off-duty from soldiering exercising in the gym on base.</p>
        <p>A strange man, elderly, maybe my age now, approached and asked, "Do you think competition is good?"</p>
        <p>I replied, "Of course!" He nodded and walked away.</p>
        <p>Thirty-seven years later, I recall this encounter vividly and with appreciation.</p>
        <p>He needed not provide me the correct answer but a question that I would revisit through my journey having not-yet a precise answer.</p>
        <p>I wondered why he cared.</p>
        <p>Stepping-aside is Not Not-Present and the nullset contains Not-Unaware.</p>
      </div>
    </section>

    <!-- 8. PROGRAMME CUT-AWAY 3 — PortusLumen™ (Navy Sailcloth + Gold Rail) -->
    <section class="band band--dark" id="portus-lumen" aria-labelledby="heading-lumen">
      <div class="band-inner">
        <div class="programme-frame--dark">
          <span class="strand-label">Constellatory Programme</span>
          <h2 id="heading-lumen">PortusLumen™</h2>
          <p class="programme-lead">PortusLumen™ explores the relational conditions through which legibility itself becomes appreciable. Differentiated interfaces, apertures and means of encounter afford examination of what becomes discernible without presuming the exhaustion of its possibilities.</p>
        </div>
      </div>
    </section>

    <!-- 9. CLOSING SIGNATURE (Warm Paper + Gold Boundary above Deep Navy Footer) -->
    <section class="closing-signature" aria-label="Closing signature">
      <div class="band-inner">
        <p class="closing-refrain">Faith≅Fellowship≅Acceptance≅Joy — Here≅and≅Now!</p>
      </div>
    </section>
</div>
