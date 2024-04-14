# Pacha Go
## _Flupsi's Prototype_


[[Steps to Reproduce this]]

[[Implementation snippets]]

[[Choices]]

**New tryout**

- No more Appwrite
- Instead, use 

a. `Prisma Schema` <-> `D1` <-> `Prisma` <-> `GraphQL` <-> `em-pages` 

b. `dGraph` <-> `GraphQL` <-> `elm-pages`

> (b) WORKS! Well, I can launch elm-pages from the github codespace with the graphQL endpoint from dGraph and it populates the types.

**Previous tryout:**

- [x] Prepare an example database hosted on Appwrite
- [ ] Run the elm-pages GraphQL example on a Cloudflare instance Pages worker
  - [ ] Remove the unnecessary bits from the elm-pages example
  - [ ] Install elm-graphql and add a minimal working connection to pachago. [[Steps to get elm-graphql working]] --CANCELLED HERE. APPWRITE DOES NOT BY DEFAULT ALLOW INTROSPECTION.
  - [ ] Refer to elm-pages examples while coding. Out of Smoothies (Hasura) | Pokedex (Fauna) | Trails (Hasura), we choose Smoothies.
  - [ ] Make sure the app runs locally
  - [ ] Follow [the Cloudflare Vite documentation](https://developers.cloudflare.com/pages/framework-guides/deploy-a-vite3-project/) to deploy
- [ ] In a new Cloudflare Worker, install the Appwrite Server SDK
- [ ] Switch from Swapi to Patcha: [Appwrite Server GraphQL SDK Docs](https://appwrite.io/docs/references/cloud/server-graphql/databases)


## Links

GraphQL-Mesh: https://the-guild.dev/graphql/mesh