# Untracked folder

Sometimes developers want some of their files excluded from version control. Therefore, Hyper has provided a list of untracked folders for developers to experiment with. Here's the full list:

*   .hyper-dev

# HyperHooks

The `HyperHooks` class is a lightweight, singleton hook management service that allows you to register, trigger, and filter events within your application. It provides a flexible way to hook into the application’s functions and modify output or trigger additional actions with minimal coupling.

## Overview

The **HyperHooks** service lets you:

*   **Register Hooks:** Define events and attach one or more callbacks to those events.
*   **Trigger Hooks:** Execute the series of callbacks for a particular event (hook). You can collect their outputs or simply execute them as actions.
*   **Filter Data:** Pass a value through a series of callbacks to transform or filter it.
*   **State Management:** Store and retrieve temporary state data that might be useful between hook invocations.
*   **Unregister/Clear:** Remove one or all callbacks associated with a hook.

  

## Singleton Instance

Since **HyperHooks** is implemented as a singleton, you only need to initialize it once. Obtain the instance using:

php

```elixir
$hooks = \App\Services\HyperHooks::getInstance();
```

This ensures that throughout your application, the same instance is used to register and trigger hooks.

## Registering Hooks

You can register a callback for a specific hook identifier. Each hook registration accepts an optional priority (default is `10`). Lower numerical priority values are executed first.

**Method Signature:**

php

```php
public function register(string $hook, callable $callback, int $priority = 10): void
```

**Usage Example:**

php

```elixir
$hooks->register('my_custom_hook', function ($arg1, $arg2) {
    // Do something with $arg1 and $arg2...return "Result from my_custom_hook";
});
```

\> **Tip:** Register as many callbacks as needed for each hook. They are stored internally by priority.

## Triggering Hooks and Actions

### trigger() Method

The `trigger()` method is used in an “action-like” context where the registered hook callbacks are executed, and their outputs are collected.

**Method Signature:**

php

```php
public function trigger(string $hook, array $params = [], bool $returnAll = false)
```

*   **Parameters:**
    *   `string $hook`: The identifier of the hook to trigger.
    *   `array $params`: The parameters to pass to each callback.
    *   `bool $returnAll`: If true, returns an array of all non-null outputs; if false, returns a single aggregated result (either a single value or concatenated string).

**Usage Example:**

php

```sql
$result = $hooks->trigger('my_custom_hook', ['foo', 'bar']);

// If only one callback returns a value, $result holds that value.// Otherwise, when multiple outputs exist, you can:$allResults = $hooks->trigger('my_custom_hook', ['foo', 'bar'], true);
```

### action() Method

The `action()` method is similar to `trigger()` but it does not collect return values. It is useful for callbacks that perform side effects.

**Method Signature:**

php

```plain
public function action(string $hook, array $params = [])
```

**Usage Example:**

php

```elixir
$hooks->action('after_save', [$record]);
```

### filter() Method

Use the `filter()` method to pass a value through registered callback filters. Each filter can transform the value before it is returned.

**Method Signature:**

php

```plain
public function filter(string $hook, $value, array $params = [])
```

**Usage Example:**

php

```php
$originalValue = "Hello, World!";
$filteredValue = $hooks->filter('modify_greeting', $originalValue, ['additional' => 'param']);

// The first parameter of each callback is the current value.
```

## Unregistering and Clearing Hooks

### unregister() Method

Remove a specific callback from a hook at a given priority.

**Method Signature:**

php

```php
public function unregister(string $hook, callable $callback, int $priority = 10): bool
```

**Usage Example:**

php

```php
$callback = function() { /* ... */ };
$hooks->register('my_hook', $callback);
$hooks->unregister('my_hook', $callback);
```

### clear() Method

Remove all callbacks for a specified hook.

**Method Signature:**

php

```php
public function clear(string $hook): void
```

**Usage Example:**

php

```elixir
$hooks->clear('my_hook');
```

## Managing Internal State

The `HyperHooks` class includes an optional state storage mechanism for temporary data between hooks.

**Setting State:**

php

```php
public function setState(string $key, $value): void
```

**Getting State:**

php

```php
public function getState(string $key);
```

**Usage Example:**

php

```elixir
$hooks->setState('current_user', $user);
$user = $hooks->getState('current_user');
```

## Error Handling and Logging

Both `trigger()`, `action()`, and `filter()` wrap callback execution in try-catch blocks:

*   If a callback throws an exception or error (any `Throwable`), the error is logged using `error_log()` (or CodeIgniter’s `log_message()` for filters) with the hook name.
*   The exception is re-thrown, ensuring that error visibility is maintained, and you can optionally handle it at a higher level.

## Example Usage

Below is a combined example that demonstrates registering, triggering, and filtering a hook.

php

