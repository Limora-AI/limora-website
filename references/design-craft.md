# Design craft

How to arrive at a design that belongs to one product. Read this before you write directions, and again before you write CSS.

## Contents

1. Start from the subject
2. Looks that show up whatever the brief
3. The token plan
4. Review the plan before building
5. Hero, structure and layout
6. Motion
7. Copy
8. States
9. Quality floor
10. CSS hygiene
11. Restraint

## 1. Start from the subject

Distinctive choices come from the subject's own world, never from design trends. Before any visual decision, write down:

- **Who** uses it, in plain words ("a physiotherapist with her own practice", not "SMBs").
- **Where and when** they meet the page (on a phone between two patients, at a desk comparing three tabs).
- **The material of that world:** its objects, tools, places, paper, signage, colors, the words people in it really use.
- **The page's one job:** the single thing a visitor should do or understand.

Every later choice should be traceable to one of these lines. If you cannot say why a color, typeface or layout fits this subject better than another subject, it is a default.

The user's own words always win. If the brief pins down a look, follow it exactly, including when it asks for something from the list below.

## 2. Looks that show up whatever the brief

These are what a model reaches for when nothing pushes back. Each is fine when the brief leads to it, and a tell when it just appears:

- Warm cream page, high-contrast serif headlines, terracotta or clay accent.
- Near-black page with one acid green, electric blue or vermilion accent.
- Purple-to-blue gradients, glows and blurred color blobs.
- Newspaper styling: hairline rules, no radius, dense columns.
- The SaaS card kit: everything chopped into identical rounded cards, one radius everywhere, the same soft grey shadow, three equal feature columns.
- Template chrome: a tracked-out uppercase label above every heading, meta strings joined with middle dots, an arrow appended to every link, 01 / 02 / 03 markers on things that are not a sequence, one headline word set in italic or a second color, a monospace face for small labels, a tinted near-black standing in for black.
- Everything centered and symmetrical, every section the same height and rhythm.
- A stock icon library with a rocket for launch and a shield for security.
- Every section fading and sliding up on scroll, every card lifting on hover.
- Headline made of a big number, a small label and three supporting stats.

Where the brief leaves an axis free, do not spend that freedom on one of these.

## 3. The token plan

Write the plan as a compact token set before any code. Every later value resolves to a token. No value is invented at the point of use.

**Color.** Four to six named hex values: page, surface, text, muted text, one accent, plus a line or border color if needed.
- One accent. It marks the primary action and the active state and nothing else.
- Neutrals come from one family, tinted toward the page color. Never mix warm and cool greys.
- Body text reaches 4.5:1 contrast on its background, large text 3:1. Check the accent on the surface it sits on.
- A dark section inside a light page (or the reverse) needs a reason in the content.
- An established brand keeps its colors. Build the neutrals around them.

**Type.** One family, or two that are clearly different in character. Name each role: display, body, and data or code if the page needs it.
- Choose faces for this subject. The face your framework ships with is not a choice.
- Fonts must be licensed for the web and loadable: a Google Fonts or Fontsource family, or files the user already owns. Self-host or preload, set `font-display: swap`, and give the fallback stack similar metrics.
- Set the scale once: five to seven sizes from one ratio, each with its line height. Headlines are tight (about 1.0 to 1.2), body text is open (about 1.5, a little more for serifs).
- Body lines stay between 45 and 75 characters.
- Use the weights between regular and bold for hierarchy. Large headlines often want slightly negative tracking, small labels slightly positive.
- `text-wrap: balance` on headings, `text-wrap: pretty` on paragraphs, `font-variant-numeric: tabular-nums` where numbers line up.
- When a headline is the visual, treat the type as the design: size, weight, width and line breaks are the composition. Break lines where the thought breaks.

**Spacing.** One scale (for example 4, 8, 12, 16, 24, 32, 48, 64, 96, 128 px) and nothing between its steps. Space between sections comes from the top of the scale, space inside components from the bottom.

**Radius and depth.** One small radius scale. A shape nested inside another with a small gap gets `inner radius = outer radius − gap`; if the result is 2 px or less, leave it square. Shadows imply one light source and are tinted toward the page color, never plain black at low opacity. Use a card only where grouping or elevation says something.

**Layout concept.** One sentence plus an ASCII wireframe of the first screen and one typical section. Decide the alignment (left, centered, or a deliberate mix), the maximum content width, and where the layout breaks its own grid.

**Principles.** Two or three sentences on what makes this page this page.

## 4. Review the plan before building

Take the plan and ask of each part: would I have produced this for any similar brief? Test it by imagining a neighbouring brief (another dentist, another SaaS tool). If the plan survives the swap unchanged, that part is generic. Revise it, and tell the user what you changed and why. Build only after this pass.

## 5. Hero, structure and layout

- **The hero opens with the most characteristic thing in the subject's world,** in the form that suits it: a headline, a picture, the product itself, a live demo, a moment of interaction. Choose it on purpose.
- **Structure is information.** Numbers mark real sequences. Labels, rules, borders and dividers appear where they tell the reader something and nowhere else.
- **Vary the rhythm.** Sections differ in density, width and height according to their content. Three to five benefits is fine as content; three equal cards is only one of many layouts for them (alternating rows, an uneven grid, one large and several small, a list beside a picture).
- **Align across neighbours.** In pricing or comparison columns, titles, prices, lists and buttons start at the same height. Pin buttons to the bottom of sibling cards.
- **Correct optically.** Icons beside text, triangles in circles and text in buttons often need a pixel or two against the mathematical center.
- Use CSS Grid for two-dimensional layout, `min-height: 100dvh` in place of `height: 100vh`, and a max-width container.

