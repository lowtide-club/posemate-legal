# PoseMate — legal pages

Public Privacy Policy for the PoseMate app, served by GitHub Pages from `main`
(root). Plain static HTML, no build step. Same layout as `clamtone-legal`.

Before submitting to the stores, replace every `[PLACEHOLDER]`:

    grep -rn '\[[A-Z0-9 /]*\]' --include=*.html .

The policy describes the offline build: no INTERNET permission, no ads, no
analytics, no billing. **Rewrite it before shipping a build that turns ads or
billing on** (see `clamtone-legal/privacy-policy` for that version), and update
Play's Data safety form at the same time.
