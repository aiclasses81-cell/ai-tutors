# AI Teacher Platform

A mobile AI video teacher app that generates animated classroom-style lecture explanations for any student question, taught in Hinglish (Hindi + English) style like top Indian coaching teachers.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/mobile run dev` — run the Expo mobile app
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Mobile: Expo (React Native) with expo-router
- API: Express 5
- AI: OpenAI via Replit AI Integrations (gpt-5.4)
- Animations: React Native Animated, react-native-svg
- Storage: AsyncStorage (lesson history)
- Build: esbuild (CJS bundle for server)

## Where things live

- `artifacts/mobile/` — Expo mobile app
  - `app/index.tsx` — Home screen (question input, subject/mode selection, history)
  - `app/classroom.tsx` — Animated classroom (teacher avatar, blackboard, step-by-step)
  - `app/_layout.tsx` — Root stack layout with providers
  - `components/TeacherAvatar.tsx` — Animated SVG Indian teacher avatar
  - `components/Blackboard.tsx` — Animated digital blackboard with typewriter equations
  - `components/SubjectCard.tsx` — Subject picker cards
  - `components/LoadingClassroom.tsx` — Lesson generation loading screen
  - `context/HistoryContext.tsx` — AsyncStorage lesson history management
  - `constants/colors.ts` — Dark neon design tokens (purple + cyan)
- `artifacts/api-server/src/routes/teacher.ts` — AI teacher solve endpoint
- `lib/integrations-openai-ai-server/` — OpenAI integration package

## Architecture decisions

- Frontend-first: no database; all history stored in AsyncStorage
- OpenAI gpt-5.4 generates structured JSON lesson with steps, equations, Hinglish scripts
- Blackboard uses typewriter animation to reveal equations character by character
- TeacherAvatar is SVG-based with bob/blink/arm animations using React Native Animated
- Auto-play mode advances steps automatically based on script length
- Single stack navigator (no tabs) for immersive classroom experience

## Product

- Students enter any question (Physics, Chemistry, Math, Electronics, English, Aptitude, Biology)
- Select study mode (JEE, NEET, B.Tech, School, General)
- AI solves the question step-by-step
- Animated classroom screen shows teacher avatar + digital blackboard
- Each step reveals equation with typewriter effect, then explanation and Hinglish teaching script
- Auto-play advances through all steps, summary screen shows exam tips at the end
- Lesson history stored locally and can be replayed

## User preferences

- Hinglish (Hindi + English) teaching style like top Indian coaching teachers
- Dark neon theme (deep space dark with purple + cyan accents)
- Teaching phrases: "Dhyan do students...", "Yahan sabse important hai...", etc.

## Gotchas

- Run `pnpm install --no-frozen-lockfile` after adding workspace packages
- OpenAI integration keys are auto-provisioned via Replit AI Integrations (no manual API keys)
- Web preview shows layout correctly; text contrast looks better on native device via Expo Go

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- AI solve endpoint: `POST /api/teacher/solve` — body: `{ question, subject, mode }`
