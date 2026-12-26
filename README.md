# Career GPS Interview Coach

Turns a resume and a job post into interview practice, for experienced professionals changing roles after many years at one company.

- **Core:** five likely questions, then honest feedback and a stronger version of each answer
- **Fit check:** three strengths and two gaps for the job
- **Saved answers:** kept in the visitor's own browser

## How it works
`index.html` is the page. `api/coach.js` runs on Vercel and is the only part that talks to the AI, so the key is never in the page or in this repository.

## Setup on Vercel
Add one environment variable, `OPENROUTER_API_KEY`, then redeploy. Optional: `OPENROUTER_MODEL`.

Made by Talent For Success LLC.
