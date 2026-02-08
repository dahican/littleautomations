# TALL Stack Security Rules

## Mass Assignment

- Always use `$fillable` or `$guarded` — never `$guarded = []`
- In Livewire: expose scalar properties or Form objects, not raw models
- Use `#[Locked]` on IDs and sensitive properties to prevent frontend tampering

## XSS Prevention

- `{{ }}` auto-escapes — only use `{!! !!}` for trusted, sanitized HTML
- Use `Str::of($input)->stripTags()` for user-provided content
- Pass data to Alpine via `@js($data)` (auto-encodes) not manual `json_encode`

## SQL Injection

- Always use query builder bindings: `where('email', $email)`
- Raw queries must use `?` placeholders: `whereRaw('LOWER(email) = ?', [strtolower($email)])`
- Never interpolate variables into raw SQL strings

## Authorization

- Authorize on `mount()` AND on every action method (permissions can change between requests)
- Use policies consistently (`$this->authorize('update', $post)`)
- Gate checks in Blade: `@can('update', $post)`

## File Uploads

- Always validate: `image`, `max:2048`, `mimes:jpg,png,webp`, `dimensions`
- Store with random names (`->store()`) — never use `getClientOriginalName()` for storage paths
- Use `#[Validate]` attribute on the upload property

## Session & Auth

- Regenerate session on login and privilege escalation
- Rate limit sensitive actions (login, OTP, password reset) via `RateLimiter`

## CSRF

- Livewire handles automatically
- Traditional forms: always include `@csrf`

## Checklist

- [ ] No `$guarded = []`
- [ ] `#[Locked]` on IDs exposed to frontend
- [ ] Authorization on mount + actions
- [ ] File uploads validated and stored safely
- [ ] No raw SQL with user input
- [ ] No `{!! !!}` with user content
- [ ] Rate limiting on sensitive actions
- [ ] No `env()` calls outside config files
