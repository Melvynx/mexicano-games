# Mexicano Games

React, TypeScript, Vite and Tailwind. Keep the padel rules in `About.tsx` aligned with `utils/mexicano.ts`, `useTournament.ts` and `handleMatchScore` in `Tournament.tsx`.

### Scoring System
- **Match Format**: First to 3 games wins
- **Game Points**: 0, 15, 30, 40, Game (or Deuce)
- **Deuce Rule**: 40-40 requires winning by 2 points
  - First deuce: Play ad-40/40-ad
  - Second deuce: Play golden ball (single deciding point)
- **Tie-break** (at 2-2 games):
  - Play to 7 points with 2-point margin (max 10 points)
  - At 9-9, receiver chooses which player receives serve
  - Serve order: First team serves left, second team serves 2 right, alternates

### Tournament Structure
- 8 players total
- 7 rounds (each with 2 matches)
- Team generation ensures no player pairs twice with same partner
- Rankings update after each match based on games won

### Serve and Golden Ball
- **Serve Determination**: Use paddle spin - handle position pointing up determines first server
- **Golden Ball**: Receiving team chooses which player to serve to

- Prioritize correctness. Use typed, pure `React.FC` components without `any`, local modal state and automatic persistence through `useLocalStorage`. Memoize expensive work. Preserve orange and slate Tailwind styling. Keep inline styles for transitions and CSS files global.
- Before committing run `npm run build` and test a sample tournament on multiple screen sizes. Check deuce, tie-break, golden ball, unique pairings and leaderboard updates. Main deploys to https://mexicano-games.vercel.app/ via Vercel.
