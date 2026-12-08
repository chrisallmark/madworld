# Repository Guidelines

## Project Structure & Module Organization

This is a Next.js 16 TypeScript application. Route files live in `src/app`, reusable UI lives in `src/components`, shared React state in `src/contexts`, browser/audio helpers in `src/helpers`, reusable hooks in `src/hooks`, and service integrations in `src/services`. Runtime media and its S3 infrastructure are maintained in the `madworld-assets` submodule at `public/assets`.

## Build, Test, and Development Commands

Use pnpm, as pinned by `packageManager`.

- `pnpm install`: install dependencies.
- `pnpm dev`: start the local Next.js development server using `public/assets`. Run `git submodule update --init --recursive` after cloning.
- `pnpm build`: create a production Next.js build.
- `pnpm start`: run the production server after `pnpm build`.
- `pnpm lint`: run ESLint using the flat config in `eslint.config.mjs` with Next core-web-vitals and TypeScript rules.
- `pnpm format` / `pnpm format:check`: write or verify Prettier formatting.
- `pnpm commit`: create a Conventional Commit through Commitizen.

## Coding Style & Naming Conventions

Write TypeScript and React function components. Keep components in `PascalCase` files such as `Player.tsx`; hooks should be `useCamelCase`, for example `useTrack.ts`. Prefer the `@/*` path alias for imports from `src`, then relative imports for nearby files. Formatting is handled by Prettier, including sorted imports via `@ianvs/prettier-plugin-sort-imports`. Use strict TypeScript-friendly code and avoid browser APIs outside client-safe React code.

## Testing Guidelines

Run Jest (jsdom) with `pnpm test`, or use `pnpm test:watch` during development. Place tests near the code they cover or in a `tests` directory, and use names like `Component.test.tsx` or `helper.test.ts`. Also verify changes with `pnpm lint`, `pnpm format:check`, and `pnpm build`.

## Commit & Pull Request Guidelines

Commits must follow Conventional Commits; commitlint runs from the Husky `commit-msg` hook. Recent history uses messages like `fix: update commit-msg`, `build: update allowed_origins`, and `docs: update docs`. Use `feat:` for user-visible features, `fix:` for patches, `build:` for deployment/build changes, and `docs:` for documentation-only updates.

Pull requests should include a concise description, verification steps run, linked issues when applicable, and screenshots or screen recordings for UI changes. Note any changes to public media assets, S3/Terraform settings, or required environment variables.

## Security & Configuration Tips

