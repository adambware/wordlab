# wordlab Architecture

> A compound word chaining game built as a public test project for the BearFrame AI agent system.

---

## Project Overview

**Name:** wordlab
**Purpose:** Daily compound word chaining puzzle game (Wordle-style)
**Tech Stack:** React, TypeScript, Tailwind CSS, Vite

---

## Feature Areas

### Feature: Game Engine

| Aspect | Files |
|--------|-------|
| Entry Point | `src/hooks/useGame.ts` |
| Core Logic | `src/lib/validation.ts`, `src/lib/dictionary.ts` |
| Tests | `tests/game.test.ts`, `tests/validation.test.ts` |
| Config | `src/data/compounds.json` |

**Description:** Manages game state, validates guesses against the compound dictionary, and tracks chain progression through 6 guesses.

**Key Functions:**
- `useGame()` — Main game state hook, returns state and actions
- `validateGuess(currentWord, guessedWord, dictionary)` — Checks if guess forms valid compound in either direction
- `lookupCompound(word1, word2)` — Dictionary lookup for compound existence

---

### Feature: Daily Puzzle

| Aspect | Files |
|--------|-------|
| Entry Point | `src/hooks/useDailyPuzzle.ts` |
| Core Logic | `src/lib/seeds.ts` |
| Tests | `tests/daily.test.ts` |
| Config | `src/data/compounds.json` (seeds array) |

**Description:** Generates deterministic daily seed word from date. All players get the same puzzle each day.

**Key Functions:**
- `useDailyPuzzle()` — Returns today's seed word and puzzle number
- `getDailySeed(launchDate, seedList)` — Deterministic seed selection from date
- `getPuzzleNumber(launchDate)` — Days since launch

---

### Feature: Share Results

| Aspect | Files |
|--------|-------|
| Entry Point | `src/lib/sharing.ts` |
| UI Components | `src/components/Results.tsx` |
| Tests | `tests/sharing.test.ts` |

**Description:** Generates spoiler-free share text with emoji grid showing guess outcomes. Copies to clipboard.

**Key Functions:**
- `generateShareText(gameState)` — Creates shareable result string
- `copyToClipboard(text)` — Clipboard API wrapper

---

### Feature: UI Components

| Aspect | Files |
|--------|-------|
| Entry Point | `src/App.tsx` |
| UI Components | `src/components/Game.tsx`, `src/components/Chain.tsx`, `src/components/GuessInput.tsx`, `src/components/Results.tsx`, `src/components/Header.tsx` |
| Styling | `src/index.css` (Tailwind) |

**Description:** React components for game interface. Chain visualization, guess input, results display, and header with help.

**Key Components:**
- `Game` — Main container, orchestrates game flow
- `Chain` — Visual display of word chain with connections
- `GuessInput` — Text input with validation feedback
- `Results` — End-game summary with share button
- `Header` — Title, puzzle number, help modal

---

## Data Flow

```
User Input (guess)
    → GuessInput component
    → useGame hook (validateGuess)
    → validation.ts (dictionary lookup)
    → State update (chain extended or guess consumed)
    → Chain component re-render
    → [If complete] Results component
    → sharing.ts (generate share text)
    → Clipboard
```

### Key Data Structures

```typescript
interface GameState {
  seed: string;                    // Today's starting word
  chain: string[];                 // Words in current chain (includes seed)
  guesses: GuessResult[];          // All guesses with outcomes
  status: 'playing' | 'complete';
  puzzleNumber: number;            // Days since launch
}

interface GuessResult {
  word: string;
  result: 'valid' | 'invalid' | 'duplicate';
  formedCompound?: string;         // e.g., "sunflower" if valid
}

interface CompoundEntry {
  compound: string;                // "sunflower"
  parts: [string, string];         // ["sun", "flower"]
}

interface CompoundDictionary {
  meta: {
    version: string;
    wordCount: number;
    generatedAt: string;
  };
  compounds: CompoundEntry[];
  seeds: string[];
}
```

---

## Component Diagram

```mermaid
graph TD
    A[App.tsx] --> B[Header]
    A --> C[Game]
    C --> D[Chain]
    C --> E[GuessInput]
    C --> F[Results]

    C --> G[useGame hook]
    G --> H[useDailyPuzzle hook]
    G --> I[validation.ts]
    I --> J[dictionary.ts]
    J --> K[compounds.json]

    F --> L[sharing.ts]
    L --> M[Clipboard API]
```

---

## File Structure

