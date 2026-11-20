# React and TypeScript

Use function components. Store minimal core state, update it immutably, and derive display data from constants and core state with pure functions. Use handlers, API infrastructure, or effects for external interactions. Keep derivations out of effects and direct DOM mutation out of rendering.

- **39–40** Reserve shared `components/ui/` for broadly reusable primitives. Keep page-only components, hooks, stores, functions, and types beside their page.
- **41–47, 57** Show the main visible business regions directly in a complex page’s `index.tsx`. Put shared coordination in page-level `hooks/`, types in `objects/`, calculations in `functions/`, and region components in `components/`. Use clear paths such as `pages/objects/` for objects shared across pages. Keep simple regions in one file. Nest only when collaborating parts or state become hard to follow.
- **48–53** Mirror backend service folders and provide a corresponding caller for each frontend-facing message where practical. Internal messages need none. Use a simple immutable transport class with explicit inputs and `send(): Promise<Response>`. Outside those folders, share token handling, base classes, name derivation, sending, and response processing. Split large utilities by responsibility. Use the backend naming rule. Send the token for protected calls so the backend can derive trusted identity.
- **54–55, 58** Remove unused scaffolding, assets, and dependencies. Use Tailwind, adding custom CSS only where necessary. Prefer direct TypeScript with types that improve safety or readability.
- **60** Explicitly model loading, ready, empty, error, and relevant operation states on complex pages. Simple forms may keep unambiguous local state.

Use route parameters, search parameters, or location state for one-time navigation input. Load destination-owned data by ID. For persistent cross-page core state, keep the Zustand store private. Expose only needed `useXXX` subscriptions, `getXXXSnap` reads outside rendering, and `setXXX` updates. Pass values into pure functions.
