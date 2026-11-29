# critter-forum

## Contents

<!-- TOC -->
* [critter-forum](#critter-forum)
    * [Contents](#contents)
    * [System Patterns](#system-patterns)
        * [App Pages](#app-pages)
        * [Documentation](#documentation)
            * [File-level Header](#file-level-header)
            * [Function-level Header](#function-level-header)
            * [Const-level Headers](#const-level-headers)
            * [Type-level and Interface-level Headers](#type-level-and-interface-level-headers)
        * [Features](#features)
            * [Admin](#admin)
                * [Permissions](#permissions)
            * [Alerts](#alerts)
                * [Defining Alerts](#defining-alerts)
                * [Alert Types and Presentation](#alert-types-and-presentation)
                    * [Severity](#severity)
                    * [Presentation](#presentation)
                * [Creating an alert](#creating-an-alert)
                * [Server Actions](#server-actions)
                * [Components](#components)
                * [Logging](#logging)
            * [Icons](#icons)
        * [Feature Structure](#feature-structure)
            * [Actions](#actions)
            * [Components](#components-1)
            * [Constants](#constants)
            * [Queries](#queries)
            * [Utilities](#utilities)
                * [Types](#types)
            * [Views](#views)
<!-- TOC -->

## System Patterns

### App Pages

- Each `/page.tsx` should be light-weight and contain only the session and permission checks, etc, and a call to the
  associated page's view.
- Pages use a default export. Views live in the owning feature.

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

With params and an ownership check (profile pattern):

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

### Documentation

- Every file, function, const, type and interface gets a JSDoc header.
- `@module` is `<feature name>` or `core-application`.

#### File-level Header

```tsx
/**
 * @fileOverview    <one-line description>
 * @module          <feature name> OR core-application
 *
 * @TODO            <summary of any pending items in the file>
 */
```

#### Function-level Header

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

#### Const-level Headers

```tsx
/** <one-line description> */
```

```tsx
/**
 * <one-line description>
 *
 * @remarks     <additional details>
 */
```

#### Type-level and Interface-level Headers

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

### Features

#### Admin

- Admin is a feature with its own dashboard (`views/`, `components/`) plus sub-features, such as `user-management/`,
  that each use the standard folders.
- Admin alerts live in `admin/constants/alerts.ts` (`ADMIN_ALERT_CODES`).
- Every admin page calls `requirePagePermission`. Every admin mutation calls `requireActionPermission`.

```ts
"use server";

export const deleteUserAction = safeAction("admin.users.delete", async (userId: string) => {
    await requireActionPermission(PERMISSIONS.<NAME>);
    await deleteUser(userId);
    return succeed(null, createAlert("ADMIN_USER_DELETED"));
});
```

##### Permissions

- `requirePagePermission` protects a page. `requireActionPermission` protects a mutation. A page guard never replaces an
  action guard.
- Permissions are defined once in `permissions/constants/permissions.ts`.
- Keys mirror values, and values use `area.resource.action` in lowercase.
- Values are stored as text in `user_permission.permission`. Never rename or reuse one without migrating the stored
  rows.
- Permissions are independent. Holding one never implies another.
- `Permission` is derived from `PERMISSIONS`; do not retype it.
- Pages: call `requirePagePermission` first in the page. Do not rely on a layout. Signed-out visitors are redirected to
  login, and signed-in users without the grant get `notFound()`.
- Actions: call `requireActionPermission` first inside `safeAction`. It returns the session. Denial throws
  `AlertError(ADMIN_ALERT_CODES.PERMISSION_DENIED)`.
- Never catch the redirect or not-found errors these guards throw.

```ts
export const PERMISSIONS = {
    ADMIN_USERS_EDIT: "admin.users.edit",
} as const;

export type Permission = (typeof PERMISSIONS)[keyof typeof PERMISSIONS];
```

```tsx
// page
await requirePagePermission(PERMISSIONS.ADMIN_USERS_ACCESS);

// action
const session = await requireActionPermission(PERMISSIONS.ADMIN_USERS_EDIT);
```

#### Alerts

##### Defining Alerts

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

##### Server Actions

- Use `safeAction()` to wrap server [Actions](#actions).
- Do not catch and suppress unexpected errors.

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
    | { ok: true; data: T; alert?: PublicAlert }
    | { ok: false; alert: PublicAlert };
```

| Helper                  | Use                                                               |
|-------------------------|-------------------------------------------------------------------|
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

- Do not catch and suppress unexpected server errors. Let `safeAction()` handle them. It preserves Next.js `redirect()`
  and `notFound()` behaviour and does not log action arguments.

##### Components

- Use `present()` routes by the registry's presentation.

```tsx
const {present, clear, formAlert, fieldAlert} = useAlerts();

async function onSubmit() {
    clear();
    const result = await saveExampleAction(input);
    if (!result.ok) return present(result.alert);
    present(result.alert ?? createAlert("EXAMPLE_SAVED"));
}

<AlertBanner alert={formAlert}/>
<AlertBanner alert={fieldAlert("name")} id="name-alert" variant="field"/>
```

##### Logging

```ts
import {logger} from "@/features/alerts/server/logger";        // server
import {clientLogger} from "@/features/alerts/client/logger";  // browser

logger.child({scope: "seed"}).info("Created user.", {email});
```

#### Icons

```tsx
<Icon name={UI_ICONS.SUN} size={ICON_SIZE.SMALL}/>
```

- Take sizes from `ICON_SIZE` and variants from `ICON_VARIANT`.
- Icons are decorative by default (`aria-hidden`). For a meaningful icon, set `semantic` and a `label`.
- Unknown names fall back to the question icon and are logged.
- New icons: add the SVG, import it in `features/icons/registry.ts`, add it to `IconName` and `ICON_REGISTRY`, then add
  a key in `UI_ICONS`

### Feature Structure

- System functionality is broken into logical packages contained within the `/features` directory.
- Each feature package should contain:

| Folder        | Holds                                                    |
|---------------|----------------------------------------------------------|
| `actions/`    | Server actions (`"use server"`, wrapped in `safeAction`) |
| `components/` | Feature UI pieces                                        |
| `constants/`  | `as const` registries: alerts, UI text, policy           |
| `queries/`    | Server-side read-only Drizzle queries                    |
| `utilities/`  | Pure helpers, including `types.ts`                       |
| `views/`      | Page-level composition rendered by `page.tsx`            |

#### Actions

- One action per file in `actions/`, named `<verb>-<noun>-action.ts`, exporting `<verb><Noun>Action`.
- The file starts with `"use server"`, and the export is wrapped in `safeAction`.
- The scope name comes from a constant (for example `ADMIN_ACTION_NAMES.USER_UPDATE`), not a literal.
- Order inside the action: guard, normalize input, validate, load, write, `succeed`.
- Expected failures use `fail(createAlert(CODE))`. Unexpected ones throw.
- Alert codes come from the feature's constants, for example `ADMIN_ALERT_CODES.USER_UPDATED`.

```ts
"use server";

export const updateUserAction = safeAction(
    ADMIN_ACTION_NAMES.USER_UPDATE,
    async (input: UpdateUserInput) => {

        await requireActionPermission(PERMISSIONS.ADMIN_USERS_EDIT);

        const normalized = {userId: input.userId.trim(), name: input.name.trim()};

        const invalid = validateUserUpdate(normalized);
        if (invalid) return fail(invalid);

        const [existing] = await getUserById({userId: normalized.userId});
        if (!existing) return fail(createAlert(ADMIN_ALERT_CODES.USER_NOT_FOUND));

        await updateUser(normalized);

        return succeed(undefined, createAlert(ADMIN_ALERT_CODES.USER_UPDATED));
    },
);
```

#### Components

- Files are kebab-case. Feature UI blocks are named `*-panel.tsx` (for example `admin-edit-user-panel.tsx`).
- Panels are composed by views. Pages never render panels directly.
- Components that use state, hooks or `useAlerts()` start with `"use client"`.
- A component that is shared across features stays in its owning feature (`Icon`, `AlertBanner`, `PageHeader`).
- Components receive prepared props, typed in the feature's `types.ts`. They do not query the database.

```tsx
"use client";

export function ExamplePanel({user}: ExamplePanelProps) {
    const {present, clear, formAlert} = useAlerts();
    /* ... */
}
```

#### Constants

- TODO

- Group related values in an upper-case object `as const`. Derive unions from the object (`typeof X[keyof typeof X]`)
  instead of retyping them. Never repeat magic strings outside the registry.
- Group values in an upper-case object `as const`. Keys mirror values where practical.
- Derive union types from the object instead of retyping them.
- Registries use `as const satisfies Record<...>`.
- Do not repeat magic strings elsewhere; import the constant.

```ts
export const ADMIN_ACTION_NAMES = {
    USER_UPDATE: "admin.users.update",
} as const;
```

#### Queries

- One query per file in `queries/`, named `<verb>-<noun>.ts`, exporting a function with the same name in camelCase.
- Parameters are a single object (`getUserById({userId})`).
- Queries are server-side Drizzle reads or writes. They return the row or rows, or `null`. Callers destructure
  (`const [row] = await ...`).
- Queries do not check authentication or permissions. Guards in the page or action do that.
- Convert database rows to the feature's own type before they reach a view.

```ts
// queries/get-thing-by-id.ts
export async function getThingById(id: string): Promise<ThingSummary | null> {
    const [row] = await db.select().from(things).where(eq(things.id, id)).limit(1);
    return row ?? null;
}
```

- Return narrowed, feature-owned shapes, not raw DB rows or Better Auth sessions.

```ts
const [existing] = await getUserById({userId});
if (!existing) return fail(createAlert(ADMIN_ALERT_CODES.USER_NOT_FOUND));
```

#### Utilities

- Pure helpers with no I/O, no React and no alerts.
- A validator is one pure function used by both the form and the server action. It returns a `PublicAlert` or `null`.

##### Types

- One `types.ts` at the feature (or sub-feature) root.
- It contains types only. Runtime constants go in `constants/`.
- Use `interface` for object contracts and `type` for unions and compositions.
- Use `import type` for type-only imports.
- Only genuinely cross-feature contracts belong in `src/lib/types.ts`.
- Component props are named `<Component>Props`.

```ts
export interface UpdateUserInput {
    userId: string;
    name: string;
}
```

#### Views

- A view composes a page from panels and shared pieces, such as `PageHeader`.
- Files are named `<name>-view.tsx`, with a default export.
- A view receives prepared props from `page.tsx`. It does not authenticate or query.
- It lives in its owning feature. Home and dashboard are the exceptions, under `src/components/views`.

```tsx
export default function ExampleView({user}: ExampleViewProps) {
    return (
        <>
            <PageHeader/>
            <ExamplePanel user={user}/>
        </>
    );
}
```
