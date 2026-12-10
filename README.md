# Atlus Library

**FBLA Website Coding & Development | 2026–2027**

Atlus is a digital library management platform designed to help students discover study spaces, reserve rooms, and access library resources through an interactive 3D environment.
-------------------------------------
Live Website: 

**[Access Atlus](https://atluslibrary.vercel.app/)**

Source Code:

**[Download Source Code](https://github.com/vixceity/Atlus/releases/download/source-latest/atlus-source.zip)**

--------------------


## Quick Tour of Atlus

| Try it | What to look for |
|---|---|
| Open the **Explore** page: Rotate and zoom into the 3D library, then switch between floors. | An interactive library model that allows users to explore physical spaces digitally. |
| Navigate to **Collections** and search for "Graphing calculator". Select **View level 1 in 3D**. | Resources are connected to their physical locations within the 3D library, including bookshelves and equipment desks. |
| On the homepage, select a date and **4 seats**, then click **Find available rooms**. | Rooms are filtered by capacity and availability.|
| Select **Book room** and choose a session length of 30 minutes, 1 hour, or 2 hours. | After signing in, users can continue their reservation without having to reselect their booking details.|
| Sign in and confirm a reservation. | Reservations are stored in the database, and room availability is updated accordingly. |
| Attempt to reserve a second room before the existing reservation ends. | Booking restrictions prevent users from holding multiple active room reservations. |
| Navigate to **My Bookings** and cancel your reservation. | Users can manage their reservations, and canceled rooms become available immediately. |

## Design and accessibility

Users can find study rooms through either the 3D explorer or the Study Spaces page. The explorer allows users to rotate the model, view individual floors, and select rooms. Alternatively, users can browse and book rooms through the keyboard-accessible room list if they prefer so instead.

Each resource in the catalog displays its floor and shelf or pickup location, so users do not need to use the 3D model to find an item.

On smaller screens, the homepage search fields adjust to a vertical layout. The sign-in and registration forms include clearly labeled fields, an option to show passwords, and helpful error messages.

## How it works

- **Interface:** React and TypeScript power the catalog, filters, account forms, and booking flow. React Router handles navigation and shareable links to individual map locations. Tailwind CSS provides the responsive layouts.
- **3D map:** A library Blender model is rendered with Three.js, React Three Fiber, and Drei. Each catalog location maps to a floor and a position in the model, allowing the camera to focus on a specific shelf rather than just opening the floor.
- **Accounts and catalog:** Supabase handles authentication and hosts the catalog in PostgreSQL. Book and music records link to Open Library and MusicBrainz where available.
- **Reservations:** The booking logic checks the entire session for conflicts and prevents reservations from extending past the 8:00 PM library closing time.

# Sources and Credits

## Development Tools and Libraries

- [React](https://react.dev/) Frontend framework
- [TypeScript](https://www.typescriptlang.org/)  Programming language
- [Vite](https://vite.dev/)  Development and build tooling
- [Tailwind CSS](https://tailwindcss.com/) Website styling
- [React Router](https://reactrouter.com/) Page navigation
- [Three.js](https://threejs.org/) 3D rendering
- [React Three Fiber](https://r3f.docs.pmnd.rs/) React-based 3D rendering
- [Drei](https://drei.docs.pmnd.rs/) 3D rendering utilities
- [Openai Codex](https://chatgpt.com/codex) Debugging, Blender assistance, development assistance



## Database and Hosting

- [Supabase](https://supabase.com/) Database and authentication
- [PostgreSQL](https://www.postgresql.org/) Database management
- [Vercel](https://vercel.com/) Website hosting

## Library Catalog Data

- [Open Library](https://openlibrary.org/) Book metadata
- [MusicBrainz](https://musicbrainz.org/) CD and music metadata


## Website Design

- [Blender](https://www.blender.org/) Creation of the 3D library model
- [Coolors](https://coolors.co/) Color palette
- [Fontshare](https://www.fontshare.com/) Font library
- [Adobe Firefly](https://firefly.adobe.com/) Website design inspiration



