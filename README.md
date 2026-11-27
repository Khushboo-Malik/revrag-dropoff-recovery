# Drop-off Recovery Planner (unofficial concept for RevRag)

A concept by Khushboo Malik. For each user who dropped out of an in-app loan journey, picks call / WhatsApp / wait, the time (inside a 09:00-21:00 calling window, max 2 attempts a day, voice consent respected) and a step-specific opening line in the user's language. Each plan row carries an idempotency key (user + step + day) so a retried job never contacts the same person twice.

Plain HTML + JS, sample users only. Live: https://khushboo-malik.github.io/revrag-dropoff-recovery/

Not affiliated with RevRag.
