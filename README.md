# DiaCare

**AI meal planning for people living with diabetes.**

🌐 **Live:** [diacare.uz](https://diacare.uz)

DiaCare helps people with diabetes plan healthy, personalized meals. It builds meal plans and recipes around each person's calorie needs, health goals, culture and the ingredients they actually have, so safer everyday eating takes less effort.

<!-- Add a screenshot or GIF here: ![DiaCare screenshot](docs/screenshot.png) -->

## Features

- **Personalized meal plans:** daily plans based on calorie needs (BMR) and health goals
- **Recipe generator:** diabetes-friendly recipes from your inputs, including meal type, cooking time, budget, skill level, available ingredients and ingredients to avoid
- **Culture-aware:** supports cultural and religious preferences, including a **Ramadan mode**
- **Nutrition at a glance:** calories, carbs and macros for every meal
- **Multilingual:** English, Russian and Uzbek
- **Accounts:** sign up, log in, password reset, profile and dashboard

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI / shadcn/ui |
| Auth & data | Supabase |
| AI | OpenAI API (via OpenRouter) |
| Hosting | Vercel |

## Getting started

**Requirements:** Node.js 18+ and npm (or pnpm)

```bash
git clone https://github.com/aksungul09/diacare1-new-version-2025.git
cd diacare1-new-version-2025
npm install
```

Create a `.env.local` file in the project root:

```bash
OPENAI_API_KEY=your_openai_key
OPENROUTER_API_KEY=your_openrouter_key
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Then run:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Disclaimer

DiaCare offers general meal-planning suggestions and is **not medical advice**. Always follow the guidance of your doctor or dietitian.

## Author

Built by **Aksungul Adilbekova**, Computer Science student at DGIST.
[LinkedIn](https://www.linkedin.com/in/aksungul-adilbekova-019aa4373)

## License

[MIT](LICENSE)
