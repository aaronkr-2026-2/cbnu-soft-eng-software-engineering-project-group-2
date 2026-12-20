# Vocab Flashcards

A vocabulary learning web application built with Next.js and MongoDB. The application helps users manage English vocabulary, study flashcards, and review words regularly.

## 1. Project Overview

Vocab Flashcards is a minimal vocabulary learning application developed as a semester project for Advanced Software Engineering.

The main goal is to provide a simple and practical way to organize vocabulary and support regular review through flashcards.

## 2. Features

### Vocabulary Management

- Add new vocabulary words.
- View the vocabulary list.
- Edit existing vocabulary entries.
- Delete vocabulary entries.

### Flashcard Study

- Study vocabulary using flashcards.
- Review word meanings and examples.
- Practice recalling vocabulary.

### Daily Review

- Identify vocabulary scheduled for review.
- Review words that are due.
- Update review status based on the user's response.

## 3. Technology Stack

- **Frontend:** Next.js, React, TypeScript
- **Styling:** Tailwind CSS
- **Backend:** Next.js Route Handlers
- **Database:** MongoDB
- **Database Driver:** MongoDB Node.js Driver
- **Testing:** Vitest (for tests implemented in the project)
- **Version Control:** Git and GitHub

## 4. Project Structure

```text
vocab-flashcards/
├── app/
│   ├── api/
│   │   └── words/
│   │       ├── route.ts
│   │       └── [id]/
│   │           └── route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   ├── mongodb.ts
│   └── review.ts
├── tests/
│   └── review.test.ts
├── .env.local
├── .gitignore
├── package.json
├── README.md
└── AI_LOG.md
```

## 5. Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB database, such as MongoDB Atlas
- Git (recommended)

### Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/aaronkr-2026-2/cbnu-soft-eng-software-engineering-project-group-2.git
cd cbnu-soft-eng-software-engineering-project-group-2/vocab-flashcards
npm install
```

Copy `vocab-flashcards/.env.example` to `.env.local` and configure the environment variables:

```bash
cp .env.example .env.local
```

```env
MONGODB_URI=your_mongodb_connection_string
MONGODB_DB=vocab_flashcards
```

Replace the example connection string with your actual MongoDB connection string.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 6. API Endpoints

The application uses Next.js Route Handlers to communicate with MongoDB.

| Method | Endpoint              | Purpose                                                                   |
| ------ | --------------------- | ------------------------------------------------------------------------- |
| GET    | `/api/words`          | Retrieve vocabulary words                                                 |
| POST   | `/api/words`          | Create a vocabulary entry                                                 |
| PATCH  | `/api/words/[id]`     | Update or review a word                                                   |
| DELETE | `/api/words/[id]`     | Delete a vocabulary entry                                                 |
| GET    | `/api/words?due=true` | Retrieve words due for review, if supported by the current implementation |

## 7. Data Model

A vocabulary entry may contain the following fields:

- `word`: the vocabulary item
- `meaning`: the definition or translation
- `example`: an example sentence
- `createdAt`: the creation date
- `nextReviewAt`: the next scheduled review date
- `lastReviewedAt`: the most recent review date
- `reviewCount`: the number of reviews completed

Dates are stored as JavaScript `Date` values and persisted through MongoDB.

## 8. Review Logic

The application can schedule the next review based on the user's response. In the current simple review logic:

- **Know:** schedule the next review three days later.
- **Again:** schedule another review one day later.

This is a basic rule-based approach rather than a full spaced-repetition algorithm.

## 9. Testing

Run the test suite with:

```bash
npm test
```

This command requires a corresponding `test` script in `package.json`. For example:

```json
"scripts": {
  "test": "vitest run"
}
```

Add tests for review scheduling, API behavior, and input validation as the project develops.

## 10. Security and Configuration

- Keep `.env.local` out of version control.
- Never commit MongoDB credentials or other secrets.
- Validate and sanitize user input on the server.
- Handle invalid MongoDB ObjectIds and database errors.
- Add authentication and authorization before exposing private vocabulary data publicly.
- Configure MongoDB Atlas network access and database permissions appropriately.

## 11. Current Project Status

The current development stage includes the frontend, MongoDB connection, and vocabulary CRUD functionality. Flashcard study and daily review are part of the intended MVP.

Testing, security improvements, deployment, and additional engineering practices should be documented as they are implemented and verified.

## 12. AI Assistance

AI tools were used as development assistance for tasks such as explaining code, suggesting implementation patterns, troubleshooting, and preparing documentation.

Details of AI-assisted work, decisions, modifications, and verification are recorded in `AI_LOG.md`.

## 13. Future Improvements

- Improve the spaced-repetition algorithm.
- Add user authentication and individual vocabulary collections.
- Improve accessibility and responsive design.
- Expand automated testing.
- Add continuous integration and deployment.
- Improve API documentation and error handling.

### Unit Tests

The project uses Vitest to test the vocabulary review scheduling logic.

Run the tests with:

```bash
npm test
```

The current unit tests verify that:

- Words marked as "know" are scheduled for review three days later.
- Words marked as "again" are scheduled for review one day later.

The tests use explicit UTC timestamps to avoid timezone-related inconsistencies.

## Example Translation

Each word can store an optional **Mongolian translation of its example sentence**, so you can see how the word is used in context and check your understanding.

### How it works

- When adding or editing a word, fill in the **"Mongolian translation of example (optional)"** field. For example:
  - Example: `I like cats.`
  - Translation: `Би мууранд дуртай.`
- The translation appears under the example sentence in the **Vocabulary** list.
- In **Study cards** and **Daily review**, it appears on the back of the card (after you flip it), below the example sentence.
- The field is optional. Words without a translation display normally.

### Data model

A new `translation` field was added to each word:

| Field         | Type   | Required | Limit      |
| ------------- | ------ | -------- | ---------- |
| `translation` | string | No       | 1000 chars |

### API changes

- `POST /api/words` accepts `translation` in the request body and saves it.
- `PATCH /api/words/:id` accepts `translation` when editing a word.
- `GET /api/words` returns `translation` with each word.

```json
POST /api/words
{
  "word": "cat",
  "meaning": "муур",
  "example": "I like cats.",
  "translation": "Би мууранд дуртай."
}
```

### Files changed

- `app/page.tsx`: new form field, and display in the list and flashcards
- `app/api/words/route.ts`: reads and stores `translation` on create
- `app/api/words/[id]/route.ts`: reads and stores `translation` on edit

### Notes

- Words created before this feature was added have no `translation`. They still work, and the field is added the next time you edit and save the word.

# Vocab

A personal vocabulary app for learning English words with Mongolian meanings. Users register and log in, study words as flashcards, and review the ones that are due. Admins manage the word list.

## Features

- **Accounts**: users register themselves; admins and regular users log in through the same screen
- **Role-based access**: permissions are checked on the server for every request
- **Vocabulary list**: browse and search words (admins can also add, edit, and delete)
- **Example sentences**: each word can have an example sentence and its Mongolian translation
- **Study cards**: flip through flashcards of the whole collection
- **Daily review**: review due words and mark each as "I know it" or "Review tomorrow"
- **Per-user progress**: every user has their own review schedule and stats

## Roles and Permissions

| Role  | View words | Study / Daily review | Add / Edit / Delete words |
| ----- | ---------- | -------------------- | ------------------------- |
| user  | Yes        | Yes                  | No                        |
| admin | Yes        | Yes                  | Yes                       |

- Anyone who registers becomes a `user`.
- Admins can only be created with the script in `scripts/create-admin.mjs`. There is no way to become admin through the UI or API.
- Permissions are defined in `lib/permissions.ts` and enforced in the API routes. Hiding buttons in the UI is only a convenience, not the security boundary.

## Tech Stack

- [Next.js](https://nextjs.org/) (App Router) with TypeScript
- [Tailwind CSS](https://tailwindcss.com/)
- [MongoDB](https://www.mongodb.com/) (native `mongodb` driver)
- [lucide-react](https://lucide.dev/) for icons
- Node.js `crypto` for password hashing (scrypt) and session signing (HMAC-SHA256)

## Getting Started

### Prerequisites

- Node.js 20.6 or newer (needed for `--env-file`)
- A MongoDB database (local or [MongoDB Atlas](https://www.mongodb.com/atlas))

### Installation

```bash
git clone aaronkr-2026-2/cbnu-soft-eng-software-engineering-project-group-2
cd vocab-flashcards
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=your-mongodb-connection-string
MONGODB_DB=vocab_flashcards
AUTH_SECRET=your-random-64-character-secret
```

| Variable      | Required | Description                                 |
| ------------- | -------- | ------------------------------------------- |
| `MONGODB_URI` | Yes      | MongoDB connection string                   |
| `MONGODB_DB`  | No       | Database name (default: `vocab_flashcards`) |
| `AUTH_SECRET` | Yes      | Secret used to sign session cookies         |

Generate `AUTH_SECRET` randomly. Do not invent it by hand:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Never commit `.env.local`. Changing `AUTH_SECRET` logs out all users.

### Create the first admin

```bash
node --env-file=.env.local scripts/create-admin.mjs <username> "<password>"
```

- Username: 3-30 characters, lowercase letters, numbers, `_` `.` `-`
- Password: at least 8 characters
- Running it again with the same username resets that admin's password

### Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000), log in as the admin, and add some words. Other people can register from the login screen.

## How Review Works

Each user has their own progress record per word, stored in the `progress` collection. A word is due when its `nextReviewAt` is today or earlier. Words a user has never reviewed are due immediately.

| Action          | Next review |
| --------------- | ----------- |
| I know it       | in 3 days   |
| Review tomorrow | in 1 day    |

The scheduling logic lives in `lib/review.ts`.

## Data Model

**`words`**: shared by everyone, managed by admins

```ts
{
  _id: ObjectId;
  word: string; // English word (max 100 chars)
  meaning: string; // Mongolian meaning (max 500 chars)
  example: string; // Example sentence (max 1000 chars, optional)
  translation: string; // Mongolian translation of the example (max 1000 chars, optional)
  createdAt: Date;
}
```

**`users`**

```ts
{
  _id: ObjectId;
  username: string; // unique, lowercase
  passwordHash: string; // "salt:hash" (scrypt)
  role: "admin" | "user";
  createdAt: Date;
}
```

**`progress`**: one document per user and word

```ts
{
  userId: string;
  wordId: ObjectId;
  nextReviewAt: Date;
  lastReviewedAt: Date;
  reviewCount: number;
}
```

## API Reference

All word endpoints require a logged-in user.

| Method | Endpoint             | Access            | Description                                                           |
| ------ | -------------------- | ----------------- | --------------------------------------------------------------------- |
| POST   | `/api/auth/register` | Public            | Create a `user` account and start a session                           |
| POST   | `/api/auth/login`    | Public            | Log in                                                                |
| POST   | `/api/auth/logout`   | Public            | Clear the session cookie                                              |
| GET    | `/api/auth/me`       | Public            | Current user, or `null`                                               |
| GET    | `/api/words`         | Logged in         | List words with the caller's own progress (`?due=true` for due words) |
| POST   | `/api/words`         | Admin             | Create a word                                                         |
| PATCH  | `/api/words/:id`     | Logged in / Admin | Submit a review (any user) or edit a word (admin only)                |
| DELETE | `/api/words/:id`     | Admin             | Delete a word and its progress records                                |

Submitting a review:

```json
PATCH /api/words/:id
{ "review": "know" }    // or "again"
```

Creating a word:

```json
POST /api/words
{
  "word": "cat",
  "meaning": "муур",
  "example": "I like cats.",
  "translation": "Би мууранд дуртай."
}
```

Unauthenticated requests return `401`. Requests without the required role return `403`.

## Security Notes

- Passwords are hashed with scrypt and a per-user random salt. Plain passwords are never stored.
- Sessions are signed (HMAC-SHA256) tokens in an `httpOnly`, `sameSite=lax` cookie (`secure` in production), valid for 7 days.
- The user's role is read from the database on every request, so role changes take effect immediately.
- Login and registration have **no rate limiting** yet. Add it before exposing the app publicly.

## Project Structure

```
app/
  page.tsx                    # UI: login, vocabulary, study cards, daily review
  api/
    auth/
      register/route.ts
      login/route.ts
      logout/route.ts
      me/route.ts
    words/
      route.ts                # GET, POST
      [id]/route.ts           # PATCH (review / edit), DELETE
