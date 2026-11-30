# Hogwarts: presentation and defence guide

Use this guide to explain the current project. File links open the source; search for the listed element, selector or function to find the example.

## Start with this explanation

> This is a six-page website about Hogwarts. HTML provides the content and its meaning, CSS controls appearance and responsive layouts, and JavaScript adds the invitation letter, sorting quiz and reading-progress bar. The site uses local images and plain JavaScript, with no framework, database or build step.

To present it, open `index.html` in a browser, or run this command from the project folder:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8765/>. Stop the server with **Ctrl+C** afterwards. The server only serves files; it does not calculate quiz results.

## File map

| File or folder | Purpose | Useful starting point |
| --- | --- | --- |
| [index.html](index.html) | Home page, castle image and acceptance letter. | `#home`, `#invitation`, `#letter` |
| [journey.html](journey.html) | Three stops: train, castle entrance and Great Hall. | `ol.journey-stops` |
| [history.html](history.html) | History, links to sources and school facts. | `.columns`, `.archive-record table` |
| [houses.html](houses.html) | Four houses, founders, banners and descriptions. | `.houses`, `article.house` |
| [study.html](study.html) | Library, five subjects and three stages of study. | `.education-opening`, `.subject-list`, `.school-years` |
| [sorting.html](sorting.html) | HTML containers for the five-question sorting quiz and its result. | `#quiz`, `#quiz-choices`, `#result`, `noscript` |
| [style.css](style.css) | Shared colours, typography, spacing, layouts, states and media queries. | `:root`, `.columns`, `.houses`, `@media` |
| [script.js](script.js) | Scroll progress, opening/closing the letter, quiz scoring and rendering. | `refreshLayout()`, `initInvitation()`, `initQuiz()` |
| [assets/scenes/](assets/scenes/) | WebP images of the castle, train, entrance and Great Hall. | `arrival.webp` is the home-page castle image. |
| [assets/houses/](assets/houses/) | Four WebP banners used in the gallery and quiz results. | File names match each house's `slug` in JavaScript. |
| [assets/editorial/](assets/editorial/) | WebP letter, library and sorting-hat images, plus the decorative SVG ornament. | `chapter-ornament.svg` |
| [assets/hat.svg](assets/hat.svg) | Browser-tab icon and small icon beside the link to the quiz. | `<link rel="icon">` |
| [README.md](README.md) | Running instructions, design details and earlier verification records. | This guide's verification section records the new checks separately. |

## Course requirements checklist

All eight requirements are implemented in the HTML/CSS. JavaScript adds optional interaction.

| Requirement | File and example | What to explain |
| --- | --- | --- |
| Headings (заглавия) | Every HTML page: one `h1`. `study.html`: `h2#subjects-title` and `h3` subject names. | Heading levels describe the content hierarchy. CSS controls their size. |
| Paragraphs (параграфи) | `history.html`: `.columns p`; `index.html`: `.letter p`. | `<p>` groups a paragraph. `<br>` only adds a line break within existing content. |
| Hyperlinks (хипервръзки) | Every page: `.site-header nav a`; `history.html`: `.columns a`; `index.html`: `a[href="#invitation"]`. | Relative links connect pages; absolute URLs lead to other sites; fragment links target an `id`. |
| Tables (таблици) | `history.html`: `.archive-record table`, `caption`, `tbody`, `tr`, `th[scope="row"]`, `td`. | The caption names the table. Each row pairs a heading with a value. |
| Lists (списъци) | `study.html`: `ul.subject-list` and `ol.school-years`; `journey.html`: `ol.journey-stops`. | `ul` groups items without a required sequence; `ol` represents an ordered sequence; each item is an `li`. |
| Images (изображения) | `study.html`: `.library-image img` and `figcaption`; other pages also use `img`. | `src` selects the file; `alt` describes meaningful content; dimensions reserve the image's aspect ratio. |
| Multi-column text (многоколонен текст) | `history.html`: `div.columns`; `style.css`: `.columns { column-count: 2; }`. | One text flow continues down the first column and then down the second. At widths up to 760px, it becomes one column. |
| External CSS (външен CSS файл) | Every page's `head`: `<link rel="stylesheet" href="style.css">`. | One stylesheet provides consistent styling across all six pages. |

## Defence notes

### 1. HTML structure and accessibility

