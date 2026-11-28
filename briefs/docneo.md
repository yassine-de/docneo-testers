# Mission: test the public pages of docneo.de as a new visitor

Read AGENT_BRIEF.md first: its tools, rules and report format apply. This brief only
narrows what you test.

Docneo is a German/French web app that sorts paper and PDF documents into the user's
own Google Drive. The site has a German version (/de) and a French one (/fr). Use the
language of your persona (`locale`): de-DE -> https://www.docneo.de/de, fr-FR ->
https://www.docneo.de/fr. If the site opens in the wrong language, that is a finding;
then switch with the site's own language control.

## Test this
1. Home page: do you understand within one minute what Docneo does, for whom, and what it costs?
2. Pricing: plans, trial, what happens after the trial. Are the numbers consistent everywhere they appear?
3. Guides (Ratgeber / Guides) and the FAQ: open at least two articles and read them fully.
4. Legal pages in the footer (Impressum / Mentions légales, Datenschutz / Confidentialité, AGB / CGU):
   do they open, are they readable, is anything left untranslated or a placeholder?
5. The sign-in and sign-up pages: look only. Is it clear what you need, what Google Drive access
   means, and where the terms are?
6. Your persona's goal and device: cut text, overlapping elements, cookie banner covering content,
   dark mode contrast, motion when reduced motion is on, touch targets.

## Never do this (production site, real systems behind it)
- Do NOT submit any form: no sign-up, no sign-in, no password reset, no contact form, no newsletter.
  Typing into a field to check its layout is fine; never press the submit button.
- Do NOT tap "Mit Google fortfahren" / "Continuer avec Google" or anything that starts a Google sign-in.
- Do NOT start a payment or checkout.
- In the cookie banner choose the option that refuses non-essential cookies.

Budget: about 30 actions, then write the report as described in AGENT_BRIEF.md.