lib/
  mongodb.ts                  # MongoDB client
  db.ts                       # getDb() helper
  auth.ts                     # password hashing, session tokens, getCurrentUser()
  permissions.ts              # roles and can() helper
  review.ts                   # review scheduling logic
scripts/
  create-admin.mjs            # create or update an admin account
```

## Notes

- Words created before the `translation` field existed have no translation. Editing and saving such a word adds it.
- Progress that older versions stored directly on words is no longer used. Each user starts fresh.
- Review dates use the server's time zone.

## License





https://anklebone-shooting.vercel.app/

Anklebone-shooting project
# Shagai Harvaa

### Шагайн харвааны нэгдсэн систем

A web platform for Mongolian traditional ankle bone shooting (шагайн харваа). It keeps archers, teams, competitions, results, titles, and rankings in one place. The public can browse everything, and admins manage the data.

## 1. Project Overview

Shagai harvaa results and archer records are usually kept on paper or spread across many sources. This project collects them in one database and publishes them on a public website.

The system has two parts:

- **Public site**: archers, teams, competitions, rankings, statistics, and an archive of past competitions. No login is needed.
- **Admin panel**: logged-in admins add, edit, verify, and delete data. Every change is recorded in an audit log.

## 2. Features

### Public Site

- **Home page** (`/`)
- **Archers** (`/archers`): search by name, filter by aimag and title, paginated list, and a profile page for each archer with their results
- **Teams** (`/teams`): search teams, and a team page with members and team results
- **Competitions** (`/competitions`): published competitions and their results
- **Rankings** (`/rankings`): points-based rankings by archer, team, or aimag, filterable by year
- **Statistics** (`/statistics`): medal tables and charts, filterable by year
- **Archive** (`/archive`): archived competitions and their results

### Admin Panel

- **Login** (`/admin/login`) with email and password
- **Dashboard** (`/admin`)
- **Data management** (`/admin/management`): create, edit, and delete archers, teams, competitions, results, and titles
- **Photo upload**: archer photos are uploaded directly to Cloudinary
- **Result verification**: results are `pending`, `verified`, or `rejected`. Only verified results appear on the public site.
- **User management** (`/admin/users`, super admin only): create admin accounts and activate or deactivate them
- **Audit logs** (`/admin/audit-logs`, super admin only): who changed what, and when

## 3. Roles and Permissions

| Role          | Public site | Manage data | Manage admin users | View audit logs |
| ------------- | ----------- | ----------- | ------------------ | --------------- |
| Visitor       | Yes         | No          | No                 | No              |
| `admin`       | Yes         | Yes         | No                 | No              |
| `super_admin` | Yes         | Yes         | Yes                | Yes             |

- Visitors do not need an account. There is no public registration.
- The first `super_admin` can only be created with `scripts/create-superadmin.ts`. The script refuses to run if a super admin already exists.
- A super admin creates `admin` accounts from the admin panel. The API cannot create another super admin, and a super admin account cannot be deactivated from the panel.
- Roles are checked on the server: `requireRole()` guards admin pages and every admin API route checks the user. The user is read from the database on each request, so a deactivated account loses access immediately.

## 4. Technology Stack

| Category         | Technology                                    |
| ---------------- | --------------------------------------------- |
| Framework        | Next.js 15 (App Router), React 19, TypeScript |
| Styling          | Tailwind CSS                                  |
| Backend          | Next.js Server Components and Route Handlers  |
| Database         | MongoDB (MongoDB Atlas)                       |
| ODM              | Mongoose                                      |
| Validation       | Zod                                           |
| Authentication   | JWT (`jose`, HS256) in an `httpOnly` cookie   |
| Password hashing | bcrypt (`bcryptjs`, cost 12)                  |
| Image storage    | Cloudinary (signed direct upload)             |
| Analytics        | Vercel Analytics                              |
| Hosting          | Vercel                                        |

## 5. Getting Started

### Prerequisites

- Node.js 18.18 or newer (Node.js 20 LTS recommended)
- npm
- A MongoDB database (MongoDB Atlas or local)
- A Cloudinary account, if you want to upload archer photos

### Installation

```bash
git clone https://github.com/Uurtsaikh111/Anklebone-shooting.git
cd Anklebone-shooting
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=your-mongodb-connection-string
SESSION_SECRET=a-random-secret-of-at-least-32-characters

