# Creative Computer Center

A computer-training center website built with React, TypeScript, Vite and Tailwind CSS, with a Supabase-backed course data integration.

## Features
- Course listing and reusable course cards.
- Landing, about, navigation and contact sections.
- Supabase client configuration and course-table migration.

## Getting started

```bash
git clone https://github.com/himanshuji003/CreativeComputer.git
cd CreativeComputer
npm install
```

Create a root .env file containing VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY from your Supabase project. Apply the SQL migration in supabase/migrations to your database and configure appropriate access policies.

Run npm run dev to launch the site.

## Structure
- src/components: website sections and course UI
- src/lib/supabase.ts: database client
- src/types/course.ts: course types
- supabase/migrations: database schema

Other commands: npm run build, npm run lint and npm run typecheck.

## Author

[Himanshu Kushwaha](https://github.com/himanshuji003)
