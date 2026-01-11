# wordlab: Project Definition

> A compound word chaining game built as a public test project for an AI agent development system.

## Project Context

**What this is:** A simple word game used as the first real project to validate an n8n-based AI agent workflow system. The game itself should be fun and functional, but the primary goal is exercising the agent architecture—not shipping a viral hit.

**Building in public:** The "lab" suffix signals this is an experiment. Expect rough edges, public iteration, and transparent development logs.

**Agent system under test:** GitHub issues drive an n8n orchestrator that coordinates Claude/Codex agents through a label-based state machine. Human (Adam) approves plans and reviews PRs at batched checkpoints.

---

## Game Design Specification

### Core Concept

Players build chains of compound words. Given a seed word, guess words that form valid compounds (in either direction). Each valid guess extends the chain.

```
Example chain:
  sun → sunflower → flowerbed → bedrock → rockslide → ...
       (sun+flower)  (flower+bed) (bed+rock) (rock+slide)
```

### Rules

| Rule | Value | Rationale |
|------|-------|-----------|
| Guesses per game | 6 | Matches Wordle mental model |
| Chain direction | Bidirectional | "flower" can become "sunflower" OR "flowerbed" |
| Valid compounds | Curated dictionary | LLM validation too slow for game feel |
| Chain structure | Linear (no branching in v1) | Simpler UI, clearer scoring |
| Daily puzzle | Yes, same seed for all players | Social sharing, comparison |
| Score | Chain length achieved | Intuitive success metric |

### Game Flow

```
1. Daily seed word revealed (e.g., "sun")
2. Player guesses a word (e.g., "flower")
3. System checks: does "sunflower" OR "flowersun" exist in compound dictionary?
4. If valid: chain extends, "flower" becomes new active word
   If invalid: guess consumed, no progress
5. Repeat until 6 guesses used or player stops
6. Final score = chain length
7. Share result (spoiler-free grid like Wordle)
```

### Feedback States

| Guess Result | Display | Meaning |
|--------------|---------|---------|
| Valid compound | 🟩 Green | Chain extended |
| Invalid/not compound | 🟥 Red | Guess wasted |
| Already used | 🟨 Yellow | Word already in chain |

### Share Format

```
wordlab #42 🔗5

🟩🟩🟩🟥🟩🟩

sun → flower → bed → rock → slide
```

---

## Technical Architecture Requirements

### Stack Decisions

| Layer | Choice | Rationale |
|-------|--------|-----------|
| Frontend | React + TypeScript | Standard, agent-friendly, good for artifacts |
| Styling | Tailwind CSS | Utility classes, minimal config |
| State management | React hooks (useState/useReducer) | Simple game, no need for Redux |
| Backend | None (v1) | Static site, all logic client-side |
| Data | Static JSON dictionary | No API latency, works offline |
| Hosting | Vercel or GitHub Pages | Free, simple deployment |
| Daily seed | Deterministic from date | No server needed |

### Data Model

```typescript
// Core types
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

// Dictionary structure
interface CompoundDictionary {
  compounds: CompoundEntry[];
}

interface CompoundEntry {
  compound: string;      // "sunflower"
  parts: [string, string]; // ["sun", "flower"]
}
```

### Key Algorithms

**1. Compound Validation**
```
validateGuess(currentWord, guessedWord, dictionary):
  // Check both directions
  forward = currentWord + guessedWord
  backward = guessedWord + currentWord
  
  if dictionary.has(forward):
    return { valid: true, compound: forward }
  if dictionary.has(backward):
    return { valid: true, compound: backward }
  return { valid: false }
```

**2. Daily Seed Generation**
```
getDailySeed(dictionary, launchDate):
  dayNumber = daysBetween(launchDate, today)
  // Deterministic selection from curated seed list
  seedIndex = dayNumber % seedList.length
  return { seed: seedList[seedIndex], puzzleNumber: dayNumber + 1 }
```

**3. Share Text Generation**
```
generateShareText(gameState):
  emoji = guesses.map(g => 
    g.result === 'valid' ? '🟩' : 
    g.result === 'duplicate' ? '🟨' : '🟥'
  ).join('')
  
  chainText = chain.join(' → ')
  return `wordlab #${puzzleNumber} 🔗${chain.length - 1}\n\n${emoji}\n\n${chainText}`