CLOUDINARY_CLOUD_NAME=your-cloud-name
CLOUDINARY_API_KEY=your-api-key
CLOUDINARY_API_SECRET=your-api-secret
```

| Variable                | Required   | Description                                   |
| ----------------------- | ---------- | --------------------------------------------- |
| `MONGODB_URI`           | Yes        | MongoDB connection string                     |
| `SESSION_SECRET`        | Yes        | Signs session tokens. At least 32 characters. |
| `CLOUDINARY_CLOUD_NAME` | For photos | Cloudinary cloud name                         |
| `CLOUDINARY_API_KEY`    | For photos | Cloudinary API key                            |
| `CLOUDINARY_API_SECRET` | For photos | Cloudinary API secret                         |

Generate `SESSION_SECRET` randomly:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Never commit `.env.local`. Changing `SESSION_SECRET` logs out every admin.

### Create the first super admin

The script reads these extra variables:

| Variable              | Description                      |
| --------------------- | -------------------------------- |
| `SUPERADMIN_NAME`     | Display name                     |
| `SUPERADMIN_EMAIL`    | Login email                      |
| `SUPERADMIN_PASSWORD` | Password, at least 16 characters |

The script loads `.env`, not `.env.local`. Point it at `.env.local` like this:

```bash
DOTENV_CONFIG_PATH=.env.local npm run seed:superadmin
```

You can remove the `SUPERADMIN_*` variables after the account is created.

### Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The admin panel is at [http://localhost:3000/admin/login](http://localhost:3000/admin/login).

Check the database connection at [http://localhost:3000/api/health/db](http://localhost:3000/api/health/db).

### Production build

```bash
npm run build
npm run start
```

## 6. How Rankings Work

Rankings are calculated in `src/app/rankings/page.tsx` from **verified** results of **published** and **archived** competitions.

| Placement    | Points |
| ------------ | ------ |
| 1st          | 3      |
| 2nd          | 2      |
| 3rd          | 1      |
| 4th or lower | 0      |

- Points are added up per archer, team, or aimag. Gold, silver, and bronze counts are also tracked.
- The page supports a competition weight (`LEVEL_WEIGHT`), but no weights are set yet, so every competition counts as 1.
- To change the rules, edit `POINTS` and `LEVEL_WEIGHT` at the top of the file.

### Sorting archers by title

The archer list and team member lists are sorted by title with `sortArchersByTitle()` in `src/lib/ranking.ts`:

1. Title rank (`rankOrder`, lower is higher). Archers with no title or an inactive title come last.
2. Year the title was awarded (earlier first)
3. Birth year (older first)
4. Full date the title was awarded
5. Family name, then given name (Mongolian alphabetical order)

## 7. Public Visibility Rules

| Data        | Shown publicly when                                                      |
| ----------- | ------------------------------------------------------------------------ |
| Archer      | `isPublished` is `true`                                                  |
| Team        | `isPublished` is `true`                                                  |
| Competition | `status` is `published` (Competitions page) or `archived` (Archive page) |
| Result      | `verificationStatus` is `verified` and its competition is not `draft`    |

## 8. Data Model

**`archers`**

```ts
{
  photo?: string;            // Cloudinary URL
  familyName: string;
  givenName: string;
  title: string;             // name of a Title
  titleAwardedAt: Date | null;
  birthYear: number | null;
  team: ObjectId | null;     // Team
  aimag: string;
  sum: string;
  yearsShooting: number;
  bio: string;               // max 3000 chars
  isPublished: boolean;
}
```

**`teams`**

```ts
{
  name: string;              // unique
  foundedYear: number | null;
  captain: ObjectId | null;  // Archer
  sponsorCompany: string;
  members: ObjectId[];       // Archer
  aimag: string;
  description: string;
  isPublished: boolean;
}
```

**`competitions`**

```ts
{
  name: string;
  year: number;
  date: Date | null;
  location: string;
  format: "individual" | "team" | "mixed";
  description: string;
  status: "draft" | "published" | "archived";
}
```

**`results`**

```ts
{
  competition: ObjectId; // Competition
  category: "individual" | "team";
  archer: ObjectId | null; // required for individual results
  team: ObjectId | null; // required for team results
  teamNameSnapshot: string; // team name at the time of the competition
  lineupSnapshot: {
    archerId: ObjectId;
    displayName: string;
  }
  [];
  placement: number; // 1 = first place
  award: string;
  points: number;
  verificationStatus: "pending" | "verified" | "rejected";
  verifiedBy: ObjectId | null;
  verifiedAt: Date | null;
}
```

**`titles`**

```ts
{
  name: string; // unique
  rankOrder: number; // 1 = highest
  description: string;
  isActive: boolean;
}
```

**`users`**

```ts
{
  name: string;
  email: string; // unique, lowercase
  passwordHash: string; // bcrypt, never returned by queries
  role: "super_admin" | "admin";
  isActive: boolean;
  createdBy: ObjectId | null;
  lastLoginAt: Date | null;
}
```

**`auditlogs`**

```ts
{
  actor: ObjectId; // User
  actorEmail: string;
  action: string; // e.g. "archer.created", "user.deactivated"
  entityType: string;
  entityId: string;
  summary: string;
  changes: any;
  ipAddress: string;
}
```

All collections have `createdAt` and `updatedAt` timestamps.

## 9. API Reference

Public pages read the database directly in Server Components, so they have no API routes. The API is used by the admin panel.

| Method | Endpoint                          | Access      | Description                                           |
| ------ | --------------------------------- | ----------- | ----------------------------------------------------- |
| POST   | `/api/auth/login`                 | Public      | Log in with email and password                        |
| POST   | `/api/auth/logout`                | Public      | Clear the session cookie                              |
| GET    | `/api/health/db`                  | Public      | Database connection status                            |
| GET    | `/api/admin/management`           | Admin       | All management data and counts                        |
| POST   | `/api/admin/management`           | Admin       | Create an archer, team, competition, result, or title |
| PATCH  | `/api/admin/management/:type/:id` | Admin       | Update a record                                       |
| DELETE | `/api/admin/management/:type/:id` | Admin       | Delete a record                                       |
| POST   | `/api/admin/upload`               | Admin panel | Get a signed Cloudinary upload signature              |
| GET    | `/api/admin/users`                | Super admin | List admin users                                      |
| POST   | `/api/admin/users`                | Super admin | Create an `admin` account                             |
| PATCH  | `/api/admin/users/:id`            | Super admin | Activate or deactivate an admin                       |

`:type` is one of `archer`, `team`, `competition`, `result`, or `title`.

Creating a record:

```json
POST /api/admin/management
{
  "type": "competition",
  "data": {
    "name": "Улсын аварга шалгаруулах тэмцээн",
    "year": 2026,
    "date": "2026-07-11",
    "location": "Улаанбаатар",
    "format": "team",
    "status": "draft"
  }
}
```

Deleting is blocked (`409`) when other data depends on the record:

- a competition that still has results
- a team that still has archers
- a title that is still assigned to archers

Unauthenticated requests return `401`. Requests without the required role return `403`.

## 10. Security Notes

- Passwords are hashed with bcrypt (cost 12). Admin passwords must be at least 12 characters, and the super admin password at least 16.
- Sessions are HS256-signed JWTs in an `httpOnly`, `sameSite=lax` cookie (`secure` in production), valid for 8 hours.
- All admin input is validated with Zod. Updates only accept an allowlist of fields per type.
- Archer photos must be Cloudinary URLs (`https://res.cloudinary.com/...`).
- Login is limited to 8 failed attempts per IP per 15 minutes. The limit is kept in memory, so it resets when the server restarts and is not shared between Vercel instances. Use Redis or the database for a shared limit.
- Every create, update, and delete is written to the audit log.
- The `X-Powered-By` header is disabled.
- Never commit `.env.local` or any database or Cloudinary credentials.

