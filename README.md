# expo-template

Full-featured [Expo](https://expo.dev) starter for [Platform Blocks](https://platform-blocks.com) — Expo Router with tabs, a persisted light/dark/auto theme switcher, flash-free dark mode on web, Jest, and ESLint. Runs on iOS, Android, and web (with statically rendered web output).

## Use this template

Click **Use this template** on GitHub to create your own repository from it, or scaffold directly:

```bash
npx create-expo-app@latest my-app --template https://github.com/platform-blocks/expo-template
```

## Get started

```bash
npm install
npx expo start
```

Press `i` for iOS simulator, `a` for Android emulator, or `w` for web.

## What's inside

- [`@platform-blocks/ui`](https://www.npmjs.com/package/@platform-blocks/ui) with all required peer dependencies installed
- **Expo Router** file-based navigation with a two-tab layout ([`app/(tabs)`](<./app/(tabs)>))
- **Dark mode done right** — a light/dark/auto switcher on the Settings tab, persisted across launches; on web, a pre-hydration script in [`app/+html.tsx`](./app/+html.tsx) applies the saved theme before first paint so dark-mode visitors never see a light flash
- **Static web output** — `npx expo export --platform web` prerenders every route
- **Jest** via `jest-expo` with an example component test in [`__tests__/`](./__tests__)
- **ESLint** (`eslint-config-expo`) and **TypeScript** in strict mode
- **EAS build profiles** stubbed in [`eas.json`](./eas.json)

## Scripts

| Script | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm test` | Run the Jest test suite |
| `npm run lint` | Lint with ESLint |
| `npm run typecheck` | Type-check with `tsc --noEmit` |

## Learn more

- [Getting started](https://platform-blocks.com/getting-started) — installation, provider, first component
- [Components](https://platform-blocks.com/components) — every component with live demos
- [Minimal template](https://github.com/platform-blocks/expo-min-template) — the same setup with a single screen and no extras

## License

MIT
