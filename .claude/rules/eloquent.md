# Eloquent Rules

## N+1 Prevention

- Always eager load relationships: `Post::with(['user', 'tags'])->get()`
- Enable `Model::preventLazyLoading(! app()->isProduction())` in `AppServiceProvider`
- Constrain eager loads when needed: `->with(['comments' => fn ($q) => $q->latest()->limit(5)])`

## Query Optimization

- Select only needed columns: `User::select(['id', 'name', 'email'])->get()`
- Use `exists()` over `count() > 0`
- Use database aggregates (`::count()`, `::sum()`, `::avg()`) — never load models just to count
- Combine aggregates in one query with `selectRaw()` + conditional `SUM()`

## Pagination

- Use `paginate()` for counted results, `simplePaginate()` when total count isn't needed (faster)
- Always `resetPage()` in Livewire when filters change

## Large Datasets

- Use `chunk(100, fn)` or `lazy()` — never `::all()` on unbounded queries
- For bulk operations, use `Model::withoutEvents()` to skip model events

## Relationships

- Always define inverse relationships
- Use query scopes for reusable filters (`scopePublished`, `scopeFilter`)
- Type-hint return types on relationships (`BelongsTo`, `HasMany`)

## Transactions

- Wrap multi-model mutations in `DB::transaction()`
- Dispatch Livewire events AFTER the transaction commits, not inside

## Indexes

- Always index foreign keys and frequently queried columns
- Add composite indexes for common multi-column `WHERE` clauses
- `foreignId()->constrained()->index()` is the standard pattern

## Laravel 12 Notes

- `HasUuids` now emits UUIDv7 by default — use `HasVersion4Uuids` to keep v4
- Carbon 3 required (Carbon 2 removed)
- Schema methods (`getTables`, `getViews`) return all schemas by default
