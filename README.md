# critter-forum

## Contents
<!-- TOC -->
* [critter-forum](#critter-forum)
    * [Contents](#contents)
    * [System Patterns](#system-patterns)
        * [1.0 App Pages](#10-app-pages)
        * [2.0 Documentation](#20-documentation)
            * [2.1 File-level Header](#21-file-level-header)
            * [2.2 Function-level Header](#22-function-level-header)
            * [2.3 Const-level Headers](#23-const-level-headers)
            * [2.4 Type-level and Interface-level Headers](#24-type-level-and-interface-level-headers)
        * [3.0 Features](#30-features)
            * [3.1.0 Admin](#310-admin)
                * [3.1.1 Permissions](#311-permissions)
            * [3.2.0 Alerts](#320-alerts)
                * [3.2.1 Defining Alerts](#321-defining-alerts)
                * [Alert Types and Presentation](#alert-types-and-presentation)
                    * [Severity](#severity)
                    * [Presentation](#presentation)
                * [Creating an alert](#creating-an-alert)
                * [Server Actions](#server-actions)
            * [Icons](#icons)
        * [Feature Structure](#feature-structure)
            * [Actions](#actions)
            * [Components](#components)
            * [Constants](#constants)
            * [Queries](#queries)
            * [Utilities](#utilities)
                * [Types](#types)
            * [Views](#views)
<!-- TOC -->

## System Patterns

### 1.0 App Pages

- Each `/page.tsx` should be light-weight and contain only the session and permission checks, etc, and a call to the
  associated page's view.

```tsx
/**
 * @fileOverview    <description>
 * @module          <primary module/feature>
 */

/**
 * <description>
 */
export default async function ExamplePage() {

    const session = await requireUnverifiedAuth();
    return <ExampleView params={<any required params>}/>;
        }
```

Alternatively:

```tsx
/**
 * @fileOverview    <description>
 * @module          <primary module/feature>
 */

/**
 * <description>
 */
export default async function ExmaplePage({params}: ExamplePageProps) {

    const profile = await sessionCheck(params);

    return <ExampleView params={<any required params>}/>;
        }
```

### 2.0 Documentation

#### 2.1 File-level Header

```tsx
/**
 * @fileOverview    <one-line description>
 * @module          features/<feature name> OR core-application
 *
 * @TODO            <summary of any pending items in the file>
 */
```

#### 2.2 Function-level Header

```tsx
/**
 * <one-line description>
 *
 * @remarks     <additional details>
 * @remarks     <additional details>
 *
 * @TODO        <something to do>
 * @TODO        <something to do>
 *
 * @param       param1      <A simple param>
 * @param       [param2]    Optional; <an optional param>
 *
 * @returns     {<type>}    <return statement>
 */
```

#### 2.3 Const-level Headers

```tsx
/** <one-line description> */

/**
 * <one-line description>
 *
 * @remarks     <additional details>
 */
```

#### 2.4 Type-level and Interface-level Headers

```tsx
/**
 * <one-line description>
 *
 * @remarks     <additional details>
 * @remarks     <additional details>
 *
 * @TODO        <something to do>
 * @TODO        <something to do>
 *
 * @param       param1      <A simple param>
 * @param       [param2]    Optional; <an optional param>
 *
 * @property    property    <A simple param>
 * @property    [property]  Optional; <an optional param>
 *
 * @returns     {<type>}    <return statement>
 */
```

### 3.0 Features

#### 3.1.0 Admin

- TODO

##### 3.1.1 Permissions

- TODO

#### 3.2.0 Alerts

##### 3.2.1 Defining Alerts

- Alerts are defined in the owning feature's `constants/alerts.ts file`.
- Core application alerts live in `features/alerts/registry.ts`.
- Each definition specifies four things:
    - `severity`: success, info, warn, or error.
    - `message`: User-facing text. Dynamic values use {tokens}.
    - `presentation`: toast, inline, or none.
    - `log`: Whether to log on the server and/or client.

```ts
export const EXAMPLE_ALERTS = {
    EXAMPLE_SUCCESS: {
        severity: "success",
        message: "Saved.",
        presentation: "toast",
        log: {server: "info", client: false},
    },

    EXAMPLE_WARNING: {
        severity: "warn",
        message: "Enter a valid name.",
        presentation: "inline",
        log: {server: false, client: false},
        field: "name",
    },
} as const satisfies Record<string, AlertDefinition>;
```

##### Alert Types and Presentation

- The severity and presentation are separate settings. Any severity can use any presentation.

###### Severity

| Type    | Use                           |
|---------|-------------------------------|
| Success | Completed operation           |
| Info    | Useful, non-error information |
| Warning | Something needs attention     |
| Error   | Operation failed              |

###### Presentation

| Presentation | Behaviour                                                 |
|--------------|-----------------------------------------------------------|
| `toast`      | Appears in the global toast stack.                        |
| `inline`     | Stored by `useAlerts()` and rendered with `AlertBanner`.  |
| `none`       | Not displayed; logging still follows the registry policy. |

##### Creating an alert

```ts
const simpleAlert = createAlert(EXAMPLE_SUCCESS);

const fullAlertOptions = createAlert(EXAMPLE_INVALID, {
    severity: "warn",
    presentation: "toast",
    ref: "...",
    field: "name",
    params: {seconds: 30},
});
```

#####  Server Actions

- Use `safeAction()` to wrap server [Actions](#actions).

```ts
"use server";

export const saveExampleAction = safeAction("example.action.scope", async (input: Input) => {
    const invalid = validate(input);
    if (invalid) return fail(invalid);

    await requireAuth();

    const something = await db.insert(/* ... */);

    return succeed(
        something,
        createAlert("EXMAPLE_SAVED"),
    );
});
```

- The above action is returned as an `ActionResult<T>`:

```ts
type ActionResult<T> =
    | {ok: true; data: T; alert?: PublicAlert}
    | {ok: false; alert: PublicAlert};
```

| Helper                  | Use                                                               |
| ----------------------- | ----------------------------------------------------------------- |
| `succeed(data, alert?)` | Return a successful result, optionally with a confirmation alert. |
| `fail(alert)`           | Return an expected failure, such as validation or missing data.   |
| `AlertError`            | Throw an expected, registered failure from deeper server code.    |
| `safeAction`            | Handles logging, references and unexpected exceptions centrally.  |

For an expected failure deep in a helper:

```ts
throw new AlertError("EXAMPLE_NOT_FOUND", {
    cause: error,
    detail: {scope: "save"},
});
```

- Do not catch and suppress unexpected server errors. Let `safeAction()` handle them. It preserves Next.js `redirect()` and `notFound()` behaviour and does not log action arguments.

#### Icons

```tsx
<Icon name={UI_ICONS.SUN} size={ICON_SIZE.SMALL}/>
```

- TODO: complete this section

### Feature Structure

- System functionality is broken into logical packages contained within the `/features` directory.
- Each feature package should contain:
    - `/actions`
    - `/components`
    - `/constants`
    - `/queries`
    - `/utilities`
        - File: `types.ts`
    - `/views`

#### Actions

- TODO

#### Components

- TODO

#### Constants

- TODO

#### Queries

- TODO

#### Utilities

- TODO

##### Types

- TODO

#### Views

- TODO
