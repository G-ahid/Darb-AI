# DarbAI
thats  bull shit
An AI chatbot that hotels and riads in Morocco can put on their own website to answer guest questions instantly — check-in times, amenities, directions, local recommendations — without a human answering the same messages all day.

Each hotel gets a chatbot branded as their own, running on a shared backend. Guests get instant answers, hotel staff get their time back.

**This repo is a public overview. The backend source is private.**

## Live

- Live demo: [demo.darbai.org](https://demo.darbai.org)
- Info page: [darbai.org](https://darbai.org)

## How it works, at a high level

- Each hotel's chatbot is isolated from the others — its own settings, its own usage limits, its own data.
- Responses stream in real time rather than appearing all at once.
- The system prompt for each hotel is built from a structured profile of that hotel (amenities, policies, local info), so answers stay grounded in facts specific to that property instead of generic guesses.

## Stack

Go, PostgreSQL, vanilla JavaScript, deployed on Railway.

## Status

Built and working. The current bottleneck isn't the product — it's getting hotel owners to try it. If you run a hotel or riad in Morocco, or know someone who does, reach out.

## Contact

See [darbai.org](https://darbai.org) for contact details.
