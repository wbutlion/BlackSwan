# Project memory

## Product intent & audience

- Production website deployed to a hosting platform that provides Apache + PHP (with restrictions on `mod_include`, `exec()`, `shell_exec()`, `passthru()`).
- Includes a contact form as a user-facing feature.

## Brand personality & voice

- Not yet inferred from current turns.

## Visual design & UX direction

- Stack: Vite + React (JSX), Tailwind CSS, Lucide React icons.
- Aesthetic direction and component preferences are governed by `.bolt/prompt` (see that file); no additional inferred direction yet.

## Decisions, constraints & rationale

- Contact form communicates directly with Supabase (client-side to database); no PHP or server-side processing involved.
- Project code uses none of the hosting-platform-disabled features (`exec`, `shell_exec`, `passthru`, Apache `mod_include`). No changes needed to comply with those restrictions.
- A PHP file was found inside a pre-installed dependency/library (internal to a code library, not part of the site). It is not invoked by the site and requires no action.
- The site is effectively a client-side React app; no server-side includes or PHP execution is required for normal operation.

## Open questions & assumptions

- Hosting platform name and exact deployment method (build pipeline, static hosting vs. shared hosting) not yet confirmed.
- Whether any future server-side features beyond the Supabase-backed contact form are planned.
- Brand voice, tone, and visual design specifics beyond the template prompt have not yet been established.