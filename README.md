# Astro Scaffolding: Svelte + Tailwind + Prettier

Create an Astro project with the basic template

```sh
pnpm create astro@latest -- --template basics
```

Add Svelte

```sh
pnpm astro add svelte
```

Add tailwindcss framework

```sh
pnpm astro add tailwind
```

Add prettier on devDependencies

```sh
pnpm install prettier prettier-plugin-astro prettier-plugin-svelte prettier-plugin-tailwindcss -D
```

Run the project

```sh
pnpm run dev
```

### Configuring Prettier
See the `.prettierrc` file.

### Configuring TypeScript
See the `tsconfig.json` file.
Using aliases

```json
{
 ...
    "@components/*": ["./src/components/*"],
 ...
}
```

Then import using the aliases in your project

```js
import Button from '@components/controls/Button.astro';
```

## 📁 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
│   └── favicon.svg
├── src
│   ├── assets
│   │   └── astro.svg
│   ├── components
│   │   └── Welcome.astro
│   ├── layouts
│   │   └── Layout.astro
│   └── pages
│       └── index.astro
└── package.json
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 💻 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `pnpm install`             | Installs dependencies                            |
| `pnpm dev`             | Starts local dev server at `localhost:4321`      |
| `pnpm build`           | Build your production site to `./dist/`          |
| `pnpm preview`         | Preview your build locally, before deploying     |
| `pnpm astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `pnpm astro -- --help` | Get help using the Astro CLI                     |
