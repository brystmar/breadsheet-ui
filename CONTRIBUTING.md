# Contributing to Breadsheet

Thanks for helping. Breadsheet (breadsheet.com) schedules long recipes like sourdough: give it a start or finish
time and it works out when each step happens, then tracks a live bake and reminds you when steps are due. It's
a small project with one maintainer, so a little up-front coordination goes a long way.

## The three repositories

| Repo | What it is | Language |
|---|---|---|
| [brystmar/breadsheet](https://github.com/brystmar/breadsheet) | The API (`/api/v1`, `/api/v2`) and database | Python, Flask, Postgres |
| [brystmar/breadsheet-ui](https://github.com/brystmar/breadsheet-ui) | The website, breadsheet.com | React, Vite, Sass |
| [brystmar/breadsheet-hass](https://github.com/brystmar/breadsheet-hass) | The Home Assistant integration and its notification blueprint | Python, Home Assistant |

The design for all three lives in one place: [`docs/second-rise.md`](https://github.com/brystmar/breadsheet/blob/main/docs/second-rise.md)
in the breadsheet repo. The API contract the website and Home Assistant depend on is
[`docs/api-v2.md`](https://github.com/brystmar/breadsheet/blob/main/docs/api-v2.md).

## Before you start

- **Small fixes** (typos, an obvious bug, a broken link): just open a pull request.
- **Anything bigger** (a feature, a behavior change, a new dependency, a refactor): open an issue first, or comment
  on an existing one, and wait for a thumbs-up before writing much code. The spec makes deliberate choices, and
  it's easier to talk about a change before it's built than to turn down a finished one.
- **Questions** are welcome as issues too.
- Issues are the backlog. Look for `good first issue` and `help wanted`. Issues labeled `parked` are ideas set aside
  on purpose; `decision` marks open questions.
- A change that crosses repos (say, a new API field the website uses) gets an issue in each repo it touches, and its
  pull requests land in dependency order: the backend first, then the website or the integration.

## Making a change

1. Fork the repo and branch from `main`. Name the branch after the issue, such as `42-skip-step-button`.
2. Keep the change focused: one issue per pull request.
3. Add or update tests for what you changed, run the whole suite, and run the formatter (see "This repo" below). CI
   checks both on your pull request.
4. Update the docs in the same pull request: the README for anything users see, and `docs/api-v2.md` for any API
   change.
5. Open the pull request against `main`. Say what changed and why, link the issue ("For #42"), and list how you
   tested it, including anything you checked by hand. Don't use closing keywords like "Closes #42": issues are
   closed once the change is released, not when it merges.
6. The maintainer reviews it, usually within a couple of days, may ask for changes, and merges with a merge commit.
   Please don't force-push after a review has started; add commits instead.

## Ground rules

- **The API contract only grows.** Endpoints and fields in `docs/api-v2.md` never change or disappear, because
  installed Home Assistant integrations and open browser tabs depend on them. Additions are fine; update the doc and
  `backend/contract_test.py` in the same pull request.
- **Schedules are worked out in three places that must agree:** the backend's `Bake.project()`, the website's
  `src/helpers/bake.js`, and the integration's `steps.with_check_off()`. A change to how steps are scheduled
  changes all three.
- **No secrets, ever.** Never commit keys, tokens, passwords, connection strings, `.env` files, or personal
  details (hostnames, IP addresses, email addresses, phone or device names). Use made-up values in tests and
  examples.
- **Recipe text is untrusted.** Community recipes are written by strangers. Treat names, steps and notes as plain
  text: never render them as HTML or pass them anywhere they could run.
- **Don't log sensitive data:** keys, cookies, tokens, webhook URLs, database URLs, or users' recipe text. Log ids.
- **Keep it simple.** Breadsheet is built for a few hundred users and one maintainer. A simpler, lower-maintenance
  approach wins over a more scalable one.

## Using AI tools

AI coding assistants are welcome; this project is built with them, and each repo has a `CLAUDE.md` describing how
it works. You're still the author: read and understand every line you submit, run the tests, and say in the pull
request if a large part was generated.

## Reporting security issues

Please don't open a public issue for a security problem. Report it privately through the repo's **Security** tab
("Report a vulnerability"). See [SECURITY.md](SECURITY.md).

## License

By contributing, you agree that your contribution is licensed under the repository's MIT license.

## Code of conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## This repo: breadsheet-ui

**You'll need:** Node 26 (`nvm use` reads `.nvmrc`), and the breadsheet API running locally (see its
CONTRIBUTING.md).

```bash
nvm use
npm ci
cp .env.example .env.development.local   # points the website at http://localhost:5050
npm start                                # http://localhost:3000
```

**Tests:** `npx vitest run`. **Before you commit:** `npm run format`.

**Things specific to this repo:**
- Unfinished milestones hide behind the footer's feature level toggle; check your change at the level it belongs to.
- Tests use fake backends; make them return the real API's response shapes (check `docs/api-v2.md` in the
  breadsheet repo).
- Every screen has to work at phone width.

## Coding standards

Formatting is automatic: Ruff in the Python repos and Prettier in the website. CI fails if a file isn't formatted.
These are the rules the tools don't cover.

### All languages
- Clear names over short ones. Comment the *why* of anything non-obvious; keep existing comments when you refactor,
  unless the code they describe is gone.
- Separate functional blocks with a blank line.
- Write user-facing text plainly, in the product's words: "Start Recipe", "Done With This Step", "Finish Recipe",
  "Make It Mine".

### JavaScript and React
- Prettier handles layout (no semicolons, double quotes, 120-character lines, how JSX props wrap).
- Function components only; hooks for state and effects.
- ES6+ syntax: arrow functions, template literals, destructuring.
- Self-closing JSX tags wherever possible.
- Keep business logic out of components: plain functions go in `src/helpers/`, hooks in `src/hooks/`.
- Components are `.jsx` files in `src/components/`, named in PascalCase with no punctuation. When a name has a verb,
  it comes first (`ConvertText`, `BtnAddStep`). Three or more related components get a subfolder.
- Components whose outer element is a form control take a prefix: `Btn` (`<button>`), `Form`, `Label`, `Picklist`
  (`<select>`), `Txt` (`<textarea>`, text `<input>`), `Num` (number `<input>`), and `Header`, `Nav`, `Footer`.
- Tests sit next to the component as `Name.test.jsx`, with Testing Library.

### Sass
Styles are Sass, never plain CSS, so they can share the colors, fonts and sizes in `src/styles/_variables.sass`
(`@use "variables" as *`).
- **Changing existing styles:** edit the `.sass` file, in its indented syntax (no braces or semicolons; nesting by
  indentation).
- **A new style file:** `.sass`, or `.scss` if you'd rather write CSS syntax. Plain CSS is valid SCSS, and Prettier
  formats `.scss`.

For `.sass` files, which Prettier can't read, these rules are by hand:
- Section headers as `/*** Name ***/`, with two blank lines before and one after.
- Variables at the top, grouped as fonts, color palette, layout defaults; lowercase, hyphenated, the operative word
  first (`$color-accent-darker`, not `$accent-color-darker`). Hex colors in lowercase.
- Several selectors sharing styles each go on their own line.
- Nest children under their parent, with no blank lines between them.
- **Buttons:** a form's main action is `btn btn-primary`; anything that deletes, revokes, cancels or resets is
  `btn btn-danger` (red, including the button that confirms it); starting something is `btn btn-success` (green);
  the way back out ("Keep baking") is `btn-default`. Don't give a component its own button colors.
