# ESTATE — Find Your Place

A premium real estate marketplace built as a front-end portfolio project. Visitors can search,
filter, sort, compare and save properties for sale and rent.

> **Demo content.** Every listing, agent, testimonial and company detail is fictional. Photos and
> the home page video were generated for this project. The map is an illustration, not a real
> location. Forms validate input but are not connected to a backend, so nothing is sent.

## Stack

- TanStack Start (React 19, TanStack Router) with TypeScript
- Tailwind CSS v4 with design tokens in `src/styles.css`
- shadcn/ui components, lucide icons, sonner toasts
- Vitest for the search rules

The original brief asked for plain HTML, CSS and JavaScript; the project was built as a React app
instead because that is what the hosting platform runs.

## Setup

```bash
bun install
bun run dev      # http://localhost:8080
bun run test     # search, filter and sort rules
bun run build
```

## Structure

```
src/
  routes/
    __root.tsx            Header, footer, fonts, page shell
    index.tsx             Home: video hero, quick search, featured, categories, cities
    properties.index.tsx  Advanced search, filters, sorting, results
    properties.$slug.tsx  Property details: gallery, specs, location, similar
    favorites.tsx         Saved properties
    about.tsx             Company, mission, approach, agents, testimonials
    contact.tsx           Property inquiry form
    login.tsx             Demo login screen
  components/site/        Header, Footer, PropertyCard, PropertyFilters, DemoMap, ...
  lib/
    properties.ts         12 sample listings + filter, sort and price rules
    favorites.ts          Saved properties (localStorage)
    images.ts             Photo URLs
  assets/                 Pointers to photos and video on the CDN
  test/properties.test.ts
```

## Implemented features

- Sticky navigation with active states, mobile hamburger menu, Login and List Your Property
- Home page hero with a looping background video (pause button, still photo for reduced motion)
- Quick search on the home page and advanced search on the Properties page
- Filters: buy/rent, property type, city or name, minimum and maximum price, bedrooms, bathrooms
- Sorting: newest, lowest price, highest price; live result count; clear and reset
- Filters stored in the page address, so searches can be shared and bookmarked
- 12 sample property cards with photo, price, type, beds, baths, area, Featured badge
- Property details page: photo gallery with previous/next and thumbnails, features, amenities,
  specifications, nearby facilities, demo map, share, similar properties
- Favorites: save and remove from any card, saved-properties page, kept after refresh
- Category cards that open a filtered search
- City explorer with schools, shopping, restaurants and transport notes
- About page, three demo agents, three demo testimonials
- Contact / inquiry form with validation and a clearly labelled demo success message
- Newsletter and login validation, back-to-top button, smooth scrolling, image fallbacks
- Responsive at 1440, 1280, 768 and 375 px with no horizontal overflow

## Known limitations

- No backend: inquiries, newsletter sign-ups and logins are not stored or sent.
- Favorites live in the browser only and do not sync between devices.
- Interior gallery photos are shared between several listings.
- Photos and video are served from the Lovable CDN; outside that hosting they must be re-hosted
  and the URLs in `src/assets/*.asset.json` updated.
- Contact details in the footer and contact page are placeholders.
"# ESTATE-Modern-Real-Estate-Website" 
