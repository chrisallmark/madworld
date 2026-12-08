![MadWorld](./public/images/madworld-logo.png)

<p align="center">NSFW Sega MadWorld Audio Player</p>

<hr/>

> <i>"Greetings, gore sport fans! It's a beautiful evening on Jefferson Island, just perfect weather for our unwilling contestants to compete in the Varrigan City DeathWatch. My name is Howard "Buckshot" Holmes, and along with my co-commentator Kreese Kreely, I'll be giving you a slay-by-slay account of tonight's bloodbath. With access to the more than ten thousand cameras in this city, you can be sure not to miss a single disembowelment or brutal ass-shanking."</i> — Howard "Buckshot" Holmes

This not-safe-for-work application is a tribute to one of my favourite games - [Madworld](https://www.platinumgames.com/games/madworld) by [Platinum Games](https://www.platinumgames.com/) where you get to experience a unique blend of brutality, humor and madness in a graphic novel-style world that’s black and white and blood-red all over.

In a blatant act of copyright infringement, this application plays randomised tracks from the MadWorld OST and lets you trigger samples of the hilarious in-game commentary from Howard "Buckshot" Holmes (Greg Proops) & Kreese Kreely (John DiMaggio) while displaying a selection of gory screen shots in the background - and if you leave it idle for 1–5 minutes, it'll remind you it's still there...

## Install Package Dependencies

Use Node.js 26.13 or later within the 26.x line to match the release workflow, and pnpm 12.26.0 as pinned in `package.json`.

```
pnpm install
git submodule update --init --recursive
```

## Development Build

```
pnpm dev
```

## Testing

```
pnpm test
```

Run in watch mode with `pnpm test:watch`.

## Production Build

Set the following environment variables when starting the production server. The server uses them to list audio in S3 and resolve media URLs.

```
AWS_ACCESS_KEY_ID=...
AWS_BUCKET=...
AWS_REGION=...
AWS_SECRET_ACCESS_KEY=...
```

```
pnpm build
pnpm start
```

### Assets

Local audio and video assets are provided by the `madworld-assets` submodule at `public/assets`. The AWS S3 and Terraform setup for those assets now lives in the [madworld-assets](https://github.com/chrisallmark/madworld-assets) repository.

## Docker

```
docker build -t madworld .
docker run -p 3000:3000 \
  -e AWS_ACCESS_KEY_ID="..." \
  -e AWS_BUCKET="..." \
  -e AWS_REGION="..." \
  -e AWS_SECRET_ACCESS_KEY="..." \
  madworld
```

The image uses `node:26-alpine` and Next.js standalone output. Audio/video assets are served from S3 at runtime — they are not baked into the image.

## Commits & releases

This repo follows [Conventional Commits](https://www.conventionalcommits.org/) and uses [semantic-release](https://semantic-release.gitbook.io/) to publish versions automatically.

- Run `pnpm commit` for an interactive prompt (commitizen), or write the message by hand.
- A husky `commit-msg` hook runs commitlint and rejects non-conventional messages.
- Pushes to `main` trigger [`.github/workflows/release.yml`](.github/workflows/release.yml), which decides the next version from the commits, updates `CHANGELOG.md` and `package.json`, tags the commit, and publishes a GitHub Release.

| Commit type                                              | Effect             |
| -------------------------------------------------------- | ------------------ |
| `feat: …`                                                | Minor version bump |
| `fix: …`                                                 | Patch version bump |
| `…\!: …` or `BREAKING CHANGE:` footer                    | Major version bump |
| `chore:`, `docs:`, `ci:`, `refactor:`, `test:`, `style:` | No release         |