```

### File Structure

```
wordlab/
├── src/
│   ├── components/
│   │   ├── Game.tsx           # Main game container
│   │   ├── Chain.tsx          # Visual chain display
│   │   ├── GuessInput.tsx     # Text input for guesses
│   │   ├── Keyboard.tsx       # Optional on-screen keyboard
│   │   ├── Results.tsx        # End-game summary + share
│   │   └── Header.tsx         # Title, puzzle number, help
│   ├── hooks/
│   │   ├── useGame.ts         # Game state management
│   │   └── useDailyPuzzle.ts  # Seed generation
│   ├── lib/
│   │   ├── dictionary.ts      # Compound lookup functions
│   │   ├── validation.ts      # Guess validation logic
│   │   └── sharing.ts         # Share text generation
│   ├── data/
│   │   └── compounds.json     # Curated compound dictionary
│   ├── App.tsx
│   └── main.tsx
├── public/
│   └── favicon.ico
├── docs/
│   ├── ARCHITECTURE.md        # System design (to be generated)
│   └── THREAT_MODEL.md        # Security considerations (to be generated)
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── README.md
```

---

## Compound Dictionary Requirements

### Source Strategy

1. Start with a curated list of ~500-1000 common compounds
2. Focus on compounds where both parts are standalone words
3. Prioritize compounds that chain well (versatile parts)
4. Exclude obscure/archaic compounds
5. Exclude hyphenated compounds (v1 simplicity)

### Seed Word Criteria

Good seeds have:
- Multiple valid next-words (not dead ends)
- Common, recognizable words
- Family-friendly associations

### Example Seed Words

```
sun, fire, water, book, home, day, night, back, out, up, 
down, over, under, light, house, work, play, time, life, hand
```

### Dictionary Schema

```json
{
  "meta": {
    "version": "1.0.0",
    "wordCount": 847,
    "generatedAt": "2026-01-11"
  },
  "compounds": [
    { "compound": "sunflower", "parts": ["sun", "flower"] },
    { "compound": "flowerbed", "parts": ["flower", "bed"] },
    { "compound": "bedrock", "parts": ["bed", "rock"] }
  ],
  "seeds": ["sun", "fire", "water", "book", "home"]
}
```

---

## Threat Model Scope

Since this is a client-side game with no authentication or user data, the threat surface is small but not zero.

### Assets to Protect

| Asset | Value | Location |
|-------|-------|----------|
| Daily puzzle integrity | Fairness—no peeking ahead | Client-side seed algorithm |
| Dictionary | Game balance | Static JSON |
| Player streaks (future) | User satisfaction | localStorage |
| Share functionality | Reputation | Clipboard API |

### Threat Actors

| Actor | Motivation | Capability |
|-------|------------|------------|
| Curious player | See tomorrow's puzzle | Browser dev tools |
| Cheater | Inflate score/streak | Dictionary inspection |
| Script kiddie | Grief/vandalism | Basic web skills |
| Competitor | Clone game data | View source |

### Key Threats to Address

1. **Puzzle spoilers** — Determined users can derive future seeds from client code
2. **Dictionary scraping** — Entire word list is client-accessible
3. **Fake share results** — No verification of claimed scores
4. **localStorage tampering** — Streaks/stats can be edited
5. **Supply chain** — npm dependencies could be compromised

### Acceptable Risks (v1)

- Puzzle spoilers: Accept for now. Wordle has the same issue. Social norms > technical controls.
- Dictionary scraping: Accept. It's not secret sauce.
- Fake shares: Accept. No leaderboard, so low impact.
- localStorage tampering: Accept. Self-cheating harms only the cheater.

### Mitigations Worth Implementing

- CSP headers (when hosted)
- Subresource integrity for CDN assets
- Dependabot for dependency updates
- No analytics/tracking (privacy by design)

---

## Agent System Integration

### GitHub Labels for wordlab Issues

```
agent:ready           — Approved for agent work
agent:in-progress     — Agent claimed it
agent:review          — PR ready for human review
agent:blocked         — Needs human input
type:feature          — New functionality
type:data             — Dictionary/content work
type:bug              — Something broken
scope:ui              — Frontend components
scope:logic           — Game engine
scope:data            — Dictionary/seeds
```

### Suggested Issue Breakdown

**Issue 1: Compound Dictionary**
- Scope: `scope:data`
- Deliverable: `src/data/compounds.json` with 500+ entries
- Acceptance: Valid JSON, schema-compliant, includes 20+ seeds

**Issue 2: Game Engine**
- Scope: `scope:logic`
- Deliverable: `src/lib/` and `src/hooks/`
- Acceptance: Unit tests pass, handles all guess states

**Issue 3: UI Components**
- Scope: `scope:ui`
- Deliverable: `src/components/`
- Acceptance: Playable game loop, mobile-responsive

**Issue 4: Daily Puzzle & Sharing**
- Scope: `scope:logic`, `scope:ui`
- Deliverable: Seed generation, share button
- Acceptance: Deterministic seed, copy-to-clipboard works

---

## Success Criteria

### For the Game
- [ ] Playable daily puzzle
- [ ] Chain visualization is satisfying
- [ ] Share results work
- [ ] Mobile-friendly
- [ ] Loads fast (<2s)

### For the Agent System Test
- [ ] Agents produce valid PRs from issues
- [ ] Plan Packs are useful (not just noise)
- [ ] Human review time is reasonable
- [ ] Disagreements between agents surface clearly
- [ ] Metrics captured for retrospective

---

## Open Questions

1. **Multiplayer/competitive mode?** — Defer to v2
2. **Hints?** — Maybe show first letter of a valid next-word?
3. **Hard mode?** — Must use a specific compound direction?
4. **Streak tracking?** — localStorage for now, server later?
5. **Dictionary expansion process?** — Community submissions?

---

## Instructions for Claude Code

Use this document to generate:

1. **ARCHITECTURE.md** — Focus on the technical stack, data flow, component responsibilities, and key algorithms. Include diagrams where helpful (Mermaid syntax). Reference the file structure and data models defined above.

2. **THREAT_MODEL.md** — Follow a structured format (STRIDE or similar). Cover the assets, actors, and threats outlined above. Be specific about what's accepted vs. mitigated. Include a risk matrix.

Keep both documents concise and actionable. They should help agents understand the system well enough to implement features without ambiguity.
