---
description: Create a Livewire Volt component
argument-hint: component name (e.g., users.profile or dashboard)
allowed-tools: ["Bash", "Edit", "Read", "Write", "Glob", "Grep"]
---

Create a Livewire Volt component for: $ARGUMENTS

1. Determine component type:
   - Page component: goes in `resources/views/livewire/` (has its own route)
   - Nested component: goes in `resources/views/livewire/` subdirectory

2. Create the Volt component file with class-based syntax:
   ```php
   <?php

   use Livewire\Volt\Component;

   new class extends Component {
       // Properties

       // Methods

       // Lifecycle hooks (mount, etc.)
   }; ?>

   <div>
       {{-- Flux UI components for forms/buttons --}}
   </div>
   ```

3. If this is a page component, add a route in `routes/web.php`:
   ```php
   Route::view('/path', 'livewire.component-name')->name('component.name');
   ```
   Or use `Volt::route()` if using Volt's routing.

4. Use Flux UI components for:
   - `<flux:input>` for text inputs
   - `<flux:button>` for buttons
   - `<flux:modal>` for modals
   - `<flux:table>` for data tables

5. Follow project patterns:
   - Use `wire:model` for two-way binding
   - Use `wire:click` for actions
   - Validate with `$this->validate()` in methods