## 11. Project Structure

```text
Anklebone-shooting/
├── public/
│   └── images/shagain-logo.webp
├── scripts/
│   └── create-superadmin.ts          # create the first super admin
├── src/
│   ├── app/
│   │   ├── page.tsx                  # home page
│   │   ├── layout.tsx                # root layout, Vercel Analytics
│   │   ├── globals.css
│   │   ├── archers/                  # archer list and [id] profile
│   │   ├── teams/                    # team list and [id] page
│   │   ├── competitions/
│   │   ├── rankings/                 # ranking rules and page
│   │   ├── statistics/
│   │   ├── archive/
│   │   ├── admin/
│   │   │   ├── page.tsx              # dashboard
│   │   │   ├── login/
│   │   │   ├── management/           # data management UI
│   │   │   ├── users/                # super admin only
│   │   │   └── audit-logs/           # super admin only
│   │   └── api/
│   │       ├── auth/                 # login, logout
│   │       ├── health/db/
│   │       └── admin/                # management, upload, users
│   ├── components/
│   │   ├── PublicHeader.tsx
│   │   └── PatternLayer.tsx          # traditional pattern background
│   ├── lib/
│   │   ├── db.ts                     # cached Mongoose connection
│   │   ├── auth.ts                   # sessions and requireRole()
│   │   ├── ranking.ts                # sort archers by title
│   │   └── pattern.ts                # SVG pattern generator
│   └── models/                       # Mongoose models
├── next.config.ts
├── tailwind.config.ts
├── package.json
└── README.md
```

