<div align="center">

# SONORA

**ISSUE 001　✦　GOOD MUSIC. LOUD FEELINGS.**

<a href="https://sonora-two-psi.vercel.app/">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=700&size=23&duration=2300&pause=1600&color=E4FF39&background=2845E8&center=true&vCenter=true&width=850&height=64&lines=01+%2F+LATE+NIGHT+%2B+AMBIENT;02+%2F+SOFT+FOCUS+%2B+ACOUSTIC;03+%2F+HIGH+ENERGY+%2B+ELECTRONIC;04+%2F+DREAM+STATE+%2B+CHILL" width="100%" alt="Four moods in rotation" />
</a>

<br>

**[▶ Open SONORA](https://sonora-two-psi.vercel.app/)**　 ·　 [Side A](#side-a)　 ·　 [Side B](#side-b)　 ·　 [Run locally](#run-locally)

<a href="https://sonora-two-psi.vercel.app/">
  <img src="./Screenshot%202026-11-17%20042114.png" width="100%" alt="SONORA Discover screen" />
</a>

*For the song you found by accident and spent the next week playing on repeat.*

SONORA is a web music player that lets you mix Jamendo tracks and YouTube videos in one playlist.

</div>

---

## Side A

### Make a three-song mixtape

**01　The opener**

Start with **Your Daily Rotation**. Pick a track from Jamendo and tap the heart to save it. Add it to **Up Next**.

**02　The switch**

Pick a mood. Each tile runs a YouTube search. Queue a track that changes the pace.

| ☾ Late Night | ✳ Soft Focus | ⚡ High Energy | ✦ Dream State |
| :---: | :---: | :---: | :---: |
| Ambient | Acoustic | Electronic | Chill |

**03　The closer**

Search for an artist you already love. Queue a song and use the arrows in **Up Next** to put the tracks in order.

To keep the mix, create a playlist in **Your Library** and add each track from its card.

---

### Contact sheet

| 01　Daily rotation | 02　Search |
| :---: | :---: |
| ![Daily rotation](./Screenshot%202026-11-17%20042129.png) | ![Search](./Screenshot%202026-11-17%20042152.png) |
| **03　Liked songs** | **04　Backstage pass** |
| ![Liked Songs](./Screenshot%202026-11-17%20042235.png) | ![Authentication](./Screenshot%202026-11-17%20042058.png) |

---

## Side B

### Two sources, one queue

SONORA gives Jamendo tracks and YouTube videos a shared [track format](./src/App.tsx).

A playlist can hold both. When you press play, the track's source determines which player takes over.

```mermaid
flowchart TD
    A[Daily rotation] --> B[Jamendo]
    C[Search and moods] --> D[YouTube Data API]
    B --> E[Shared track list]
    D --> E
    E --> F[Up Next]
    F --> G{Source}
    G -->|Jamendo| H[Browser audio]
    G -->|YouTube| I[Embedded video]
```

<details>
<summary><strong>✦ Liner notes · How recommendations and storage work</strong></summary>

- **Search** waits 400 ms after you type at least two characters, then requests up to six suggestions.

- **For your ears** uses an artist from your likes or listening history to find more music. It filters out tracks you've already liked or played.

- **Your library** saves likes, playlists, track details, listening history and recent searches in this browser. The queue lasts for the current session.

- **Sign-in** uses Clerk. The Express backend checks PostgreSQL connectivity and exposes a protected identity route. Library sync across devices is still on the wishlist.

</details>

---

### Studio credits

<div align="center">

![React](https://img.shields.io/badge/React-2845E8?style=for-the-badge&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-161719?style=for-the-badge&logo=typescript&logoColor=E4FF39)
![Vite](https://img.shields.io/badge/Vite-E4FF39?style=for-the-badge&logo=vite&logoColor=161719)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-2845E8?style=for-the-badge&logo=postgresql&logoColor=white)

![Express](https://img.shields.io/badge/Express-161719?style=for-the-badge&logo=express&logoColor=white)
![Clerk](https://img.shields.io/badge/Clerk-2845E8?style=for-the-badge&logo=clerk&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-E4FF39?style=for-the-badge&logo=framer&logoColor=black)
![YouTube](https://img.shields.io/badge/YouTube-161719?style=for-the-badge&logo=youtube&logoColor=red)

</div>

| Part | Built with |
| --- | --- |
| [Interface](./src/App.tsx) | React · TypeScript · Vite · Framer Motion · Lucide |
| [Daily rotation](./src/jamendo.ts) | Jamendo API · HTML audio |
| [Search and video](./src/youtube.ts) | YouTube Data API v3 · YouTube embeds |
| [Accounts and API](./backend/src/index.ts) | Clerk · Express · PostgreSQL |

---

## Run locally

Use Node.js 22.12+ and npm. The browser player runs independently of the Express server.

### 01 — Clone the repository

```bash
git clone https://github.com/oishipaul45-engineer/sonora.git
cd sonora
npm ci
```

### 02 — Configure the environment

Create `.env.local` in the project root.

Fill in your [Clerk](https://dashboard.clerk.com/), [Jamendo](https://devportal.jamendo.com/) and [YouTube](https://console.cloud.google.com/) values.

```dotenv
VITE_CLERK_PUBLISHABLE_KEY=
VITE_JAMENDO_CLIENT_ID=
VITE_YOUTUBE_API_KEY=
```

The app needs the Clerk publishable key to start.

Enable YouTube Data API v3 and restrict the browser key to that API and your allowed website origins.

Keep secrets out of `VITE_` variables and Git.

### 03 — Press play

```bash
npm run dev
```

Open the URL Vite prints, usually [localhost:5173](http://localhost:5173).

<details>
<summary><strong>Optional · Start the Express API</strong></summary>

In a second terminal, open the project root and run

```bash
cd backend
npm install
```

Create `backend/.env` with a PostgreSQL connection string and keys from the same Clerk application.

```dotenv
DATABASE_URL=
CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
FRONTEND_URL=http://localhost:5173
PORT=4000
```

Run the backend server.

```bash
npm run dev
```

The server checks the database before it starts listening.

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Check the server |
| `GET /api/database-test` | Test the PostgreSQL connection |
| `GET /api/me` | Get the signed-in user's ID with a valid Clerk session |

</details>

---

### Next pressing

- [ ] Sync playlists across devices with an opt-in account library.
- [ ] Let listeners share a mixtape with a single link.
- [ ] Restore the queue after a refresh.

---

<div align="center">

### 🎧 Every mood has a soundtrack.

**Designed and built by [Oishi Paul](https://github.com/oishipaul45-engineer)**

[LinkedIn](https://www.linkedin.com/in/oishi-paul-328a37399/)　 ·　 [GitHub](https://github.com/oishipaul45-engineer)

**[↻ Play it again](https://sonora-two-psi.vercel.app/)**　 ·　 [Back to the sleeve ↑](#sonora)

<img src="https://readme-typing-svg.demolab.com?font=Space+Mono&weight=700&size=18&duration=3000&pause=1500&color=161719&background=E4FF39&center=true&vCenter=true&width=850&height=50&lines=END+OF+SIDE+B.;FLIP+THE+RECORD.;PRESS+PLAY+AGAIN." width="100%" alt="End of Side B. Flip the record. Press play again." />

</div>
