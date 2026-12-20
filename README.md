# Hi, I'm Donald Parchment

I'm a software engineer who builds Python backends and real-time apps, with a focus on
accessibility.

## [Accessible Places API](https://github.com/retron3wg3n-bot/accessible-places-api)

A REST API for finding places and reporting their accessibility features, such as step-free
entrances and working elevators. **[Try it live](https://accessible-places-api.fly.dev)**

- **Built with:** FastAPI, PostgreSQL, SQLAlchemy and Docker, running on Fly.io
- **Secure:** Argon2 password hashing, expiring login tokens, ownership checks and rate limits
- **Fast:** searching 200,000 made-up places by city took about 2 ms, using database indexes
- **Tested:** more than 200 automated tests run on every pull request

I built it with Claude as an AI coding assistant. The
[pull requests](https://github.com/retron3wg3n-bot/accessible-places-api/pulls?q=is%3Apr+is%3Amerged)
explain each decision and its trade-offs.

## [Frigate Voice](https://github.com/retron3wg3n-bot/frigate-voice)

A voice assistant for people who are blind or have low vision. It watches a room through a camera
and says what's there, where it is, and what's in the way, without sending anything to the cloud.

[![Frigate Voice demo](https://raw.githubusercontent.com/retron3wg3n-bot/frigate-voice/master/docs/images/demo.gif)](https://github.com/retron3wg3n-bot/frigate-voice)

- **Fast:** in live tests, all 99 spoken warnings started within 1.5 seconds of the camera frame
- **Light:** 14–28% average CPU on one laptop, with detection on a Google Coral
- **Tested:** automated tests run on every push
- **Documented:** the [design document](https://github.com/retron3wg3n-bot/frigate-voice/blob/master/docs/DESIGN.md)
  covers the decisions, the rewrite that made it work, and what still needs fixing

It began as a two-person capstone. I designed and wrote the application; it's built on the
open-source [Frigate NVR](https://github.com/blakeblackshear/frigate).

## What I work with

**Languages and testing:** Python, SQL, Bash, pytest, GitHub Actions<br>
**Backend:** FastAPI, PostgreSQL, SQLAlchemy, Alembic<br>
**Systems:** Linux (Debian), Docker, MQTT, HTTP APIs, RTSP cameras<br>
**Applied AI:** object detection on Edge TPU, offline speech recognition, text-to-speech

## Next

Testing Frigate Voice with people who are blind or have low vision, and making it small enough to carry.

## Availability

Open to remote backend and software engineering roles.
