# Page strategy

What the site says and in which order, decided before anything is drawn or coded.

## Contents

1. One job per page
2. The brief
3. Which kind of site
4. Sections of a landing page
5. Rules that make a page convert
6. Writing the page
7. Search and sharing
8. What to show before building

## 1. One job per page

A page that tries to serve everyone serves no one. Fix three things for each page:

**one offer, one audience, one primary action.**

A homepage may point to several paths, but it still has one action it wants most. A landing page has exactly one.

## 2. The brief

Read what the user already gave you: the request, files in the folder, an existing brand, anything you remember about them. Then ask for what is missing in **one batch**, not one question at a time.

**Purpose**
- What is the offer, exactly? What does someone get?
- What is the one action (book, buy, sign up, call, join a waitlist, download)?
- Where does that action lead (a form, a calendar link, a checkout, an email address)?

**Audience**
- Who is it for, in plain words?
- What are they trying to get done, and what stops them saying yes today?
- How do they arrive (search, an ad, a link in a profile, word of mouth) and what do they already know?

**Material**
- Proof that is real: customer quotes, numbers, client names, press, certificates.
- Pictures that are real: the product, the place, the people, screenshots, a logo.
- Facts: prices, opening hours, address, guarantees, terms.

**Constraints**
- An existing brand (colors, typefaces, logo, tone) or a free hand?
- A technical preference, and where the site will be hosted?
- The language of the site.

If the user cannot or does not want to answer, make a sensible assumption, state it in one line and carry on. Never stall the build on a missing answer, and never fill a gap in *Material* with something invented: missing proof and missing facts become visible placeholders (`{{price}}`, `{{testimonial}}`).

## 3. Which kind of site

Pick one and say why in a sentence.

| Kind | Use when |
|---|---|
| **Landing page with sections** | One offer that a first screen and a few sections can explain. The usual case. |
| **Long story page** | The visitor is sceptical or the offer is new, and needs to be walked through an argument. |
| **Short action page** | The visitor already wants it (a waitlist, a download, an invitation). One screen, one form. |
| **Small site** | A business with several things to say: home, services or products, about, contact. Three to six pages sharing one system. |

For a small site, design and build the homepage first and get it approved. The other pages reuse its tokens, components and pictures' style.

## 4. Sections of a landing page

A starting order. Leave out what the offer does not need, and add nothing just because pages usually have it.

**First screen**
1. A headline that says what this is and for whom.
2. One or two sentences that make it concrete.
3. The primary action, named by what the visitor gets.
4. One sign of trust, if a real one exists (a client name, a number, a short quote).
5. The most characteristic thing from the subject's world: the product, a picture, a demonstration.

**The argument**
6. The problem as the visitor would describe it, and how this answers it.
7. What they get: three to five outcomes, each tied to something concrete.
8. How it works, as steps only if it really is a sequence.
9. Proof, placed next to the claim it supports.

**Removing doubt**
10. Questions people really ask, answered plainly. Move this up for offers with high friction.
11. What makes saying yes safe, if true: a free trial, no card needed, cancel anytime, a guarantee.
12. The primary action again, worded exactly as at the top.

## 5. Rules that make a page convert

- **Keep the promise from the source.** A visitor from an ad or a search result should see the same promise in the headline they clicked on.
- **One primary action.** No competing buttons on the first screen. A secondary link is quiet text.
- **Outcome before feature.** Say what changes for the visitor, then how.
- **Proof beside the claim,** never collected at the bottom.
- **Objections get their own space.** If price, effort or trust is the obstacle, answer it where it arises.
- **The page reads on a phone.** Most first visits happen there. The first screen at 390 px shows the headline and the action.

Things that sink a page: a vague headline, several equal buttons, a long list of features with no outcomes, proof that looks invented, a form that asks for more than the action needs.

## 6. Writing the page

Write the real copy before designing. The copy is the content the design is built around, and its length decides the layout.

- Follow the copy rules in `design-craft.md` section 7.
- Text the user handed over (a document, an old site, a flyer) is theirs. Arrange it as that section describes under "Text that already exists": one topic per section, facts out of the prose, each fact once per place. Ask before you shorten or reword it.
- The headline is a plain statement someone could repeat to a friend. Try three versions that differ in angle (the outcome, the audience, the difference from the alternative) and pick the most specific.
- Write in the site's language, in the voice the audience uses.
- Every factual claim is either from the user or marked as a placeholder.
- Draft the alt text of each planned picture now. It doubles as the first line of its image prompt.

## 7. Search and sharing

- A page meant to be found gets a specific `<title>` (about 50 to 60 characters), a meta description (about 150), one `h1`, descriptive link text, and the questions section in plain question and answer form. Add FAQ or local business structured data only when the content truly matches the type.
- A page for a single campaign or a time-limited offer gets `noindex`.
- Every page gets `og:title`, `og:description` and `og:image`, and a favicon.

## 8. What to show before building

Show the user this, briefly, and wait for their answer together with the directions. The image plan comes later, on the built site:

1. The kind of site and why.
2. The outline: sections in order, one line each.
3. The first screen's copy in full: headline, supporting sentences, the action, the sign of trust.
4. One line per further section on what it will say.
5. Every assumption you made and every placeholder that needs their material.
