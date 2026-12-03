# Berry Studio

Websites with a bit of flavor.

This is the studio site: a strawberry in glasses, a stack of real client work, and a contact form that actually sends mail. It opens in light mode. Dark mode is one toggle away, and that choice stays on the device.

Live: [dev.berrystudio.shop](https://dev.berrystudio.shop)

## What's on the plate

- A homepage that leads with services, then selected work
- Project cards you can scroll through before you open them
- Project pages with pictures, and a looping clip when a project has one
- About, reviews, a short stack, certifications, and an FAQ
- A contact form that emails Berry Studio

Hidden projects stay in `lib/site.ts` with `hidden: true`. They drop off the list, the sitemap, and their pages.

## The recipe

| | |
| --- | --- |
| Framework | Next.js 16 |
| UI | React 19 |
| Language | TypeScript |
| Style | Tailwind CSS 4 |
| Mail | Nodemailer over SMTP |
| Type | Barlow |

No database. Words, prices, and projects live in code. Pictures and video live in `public/berry`.

## Serve it

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). If that port is taken, Next prints the one it picked.

```bash
npm run build
npm start
npm run lint
```

## Where to stir

| You want to change… | Open |
| --- | --- |
| Copy, projects, prices, nav, reviews | `lib/site.ts` |
| Homepage sections | `components/home.tsx` |
| Project cards | `components/project-list.tsx` |
| A project page | `components/project-article.tsx` |
| The hero and the mascot | `components/hero.tsx` |
| Header, footer, light and dark | `components/chrome.tsx` |
| Colors | `app/globals.css` |
| Pictures and video | `public/berry` |

A project picture shows on its card when `cover` is set. Extra shots scroll sideways on the card and on the project page. A `video` plays on a loop, muted, right after the first picture.

Set `contentUpdated` in `lib/site.ts` when the public pages change. The sitemap uses that date.

## The contact form

Mail only leaves the building when these are set. Never commit the values.

```bash
SMTP_HOST=
SMTP_PORT=465
SMTP_USER=
SMTP_PASS=
NOTIFY_EMAIL=
```

`SMTP_PORT` defaults to `465`. The form asks for a name, a real email, a business type, and a message.