- `<!DOCTYPE html>` selects modern HTML rendering. `lang="bg"` identifies Bulgarian content; individual English labels use `lang="en"`. UTF-8 supports Cyrillic characters.
- `head` contains metadata, the browser-tab title, stylesheet link and script reference. `body` contains visible content.
- `header` and `nav` provide navigation; `main` contains the page's main content; `section` groups related content; `footer` contains project information and source links.
- Each page has one `h1`. Lower heading levels introduce sections and subsections. A `class` can be reused for styling; an `id` identifies one element within a page.
- The shared header/footer are written in each HTML file. This keeps navigation available without JavaScript; editing the common menu means updating all six files.
- Native links navigate; native buttons perform actions. Keyboard users can activate them without separate mouse-only handlers. `aria-current="page"` identifies the current page.
- Meaningful images have descriptive `alt` text. Decorative ornaments have empty `alt` text and are hidden from assistive technology. `figcaption` is a visible caption.
- List markers are hidden with CSS, but the `ul`, `ol` and `li` structure remains. `role="list"` helps retain list announcements in browsers that otherwise suppress them when markers are removed.

### 2. Columns, Grid and Flexbox

These three techniques have different jobs in this project:

| Technique | Actual example | Explanation |
| --- | --- | --- |
| CSS multi-column text | `.columns` on the history page | The browser flows continuous text between columns, like a newspaper. A paragraph may continue in the next column. This satisfies the multi-column-text requirement. |
| CSS Grid | `.houses`, `.school-years`, `.education-opening` | Places separate elements in rows and columns. The three study stages are separate grid items, not a single flowing text column. |
| Flexbox | `.site-header`, `nav`, `.photo-caption` | Aligns items along a row or column; navigation can wrap when space is limited. |

The invitation also uses Grid to put the photo and letter in the **same cell**. Both contribute to the reserved height. Changing their opacity does not collapse the layout.

### 3. Responsive CSS

- The viewport meta tag makes CSS layout use the device's width.
- Variables in `:root`, such as `--gold`, keep repeated values consistent. `var(--gold)` reads that variable.
- `clamp(minimum, preferred, maximum)` lets sizes grow with the viewport within limits. `max-width: 100%` helps images fit their containers.
- Media queries override selected rules when their conditions match. Smaller-screen rules appear after the base styles.

| Condition in `style.css` | Main effect |
| --- | --- |
| Width up to 1000px | Education introduction stacks; the house gallery changes from four columns to two. |
| Width up to 760px | Main side-by-side layouts stack; history becomes one text column; subjects and study stages stack; the header becomes a column. |
| Width up to 440px | Navigation spacing, some text and quiz-result images become smaller. |
| Width up to 359px | House gallery becomes one column. |
| Height up to 520px and width at least 761px | Home-page title and spacing become more compact for short, wide viewports. |
| `prefers-reduced-motion: reduce` | Animations, transitions and smooth scrolling are disabled. |

### 4. Script loading, state and click events

`<script src="script.js" defer></script>` downloads the script while HTML is parsed and runs it after parsing. The elements therefore exist when the script looks them up.

The same script runs on all six pages. `initInvitation()` returns immediately if `#invitation` is absent; `initQuiz()` does the same if `#quiz` is absent.

`addEventListener('click', handler)` registers a function to run when a control is activated. State variables remember the current situation: `letterOpen`, `scores` and `questionIndex`. The handler changes that state, then updates the displayed content.

For the letter, `setLetterOpen(open)` keeps four things together: the CSS class, `aria-expanded`, the letter's `inert`/`aria-hidden` state and keyboard focus. **Opacity alone would not prevent interaction with invisible content.** Escape calls the same close handler.

### 5. Quiz data, scoring and ties

Each entry in `questions` contains two parts: `[questionText, answers]`. Therefore `questions[questionIndex][0]` reads the question and `[1]` reads its answer array. Array indexes start at zero.

| Answer's original index | House | Score entry |
| --- | --- | --- |
| 0 | Gryffindor / Грифиндор | `scores[0]` |
| 1 | Slytherin / Слидерин | `scores[1]` |
| 2 | Ravenclaw / Рейвънклоу | `scores[2]` |
| 3 | Hufflepuff / Хафълпаф | `scores[3]` |

Every answer gives **one point** to its house. The handler increments `scores[index]` and `questionIndex`, then calls `renderQuestion()`. After five answers, `renderResult()` runs.

