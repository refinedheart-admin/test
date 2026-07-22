# Remote Resources Config

This folder shows a remote-config version of the current Resources tab.

## Files

- `resources_manifest.json` controls the card tree, order, icons, colors, and destinations.
- `content/spiritual-development/*.md` contains Spiritual Development pages.
- `content/umrah/*.md` and `content/umrah/curriculum/*.md` contain Umrah pages.

## Supported Item Types

- `section`: opens another folder-like page using its `children`.
- `native`: opens an existing Flutter screen using `screen`.
- `folder`: opens an existing storage folder using `folderName`.
- `markdown`: opens a generic Markdown content page.
- `expandable_content`: opens a Markdown-driven expandable summary page, where each `# Heading` can become a collapsible card.
- `pdf`: opens a direct remote PDF link.
- `video_playlist`: opens a named video playlist.
- `web`: opens an external link.

## Notes

The JSON tree can nest as deeply as needed because every `section` can contain more `children`.

The app should keep a bundled fallback manifest so the Resources tab still works if the remote JSON cannot be fetched.

## Spiritual Development Structure

The manifest models Spiritual Development as a remote `section`.

The Spiritual Development section includes:

- Introduction to Spiritual Development Markdown
- Spiritual Development Summary expandable Markdown
- Why Refined Heart Markdown
- Curated Classroom native screen
- Daily Routine Tracker native screen
- Dhikr Documents folder

All long-form Spiritual Development markdown lives under `content/spiritual-development/` so it follows the same section-owned folder pattern as Umrah.

## Umrah Structure

The manifest models Umrah as a remote `section`.

The Umrah section includes:

- overview Markdown
- Umrah Classroom video playlist
- Preparatory Curriculum with Week 1-6 Markdown files
- Curriculum Overview PDF
- Umrah Companion PDF
- Ziyarah Guides
- Conceptual Guides folder
- How-To Guides folder
- Kids Activity Book PDF

Some items still use `native` where the current app has specialized UI:

- `ziyarah_guides`

Everything else is represented as JSON, Markdown, PDF, folder, or video-playlist entries.