Do not commit AWS credentials, `.env` files, or `terraform/terraform.tfvars`. Production audio uses S3 and expects `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, and `AWS_BUCKET` in the deployment environment.

## Architecture

Next.js 16 App Router app (TypeScript, React 19) — a single-page audio player. Path alias `@/*` → `src/*`.

### Asset-source split (development vs production)

`src/services/audio.ts` selects the asset source using `NODE_ENV`:

- **Development**: `getExtras` / `getSamples` / `getTracks` read filenames from `public/assets/extras`, `public/assets/samples`, and `public/assets/tracks` via `fs.readdirSync` (populated by the `madworld-assets` git submodule). The `package.json` `"browser": { "fs": false }` field prevents `fs` from leaking into client bundles — these helpers must stay server-only (called from `src/app/page.tsx`, a server component).
- **Production**: same helpers list objects from an S3 bucket using `@aws-sdk/client-s3` (lazy-initialised via `getS3Client()`, which calls `requireEnv()` for `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET`). `listS3` paginates via `ListObjectsV2Command` continuation tokens. The Terraform and S3 bucket configuration live in the `madworld-assets` submodule repo.
- `getVideoUrl()` follows the same dev/prod split and is consumed by `page.tsx` (server) → threaded as a `videoUrl` prop through `MadWorld` → `Background`. Don't reintroduce the prod URL inline in any client component.

`page.tsx` exports `dynamic = "force-dynamic"` to prevent Next.js from statically pre-rendering it at build time — static generation would invoke `requireEnv()` without AWS credentials and fail. The page is always server-rendered on demand.

When adding new audio asset categories, update `audio.ts` and the Terraform config in the `madworld-assets` repo.

### Component flow

`page.tsx` (server) fetches extras/sample/track lists and the video URL → `MadWorld` (client) gates the UI on a click via `Splash` to satisfy browser autoplay policies → `Player` mounts `AudioVolumeProvider`, with an inner `PlayerContent` component that calls `useExtra` and renders `Track` and `Sample`.

### Audio coordination via context

`src/contexts/Audio.tsx` exposes `AudioVolumeContext` / `AudioVolumeProvider`. The context is deliberately _not_ called `AudioContext` because that would shadow the browser's `window.AudioContext` global used by `useTrack`. In addition to `volume`/`setVolume`, the context carries `lastAudioPlayedAt` (timestamp, initialized to `Date.now()`) and `notifyAudioPlayed` (resets the timestamp). Both `useSample` and `useExtra` call `notifyAudioPlayed()` when they begin playback.

- `useTrack` (background music) creates a Web Audio `AudioContext` + `GainNode` chained to the `<audio id="track">` element and writes `volume` into the gain node. Track shuffles to a different track on `onEnded`.
- `useSample` (commentary clips) plays `<audio id="sample">` and ducks the music to `DUCK_VOLUME` (0.33) while playing, restoring `FULL_VOLUME` (1) on `onended`/error. It calls `audio.removeAttribute("src")` before `audio.load()` to clear any `src` set by `useExtra` — per HTML spec, a `src` attribute takes precedence over `<source>` children.
- `useExtra` (idle extras) waits a random 1–5 minute idle interval (chosen fresh each effect run) with no audio activity then auto-plays a random clip from the `extras/` prefix using the same `<audio id="sample">` element and the same ducking behaviour. The idle timer is reset via `lastAudioPlayedAt` whenever either hook plays audio. The `idleTimer` callback performs no React state updates (only `audio.src` / `audio.load()`); all state updates happen inside a nested `playTimer` — this avoids a re-render that would run effect cleanup and cancel `playTimer` before it fires.

Shared audio constants (`DUCK_VOLUME`, `FULL_VOLUME`, `SAMPLE_START_DELAY_MS`) live in `src/hooks/audioConstants.ts`.

The two `<audio>` elements are referenced by DOM id (looked up via `getAudioElement` in `src/helpers/audioElement.ts`, which uses `instanceof HTMLAudioElement` rather than an `as` cast). Keep the ids `track` and `sample` and the `crossOrigin="anonymous"` attribute (required for the Web Audio graph to read S3-hosted media).

### Background visuals

`Background.tsx` layers (a) a randomized still from `/images/madworld-NN.jpg` chosen by `useBackground` (rotates every 30s, 20 images), (b) an autoplaying muted looping MP4 that fades in on `canplay` and falls back to the still on error, (c) animated rain `<hr>` elements from `useRain`, and (d) a scanlines overlay wrapping `children`. The still index is zero-padded to two digits — image filenames must follow `madworld-00.jpg` … `madworld-19.jpg`.

### UI library

`semantic-ui-react` (beta) plus `styled-components`. The compiled Semantic UI CSS lives at `src/app/semantic.css` (~750KB) and is imported once in `layout.tsx`; custom theme overrides live in `src/app/themes/`. Component-level styling uses `styled-components` with the `$prop` transient-prop convention. The root layout uses `StyledComponentsRegistry` to insert server-rendered styles into the HTML stream. The shared dropdown wrapper for the music-track and sample selectors is `src/components/AudioDropdown.tsx`; filename-display formatting is `displayNameFromUrl` in `src/helpers/format.ts`.

## Dependency pins

- **React is `^19`** — `semantic-ui-react@3.0.0-beta.2` advertises peer-deps capped at `react@^18`, and `pnpm-workspace.yaml` explicitly allows React and React DOM 19 for peer resolution.
- `@types/node` is pinned to the Node.js 26 major.

## Security headers

`next.config.mjs` exports a `headers()` function that applies CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, and Permissions-Policy to all routes. The CSP allows `'unsafe-inline'` for both scripts (Next inline) and styles (styled-components / Semantic UI); in development it also adds `'unsafe-eval'` to `script-src` for Next.js HMR. `https://*.amazonaws.com` is allowed for S3 media, `https://va.vercel-scripts.com` in `script-src` and both `https://va.vercel-scripts.com` / `https://vitals.vercel-insights.com` in `connect-src` for Speed Insights, and `https://fonts.googleapis.com` / `https://fonts.gstatic.com` for the Lato webfont imported by `semantic.css`. If you add a new third-party script, font, or media host, update the matching CSP directive.

## Deployment

**Vercel**: `@vercel/speed-insights` is wired into the root layout, `metadataBase` points at `mad-world.vercel.app`. Audio/video assets live in the `public/assets` submodule and are not deployed to Vercel — production serves them from S3.

**Docker**: a `Dockerfile` (shared build base, deps, builder, and runner stages on `node:26-alpine`) and `.dockerignore` are included. `next.config.mjs` sets `output: 'standalone'` for a minimal runner image. The `.dockerignore` excludes `public/assets` (the audio/video submodule) from the build context since production fetches them from S3. Inject the four AWS env vars at container runtime.
