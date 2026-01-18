---
description: Expert guidance on Laravel patterns, Eloquent ORM, and Livewire best practices
globs: ["app/**/*.php", "resources/views/**/*.blade.php", "routes/*.php", "database/migrations/*.php"]
---

# Laravel Patterns Expert

Use this skill when working with:
- Eloquent models and relationships
- Query optimization and N+1 prevention
- Service class architecture
- Form request validation
- Livewire/Volt components
- Database migrations and seeders

## Eloquent Relationships

### Defining Relationships
```php
// One-to-Many
public function posts(): HasMany
{
    return $this->hasMany(Post::class);
}

// Belongs To
public function user(): BelongsTo
{
    return $this->belongsTo(User::class);
}

// Many-to-Many with pivot
public function tags(): BelongsToMany
{
    return $this->belongsToMany(Tag::class)->withTimestamps();
}
```

### Eager Loading (N+1 Prevention)
```php
// Always eager load when iterating
$users = User::with(['posts', 'profile'])->get();

// Nested eager loading
$users = User::with('posts.comments.author')->get();

// Conditional eager loading
$users = User::with(['posts' => fn($q) => $q->published()])->get();
```

## Service Class Pattern

Place business logic in `app/Services/`:
```php
class OrderService
{
    public function __construct(
        private readonly PaymentGateway $payments,
        private readonly InventoryService $inventory,
    ) {}

    public function process(Order $order): void
    {
        // Business logic here
    }
}
```

## Form Request Validation

```php
class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Post::class);
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'body' => ['required', 'string'],
            'status' => ['required', new Enum(PostStatus::class)],
        ];
    }
}
```

## Livewire/Volt Patterns

### Component State
```php
#[Validate('required|string|max:255')]
public string $title = '';

#[Computed]
public function posts(): Collection
{
    return Post::where('user_id', auth()->id())->get();
}
```

### Actions
```php
public function save(): void
{
    $this->validate();

    Post::create([
        'title' => $this->title,
        'user_id' => auth()->id(),
    ]);

    $this->reset('title');
    $this->dispatch('post-created');
}
```

## Query Optimization

### Use Query Scopes
```php
// In Model
public function scopePublished(Builder $query): Builder
{
    return $query->where('status', PostStatus::Published);
}

// Usage
Post::published()->get();
```

### Chunking Large Datasets
```php
User::chunk(100, function ($users) {
    foreach ($users as $user) {
        // Process
    }
});
```

## Migration Best Practices

```php
Schema::create('posts', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('title');
    $table->text('body');
    $table->string('status')->default(PostStatus::Draft->value);
    $table->timestamp('published_at')->nullable();
    $table->timestamps();

    $table->index(['user_id', 'status']); // Composite index for common queries
});
```
