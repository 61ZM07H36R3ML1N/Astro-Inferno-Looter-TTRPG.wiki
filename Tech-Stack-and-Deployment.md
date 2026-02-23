💻 Tech Stack & Deployment
Astro Inferno is designed to be lightweight, incredibly fast, and mobile-first, ensuring players can run their character sheets and Squad Radar smoothly from their phones during a live tabletop session. To achieve this, the engine relies on a modern, highly reactive web stack.

1. The Frontend Core (React & Vite 6)
The entire user interface, from the Overseer Dashboard to the Blackjack math engine, is built using React.

Component-Based Architecture: The app is strictly divided into modular tabs (UnitTab.jsx, SquadTab.jsx, OverseerTab.jsx). This ensures that the heavy real-time listeners required for the GM dashboard don't bog down the mobile performance of a standard infantry player.

Vite 6: The project is bootstrapped and bundled using Vite 6. This provides lighting-fast Hot Module Replacement (HMR) during development and highly optimized static builds for deployment.

2. The Tactical UI (Tailwind CSS)
Astro Inferno's distinct, terminal-style aesthetic—heavy blacks, neon cyans, hazard yellows, and blood reds—is entirely powered by Tailwind CSS.

Utility-First Styling: Rather than maintaining massive, tangled CSS files, the UI is styled directly within the JSX utilizing Tailwind utility classes (e.g., bg-red-950/40 border border-red-900/50).

Mobile Responsiveness: Because players access the VTT primarily via their phones, Tailwind's responsive prefixes ensure the Target Grid and Procedural Drop Pods scale perfectly to fit mobile screens without horizontal scrolling.

Custom Animations: The engine utilizes custom keyframe animations injected into the Tailwind config for tactical alerts, such as the animate-pulse on a Hostile Threat warning or the screen-shake animate-impact effect when claiming Relic gear.

3. The Backend Infrastructure (Firebase)
Astro Inferno operates entirely serverless, relying on Google's Firebase ecosystem to handle the complex, real-time multiplayer networking.

Cloud Firestore: The NoSQL database handles the active lobbys (squads collection) and individual player telemetry (characters collection).

Real-Time Sync: Utilizing Firestore's onSnapshot listeners, the app pushes and pulls JSON data between the Overseer and the squad in milliseconds, powering the live health bars and instant combat logs.

4. Local Development Setup
To spin up a local instance of the Astro Inferno VTT for testing or development:

Clone the Repository: Pull the main branch to your local machine.

Install Dependencies: Run npm install to grab Vite, React, Tailwind, and the Firebase SDK.

Configure the Environment: Create a .env file in the root directory. You must provide your own Firebase configuration keys for the engine to initialize:

Code snippet
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
Deploy Local Server: Run npm run dev to launch the Vite development server.