# Contributing to Learning Hub

Thanks for helping make the Hub accurate, approachable, and useful. Contributions can be small: fixing a typo, explaining a term, improving setup steps, adding an exercise, or reporting a broken example.

## Before you edit

1. Read the course README and nearby lessons so your change fits the learning sequence.
2. Check open issues and pull requests for similar work. Discuss larger changes in an issue first.
3. Fork the repository and create a focused branch, for example `docs/clearer-array-explanation`.

## Write for beginners

- Keep one main idea per section and explain new terms before relying on them.
- Use small examples with meaningful names and explain important lines.
- Add an exercise or expected observation when it helps learners practice.
- Keep lesson filenames numbered and use repository-relative links.
- For notebooks, include Markdown explanations, keep cells runnable from top to bottom, and avoid machine-specific paths or private data.
- Preserve earlier notes in `archive/`; add guided content to the numbered lesson path.
- Use original examples or material with a license that permits sharing. Credit external sources and respect their licenses.

## Check your change

Before opening a pull request:

- Read the rendered Markdown and follow links you changed.
- Run changed Python examples or notebook cells when practical. If you cannot run them, say so in the pull request.
- For notebooks, restart the kernel and run the lesson from the first cell when practical.
- Review `git diff` and remove credentials, private data, generated output, and unrelated changes.

## Open a pull request

Push your branch and open a pull request against `main`. Explain the learner problem, summarize the change, list the files affected, and note what you checked. Link a related issue when there is one. A maintainer may suggest revisions before merging.

## Be kind and safe

Assume good intent, give specific and respectful feedback, and welcome questions from first-time contributors. Never commit passwords, API keys, personal records, or data you do not have permission to publish.
