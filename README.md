# Nada's Birthday Celebration

An interactive, confetti-filled birthday celebration web application built with **Next.js**, **React**, **Tailwind CSS**, and **Motion**.

**Live Demo:** [nada-birthday-rho.vercel.app](https://nada-birthday-rho.vercel.app)

---

## Features

- **Teaser Gate** — Opening entry screen that unlocks the full celebration dashboard.
- **Birthday Video Reel** — Dedicated video player featuring a custom animated celebration tribute (`/Birthday-Video.mp4`).
- **Interactive Virtual Cake** — Cake with 3 lit candles that can be extinguished by blowing into your microphone (via Web Audio API) or tapping the candles, with a relight option.
- **Secret Wish Reveal Modal** — Unlocks a sealed birthday message once the candles are blown out.
- **Audio Jukebox** — Built-in playlist player for birthday songs and personal voice memos.
- **Friend Wishes Wall** — Gallery of cards with photos, full birthday notes, and optional voice messages from friends.
- **Centralized Configuration** — All recipient details, cake settings, jukebox playlist, and friend wishes are managed in [`config/celebration.config.ts`](config/celebration.config.ts).

---

## Tech Stack

- **Framework:** [Next.js 16](https://nextjs.org/) (App Router) & [React 19](https://react.dev/)
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4
- **Animations & Effects:** Motion (`motion`) & `canvas-confetti`
- **Icons:** Phosphor Icons (`@phosphor-icons/react`)

---

## Project Structure

```text
nada-birthday/
├── app/
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── AudioJukebox.tsx
│   ├── BirthdayVideoPlayer.tsx
│   ├── CelebrationContext.tsx
│   ├── CelebrationHeader.tsx
│   ├── FriendWishesWall.tsx
│   ├── SecretWishModal.tsx
│   ├── TeaserGate.tsx
│   └── VirtualCake.tsx
├── config/
│   └── celebration.config.ts
└── public/
```

---

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/muhammadhozaif/nada-birthday.git
   cd nada-birthday
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Available Scripts

- `npm run dev` — Start the Next.js development server
- `npm run build` — Build the production bundle
- `npm start` — Run the production server
- `npm run lint` — Run ESLint
