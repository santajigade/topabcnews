# Top ABC News (topabcnews.com)

Static Astro news site. Every push to `main` builds and deploys to Hostinger by FTP (`.github/workflows/deploy.yml`). Live about 2 minutes after push.

## Repo layout
- `src/content/posts/*.md` : news articles (one file each, HTML or Markdown body)
- `src/content/pages/*.md` : static pages (about, privacy, contact...)
- `public/images/posts/` : featured images for new posts (made by `scripts/make_image.py`)
- `public/wp-content/uploads/` : images of old migrated WordPress posts
- `src/lib/site.ts` : site name, categories, header menu (`NAV`), AdSense id. A new category also needs a colour in `scripts/make_image.py`.

## Writing a news post (auto publishing run)

0. **Focus and volume (changed 2026-11-30).** The site is now a focused India utility site, not a general news site, because Google was not indexing general world, tech, sports and entertainment news from a new site. Write **at most 2 articles per run** (2 runs a day, so 2 to 4 a day). Publishing 1 strong article, or none, is better than adding a weak one.
1. **Avoid duplicates.** List titles of the last 10 days first (sorted by the `date` field, not file time):
   `grep -H '^date:' src/content/posts/*.md | sort -t: -k3 -r | head -80 | cut -d: -f1 | xargs grep -h '^title:'`
   Never cover a topic already covered. If an existing post on the topic has a genuine new development, use step 4c (update it) instead.
2. **Pick topics ONLY from these 3 categories:**
   - **Yojana**: central and state government schemes for Indian citizens. Eligibility, benefits, documents, how to apply online and offline, status check, installment dates, helpline. Example: "PM Kisan 22nd Installment Date, Status Check and eKYC Steps".
   - **Education**: Sarkari recruitment notices (posts, vacancies by category, age limit, qualification, fees, salary, selection process, how to apply, last date), exam dates, admit cards, answer keys, results, cut offs, scholarships, admissions.
   - **Finance**: practical money guides for Indian households. Income tax, ITR, PAN, Aadhaar, UPI, EPF, PPF, small savings interest rates, bank FD rates, RBI rate decisions explained for home loans and EMIs, gold and fuel price changes, new rules from the 1st of the month, how to do X online (with steps).
   Do NOT write World, Technology, Sports, Health, Science, Entertainment, Bollywood or Automobile articles any more. A tech or health story is allowed only when it is a practical Indian how-to that fits Finance or Education (for example a DigiLocker or UPI step by step guide); then use that category.
   **How to find topics:** official sources first: pib.gov.in press releases, myscheme.gov.in, state portals, the official sites of UPSC, SSC, IBPS, RRB, state PSCs, NTA, CBSE, PSUs (recruitment pages), incometax.gov.in, rbi.org.in, npci.org.in, epfindia.gov.in. Major Indian outlets (Times of India, Indian Express, Hindustan Times, The Hindu, Economic Times, Mint) only for ideas and cross checks. Prefer topics with steady search demand (a recruitment with a last date, a scheme people apply for, a rule change that affects everyone) over one day news.
   **Value add:** before writing, name in one line what a reader gets here that the official notice and the top Google result do not give as clearly (for example: all dates and fees in one table, step by step apply process with screenshots described in words, who is eligible explained with examples, a comparison with last year).