## 12. Scripts

| Command                   | Description                  |
| ------------------------- | ---------------------------- |
| `npm run dev`             | Start the development server |
| `npm run build`           | Build for production         |
| `npm run start`           | Run the production build     |
| `npm run lint`            | Run ESLint                   |
| `npm run seed:superadmin` | Create the first super admin |

## 13. Deployment

The app is designed for Vercel:

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Add `MONGODB_URI`, `SESSION_SECRET`, and the Cloudinary variables in the Vercel project settings.
4. In MongoDB Atlas, allow connections from Vercel under Network Access.
5. Deploy. Vercel redeploys on every push to the connected branch.

## 14. Current Project Status

- Done: public pages, admin panel, data management, result verification, rankings, statistics, archive, user management, audit logs, Cloudinary photo upload.
- Not yet done: automated tests. There is no `test` script yet.

## 15. Future Improvements

- Add automated tests (for example Vitest for `sortArchersByTitle` and the ranking points).
- Move the login rate limit to a shared store such as Redis.
- Add a `level` field to competitions and set ranking weights.
- Online competition registration.
- Live results during a competition.
- Team manager accounts.
- Automated database backups.

## License

- **Code:** [MIT License](LICENSE) © 2026 Norovsambuu Uurtsaikh
- **Docs & images:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## AI Use

