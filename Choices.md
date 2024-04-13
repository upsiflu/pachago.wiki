## CDN

The fastest is Cloudflare. Luckily, it also offers a generous free tier for hosting sites.


## Frontend

- Hosted on Cloudflare "Pages" because it's convenient. _Alternatives such as Netlify and Vercel are slightly less generous._
- We are not using Cloudflare's own SQLite database D1 because it would require some effort to set up something solid around it.
- In the future, we can run Mesh or any other data federation directly on Cloudflare so that data is close to the SSR and SSG workers.


## App

- The most straightforward is elm-pages plus elm-graphQL. It covers frontend (SSR+SSG for highly optimised SPA with hydration) and cloud in a single app, has strong types all the way from data to pixel, very helpful compiler messages, and crucially, it guarantees "if it compiles, it works". _Alternatives: Next, Nuxt, React, Remix, Astro, php, Vue, Ember, Qwik, ........._


## Backend

- While it might be possible to just use the D1 (SQLite) file from Cloudflare, we'd have to build all admin functionality ourselves.
- So instead we should use appwrite. _Alternatives: nhost, supabase._
- It offers a free PRO tier for open source projects with 15 contributions, and it doesn't silo the data.
- It also offers by far the nicest admin interface with user and group management and 75.000 users in the free tier, plus services such as email, SMS and password auth, and image scaling.