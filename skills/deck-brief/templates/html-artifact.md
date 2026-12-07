# Deck brief parts for an HTML artifact deck

Snippets for adding a brief to a single-file HTML deck (a Claude artifact or any self-contained page). Every deck's presenter is different, so these are parts to fit, not a script to run. They assume the common pattern: each slide is a `section.frame`, a script collects them into a `frames` array, `go(i)` shows slide `i`, and a bar at the bottom holds buttons like Slides and Notes. Rename to match the deck.

Fit the styling to the deck's own variables. The snippets use `--brief-accent` (a strong accent colour) and `--brief-ink` (text on that accent); set them once, from the deck's palette.

## 1. Pointer in the head

Right after the viewport `<meta>`, so a reader sees it in the first lines of the file:

```html
<meta name="deck-brief" content="0.3; the brief is the appendix frame (data-appendix, #brief) at the end of this file; slides carry data-slide IDs that match its headings">
```

Descriptive, never directive. Don't use an HTML comment: readers' tools flag comments in shared documents.

## 2. Slide IDs

Add `data-slide="<id>"` to every frame: short, lowercase, hyphenated, unique, taken from the slide's title (`investment-round`, `prediction-3`). Don't change an ID once the deck is shared. For slides a script builds from data, derive the ID from the data in the template:

```js
const slug=s=>String(s).toLowerCase().replace(/&/g,"and").replace(/[^a-z0-9]+/g,"-").replace(/^-|-$/g,"");
// in the template: data-slide="award-${slug(a.name)}"
```

## 3. Cover footnote

On the cover, small and quiet, in the deck's caption style:

```html
<p class="cfoot">The evidence behind each slide is in the deck brief at the end.</p>
```

## 4. Bar button and panel

The button sits in the bar beside Slides. It says "Brief" with a small accent dot, and on the last two presented slides it becomes a filled "This deck has a brief" pill that pulses twice. The panel copies the deck's link and opens the brief.

```html
<button class="briefb" id="briefB" aria-expanded="false" aria-controls="briefP" aria-label="This deck has a deck brief" title="This deck has a deck brief"><span class="bs">Brief</span><span class="bl">This deck has a brief</span></button>
```

```html
<div class="panel" id="briefP" hidden>
  <h3>This deck has a deck brief</h3>
  <p>Behind every slide: the evidence, where it came from, how sure we are, and what the slide leaves out.</p>
  <p>Give this deck's link to Claude, or any assistant that can open it, and ask about any slide.</p>
  <div class="linkrow"><input id="briefUrl" readonly value="DECK_URL" aria-label="Link to this deck"><button class="pbtn" id="copyUrl">Copy link</button></div>
  <button class="pbtn pri" data-go-brief>Open the brief</button>
  <small id="copyMsg">Readers need access to this deck for their assistant to open it.</small>
</div>
```

```css
.bar .briefb{display:inline-flex;align-items:center;gap:8px}
.bar .briefb::before{content:"";width:8px;height:8px;border-radius:50%;background:var(--brief-accent)}
.briefb .bl,.briefb.loud .bs{display:none}
.briefb.loud .bl{display:inline}
.bar .briefb.loud{background:var(--brief-accent);border-color:var(--brief-accent);color:var(--brief-ink);animation:bpulse 1.8s .5s 2}
.bar .briefb.loud::before{background:var(--brief-ink)}
@keyframes bpulse{0%{box-shadow:0 0 0 0 color-mix(in srgb,var(--brief-accent) 60%,transparent)}100%{box-shadow:0 0 0 18px transparent}}
@media (prefers-reduced-motion:reduce){.bar .briefb.loud{animation:none}}
.linkrow{display:flex;gap:8px;margin:12px 0}
.linkrow input{flex:1;min-width:0;font:13px ui-monospace,monospace;padding:8px 10px;border-radius:10px}
```

The bar must already hide in full screen, so the room never sees the button. Check that it does.

## 5. "This deck comes with a brief" slide

The last presented slide. A heading, two short paragraphs, an "Open the brief" button, the deck's link with a copy button, and three example questions a reader might ask about this deck, written as the reader's own questions:

```html
<section class="frame" data-slide="about-this-deck" data-title="This deck comes with a brief"><div class="slide">
  <h2>This deck comes with a <b>brief</b></h2>
  <p>Behind every slide: the evidence, where it came from, how sure we are, and what the slide leaves out.</p>
  <p>Give this deck's link to <b>Claude</b>, or any assistant that can open it, and ask about any slide. Prefer to read it yourself? It's the last page.</p>
  <button class="go" data-go-brief>Open the brief</button>
  <div class="urlrow"><span class="url">DECK_URL</span><button class="cp" data-copy="DECK_URL" aria-label="Copy this deck's link" title="Copy link"><svg viewBox="0 0 24 24" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="9" y="9" width="12" height="12" rx="2"/><path d="M5 15V5a2 2 0 0 1 2-2h10"/></svg><span class="cpd" aria-hidden="true">Copied</span></button><span class="sr" aria-live="polite"></span></div>
  <div class="ask"><span class="mark" aria-hidden="true">Brief</span><small>Things to ask</small>
    <div class="q">QUESTION ONE</div><div class="q">QUESTION TWO</div><div class="q">QUESTION THREE</div></div>
</div></section>
```

```css
.urlrow{display:flex;align-items:center;gap:12px}
.cp{all:unset;cursor:pointer;display:inline-flex;align-items:center;gap:6px;padding:8px;border-radius:10px}
.cp:focus-visible{outline:3px solid var(--brief-accent);outline-offset:2px}
.cpd{display:none;font-weight:600;color:var(--brief-accent)}
.cp.ok svg{display:none}.cp.ok .cpd{display:inline}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0)}
.ask .mark{width:104px;height:104px;border-radius:50%;background:var(--brief-accent);color:var(--brief-ink);display:grid;place-items:center;font-weight:800;font-size:26px;rotate:-8deg}
```

Pick questions the brief can answer well: a number's source, which visuals are illustrations, an open question.

## 6. The appendix frame

The very last frame. One frame, however long the brief: the `<pre>` scrolls.

```html
<section class="frame" data-appendix data-slide="deck-brief" data-title="Appendix · Deck brief" data-notes="The deck brief, as raw Markdown. Not presented."><div class="slide">
  <div class="k"><span>Appendix · Deck brief · not presented</span><span>deck-brief 0.3</span></div>
  <pre class="brief" tabindex="0" aria-label="Deck brief">BRIEF_MARKDOWN</pre>
</div></section>
```

```css
.brief{margin:0;flex:1;min-height:0;overflow:auto;background:#fff;border-radius:20px;padding:30px 36px;font:15px/1.55 ui-monospace,monospace;white-space:pre-wrap;overflow-wrap:anywhere}
```

Escape only `&`, `<` and `>` in the Markdown (Python: `html.escape(brief, quote=False)`). Escaping quotes turns every `"` into `&quot;` in the raw file, which is what readers' tools see.

## 7. Presenter changes

```js
const pres=frames.filter(f=>!f.hasAttribute("data-appendix")),
      lastPres=frames.indexOf(pres[pres.length-1]),
      appx=frames.findIndex(f=>f.hasAttribute("data-appendix"));
document.querySelectorAll("[data-go-brief]").forEach(b=>b.dataset.go=appx);
const briefB=document.getElementById("briefB");
```

- **Counter and progress:** count presented slides only, and show "Brief" on the appendix: `cnt.textContent=i>lastPres?"Brief":\`${i+1} / ${pres.length}\``.
- **Button:** in `go(i)`, `briefB.classList.toggle("loud",i>=lastPres-1)`.
- **Skip the appendix:** next stops at `lastPres` (`if(cur<lastPres)go(cur+1)`), and End goes to `lastPres`.
- **Address:** `#brief` opens the appendix; write `#brief` to the address bar when it's shown.
- **Panels:** opening the brief closes the Slides and Brief panels.
- **Copy:**

```js
document.getElementById("copyUrl").onclick=()=>{const u=document.getElementById("briefUrl"),m=document.getElementById("copyMsg");
  const done=ok=>{m.textContent=ok?"Link copied.":"Couldn't copy here: select the link and copy it.";if(!ok)u.select()};
  try{navigator.clipboard.writeText(u.value).then(()=>done(true),()=>done(false))}catch(e){done(false)}};
document.querySelectorAll("[data-copy]").forEach(b=>b.onclick=()=>{const sr=b.parentNode.querySelector(".sr"),
  done=ok=>{if(ok){b.classList.add("ok");sr.textContent="Link copied.";setTimeout(()=>{b.classList.remove("ok");sr.textContent=""},1600)}
  else{const r=document.createRange();r.selectNodeContents(b.parentNode.querySelector(".url"));getSelection().removeAllRanges();getSelection().addRange(r);sr.textContent="Couldn't copy here: the link is selected."}};
  try{navigator.clipboard.writeText(b.dataset.copy).then(()=>done(true),()=>done(false))}catch(e){done(false)}});
```

The clipboard can be blocked inside a sandboxed preview; the fallbacks select the link instead.

## 8. The link

The deck's URL isn't known until the first publish. Publish once, then fill in `DECK_URL` and publish again.