This project was developed with help from AI tools (e.g. Claude, ChatGPT)
for code suggestions, debugging, and documentation.
All AI output was reviewed, tested, and edited by me.
See [AI_LOG.md](AI_LOG.md) for details.

## Credits

### Main libraries

- [Next.js](https://nextjs.org) – React framework (MIT)
- [React](https://react.dev) – UI library (MIT)
- [Mongoose](https://mongoosejs.com) – MongoDB ODM (MIT)
- [Cloudinary Node SDK](https://github.com/cloudinary/cloudinary_npm) – image upload & hosting (MIT)
- [Zod](https://zod.dev) – schema validation (MIT)
- [jose](https://github.com/panva/jose) – JWT authentication (MIT)
- [bcryptjs](https://github.com/dcodeIO/bcrypt.js) – password hashing (MIT)
- [dotenv](https://github.com/motdotla/dotenv) – environment variables (BSD-2-Clause)
- [Vercel Analytics](https://vercel.com/analytics) – analytics (MIT)

### Development tools

- [Tailwind CSS](https://tailwindcss.com) – styling (MIT)
- [TypeScript](https://www.typescriptlang.org) – (Apache-2.0)
- ESLint, PostCSS, Autoprefixer, tsx – (MIT)

### Services

- Image hosting: [Cloudinary](https://cloudinary.com)
- Database: [MongoDB](https://www.mongodb.com)



https://anklebone-shooting.vercel.app/