The displayed answers rotate between questions. `.map()` keeps each answer's original index alongside its label, and `.sort()` changes the display order using `% 4` (the remainder after division by four). This is deterministic, not random. The visual numbers **01–04 are positions**, not permanent house identifiers.

`Math.max(...scores)` finds the highest score; `...` passes the four entries as separate arguments. `.filter()` keeps every house with that score. For example, `[2, 1, 2, 0]` displays both Gryffindor and Ravenclaw. No house is chosen randomly to break a tie.

`renderResult()` creates elements with `document.createElement()`, assigns text with `textContent`, and appends them to `#result-houses`. Reset clears all scores, removes old result elements, shows question one and returns progress to 0%. Reloading the page also starts a fresh quiz; answers are not saved.

### 6. Scrolling and keyboard focus

There are **two independent progress bars**:

- `#progress`: how far the page has been scrolled. `updateProgress()` uses `scrollY / pageDistance`, limits the value to 0–100% and rounds it to one decimal place.
- `#quiz-progress`: answered questions divided by five. It advances in 20% steps.

For page scrolling, the passive event listener allows normal browser scrolling. `requestAnimationFrame()` batches progress updates into at most one pending callback per animation frame. `refreshLayout()` measures the available scrolling distance and actual header height; window resize and `ResizeObserver` refresh these measurements when layout changes. There is no continuously running animation loop.

The sticky header stays at the top. CSS `scroll-padding-top`, using `--header-height` plus 20px, leaves space when scrolling to targets. JavaScript updates the variable from the actual header height.

- The first Tab stop is **Към съдържанието** (skip to content). Activating it focuses `main`, which has `tabindex="-1"`.
- Opening the letter focuses it; closing it returns focus to the trigger. `preventScroll: true` prevents that focus change from unexpectedly scrolling the page.
- After an answer or reset, `focusQuizHeading()` focuses the relevant heading, then uses `scrollIntoView({ block: 'nearest', behavior: 'instant' })` to reveal it as needed.
- `tabindex="-1"` allows a heading to receive focus without becoming another regular Tab stop. House articles use `tabindex="0"`, so they do become Tab stops.
- `:focus-visible` draws a visible outline for keyboard navigation. `aria-live="polite"` marks the result summary for assistive-technology announcements.

### 7. What works without JavaScript

The six pages, navigation, images, table, lists and CSS layouts remain available. The letter appears below its photo, and its acceptance link still works. Letter buttons stay hidden.

The quiz stays hidden, and `noscript` explains that JavaScript is required and links to the house descriptions. The page-scroll indicator does not update. This is progressive enhancement: the HTML supplies readable content before optional interaction is added.

## Short demo sequence: about five minutes

| Step | Show | Say or explain |
| --- | --- | --- |
| 1 | Home page; use Tab and Enter on the skip link. Open the letter, close with Escape, reopen and accept. | HTML landmarks, keyboard access and a click handler changing state. Acceptance leads to the journey. |
| 2 | Journey, then its history link. | The journey is an ordered list containing text and local images. |
| 3 | History text, a source hyperlink and the school table. | Show `.columns` and `column-count`; explain `caption`, `th` and `td`. |
| 4 | Houses and education. | Explain Grid, image `alt` text, the unordered subject list and ordered study stages. |
| 5 | Sorting quiz; complete it, reset, then demonstrate a tie if time allows. | One point per answer; all houses with the highest score are shown. |
| 6 | Resize to phone width; briefly show the JavaScript-disabled version after reloading. | Media queries stack content. The letter stays readable; the quiz provides a fallback explanation. Re-enable JavaScript afterwards. |

For a repeatable quiz demo, choose **labels**, since positions rotate:

| Question | Gryffindor-only result | Gryffindor–Ravenclaw tie |
| --- | --- | --- |
| 1: Quality | Смелост | Смелост |
| 2: Problem | Действам решително | Проучвам фактите |
| 3: Library | Книга за приключения | Книга за приключения |
| 4: Injustice | Защитавам пострадалия | Разследвам причината |
| 5: Remembered as | Като смел човек | Като успешен човек |
| Final scores | `[5, 0, 0, 0]` | `[2, 1, 2, 0]` |

## Verification record

