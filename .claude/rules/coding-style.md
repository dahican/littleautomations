# TALL Stack Coding Style

> Stack: Laravel 12, Livewire 4, Alpine.js 3, Tailwind CSS 4, PHP 8.2+

## PHP Standards

- PSR-12 via Laravel Pint (parallel mode in Laravel 12)
- 4 spaces, opening braces on same line, blank line before return in multi-statement methods
- `declare(strict_types=1)` recommended

## Naming Conventions

- **Controllers**: singular PascalCase + `Controller` suffix
- **Models**: singular PascalCase
- **Migrations**: `snake_case` descriptive (`create_users_table`, `add_status_to_orders_table`)
- **Views**: `kebab-case.blade.php`
- **Livewire**: PascalCase class → kebab-case tag (`CreateUser` → `<livewire:create-user />`)
- **Boolean methods**: `is`, `has`, `can`, `should` prefix
- **Query scopes**: descriptive, no `scope` prefix in usage
- **Actions**: verb-first (`calculateTotal`, `sendWelcomeEmail`)

## Livewire Component Structure (ordering)

1. Traits → 2. Public properties → 3. Protected/private properties → 4. Validation (`#[Validate]` attributes) → 5. Lifecycle hooks (`mount`, `hydrate`, `updated`) → 6. Computed properties (`#[Computed]`) → 7. Actions → 8. `render()` (always last)

## Key Livewire Attributes

| Attribute | Purpose |
|-----------|---------|
| `#[Validate]` | Inline validation rules on properties |
| `#[Computed]` | Derived/cached properties |
| `#[Locked]` | Prevent frontend tampering (IDs, sensitive data) |
| `#[Reactive]` | Auto-update child when parent changes |
| `#[Modelable]` | Allow parent to `wire:model` into child component |
| `#[Renderless]` | Skip re-render for actions that don't change the view |
| `#[Url]` | Persist property in query string |
| `#[On('event')]` | Listen to dispatched events |
| `#[Isolate]` | Parallel server roundtrips |
| `#[Js]` | Bind JS property to component |

## Blade Attribute Order

Props/type → `wire:` directives → `x-` Alpine directives → `class` (Tailwind)

## Tailwind CSS 4

- CSS-first config via `@theme {}` block — no `tailwind.config.js` needed
- Import: `@import "tailwindcss";`
- Design tokens as CSS custom properties (`--color-*`, `--font-*`, `--breakpoint-*`)
- Class order: layout → position → sizing → spacing → typography → colors → effects → states

## Import Order (PHP)

1. `declare(strict_types=1)` + namespace
2. PHP built-ins
3. Laravel framework (`Illuminate\*`)
4. Third-party packages
5. Application classes (`App\*`)

## File Organization

```
app/
├── Actions/           # Single-purpose action classes
├── Http/Controllers/  # Thin controllers (delegate to actions)
├── Livewire/          # Components: Forms/, Tables/, Modals/
├── Models/Concerns/   # Model traits
├── Services/          # Complex business logic
└── View/Components/   # Blade components
```
