<p align="center">
  <img src="public/berry/mascot.png" width="200" alt="Berry, a pixel strawberry in glasses, holding a code tag">
</p>

<p align="center">
  <img src="brand/logo/r7/final/renders/bs-horizontal-color.png" width="320" alt="BS berry studio">
</p>

<p align="center">
  <strong>Websites with a bit of flavor.</strong><br>
  Stores, invitations, and brand sites for people who are tired of looking like a template.<br><br>
  <a href="https://dev.berrystudio.shop">Taste the live site</a>
  &nbsp;·&nbsp;
  <a href="mailto:contact@berrystudio.shop">contact@berrystudio.shop</a>
</p>

---

## The counter

Four plates, straight from the studio. Scroll the real site and these same pictures slide before you ever open a project.

<p align="center">
  <img src="public/berry/badee-devices.jpg" width="420" alt="Badee Beauty, a beauty store on a phone and a tablet">
  &nbsp;
  <img src="public/berry/wellnest-devices.jpg" width="420" alt="WELLNEST, a family nutrition site on a phone and a tablet">
</p>

<p align="center">
  <img src="public/berry/wedding-scroll-1.jpg" width="420" alt="All-occasion invitations on two phones">
  &nbsp;
  <img src="public/berry/portfolio-desktop.jpg" width="420" alt="A custom portfolio on a desktop screen">
</p>

| Plate | What it is |
| --- | --- |
| **Badee Beauty** | A live beauty store. Catalog, cart, favorites. |
| **WELLNEST** | Family nutrition in Algiers. Questionnaire on the phone, homepage on the tablet. |
| **All-Occasion Invitations** | An invitation you send as a link. The clip on the site plays on a loop. |
| **Portfolio** | A bilingual portfolio with a project inquiry form. |

The hero stays night-black, because the strawberry looks better that way. The rest of the site opens in daylight. Dark mode is a switch, and the browser remembers it.

---

## In the kitchen

Next.js 16, React 19, TypeScript, and Tailwind CSS 4. Mail goes out through Nodemailer. There is no database. The words live in `lib/site.ts`. The pictures and the invitation video live in `public/berry`.

```bash
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000). If the port is busy, Next will hand you another one.

```bash
npm run build && npm start
```

---

## If you are here to change the menu

| Craving | Drawer |
| --- | --- |
| A sentence, a price, a project, a review | `lib/site.ts` |
| The order of the homepage | `components/home.tsx` |
| Cards that scroll their pictures | `components/project-list.tsx` |
| What a project page looks like | `components/project-article.tsx` |
| The strawberry and the headline | `components/hero.tsx` |
| The red, the white, the night | `app/globals.css` |

Give a project `cover: true` and its first picture sits on the card. The rest of `shots` wait in a sideways scroll. A `video` plays muted, on repeat, right after that first picture.

A project with `hidden: true` stays in the file and leaves the menu.

When the public pages change, bump `contentUpdated` in `lib/site.ts`. The sitemap reads that date.

---

## The bell on the counter

The contact form only rings if these exist. Keep the values out of git.

```bash
SMTP_HOST=
SMTP_PORT=465
SMTP_USER=
SMTP_PASS=
NOTIFY_EMAIL=
```

It asks for a name, an email, a business, and a message. Then it writes to Berry.
