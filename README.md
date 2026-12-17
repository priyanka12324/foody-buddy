# Foody Buddy (concept prototype)

A mobile-first, clickable prototype of a campus group-ordering app. Students join a hostel-block order, add their own items, and pay only their share, so delivery cost is split.

> **Status:** concept / class prototype. Not affiliated with, or an official product of, any food-delivery company. All restaurants, prices and students are fictional. No real payments or verification happen.

## Problem

Hostel students often order alone, paying the full delivery fee and minimum-order top-ups, while neighbours order from the same places at the same time. Coordinating through group chats means one person fronts the money and chases others.

## What the prototype covers (MVP scope from the spec)

| Feature | Where |
|---|---|
| Student onboarding + simulated verification | first launch |
| Campus / hostel-block selection (no room numbers) | onboarding |
| Live group orders with countdown and minimum-order progress | Home |
| Start your own order room | Home → "+ Start one" |
| Individual carts, individual payment (mocked), delivery share that drops as people join | Room screen |
| Campus deals feed with filters and "Sponsored" labels | Home |
| Order tracking (simulated stages) | Orders |
| Basic credits | Wallet |
| Privacy and notification controls | Profile |

Deliberately **not** built (Release 2/3 in the spec): shared Instamart carts, meal plans, student pass, AI group match, budget insights.

## Run locally

No build step.

```bash
git clone <your-repo-url>
cd foody-buddy
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. Repo → **Settings → Pages**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Your link will be `https://<username>.github.io/<repo-name>/`.

## Project structure

```
index.html      app shell
css/style.css   styles (mobile-first)
js/data.js      fictional restaurants, rooms, deals
js/app.js       state, rendering, actions
docs/           validation plan and test script
```

## Known limitations

- State lives in the browser (`localStorage`); there is no backend, so other "students" and rooms are mock data.
- Savings shown are estimates from a simple delivery-fee split, not measured results.
- Not tested with real users yet. See `docs/validation-plan.md`.

## AI assistance disclosure

The code scaffold for this prototype was generated with Claude (Anthropic) from the feature specification, then reviewed by the author. Update this section with what *you* changed, tested and decided.

## License

MIT (see `LICENSE`). Replace the copyright holder with your name.
