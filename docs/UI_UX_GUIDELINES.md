# UI and UX guidelines proposal

Establish tokens and shared components in Phase 2 before building screens. Use legible system sans typography as a development default, a clear type hierarchy, a 4/8-pixel spacing scale, and warm neutral surfaces with high-contrast text. Reserve the accent for actions, selection and focus. Confirm school-approved branding and media before finalizing the palette, wordmark and imagery. Use professional event galleries such as ETHGlobal as a reference for media presentation.

| Route | Product behavior |
| --- | --- |
| / | Photography-led cover grid with academic-year and event filters, clear event titles, and a visible Find My Child entry point. |
| /events/:slug | Album header, photo/video tabs, responsive media grid, fullscreen photo navigation, native video controls and downloads where allowed. |
| /find | Registered email then code, with generic acceptance feedback and readable cooldown, retry and expired-code states. |
| /memories | Authorized child selection with scoped search, filters and approved photos, videos and timestamps. Keep selection private and offer logout. |
| /privacy | Explain verification, publication permissions and the school-approved route for consent and removal requests. |
| /admin/login and /admin | Separate staff entry and task-focused event, upload, processing, review, and publication views. Add nested routes only for distinct tasks. |

Use a mobile-first flow with fluid grid columns, responsive images, fixed media aspect-ratio boxes, and stable skeleton layouts. Keep motion restrained and respect reduced-motion preferences. Provide sufficiently large touch targets, visible focus, contrast checks, semantic labels and controls usable without a pointer. Restore focus after closing viewers, support Escape and keyboard navigation, and provide an accessible close control. Distinguish temporary loading, empty albums, absent permissions and recoverable errors through clear actions and safe copy.
