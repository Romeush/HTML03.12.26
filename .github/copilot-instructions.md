# Project instructions

## Project overview

- This is a small static HTML project. The only application file is `index.html`.
- There is no package manifest, build system, framework, or automated test suite in the workspace.
- Keep changes self-contained and avoid introducing dependencies unless the user explicitly requests them.

## Editing HTML

- Preserve the existing page structure and visible text unless a change explicitly requests otherwise.
- Use standard HTML5 syntax and keep elements correctly nested and closed.
- Preserve the document charset declaration and the external link's `target="_blank"` behavior.
- Prefer semantic, accessible markup. Add meaningful `alt` text to images and a clear accessible name to controls when they are introduced.
- Do not add inline frameworks or generated assets for small page changes.
- Keep the existing `index.html` formatting style: 4-space indentation, lowercase tags and attributes, and double-quoted attribute values.

## Validation

- Before finishing, open or inspect `index.html` and verify that the HTML is well-formed and the requested changes appear in the document.
- If browser or HTML validation tools are available, use the smallest relevant check. Do not install dependencies solely to validate a static page.
- For CSS or JavaScript changes, also check relevant selectors and syntax directly; the repository has no existing lint or test command.
- Report any pre-existing problem separately instead of silently expanding the scope of the requested change.

## Change discipline

- Make only the files necessary for the request.
- Do not delete or rewrite unrelated content.
- If malformed markup needs correction as part of an HTML task, preserve the intended content and semantics.
- Summarize the changed file and validation performed in the final response.