```
wordlab/
├── src/
│   ├── components/
│   │   ├── Game.tsx           # Main game container
│   │   ├── Chain.tsx          # Visual chain display
│   │   ├── GuessInput.tsx     # Text input for guesses
│   │   ├── Results.tsx        # End-game summary + share
│   │   └── Header.tsx         # Title, puzzle number, help
│   ├── hooks/
│   │   ├── useGame.ts         # Game state management
│   │   └── useDailyPuzzle.ts  # Seed generation
│   ├── lib/
│   │   ├── dictionary.ts      # Compound lookup functions
│   │   ├── validation.ts      # Guess validation logic
│   │   ├── sharing.ts         # Share text generation
│   │   └── seeds.ts           # Daily seed algorithm
│   ├── data/
│   │   └── compounds.json     # Curated compound dictionary
│   ├── types/
│   │   └── index.ts           # TypeScript interfaces
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── tests/
│   ├── game.test.ts
│   ├── validation.test.ts
│   ├── daily.test.ts
│   └── sharing.test.ts
├── public/
│   └── favicon.ico
├── docs/
│   ├── wordlab-definition.md
│   ├── ARCHITECTURE.md
│   └── THREAT_MODEL.md
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── vite.config.ts
└── README.md
```

---

## Key Algorithms

### Algorithm: Compound Validation

**Purpose:** Check if a guessed word forms a valid compound with the current chain end

**Location:** `src/lib/validation.ts`

**Logic:**
```
1. Receive currentWord (chain end) and guessedWord
2. Check forward: does currentWord + guessedWord exist in dictionary?
3. Check backward: does guessedWord + currentWord exist in dictionary?
4. If either exists, return valid with the formed compound
5. If neither exists, return invalid
```

**Edge Cases:**
- Case insensitivity: normalize both words to lowercase before lookup
- Duplicate check: verify guessedWord not already in chain before validation
- Empty input: reject empty strings before dictionary lookup

---

### Algorithm: Daily Seed Generation

**Purpose:** Generate deterministic puzzle seed from current date

**Location:** `src/lib/seeds.ts`

**Logic:**
```
1. Calculate days since launch date (puzzleNumber)
2. Use puzzleNumber modulo seedList.length as index
3. Return seed at calculated index
4. Same date always produces same seed globally
```

**Edge Cases:**
- Timezone handling: use UTC to ensure global consistency
- Seed list exhaustion: wraps around using modulo (intentional)
- Launch date validation: must be in the past

---

### Algorithm: Share Text Generation

**Purpose:** Create spoiler-free shareable result string

**Location:** `src/lib/sharing.ts`

**Logic:**
```
1. Map each guess to emoji: valid=🟩, invalid=🟥, duplicate=🟨
2. Join emojis into single line
3. Format chain as "word → word → word"
4. Combine: "wordlab #{puzzleNumber} 🔗{chainLength}\n\n{emojis}\n\n{chain}"
```

**Edge Cases:**
- Empty guesses: handle games with 0 guesses gracefully
- Long chains: no truncation needed (max 6 guesses)

---

## External Dependencies

| Dependency | Purpose | Documentation |
|------------|---------|---------------|
| react | UI framework | https://react.dev |
| typescript | Type safety | https://typescriptlang.org |
| tailwindcss | Utility-first CSS | https://tailwindcss.com |
| vite | Build tooling | https://vitejs.dev |
| vitest | Testing framework | https://vitest.dev |

---

## Configuration

| Config File | Purpose | Key Settings |
|-------------|---------|--------------|
| `vite.config.ts` | Build configuration | base path, plugins |
| `tailwind.config.js` | Tailwind customization | theme, content paths |
| `tsconfig.json` | TypeScript settings | strict mode, paths |
| `src/data/compounds.json` | Game data | compounds array, seeds array |

---

## Build & Deploy

**Build Command:** `npm run build`
**Test Command:** `npm test`
**Dev Server:** `npm run dev`

**Deploy Target:** Vercel or GitHub Pages (static site)

**Environment Variables:** None required (fully client-side)

---

## Conventions

### Naming
- Components: PascalCase (`Game.tsx`, `GuessInput.tsx`)
- Hooks: camelCase with `use` prefix (`useGame.ts`)
- Utilities: camelCase (`validation.ts`, `sharing.ts`)
- Types: PascalCase (`GameState`, `GuessResult`)
- CSS classes: Tailwind utilities (no custom class names)

### Code Style
- ESLint with React + TypeScript rules
- Prettier for formatting
- Strict TypeScript (`strict: true`)

### Git
- Branch naming: `feature/description`, `fix/description`
- Commit messages: conventional commits (`feat:`, `fix:`, `docs:`)

---

## Known Limitations

1. **Client-side only** — No server means no persistent leaderboards or verified scores. Intentional for v1 simplicity.

2. **Dictionary is public** — The compound list is in the client bundle. Determined users can see all valid words. Accepted trade-off.

3. **Future puzzles derivable** — Seed algorithm is in client code. Users could calculate future seeds. Same limitation as Wordle.

4. **No offline support** — No service worker in v1. Could be added later.

---

## Future Considerations

- [ ] Hard mode (must chain in specific direction)
- [ ] Hints (show first letter of valid next-word)
- [ ] Streak tracking (localStorage, then server)
- [ ] Multiplayer/competitive mode
- [ ] Community dictionary submissions

---

_Last updated: 2026-01-11_