```php
// Retrieve the singleton instance.$hooks = \App\Services\HyperHooks::getInstance();

// Register a filter that appends an exclamation mark.$hooks->register('format_text', function ($value) {
    return $value . '!';
}, 10);

// Register an action hook that simply logs a message.$hooks->register('log_event', function ($message) {
    // Imagine using CodeIgniter's log_message() here.error_log("Event logged: " . $message);
    // No return necessary.});

// Trigger the filter:$result = $hooks->filter('format_text', 'Hello');
echo $result; // Outputs: Hello!// Execute an action – no returned data.$hooks->action('log_event', ['User registered']);

// Trigger a hook and collect output.$hooks->register('collect_data', function () {
    return 'Data1';
});
$hooks->register('collect_data', function () {
    return 'Data2';
});

$output = $hooks->trigger('collect_data', [], true);
print_r($output); // Outputs: Array ( [0] => Data1 [1] => Data2 )
```

## Notes

*   **Ordering:** Hooks are sorted by their numerical priorities; lower numbers run earlier. Be mindful when registering multiple callbacks to maintain the desired order.
*   **Singleton Design:** As this is a singleton pattern, any modifications to hooks or state remain globally available throughout your application lifecycle.
*   **Flexibility:** The system supports both “action” (no returned value) and “filter” (value transformations) use cases. Choose the method that best fits your scenario.
*   **State Storage:** The optional state management can be used to pass temporary information between hooks without polluting global scope.

# Available Hooks & Filters

This documentation describes what each hook or filter is intended for, the naming conventions, and where they are used within the system.

> **Note:** In this documentation, any hook whose name ends with `:data` is used as a filter. Filters work by taking an input value, passing it through a chain of callbacks (hook handlers), and then returning the modified value. Hooks without `:data` in their name are “action” hooks—they execute callbacks to perform tasks (actions) without necessarily modifying a common value.

## 1\. Hyper CMS Core

Hyper CMS core makes use of hooks both in the _backend_ and _core_ areas to allow customization of the administrative interface and internal module processing.

### Backend Hooks & Filters

The following hooks and filters are available to extend or modify the behavior of the Hyper CMS backend (administrative area):

#### `part:view:sidebar:settings`

**Internal Name:** `backend:part:view:sidebar:settings`

**Label:** Settings Sidebar

**Description:** Used to insert or modify content in the sidebar settings panel. This hook allows developers to add new panels or settings related to the administration sidebar

#### `controller:entries:edit`

**Internal Name:** `backend:controller:entries:edit`

**Label:** Edit Entries Controller

**Description:** Triggers when the Edit Entries Controller is invoked. Developers can use this hook to modify controller behavior or add custom entry editing features.

#### `view:models:new`

**Internal Name:** `backend:view:models:new`

**Label:** New Models View

**Description:** Allows customization of the view used when creating new models.

#### `view:models:edit`

**Internal Name:** `backend:view:models:edit`

**Label:** Edit Models View

**Description:** Provides the ability to alter or enhance the view presented when editing a model.

#### `view:entries:new`

**Internal Name:** `backend:view:entries:new`

**Label:** New Entries View

**Description:** Allows customization of the view used when creating new entries.

#### `view:entries:edit`

**Internal Name:** `backend:view:entries:edit`

**Label:** Edit Entries View

**Description:** Provides the ability to alter or enhance the view presented when editing an entry.

#### `controller:settings`

**Internal Name:** `backend:controller:settings`

**Label:** Settings Controller

**Description:** Fires in the main settings controller, permitting additional processing as the settings interface is handled.

#### `controller:settings:data` (filter)

**Internal Name:** `backend:controller:settings:data`

**Label:** Data on Settings Controller

**Description:Filter:** Use this filter to modify or add data before it is used or rendered by the Settings Controller.

#### `controller:settings:update`

**Internal Name:** `backend:controller:settings:update`

**Label:** Update Settings Controller

**Description:** Provides a hook that is called when settings are updated. Developers can use this to perform additional actions or validations upon settings updates.

#### `view:settings`

**Internal Name:** `backend:view:settings`

**Label:** Settings View

**Description:** This hook provides an extension point for modifying the settings view as shown in the backend interface.

#### `controller:menu:data` (filter)

**Internal Name:** `backend:controller:menu:data`

**Label:** Menu Data on Base Controller

**Description:Filter:** This filter allows modification of the menu data generated by the base controller. Ideal for altering or decorating the administrative menu.

#### `controller:entries:edit:data` (filter)

**Internal Name:** `backend:controller:entries:edit:data`

**Label:** Data on Edit Entries Controller

**Description:Filter:** Use this filter to transform or supplement the data processed during the editing of entries.

### Core Hooks & Filters

These hooks run during the internal processes of Hyper CMS (outside of the standard backend rendering):

*   `modules:init`

**Internal Name:** `core:modules:init`

