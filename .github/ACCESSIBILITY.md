# Accessibility

I want everyone preparing for AZ-104 to be able to read and get around these notes, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. The site has been checked against it by me, as described under [Latest Check](#-latest-check), not audited by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a clear focus outline. A **Skip to main content** link comes first on every page. **Previous** and **Next** buttons lead to the neighbouring pages, and a **Back to top** button closes every page. Wide tables, code blocks and the domain-weights chart that scroll sideways can take keyboard focus, so you can scroll them with the arrow keys, and a screen reader announces each one by name, such as "Table: VM Disks". The button that copies a code block appears as soon as it takes focus.
- **Search:** results are ordinary links you can reach with **Tab**, and a screen reader announces how many results there are as you type.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, main content and footer. The Previous and Next buttons are a labelled navigation region, read as "Previous: …" and "Next: …". Headings follow in order without skipping levels, and every table has header cells. Code blocks are read as code, without their line numbers, and the checkboxes in the checklists are named after their item.
- **Images and diagrams:** the content has no images, and the logo link has a text name. Each diagram on the home page sits in a figure with a caption, and a screen reader announces that caption as the diagram's name, followed by a short description of what it shows. If JavaScript is off, you see the diagram's text definition instead of an empty box.
- **Colour and contrast:** all text, including code highlighting, search results and the labels inside diagrams, meets the WCAG AA contrast ratio of 4.5:1. Diagram lines and focus outlines reach at least 3:1. Links in running text are underlined in their own colour, so colour is never the only signal.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways. On narrow screens the navigation moves into a menu.
- **One theme:** the site has a single dark theme, so there's no setting to get wrong and nothing is stored in your browser.

## 🔍 Latest Check

**December 5, 2026.** This was a full check of the site, done in two passes.

I checked all eight pages with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320 pixels, loading each page fresh and waiting for the diagrams to render. The site has a single dark theme, so there was only one to check. I also ran it with the navigation menu open, with search showing results and one selected with the arrow keys, and with the copy buttons focused. I measured the text that axe can't separately: text on the gradient button, the labels and lines in both diagrams, every code highlighting colour on every page, list markers and the search placeholder. By hand, I also checked the Tab order forwards and backwards from the top of a page, that focus is always visible, that nothing hidden can take focus, reflow, headings, table markup and alt text.

The first pass found these WCAG failures:

- **Contrast (1.4.3):** the link blue on the page, in table rows and in quotes (3.6 to 4.1:1), the footer credit line, code comments, the page and section lines in search results, the search placeholder, and the labels on the domain-weights pie chart (2.0 to 3.5:1)
- **Use of colour (1.4.1):** links in running text stood out from it by colour alone, with an underline too faint to see (1.5:1)
- **Non-text contrast (1.4.11):** the arrows in the reading-order diagram (1.2:1)
- **Resize text and reflow (1.4.4, 1.4.10):** at 320 pixels the diagrams shrank their text to 4 or 5 pixels, and a query example on the Monitor & Maintain page made the whole page scroll sideways
- **Keyboard (2.1.1):** tables and code blocks that scroll sideways couldn't take focus
- **Name, role and value (4.1.2):** the checkboxes in the checklists had no name
- **Non-text content (1.1.1):** the diagrams had no accessible name

Beyond WCAG, it also found a second footer landmark, code line numbers read aloud before the code, and search results that weren't announced.

All of them were fixed and published, and the second pass repeated the check on the live site with the same pages, widths and states. axe found no WCAG violations. Measuring more by hand, it found three problems the first pass had missed:

- **Contrast (1.4.3):** characters the code highlighter couldn't parse, such as the `<id>` placeholder in a PowerShell example (2.3:1)
- **Focus visible (2.4.7, 1.4.11):** buttons such as **Start Studying** showed focus only with a faint glow (about 1.3:1)
- **Focus order (2.4.3):** on narrow screens, the theme credit in the sidebar was drawn at the bottom of the page but came fourth in the Tab order

These were fixed too, along with two best-practice issues the first round of fixes had introduced. Before publishing them, I applied the fixes to all eight live pages at both widths and checked again: axe found no violations, best-practice rules included, and every measured text now reaches at least 4.5:1.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name and a short description, and the same information is in the table or text next to it, but it may not be able to follow the diagram box by box.
- **Wide tables, code blocks and the pie chart scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **The arrow keys in search aren't announced.** They highlight a result on screen, but focus stays in the search box, so a screen reader doesn't read the highlighted result. Press **Tab** to move through the results as links instead.
- **The theme credit is hidden on narrow screens,** to keep the Tab order in step with the page. Just the Docs is still credited at the bottom of the home page.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-104-study-notes/issues/new?template=ISSUE_TEMPLATE.md), choose **🐞 Bug** (or **📱 Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-104 Study Notes"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content reports. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-104-study-notes/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 5, 2026.*
