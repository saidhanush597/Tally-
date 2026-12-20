# Tally: an AI personal finance manager

A product design case study for first-time earners in India. Tally covers expense tracking, budgeting, AI insights and spending visualization. The design starts from three real events, each told as a story and turned into a user workflow.

**Live case study:** https://YOUR-USERNAME.github.io/tally-portfolio/
**Interactive prototype:** [prototype.html](prototype.html) (expense tracking, spending donut, budgets, pace chart and an “Ask Tally” question box, all running on sample data)
**LinkedIn carousel:** [assets/tally-linkedin-carousel.pdf](assets/tally-linkedin-carousel.pdf)

## The three case studies

| Story | Verified fact | Design response |
|---|---|---|
| Mint closes | About 3.6M active users in 2021. Announced 31 Oct 2023, offline 23 Mar 2024. Credit Karma lacked monthly and category budgets. | One-tap export, portable budget rules, 90-day wind-down promise. |
| UPI everywhere | 24.72B payments in Nov 2026 worth ₹31.13 lakh crore, up 21% in volume year on year. Average payment about ₹1,259. UPI is 86.7% of payments by volume but 9.6% by value (RBI, H1 2026). | SMS and UPI capture, categorization that asks when under 80% sure, evening review. |
| Knowing vs doing | 24% of Indian adults financially literate in the S&P survey (older data). About 40% of affluent respondents in a 2024 survey lacked a sufficient emergency fund. | Five-minute first budget, one goal, teaching with the user’s own numbers. |

## Product features
- **Expense tracking:** type “Swiggy dinner 450” and it is categorized automatically.
- **Visualization:** tappable spending donut, weekly trend and spend-pace line against budget.
- **Budgeting:** limits suggested from history; bars warn at 85%.
- **AI insights:** forecast, overspend alerts and plain-language answers to questions.

## What is real and what is a proposal
Facts above are sourced from public reporting and official data (see the Sources section on the last page of the case study). The workflows, targets and distribution plan are my design proposals, not measured outcomes. The prototype uses sample data and rule-based logic, not a trained model.

## Run locally
Open `index.html` in a browser. No build step or dependencies.

## Deploy on GitHub Pages
1. Create a repo named `tally-portfolio` and upload these files.
2. Settings → Pages → Deploy from branch → `main` / root.
3. Replace `YOUR-USERNAME` in `README.md` and in the `og:image` tag in `index.html`.

## Tech
Single-file HTML, CSS and JavaScript. Fonts: Bricolage Grotesque and Figtree (Google Fonts).

## License
MIT for the code. Case study text and visuals © you, all rights reserved.

