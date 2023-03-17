## Directories structure

```
.
├── dist
├── git-hooks
├── public
├── firebase
└── src
    ├── common
    ├── mui
    ├── locales
    ├── router
    ├── components
    ├── errors
    ├── services
    ├── templates
    └── pages
```

## ***dist/***

Directory contains production version of the application

## ***git-hooks/***

Directory contains git-hooks scripts that are run on certain git lifecycles

## ***public/***

Directory contains public assets of the application, like images/global-styles...

## ***fierebase/***

Directory contains Firebase configs like security rules and indexes and also emulators configs for dev needs

## ***src/common/***

```
common
├── CONSTANTS.ts
├── hooks
├── typeguards
├── types
└── utils
```

Directory contains all constant variables, types, typeguards, utils and hooks that should be available across whole
application

### ***src/common/CONSTANTS.ts***

In this file, we should put all constants variables that keep some meaning full data that doesn't change and can be
potentially be usefully across whole application

### ***src/common/hooks***

```
hooks
├── useKeyboardShortcats.ts
└── useLocalStorage.ts
```

Directory contains all hooks that are generic and can be used in many components in this application

### ***src/common/typeguards***

```
typeguards
├── isDefined.ts
└── isNullOrUndefined.ts
```

Directory contains all function that can guarantee variable type that can be sued across whole application. For
example: `isDefined` `isNullOrUndefined`

### ***src/common/types***

```
types
├── OptionalFields.ts
└── RequiredFields.ts
```

Directory contains all common types that can be used across whole application

### ***src/common/utils***

```
utils
├── areObjectsWithSameKeyValues.ts
└── distinctArray.ts
```

Directory contains all helper functions that can be used across whole application

## ***src/mui***

```
mui
├── mui.config.ts
└── colors.ts
```

Directory contains mui configuration files

## ***src/locales***

```
locales
├── pl
│   ├── component-a.json
│   └── component-b.json
├── en
│   ├── component-a.json
│   └── component-b.json
└── i18n.ts
```

Directory contains all available translations for the application

## ***src/router***

```
router
├── router.tsx
├── offers.route.tsx
└── shops.route.ts
```

Directory contains routing table for the application where:

- **`router.tsx`** → main router configuration exposed for `RouterProvider`
- **`[routingTreeName].route.ts`** → file containing all routing information for set of associated routing paths 

## ***src/components***

```
components
└── ComponentA
    ├── ComponentA.tsx
    └── ComponentA.types.ts
```

Directory contains all components that can be used in ***templates** ***pages*** or another components. Single component
should have:

- **`[ComponentName].tsx`** → template and component logic
- **`[ComponentName].types.ts`** → all associated types with component

> In the feature we can think about splitting this directory into ***atoms***, ***molecules*** and ***organisms***

## ***src/errors***

```
errors
├── IncorrectBufferSizeError.ts
└── ShouldNeverHappenError.ts
```

Directory contains all errors that can be found in application

## ***src/services***

```
services
└── ServiceA
    ├── ServiceA.ts
    └── ServiceA.types.ts
```

Directory contains all services that can be sued across the entire application. For example: **`FilterService`**
, **`SortService`**

- **`[ServiceName].ts`** → core logic of the service
- **`[ServiceName].types.ts`** → all associated types with service

## ***src/templates***

```
templates
└── Footer
    ├── Footer.tsx
    └── Footer.types.ts
```

Directory contains all template components that can be used in many pages. For example **`Footer`** and **`Header`** can
be common for Dashboard, Reservation...

- **`[TemplateComponentName].tsx`** → template and template-component logic
- **`[TemplateComponentName].types.ts`** → all associated types with template-component

## ***src/pages***

```
pages
└── ShopsPgae
    ├── ShopsListPgae
    │   ├── ShopsListPgae.tsx
    │   └── ShopsListPgae.types.ts
    └── ShopDetailsPage
        ├── ShopDetailsPage.tsx
        └── ShopDetailsPage.types.ts
```

Directory contains all pages that can be navigated in the application

- **`[PageName].tsx`** → template and page-component logic
- **`[PageName].types.ts`** → all associated types with page-component