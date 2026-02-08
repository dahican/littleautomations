# Testing Rules

> Pest 4 (PHPUnit 12, PHP 8.3+) — includes mutation testing, arch presets, browser testing

## Configuration

```php
// tests/Pest.php (Pest 3+ API)
pest()->extends(TestCase::class);
pest()->use(RefreshDatabase::class)->in('Feature');
```

## Test Organization

```
tests/
├── Feature/Livewire/   # Component tests
├── Feature/Auth/       # Auth flow tests
├── Feature/Http/       # Route/controller tests
├── Unit/Models/        # Model tests
├── Unit/Actions/       # Action class tests
└── Pest.php            # Configuration
```

## Principles

- Arrange-Act-Assert structure
- One assertion concept per test (multiple `expect` calls are fine if testing one thing)
- Use factories with states (`User::factory()->admin()->create()`)
- Test behavior, not implementation
- Use `describe()` blocks (nestable in Pest 3+) to group related tests
- Use `dataset()` for parameterized tests

## Livewire Testing

- `Livewire::test(Component::class)` for all component tests
- `->set()` for properties, `->call()` for actions
- `->assertHasErrors()` / `->assertHasNoErrors()` for validation
- `->assertDispatched()` for events
- `Livewire::actingAs($user)` for authenticated tests

## Architecture Testing

- Use Pest arch presets: `arch()->preset()->php()`, `arch()->preset()->laravel()`, `arch()->preset()->security()`
- Custom arch tests: `arch('no debug statements')->expect('App')->not->toUse(['dd', 'dump', 'ray'])`

## Mutation Testing

- Run with `pest --mutate` to verify test quality
- Catches tests that pass but don't actually verify behavior
- Focus on critical business logic paths

## Browser Testing (Pest 4)

- Uses Playwright under the hood
- `visit('/path')` to open a real browser
- Chain: `->assertSee()`, `->click()`, `->type()`, `->press()`
- Supports `->on()->mobile()`, `->inDarkMode()`
- Access Laravel helpers (`Notification::fake()`, `actingAs()`) in browser tests

## Helpers

```php
// tests/Pest.php
function loginAs(User $user = null): User {
    $user ??= User::factory()->create();
    test()->actingAs($user);
    return $user;
}
```
