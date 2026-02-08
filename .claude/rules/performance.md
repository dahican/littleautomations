# Performance Rules

## Database

- Index foreign keys and frequently queried columns
- Composite indexes for multi-column WHERE clauses
- `simplePaginate()` when total count isn't needed
- `exists()` over `count() > 0`
- Single query with `selectRaw()` for multiple aggregates
- `chunk()` or `lazy()` for processing large datasets

## Livewire

- Query in `render()` or `#[Computed]` — don't store collections in public properties
- Use `lazy` on heavy components (charts, complex tables)
- Use `wire:navigate` for SPA-like navigation, `wire:navigate.hover` to prefetch
- Use `#[Renderless]` on actions that don't affect the view
- Use `#[Isolate]` on independent components for parallel requests
- Always add `wire:key` on list items
- Use `wire:poll.30s.visible` — only poll when tab is visible

## Caching

- `Cache::remember()` for expensive/static queries
- Clear cache in model observers (`saved`, `deleted`)
- Production: `php artisan optimize` (config, route, view, event cache)

## Tailwind CSS 4

- CSS-first config with `@import "tailwindcss"` — automatic content detection
- No manual content paths needed (auto-detects)
- `npm run build` for production (minified)

## Assets

- Only import Alpine plugins you use
- Use `@vite()` for asset bundling
- Lazy load images with `loading="lazy"`
- Use responsive `srcset` for hero/content images

## Background Work

- Queue anything that doesn't need an immediate response (emails, exports, notifications)
- Chunk large dispatches into smaller jobs
- Use `horizon:listen` in development (Laravel 12) for auto-restart on file changes
