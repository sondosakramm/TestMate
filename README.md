# 🧪 TestMate

A lightweight HTML-based QA workspace that replaces Excel for solo testers and freelancers — track bugs, manage test cases, customize your report labels, and deliver a self-contained report your client can open anywhere. No setup required.

![TestMate overview — sidebar navigation and bug tracker](docs/screenshots/01-overview.png)

---

## The problem

You're a solo QA tester or freelancer. You need to track bugs, manage test cases, and hand your client a clean report. So you open Excel — again.

Columns everywhere. No charts. No structure. Copy-pasting bug descriptions into emails.

There's a better way.

---

## What is TestMate?

A **standalone HTML app** that runs entirely in your browser.

It gives you a professional bug tracker and test case manager in one place — with live charts, filters, searchable module pickers, collapsible module-based grouping, configurable report labels, and the ability to share everything as a self-contained file that anyone can open anywhere.

No installation. No account. No internet required after download (Chart.js is loaded from a CDN on first open).

You can use:
- `testmate.html` for the default light theme
- `dark-testmate.html` for the dark theme

---

## Navigation

TestMate uses a **sidebar menu** to switch between views:

| Section | View | Description |
|---|---|---|
| Tracker | 🐛 Bug Tracker | Log and report bugs with live charts |
| Tracker | 🧪 Test Cases | Manage and execute test cases |
| Configuration | 📦 Modules | Add, rename, and delete product modules |
| Configuration | 📊 Report Config | Customize severities, states, statuses, and priorities |

Action buttons live in the sidebar footer:

| Button | What it does |
|---|---|
| 💾 Save as HTML | Bakes all current data into the file and downloads it |
| ↩️ Restore | Undoes the last "Delete all data" — one-click recovery |
| 🗑️ Delete all data | Wipes everything clean — requires typing `DELETE` to confirm |

---

## What's inside

### 🐛 Bug Tracker
- Log bugs with ID, module(s), severity, steps, expected vs. actual result
- Default severities: **Critical / High / Medium / Low** (fully customizable)
- Default states: **New / In Progress / Fixed / Closed** (fully customizable)
- Live charts: bugs per module, severity breakdown, state distribution
- Search and filter by module, severity, or state
- **Searchable module filter** in the tracker toolbar
- **Grouped by module** — bugs are displayed in separate cards, one per module
- **Expandable/collapsible module cards** in the tracker view


### 🧪 Test Cases
- Write test cases with steps, expected result, and actual result
- Default priorities: **High / Medium / Low** (fully customizable)
- Default statuses: **Not Run / In Progress / Pass / Fail / Blocked** (fully customizable)
- Live charts: test cases per module, status breakdown, priority distribution
- Inline status update — change from the list without opening the form
- **Searchable module filter** in the tracker toolbar
- **Grouped by module** — test cases are displayed in separate cards, one per module
- **Expandable/collapsible module cards** in the tracker view

### 📦 Modules
- One shared module list used by both bugs and test cases
- Add, rename, or delete modules from the sidebar **Modules** view
- See bug and test case counts per module
- **Multi-select modules per item** — one bug or test case can span multiple modules (it appears in each relevant module card)

### 📊 Report Configuration
Customize the labels and colors that drive your reports:

- **Bug severities** — used in charts, stats strip, filters, and bug forms
- **Bug states** — workflow states shown on bug cards and state charts
- **Test case statuses** — execution statuses on test case charts and cards
- **Test case priorities** — priority levels on test case charts and filters

For each item you can:
- Rename labels (existing bugs and test cases are updated automatically)
- Pick a chart/badge color
- Add new values or remove unused ones (at least one value per category is required)

Changes apply immediately across charts, stats, filters, and forms.

---

## The key feature: 💾 Save as HTML

When you're done for the day, click **Save as HTML** in the sidebar.

TestMate downloads a new version of itself with **all your data baked directly into the file**:
- Modules
- Bugs and test cases
- Report configuration (severities, states, statuses, priorities)

Open it on any computer, in any browser — your full tracker is right there, no setup needed.

> Send the file to your client. They open it and see everything — charts, grouped bug reports, test case results, and your custom labels — without installing anything.

---

## How to use

```
1. Download  `testmate.html` or `dark-testmate.html`
2. Open      in any browser (Chrome, Firefox, Safari, Edge)
3. Configure modules and report labels (optional)
4. Add       your bugs and test cases
5. Filter    use searchable module filters and collapsible module groups as needed
6. Save      click 💾 Save as HTML when done
7. Share     send the file to your client or team
```

That's it.

---

## Who it's for

✅ Freelance QA testers delivering reports to clients  
✅ Solo testers who want structure without the overhead  
✅ Teams that need customizable severity/status labels per project  
✅ Anyone tired of tracking bugs in Excel  

---

## License

TestMate is released under the [MIT License](LICENSE).

### Third-party software

TestMate uses [Chart.js](https://www.chartjs.org/) (v4.4.1), loaded from CDN, for charts and visualizations. Chart.js is licensed under the [MIT License](https://github.com/chartjs/Chart.js/blob/master/LICENSE.md). See [NOTICE](NOTICE) for attribution details.
