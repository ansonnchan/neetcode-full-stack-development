# 11. Create the Nav Bar

## Overview

In this lesson, we start building the frontend of our YouTube clone using Next.js.

After scaffolding our basic Next.js project, we can finally start creating pages and reusable UI components.

We begin by exploring the Next.js App Router, learning how folders and `page.tsx` files define routes. We then create our first page (`/watch`) and build a reusable navigation bar that appears across our application.

The navigation bar includes a YouTube-style logo that users can click to navigate back to the homepage.


## Key Concepts

- **Next.js:** A React-based web framework that provides additional features and conventions on top of React, including file-system-based routing, server-side rendering, static rendering, and built-in optimizations.

  Next.js is often described as a React meta-framework because it provides the infrastructure and additional capabilities needed to build complete web applications.

- **App Router:** Next.js's routing system based on the `app` directory. Rather than manually configuring routes, we create folders and special files to define the structure of our application.

- **File-System-Based Routing:** Next.js automatically maps folders and special files inside the `app` directory to URL paths.

  For example:

  ```text
  app/
  ├── page.tsx
  └── watch/
      └── page.tsx
  ```

  This creates two routes:

  | File | URL |
  |---|---|
  | `app/page.tsx` | `/` |
  | `app/watch/page.tsx` | `/watch` |

- **`page.tsx`:** A special Next.js file that defines the UI for a particular route. A folder alone does not create a page; it needs a `page.tsx` file.

- **Reusable Components:** Components are independent pieces of UI that can be imported and reused throughout the application.

  For example, our navigation bar is a reusable component. We create it in its own file (`navbar.tsx`) and render it wherever needed.

  Unlike `page.tsx`, a regular component file does not automatically create a URL route.

- **Next.js Link:** The `Link` component from `next/link` allows users to navigate between routes without performing a full browser page reload.

  We use it for our YouTube logo so clicking the logo takes users back to the homepage.

## Architecture & Workflow

### 1. Project Structure and Routing

Our application uses Next.js's App Router, which determines routes based on the directory structure.

```text
app/
├── page.tsx
├── watch/
│   └── page.tsx
└── components/
    └── navbar.tsx
```

The resulting routes are:

```text
/        → Homepage
/watch   → Watch page
```

Notice that `navbar.tsx` does not create a route because it is a regular component rather than a special routing file.

### 2. Shared Navigation Component

Our navigation bar is a reusable UI component that can appear across multiple pages.

```text
              Application
                   |
          +--------+--------+
          |                 |
          v                 v
       Homepage          Watch Page
          |                 |
          +--------+--------+
                   |
                   v
              Navbar
          (Shared Component)
```

The navigation bar provides consistent navigation across the application.

As we introduce more pages, we can reuse the same component rather than recreating the navigation UI each time.

## Implementation

### 1. Run the Next.js Development Server

After scaffolding our Next.js project, start the local development server:

```bash
npm run dev
```

By default, Next.js runs the application at:

```text
http://localhost:3000
```

The port may differ if port 3000 is already occupied or if we explicitly configure another port.

![Initial Next.js application](../assets/lesson-11-initial.png)

Initially, the application looks fairly plain because we removed most of the default styling and starter components generated during scaffolding.

Thanks, Vercel!

### 2. Create the Watch Page

Inside the `app` directory, create a folder called `watch`.

Inside that folder, create `page.tsx`:

```tsx
export default function Watch() {
    return (
        <div>
            <h1>Watch Page</h1>
        </div>
    );
}
```

Next.js automatically recognizes this file as a route.

We can now navigate to:

```text
http://localhost:3000/watch
```

![Watch page](../assets/lesson-11-watch.png)

This gives us a basic watch page that we can build upon as we implement video playback.

### 3. Create the Navigation Bar Component

Next, create a reusable navigation component.

For example:

```text
app/
└── components/
    └── navbar.tsx
```

We can place our navigation bar implementation inside `navbar.tsx`.

An important distinction: simply creating `navbar.tsx` does not create a `/navbar` route.

Next.js only automatically creates routes from its special routing files, such as `page.tsx`.

If we instead created `app/navbar/page.tsx`, that would create a `/navbar` route.

Our navigation bar is a component, not a standalone page, so we keep it as a regular component file.

### 4. Add the YouTube Logo

We now add a YouTube-style logo to our navigation bar.

The logo should be clickable and take users back to the homepage.

We can use Next.js's `Link` component:

```tsx
import Link from "next/link";

export default function Navbar() {
    return (
        <nav>
            <Link href="/">
                {/* YouTube logo */}
            </Link>
        </nav>
    );
}
```

The important part is:

```tsx
<Link href="/">
```

This navigates users to the root route (`/`), which corresponds to our homepage.

![YouTube navigation logo](../assets/lesson-11-youtube-logo.png)

### 5. Render the Navigation Bar

Finally, we render our navigation component wherever we want it to appear.

For example, we can import it into our pages:

```tsx
import Navbar from "./components/navbar";

export default function Watch() {
    return (
        <div>
            <Navbar />
            <h1>Watch Page</h1>
        </div>
    );
}
```

We can do the same for our homepage.

As our application grows, we can move shared UI components into a common layout so that the navigation bar automatically appears across all routes without importing it individually into every page.

## Important Details

### Development Server

```bash
# Start the development server
npm run dev
```

Default local URL:

```text
http://localhost:3000
```

Our eventual production URL will be different. For example, we could deploy the application through Vercel and use a domain such as `neetcode-youtube-clone.vercel.app`.


## Key Takeaways

- Next.js is a React meta-framework that provides additional functionality such as routing and rendering strategies.
- The App Router uses file-system-based routing.
- A folder containing `page.tsx` defines a route.
- Regular component files do not automatically create routes.
- Reusable components allow us to share UI across multiple pages.
- Next.js's `Link` component enables navigation without a full browser reload.
- Shared components such as navigation bars can eventually be placed in layouts to avoid duplicating them across pages.

## Related Concepts

- **React:** JavaScript library used to build component-based user interfaces.
- **Next.js App Router:** File-system-based routing system used to define application pages.
- **React Components:** Reusable building blocks of a React application.
- **Next.js Link:** Component used for client-side navigation.
- **Layouts:** Shared UI structures that wrap multiple routes.
- **Server Components:** Components that render on the server by default in the Next.js App Router.
- **Client Components:** Components that use browser-side interactivity, state, and event handlers.
- **Vercel:** Hosting platform that provides deployment infrastructure for Next.js applications.

