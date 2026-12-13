# Local Agent Notes

## Public Repo Rules

- Never include private business goals, internal strategy, or non-public objectives in commit messages, PR titles/bodies, issues, or any other public artifacts.
- Keep all public-facing explanations neutral and implementation-focused.

## Linting

- Always run `npx awesome-lint` locally before committing changes to `README.md`. CI runs `awesome-lint` and will block PRs that fail.
- The `awesome-spell-check` rule enforces capitalization of known terms (e.g., "Expo" not "expo", "GitHub" not "github"). Check descriptions for proper casing of product and brand names.

## README Structure

- Each section in `README.md` follows the format: `- [Name](https://url) - One-sentence description ending with a period.`
- New entries go at the end of their respective section, before the next `##` heading.
- Descriptions should be concise, factual, and avoid marketing language or superlatives.

## American English

All user-facing copy is American English, never British: color, behavior, favorite, center, catalog, gray, program, canceled, labeled, traveled, license, judgment, artifact, skeptical, enrollment, and -ize/-ization/-yze (customize, organization, recognize, optimize, analyze). This covers UI strings, labels, placeholders, aria-labels, alt text, error and empty-state messages, emails, notifications, API and GraphQL descriptions, docs, marketing pages, sales and client-facing material, video copy, AI prompts that generate any of these, and anything else published or sent outside the team. When you touch copy, fix any British spelling in it.

Keep a British spelling only where changing it would break or misquote something: identifiers, data keys, enum and status values, URLs, brand and proper names (Under Armour, Artefact), verbatim quotes, third-party content, and legal text.