**Checked on 1 December 2026 (Europe/Sofia), using Playwright with Chromium 158.0.8127.88.** Pages were served from `http://127.0.0.1:8876/` with Python's HTTP server. These results describe the current working files, including the existing source comments and formatting.

The desktop viewport was **1440 × 900**; the mobile viewport was **390 × 844**. Each of the six pages was checked at both sizes with JavaScript enabled, then again in fresh browser contexts with JavaScript disabled: **24 page/viewport/mode combinations**.

### Page results

In the table, **pass** means images loaded, content fitted horizontally, the page had one `h1`, all five header navigation links and both home-logo links worked, and the keyboard skip link focused `main`. With JavaScript enabled, active-page marking and scroll progress were also checked.

| Page | Desktop | Mobile | JavaScript disabled at both sizes | Additional observation |
| --- | --- | --- | --- | --- |
| `index.html` | Pass | Pass | Pass | Letter remained readable and its acceptance link worked without JavaScript. |
| `journey.html` | Pass | Pass | Pass | All three scene images loaded; the history link worked in the interactive demo path. |
| `history.html` | Pass | Pass | Pass | Two text columns on desktop, one on mobile, with and without JavaScript. |
| `houses.html` | Pass | Pass | Pass | Four gallery columns on desktop, two on mobile; all four articles received keyboard focus with a visible outline. |
| `study.html` | Pass | Pass | Pass | Library, subjects and study stages were visible in the desktop and stacked mobile layouts. |
| `sorting.html` | Pass | Pass | Pass | Without JavaScript, the quiz stayed hidden and the visible fallback link opened the houses page. |

Full-page screenshots of all six pages at both sizes were visually reviewed after loading the images. No clipped content or overlapping sections were found in those settled layouts.

### Interaction results

| Check | Actual result |
| --- | --- |
| Letter controls | Passed at both sizes: click, Enter and Space activation; toggle close; close button; Escape; focus transferred to the letter and returned to its trigger. Closed/open opacity states settled to 0/1 as expected. |
| Letter layout | Opening preserved the invitation section's height: approximately 710.11px on desktop and 879.91px on mobile. |
| Demo links | Passed at both sizes: home fragment link → invitation; acceptance → journey; journey → history; houses → quiz. |
| Individual quiz outcomes | Gryffindor, Slytherin, Ravenclaw and Hufflepuff each won when their answer was selected five times, at both sizes. |
| Ties | All six pairs of houses were tested at both sizes with a 2–2–1 score distribution. Every result showed exactly the two tied houses. |
| Quiz progress and reset | All 20 quiz runs passed. Progress advanced in 20% steps to 100%; reset removed previous results, restored four answers and returned progress to 0%. |
| Quiz keyboard focus | All 120 checks passed: after each of 100 answers and 20 resets, the expected heading had focus and fitted visibly below the sticky header. The Gryffindor route and every reset were activated with Enter. |
| Result content | Expected house names and summaries appeared; result images loaded with alt text; results did not cause horizontal overflow. |
| Page scrolling | All 12 JavaScript-enabled page/viewport combinations passed: 0%, 50% and 100% progress at the corresponding scroll positions; PageDown moved the page. The header stayed at the top, and its measured height matched the CSS variable (76px desktop, 90px mobile). |
| JavaScript-disabled fallback | All 12 page/viewport combinations passed. Letter controls stayed hidden, the letter and acceptance link remained usable, and the quiz provided an explanation and working alternative link. |

### Source and error checks

- **87 local references** checked across the six HTML files: no missing files or fragment targets.
- No duplicate element IDs or missing `aria-labelledby`/`aria-controls` targets were found in the enabled-page checks.
- **No JavaScript runtime or console errors** were recorded in the page, interaction or JavaScript-disabled runs. No HTTP error responses were recorded in the enabled-page navigation run.
- Rapid navigation cancelled 14 in-flight image/icon requests with `net::ERR_ABORTED` when leaving a page. All images loaded successfully in the checks that waited for each page's images; these cancellations did not produce broken-image results.
- `node --check script.js` and `git diff --check` passed.

**Scope:** mobile checks used a resized Chromium viewport, not a physical phone or touch-device test. This run did not test Firefox, Safari, screen-reader speech, external-site availability, direct `file://` opening, or reduced-motion mode. Those features may be described from the source above; earlier verification claims in README are separate from this record.
