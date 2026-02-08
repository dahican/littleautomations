# Livewire Rules

> Livewire 4.x — PHP attributes, Form objects, wire:navigate, lazy components

## Component Design

- Single responsibility — one component, one job
- Prefer Form objects (`extends Form`) for complex forms over inline properties
- Initialize complex defaults in `mount()`, not property definitions

## Properties

- Use `#[Locked]` on properties that must not be tampered with from the frontend (IDs, slugs)
- Use `#[Url]` to persist filter/search state in the query string
- Use `#[Reactive]` on child component properties that should sync from parent
- Use `#[Modelable]` to allow `wire:model` binding from parent into child

## wire:model Modifiers

- `wire:model` — deferred (default, syncs on submit)
- `wire:model.live.debounce.300ms` — for search inputs
- `wire:model.blur` — for form fields (validate on blur)
- `wire:model.change` — for selects/checkboxes

## Validation

- Prefer `#[Validate('rule')]` attribute over `rules()` method
- `validateOnly($property)` in `updated()` for real-time feedback
- Use Form objects for complex validation logic

## Events

- `$this->dispatch('event-name', key: $value)` — to parent/browser
- `$this->dispatch('event')->to(Component::class)` — to specific component
- `#[On('event-name')]` on listener methods

## Performance

- Use `#[Renderless]` on actions that don't change the view (tracking, logging)
- Use `lazy` attribute on heavy components: `<livewire:chart lazy />`
- Use `wire:navigate` on links for SPA-like page transitions
- Use `wire:navigate.hover` to prefetch on hover
- Use `#[Isolate]` for components that should make parallel server requests
- Use `wire:key` on all list items
- Don't store collections in public properties — query in `render()` or use `#[Computed]`

## Loading States

- `wire:loading.attr="disabled"` on buttons
- `wire:loading` / `wire:loading.remove` for text swap
- `wire:target="method"` to scope loading to specific actions

## Alpine Integration

- `$wire.property` to read Livewire state from Alpine
- `$wire.method()` to call Livewire actions from Alpine
- `@entangle('property')` for two-way Alpine ↔ Livewire binding
- Use `@js($data)` for safe data passing to Alpine
