<a name="readme-top"></a>

# LearnHub - your all-in-one Learning Management System.

![LearnHub - your all-in-one Learning Management System.](/.github/images/img_main.png "LearnHub - your all-in-one Learning Management System.")

[![Ask Me Anything!](https://flat.badgen.net/static/Ask%20me/anything?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy "Ask Me Anything!")
[![GitHub license](https://flat.badgen.net/github/license/sanidhyy/learnhub?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/blob/main/LICENSE "GitHub license")
[![Maintenance](https://flat.badgen.net/static/Maintained/yes?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/commits/main "Maintenance")
[![GitHub branches](https://flat.badgen.net/github/branches/sanidhyy/learnhub?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/branches "GitHub branches")
[![Github commits](https://flat.badgen.net/github/commits/sanidhyy/learnhub?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/commits "Github commits")
[![Vercel status](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://learnhub-lms.vercel.app/ "Vercel status")
[![GitHub issues](https://flat.badgen.net/github/issues/sanidhyy/learnhub?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/issues "GitHub issues")
[![GitHub pull requests](https://flat.badgen.net/github/prs/sanidhyy/learnhub?icon=github&color=black&scale=1.01)](https://github.com/sanidhyy/learnhub/pulls "GitHub pull requests")

<!-- Table of Contents -->
<details>

<summary>

# :notebook_with_decorative_cover: Table of Contents

</summary>

- [Folder Structure](#bangbang-folder-structure)
- [Getting Started](#toolbox-getting-started)
- [Screenshots](#camera-screenshots)
- [Tech Stack](#gear-tech-stack)
- [Stats](#wrench-stats)
- [Contribute](#raised_hands-contribute)
- [Acknowledgements](#gem-acknowledgements)
- [Buy Me a Coffee](#coffee-buy-me-a-coffee)
- [Follow Me](#rocket-follow-me)
- [Learn More](#books-learn-more)
- [Deploy on Vercel](#page_with_curl-deploy-on-vercel)
- [Give A Star](#star-give-a-star)
- [Star History](#star2-star-history)
- [Give A Star](#star-give-a-star)

</details>

## :bangbang: Folder Structure

Here is the folder structure of this app.

<!--- FOLDER_STRUCTURE_START --->
```bash
learnhub/
  |- actions/
    |-- get-analytics.ts
    |-- get-chapter.ts
    |-- get-courses.ts
    |-- get-dashboard-courses.ts
    |-- get-progress.ts
  |- app/
    |-- (auth)/
    |-- (course)/
    |-- (dashboard)/
    |-- api/
    |-- favicon.ico
    |-- globals.css
    |-- layout.tsx
  |- components/
    |-- modals/
    |-- providers/
    |-- ui/
    |-- banner.tsx
    |-- course-card.tsx
    |-- course-progress.tsx
    |-- courses-list.tsx
    |-- editor.tsx
    |-- file-upload.tsx
    |-- icon-badge.tsx
    |-- navabar-routes.tsx
    |-- preview.tsx
    |-- react-quill-wrapper.tsx
    |-- search-input.tsx
  |- config/
    |-- index.ts
  |- hooks/
    |-- use-confetti-store.ts
    |-- use-debounce.ts
  |- lib/
    |-- db.ts
    |-- format.ts
    |-- stripe.ts
    |-- teacher.ts
    |-- uploadthing.ts
    |-- utils.ts
  |- prisma/
    |-- schema.prisma
  |- public/
  |- scripts/
    |-- seed.ts
  |- .env.example
  |- .env/.env.local
  |- .eslintrc.json
  |- .gitignore
  |- bun.lock
  |- components.json
  |- environment.d.ts
  |- middleware.ts
  |- next.config.js
  |- package.json
  |- postcss.config.js
  |- tailwind.config.ts
  |- tsconfig.json
  |- vercel.ts
```
<!--- FOLDER_STRUCTURE_END --->

<br />

## :toolbox: Getting Started

1. Make sure **Git** and **NodeJS** is installed.
2. Clone this repository to your local computer.
3. Create `.env` file in root directory.
4. Contents of `.env`:

```env
# .env

# disabled next.js telemetry
NEXT_TELEMETRY_DISABLED=1

# clerk auth keys
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
CLERK_SECRET_KEY=sk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX

# clerk auth urls
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# neon database url
DATABASE_URL="postgresql://<username>:<password>@<host>:<port>/learnhub?sslmode=require"
DIRECT_URL="postgresql://<username>:<password>@<host>:<port>/learnhub?sslmode=require"

# uploadthing keys
UPLOADTHING_SECRET=sk_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
UPLOADTHING_APP_ID=xxxxxxxxx

# app base url
NEXT_PUBLIC_APP_BASE_URL=http://localhost:3000

# mux keys
MUX_TOKEN_ID=xxxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx
MUX_TOKEN_SECRET=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX/xxxxxxxxxxxxxxxxxx

# stripe api key & webhook secret
STRIPE_API_KEY=sk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# teacher id (go to dashboard.clerk.com and copy your desired user id)
NEXT_PUBLIC_TEACHER_ID=user_xxxxxxxxxxxxxxxxxxxxxxxxx
```

5. Clerk Configuration

- Visit the Clerk Dashboard at [dashboard.clerk.com](https://dashboard.clerk.com/).

- Create a new project and obtain the Publishable Key and Secret Key.

- Set up authentication URLs in the Clerk Dashboard and update `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY` values in the `.env` file.

- Replace `/sign-in`, `/sign-up`, and the redirect URLs with the actual URLs configured in your Clerk Dashboard.

  ```env
  NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
  NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
  NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
  NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/
  ```

6. PostgreSQL DB URI

- Replace `<username>`, `<password>`, `<host>`, and `<port>` in the DATABASE_URL and DIRECT_URL with your Neon PostgreSQL database credentials.

```env
DATABASE_URL="postgresql://<username>:<password>@<host>:<port>/learnhub?sslmode=require"
DIRECT_URL="postgresql://<username>:<password>@<host>:<port>/learnhub?sslmode=require"
```

7. Mux Configuration

- Visit the Mux Dashboard at [dashboard.mux.com](https://dashboard.mux.com/) to obtain your `MUX_TOKEN_ID` and `MUX_TOKEN_SECRET`. Update these values in your `.env` file.

8. Stripe Configuration

- Visit the Stripe Dashboard at [dashboard.stripe.com](https://dashboard.stripe.com/) and sign in or create an account.

- Obtain your Stripe API Key. You can find this under the "Developers" section.

- Create a webhook endpoint in the Stripe Dashboard:
  - Navigate to the "Developers" section and then to "Webhooks."
  - Click on "Add endpoint" and enter the following details:
    - **Endpoint URL:** `http://localhost:3000/api/webhooks/stripe` (Update this URL based on your deployment environment)
    - **Events to send:** Select "checkout.session.completed" and any other events you want to handle in your application.
  - Save the webhook endpoint.

- After saving, copy the "Signing secret" from the newly created webhook endpoint.

- Update the `.env` file with the Stripe API Key and Webhook Secret:

```env
STRIPE_API_KEY=sk_test_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
STRIPE_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

9. App Base URL

```env
NEXT_PUBLIC_APP_BASE_URL=http://localhost:3000
```

10. Uploadthing Keys

To obtain Uploadthing keys, follow these steps:

1. **Sign up for an Uploadthing account:**
   - Visit [Uploadthing](https://uploadthing.com/) and create an account.

2. **Create a new application:**
   - Log in to your Uploadthing account.
   - Navigate to the dashboard and create a new application.

3. **Get Secret and App ID:**
   - Once the application is created, find or generate the Secret and App ID.

```env
UPLOADTHING_SECRET=sk_live_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
UPLOADTHING_APP_ID=XXXXXXXXX
```

11. Clerk Teacher ID

- Visit the Clerk Dashboard at [dashboard.clerk.com](https://dashboard.clerk.com/). Go to users tab and update Teacher ID with any user id you created to be able to create new courses. Update `NEXT_PUBLIC_TEACHER_ID` in your `.env` file.

12. Open terminal in root directory. Run `npm install --legacy-peer-deps` or `yarn install --legacy-peer-deps`.

13. **Run the Seed Script:**
    In the same terminal, run the following command to execute the seed script:

```bash
npx ts-node scripts/seed.ts
```

This command uses `npx` to execute the TypeScript file (`scripts/seed.ts`) directly using `ts-node` and writes category data in postgresql database.

14. **Verify Data in Database:**
    Once the script completes, check your PostgreSQL database to ensure that the category data has been successfully seeded.

15. Now app is fully configured 👍 and you can start using this app using `npm run dev` or `yarn dev`.

**NOTE:** Please make sure to keep your API keys and configuration values secure and do not expose them publicly.

### :raising_hand: Need Help?

If you run into issues during installation or setup:

- **GitHub Discussions** — [Open a Q&A discussion](https://github.com/sanidhyy/learnhub/discussions/new?category=q-a) for setup and troubleshooting help.
- **Email** — [sanidhyyy@gmail.com](mailto:sanidhyyy@gmail.com)
- **Discord** — `@sanidhyy`

## :camera: Screenshots:

![Modern UI/UX](/.github/images/img1.png "Modern UI/UX")

![Course Setup](/.github/images/img2.png "Course Setup")

![Chapter Creation](/.github/images/img3.png "Chapter Creation")

![Watch Chapters](/.github/images/img4.png "Watch Chapters")

## :gear: Tech Stack

[![React JS](https://skillicons.dev/icons?i=react "React JS")](https://react.dev/ "React JS") [![Next JS](https://skillicons.dev/icons?i=next "Next JS")](https://nextjs.org/ "Next JS") [![Typescript](https://skillicons.dev/icons?i=ts "Typescript")](https://www.typescriptlang.org/ "Typescript") [![Tailwind CSS](https://skillicons.dev/icons?i=tailwind "Tailwind CSS")](https://tailwindcss.com/ "Tailwind CSS") [![Vercel](https://skillicons.dev/icons?i=vercel "Vercel")](https://vercel.app/ "Vercel") [![Prisma](https://skillicons.dev/icons?i=prisma "Prisma")](https://prisma.io/ "Prisma") [![PostgreSQL](https://skillicons.dev/icons?i=postgres "PostgreSQL")](https://postgresql.org "PostgreSQL")

## :wrench: Stats

[![Stats for LearnHub](/.github/images/stats.svg "Stats for LearnHub")](https://pagespeed.web.dev/analysis?url=https://learnhub-lms.vercel.app/ "Stats for LearnHub")

## :raised_hands: Contribute

You might encounter some bugs while using this app. You are more than welcome to contribute. Just submit changes via pull request and I will review them before merging. Make sure you follow community guidelines.

## :gem: Acknowledgements

Useful resources and dependencies that are used in LearnHub.

- Thanks to CodeWithAntonio: https://codewithantonio.com/
<!--- DEPENDENCIES_START --->
- [@clerk/nextjs](https://www.npmjs.com/package/@clerk/nextjs): ^4.31.5
- [@hello-pangea/dnd](https://www.npmjs.com/package/@hello-pangea/dnd): ^16.6.0
- [@hookform/resolvers](https://www.npmjs.com/package/@hookform/resolvers): ^3.10.0
- [@mux/mux-node](https://www.npmjs.com/package/@mux/mux-node): ^7.3.5
- [@mux/mux-player-react](https://www.npmjs.com/package/@mux/mux-player-react): ^2.9.1
- [@prisma/client](https://www.npmjs.com/package/@prisma/client): ^5.7.1
- [@radix-ui/react-alert-dialog](https://www.npmjs.com/package/@radix-ui/react-alert-dialog): ^1.2.1
- [@radix-ui/react-checkbox](https://www.npmjs.com/package/@radix-ui/react-checkbox): ^1.3.3
- [@radix-ui/react-dialog](https://www.npmjs.com/package/@radix-ui/react-dialog): ^1.1.15
- [@radix-ui/react-dropdown-menu](https://www.npmjs.com/package/@radix-ui/react-dropdown-menu): ^2.1.16
- [@radix-ui/react-label](https://www.npmjs.com/package/@radix-ui/react-label): ^2.1.8
- [@radix-ui/react-popover](https://www.npmjs.com/package/@radix-ui/react-popover): ^1.1.15
- [@radix-ui/react-progress](https://www.npmjs.com/package/@radix-ui/react-progress): ^1.2.1
- [@radix-ui/react-separator](https://www.npmjs.com/package/@radix-ui/react-separator): ^1.1.8
- [@radix-ui/react-slot](https://www.npmjs.com/package/@radix-ui/react-slot): ^1.2.4
- [@tanstack/react-table](https://www.npmjs.com/package/@tanstack/react-table): ^8.21.3
- [@types/node](https://www.npmjs.com/package/@types/node): ^26.6.6
- [@types/react](https://www.npmjs.com/package/@types/react): ^19.2.14
- [@types/react-dom](https://www.npmjs.com/package/@types/react-dom): ^19.2.3
- [@uploadthing/react](https://www.npmjs.com/package/@uploadthing/react): ^6.1.0
- [@vercel/config](https://www.npmjs.com/package/@vercel/config): ^0.0.33
- [autoprefixer](https://www.npmjs.com/package/autoprefixer): ^10.4.24
- [axios](https://www.npmjs.com/package/axios): ^1.13.5
- [class-variance-authority](https://www.npmjs.com/package/class-variance-authority): ^0.7.1
- [clsx](https://www.npmjs.com/package/clsx): ^2.1.1
- [cmdk](https://www.npmjs.com/package/cmdk): ^0.2.1
- [eslint](https://www.npmjs.com/package/eslint): ^8
- [eslint-config-next](https://www.npmjs.com/package/eslint-config-next): 14.0.4
- [lucide-react](https://www.npmjs.com/package/lucide-react): ^0.574.0
- [next](https://www.npmjs.com/package/next): 15.5.24
- [postcss](https://www.npmjs.com/package/postcss): ^8
- [prisma](https://www.npmjs.com/package/prisma): ^5.7.1
- [query-string](https://www.npmjs.com/package/query-string): ^9.3.1
- [react](https://www.npmjs.com/package/react): ^19.2.4
- [react-confetti](https://www.npmjs.com/package/react-confetti): ^6.4.0
- [react-dom](https://www.npmjs.com/package/react-dom): ^19.2.4
- [react-hook-form](https://www.npmjs.com/package/react-hook-form): ^7.71.1
- [react-icons](https://www.npmjs.com/package/react-icons): ^5.5.0
- [react-quill](https://www.npmjs.com/package/react-quill): ^2.0.0
- [recharts](https://www.npmjs.com/package/recharts): ^2.15.4
- [sonner](https://www.npmjs.com/package/sonner): ^2.0.7
- [stripe](https://www.npmjs.com/package/stripe): ^20.3.1
- [tailwind-merge](https://www.npmjs.com/package/tailwind-merge): ^2.2.0
- [tailwindcss](https://www.npmjs.com/package/tailwindcss): ^3.3.0
- [tailwindcss-animate](https://www.npmjs.com/package/tailwindcss-animate): ^1.0.7
- [typescript](https://www.npmjs.com/package/typescript): ^5.9.3
- [uploadthing](https://www.npmjs.com/package/uploadthing): ^6.1.1
- [zod](https://www.npmjs.com/package/zod): ^4.3.6
- [zustand](https://www.npmjs.com/package/zustand): ^5.0.11

<!--- DEPENDENCIES_END --->

## :coffee: Buy Me a Coffee

[<img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" width="200" />](https://www.buymeacoffee.com/sanidhy "Buy me a Coffee")

## :rocket: Follow Me

[![GitHub followers](https://img.shields.io/github/followers/sanidhyy?style=social&label=Follow&maxAge=2592000)](https://github.com/sanidhyy "Follow Me")
[![Twitter](https://img.shields.io/twitter/url?style=social&url=https%3A%2F%2Fx.com%2F_sanidhyy)](https://x.com/intent/tweet?text=Wow:&url=https%3A%2F%2Fgithub.com%2Fsanidhyy%2Flearnhub "Tweet")

## :books: Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## :page_with_curl: Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

## :star: Give A Star

You can also give this repository a star to show more people and they can use this repository.

## :star2: Star History

<a href="https://star-history.com/#sanidhyy/learnhub&Timeline">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=sanidhyy/learnhub&type=Timeline&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=sanidhyy/learnhub&type=Timeline" />
  <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=sanidhyy/learnhub&type=Timeline" />
</picture>
</a>

<br />
<p align="right">(<a href="#readme-top">back to top</a>)</p>