## 6. Motion

- One orchestrated moment per page (a load sequence or a single reveal) beats many small effects. Do not put an entrance animation on every section.
- Motion that answers an action is welcome when it shows what changed: opening, expanding, confirming, pressing.
- Animate `transform` and `opacity` only. Give movement a custom deceleration curve such as `cubic-bezier(0.22, 1, 0.36, 1)`; never ship `ease` or `linear` as is. Nothing shorter than 200 ms.
- Trigger on-scroll effects with `IntersectionObserver`, never with an unthrottled scroll listener, and play them once.
- Under `prefers-reduced-motion: reduce`, replace movement with a plain fade or nothing.

## 7. Copy

Words are design material. They exist to make the page easier to understand and use.

- Write from the visitor's side. Name things the way they would. Say what it is and what it does before you praise it.
- Be specific. "Cut the weekly report from four hours to fifteen minutes" beats "save time". If you don't have the specific fact, see the next point.
- **Never invent facts.** Prices, statistics, customer counts, testimonials, client logos, awards and guarantees come from the user or a real source. Where one is missing, put a visible placeholder such as `{{price}}` or `{{testimonial}}` and list the placeholders in your report.
- A button says what happens: "Book a table", "Start the free trial". Never "Submit" or "Learn more". An action keeps one name through the whole flow.
- Sentence case for headings and buttons. Active voice. Plain verbs. Each element does one job.
- Cut filler: "revolutionize", "supercharge", "seamless", "effortless", "cutting edge", "next level", "unlock", "world class".
- Errors say what happened and what to do next, without apology or mood. An empty state invites the first action.
- No placeholder Latin. Write real draft copy in the product's voice and mark what the user must confirm.

### Text that already exists

Text that the user wrote, or that stands on the site being redesigned, has three levels of care. The user picks one; without an answer it is the second.

1. **Keep:** every word stays where it is. Only its type and spacing change.
2. **Rearrange:** every word stays, its place may change. This is layout, not rewriting.
3. **Shorten:** rearrange, then cut.

**Rearranging.** Read the text as a list of statements and note the topic of each. Then:

- **One topic per block.** A paragraph that covers several topics becomes several blocks, cut at sentence borders. A block that is long enough to carry a section gets one.
- **Text goes to its picture or label.** A tile, photo or heading that names a topic with no text of its own gets the sentences that belong to it.
- **Facts leave the prose.** Opening hours, address, phone, prices and dates become structured elements (a list, a table, a line with a link) at the place where a visitor looks for them.
- **Each fact once per place.** The same number twice on one screen is a finding. Remove the repeat; a repeat far away (the footer) may stay.
- **One sentence may lead.** The sentence that says what this is can stand larger above the rest, in its own words.
- **A new section may need a heading.** Take it from the words on the page (a label, a phrase from the text). If you have to write one, keep it to a few plain words and list it in the report as new.
- Sentences are never reworded, merged or reordered inside a topic, and legal lines stay whole.

**Shortening.** Cut repetition, greetings that say nothing, and sentences that restate the one before. Never cut a fact, a name, a legal line or the thing that makes this business different. Build the page with the cuts in place, and show each cut passage beside its original at the stop before the pictures. A cut the user declines goes back in word for word.

**The text map.** Keep `limora/copy.md`: one line per passage of the original, in its old order, with where it went (section), and whether it is unchanged, moved, shortened or removed as a repeat. Nothing may be missing from it. It is shown at the stop before the pictures and goes into the report.

## 8. States

Every interactive element ships complete:

- **Hover** and **pressed** feedback (a shift in background, a 1 px move or a slight scale).
- **Focus:** a visible ring for keyboard users, on every focusable element.
- **Loading:** a skeleton in the shape of the content.
- **Empty** and **error:** composed, inline and specific. Never `alert()`.
- No dead links. A link to `#` is either wired up or removed. The current page is marked in the navigation.

## 9. Quality floor

Build to this without announcing it:

- Works from 360 px to wide desktop. Check at 390 px: no sideways scroll, button text stays inside its button, the primary action is on the first screen.
- Semantic HTML: `header`, `nav`, `main`, `section`, `article`, `footer`, one `h1`, headings in order.
- A skip link, alt text on every meaningful image, empty `alt` on decorative ones, labels on form fields.
- `<title>`, meta description, `og:title`, `og:description`, `og:image`, a favicon.
- Client-side validation on forms, with the error next to the field.
- Footer links to the privacy policy and legal notice. A 404 page with a way back. Cookie consent only where the page really sets non-essential cookies.
- Images have `width` and `height`, load lazily below the first screen, and the hero image is prioritised.

## 10. CSS hygiene

- Define tokens once: CSS custom properties, or the Tailwind theme. Check the Tailwind major version before touching its configuration, because v3 and v4 define themes differently. For any framework API you are not certain of, look up the current documentation first.
- Keep selector weight flat. A type-level rule such as `.section { padding }` and an element-level rule such as `.cta { padding }` cancel each other easily; decide which level owns spacing between sections.
- No inline styles next to classes, no arbitrary one-off values, no `z-index: 9999`. Use a short z-index scale.
- Verify that every import exists in the project's dependencies before using it.

## 11. Restraint

Spend the boldness in one place. Let one element be the thing people remember and keep everything around it quiet. Before you call it done, look at the rendered page (a screenshot tells you more than the code), and take one thing away.