3. **Research** with web search. Use at least 2 reliable sources (official sites like pib.gov.in, rbi.org.in, who.int, federalreserve.gov, company press releases, and major Indian or international news outlets). Every number, date, price and name must come from a source you actually read in this run. If you cannot verify a fact, leave it out. Do not rely on Substack, personal blogs, coaching sites or small unknown news blogs; prefer the original official notice or a major outlet.
4. **Write** an original article, 750 to 1100 words, in simple English for Indian and international readers. Write for ordinary Indian readers, including first time applicants: explain every step and term simply.
   - Structure: short intro paragraph answering what/when/why, then 3 to 6 `##` sections, a "Key highlights" bullet list or a table where useful, and a short conclusion.
   - **Original value section (required).** Every article must have at least one `##` section that the sources do not provide in that form, built only from verified facts: for example what it means for Indian readers (prices, students, travellers, investors, job seekers) with real numbers, IST timings, a step by step how-to (apply, check, watch, claim), a comparison table with earlier years or rival options, or a short explainer of background terms. Never invent an angle or a number to fill it; if no genuine value section is possible, pick a different story.
   - **Reader FAQ for utility stories.** Yojana, Education, Finance and Automobile articles end with a `## <Topic>: Common Questions` section of 3 or 4 short questions that people really type into Google (for example "How to check PM Kisan status?", "What is the age limit for ...?"), each answered in 1 to 3 sentences from verified facts only. Skip a question rather than guess. Other categories add an FAQ only when the story naturally raises questions.
   - **Facts first.** Put the most important verified numbers (dates, amounts, eligibility, deadlines, prices) in the first 2 paragraphs or in a small table near the top, so a reader gets the answer without scrolling.
   - Vary the structure between articles. Do not give every post the same section pattern, the same "Key highlights" list or the same closing style.
   - Do not copy sentences from sources. Rewrite fully in your own words. Quotes max 1 per source, under 15 words.
   - Headings must be specific to the story (e.g. "What the RBI Decision Means for Home Loans"). Never use generic AI style headings like Conclusion, Final Takeaway, Final Thoughts, Summary, Key Takeaways, Wrapping Up, The Bottom Line, In Conclusion.
   - Never start the body with an H1 (the title is already the H1). Use `##` and `###` only.
   - Avoid AI cliches such as "in today's fast-paced world", "delve", "game-changer", "it is worth noting", "landscape", "navigate".
   - Never use em dash or en dash characters. Hyphens inside words are fine.
   - No clickbait, no invented quotes, no speculation presented as fact.
   - Health / Finance / Yojana: add one line at the end saying it is general information, not professional advice.
   - Do NOT write a Sources or References section. Keep all sources in the frontmatter `sources` field (hidden on the site, used as a record).
   - Add 2 or 3 external links inside the text to high authority sites only: official government sites (gov.in, nic.in, pib.gov.in, rbi.org.in, sebi.gov.in, and other countries' official .gov sites), official company or international organisation sites (who.int, imf.org, un.org, etc.), and major outlets (The Hindu, Indian Express, Times of India, Hindustan Times, Economic Times, Mint, Reuters, AP, BBC, Al Jazeera, CNN, Bloomberg, The Guardian, CNBC, ESPNcricinfo, ESPN). Put the link naturally on a relevant phrase, never on words like "click here" or "source". Format: `<a href="https://..." target="_blank" rel="noopener">anchor text</a>`. Never link to blogs, aggregators or competitor news blogs.
   - Tables are fine and display full width.
   - Add 1 or 2 internal links to related older posts on the site when relevant (`/slug/`).
4b. **Quality check before saving.** Answer these honestly for each article. If any answer is no, fix it, and if it cannot be fixed, drop the article:
   - Would a reader learn something here that the top Google result for this story does not tell them as clearly?
   - Is every number, date and name traceable to a source in the `sources` field?
   - Does the original value section contain real facts, not general filler?
   - Is the title specific and honest (no exaggeration, no question bait)?
   - Is it clearly different from every article published on this site in the last 7 days?
4c. **Update instead of repeating.** If a story covered in the last 30 days has a genuine official development (result declared, deadline extended, scheme amount changed, launch price announced), update that existing post instead of writing a new one: add a short `## Update (<date>)` section near the top with the new facts and sources, add the source to `sources`, and set `updated:` in the frontmatter to the current IST time. Never change the slug or the original date. An update counts toward the 2 per run limit. This is the only case where an older post may be edited during a writing run.
5. **Featured image**: `python3 scripts/make_image.py <slug> "<Title>" <Category>` (prints the image path). Never download photos from news sites.
6. **Save** as `src/content/posts/<slug>.md` with this frontmatter:

```md
---
title: "Headline, 55 to 70 characters, main keyword first"
slug: "lowercase-hyphenated-slug"
description: "Meta description, 140 to 160 characters"
date: 2026-11-06T10:30:00+05:30
category: "Technology"
tags: ["tag one", "tag two"]
keywords: "main keyword, secondary keyword"
image: "/images/posts/lowercase-hyphenated-slug.webp"
imageAlt: "Short description of the image"
author: "Santaji Gadepatil"
sources:
  - name: "Source name"
    url: "https://..."
---
```
   `date` = current IST time. `category` must be exactly one of the 11 names above. Slug: only a-z, 0-9 and hyphens, max 8 words.
7. **Build check**: `npm ci` (first time) then `npm run build`. Fix any error before committing.
8. **Commit and push** to `main` with message `news: <short title>` (one commit for the whole batch is fine). Pushing publishes.

## Do not
- Do not edit or delete migrated old posts or pages unless asked (the only exception is step 4c updates to posts from the last 30 days).
- Do not change workflows, `.htaccess` or design files during a writing run.
- Do not write about topics in a way that targets private individuals, or publish rumours about deaths, crimes or health of named people without official confirmation.