**Label:** Core Init Modules

**Description:** Triggered during module initialization, allowing changes or extensions to the module loading and initialization process.

## 2\. Paging System Hyper CMS Module

The Paging System module (part of Hyper CMS) has its own set of hooks to allow customization in both frontend display areas and backend control panels.

### Frontend Hooks & Filters

These hooks affect the public-facing parts of your site where the paging system is in use:

#### `main`

**Internal Name:** `frontend:main`

**Label:** Main Frontend

**Description:** Used to insert or modify custom content within the main section of the frontend. This is useful for adding dynamic content, banners, or other elements on primary pages.

#### `head`

**Internal Name:** `frontend:head`

**Label:** Head Frontend

**Description:** Provides an insertion point in the `<head>` section of your pages so that custom meta tags, CSS, or scripts can be added.

#### `header`

**Internal Name:** `frontend:header`

**Label:** Header Frontend

**Description:** Allows modification or augmentation of the header area of your site. You can add navigation elements, extra branding, or other components.

#### `footer`

**Internal Name:** `frontend:footer`

**Label:** Footer Frontend

**Description:** Provides a hook to change or enhance the footer area. Ideal for adding custom footnotes, links, or tracking scripts.

### PagingSystemBackend Hooks & Filters

These are used in the backend aspects of the Paging System module (typically for administration or editor interfaces):

#### `controller:editor:index:data` (filter)

**Internal Name:** `pagingsystembackend:controller:editor:index:data`

**Label:** Data on Index Editor Paging System Controller

**Description:Filter:** Modify or extend the data provided by the index editor controller within the paging system.

#### `controller:frontend:index`

**Internal Name:** `pagingsystembackend:controller:frontend:index`

**Label:** Index Frontend Paging System Controller

**Description:** This hook lets you customize the behavior of the frontend index controller within the paging system, allowing changes to how content is loaded or displayed.

#### `controller:frontend:index:pagehtml` (filter)

**Internal Name:** `pagingsystembackend:controller:frontend:index:pagehtml`

**Label:** Page HTML on Index Frontend Paging System Controller

**Description:Filter:** Use this filter to alter or inject custom HTML into the page output generated by the frontend index controller of the paging system.

## Using These Hooks and Filters

Developers integrate with these hooks by registering callbacks using the HyperCMS Hooks system. For example:

php

```php
// Retrieve the singleton instance of HyperHooks
$hooks = \App\Services\HyperHooks::getInstance();

// Register a callback for a filter (example: modifying menu data)
$hooks->register('controller:menu:data', function ($menuData) {
    // Modify the $menuData array as needed$menuData[] = 'New Custom Menu Item';
    return $menuData;
});

// Register an action callback for a controller hook
$hooks->register('controller:settings:update', function () {
    // Perform additional actions when settings are updated
    log_message('info', 'Settings have been updated.');
});
```

> **Important:**  
> When using filters (hooks ending in `:data`), your callback should accept the data as its first argument, modify it if necessary, and return the new value.  
> For action hooks, callbacks perform tasks or side effects and do not necessarily require a return value.

## Summary

*   **Backend Core Hooks & Filters:** Customize the admin interface and settings controllers.
*   **Core Hooks:** Extend internal module initialization.
*   **Paging System Frontend Hooks & Filters:** Insert or modify content in public-facing areas like the main, head, header, and footer sections.
*   **PagingSystemBackend Hooks & Filters:** Adjust the behavior of backend controllers in the paging system.

# Routes

Routes are separated based on its visibility and functionality. To keep the consistency and separation of concern, look at the following route conventions in Hyper CMS. It's up to you whether to respect it or not.

*   `public` Where we place publicly available features such as File Server.
*   `auth` All authentication related features.
*   `admin` Administrator's home and all admin related features.
*   `admin/api` Administrator-only API endpoints. For instance, File Manager APIs, as we don't want those endpoints to be publicly accessible for security reasons.
*   `api` Publicly available API endpoints accessible by including Bearer token in the request header.
*   We rarely name or use aliases to routes to make the route group and actual route name visible at a glance unless necessary, such as Auth routes.

# Naming Conventions

## Model Fields

*   A field must have the same name across model, view, and controller to maintain consistency. For example, a table has a field named 'foo' should have an input name of 'foo' in the view. Another example is, you have a table named 'bar', if you have a field 'foo' aliased as 'bar\_foo' to prevent name collision with another table's 'foo' field, you should also name the input as 'bar\_foo' in the view.

## Views

*   Window-scoped JS variables must be prefixed with the view name. For example, variable 'monaco' inside 'models\_action' should be named as 'window.modelsAction\_monaco'.

# Queries

## ModelDataModelGet

*   The `ID` field is named from the perspective of Models, that is, it represents the model's identifier, while the identifier for the model data is named `data_id`.