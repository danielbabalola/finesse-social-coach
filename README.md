# Finesse · AI conversation coach for iOS

I built Finesse for the moment when you know what you want to say but you're unsure how it'll come across.

[View on the App Store](https://apps.apple.com/us/app/finesse-social-coach/id6759268100) · [Engineering decisions](#engineering-decisions) · [Support](https://social-gym-web.vercel.app/support/) · [Privacy](https://social-gym-web.vercel.app/privacy/) · [Terms](https://social-gym-web.vercel.app/terms/)

<p align="center">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/90/65/4a/90654a04-6080-86f7-6ef0-82d5f38ac32b/02-know-what-to-say.png/600x1300bb-60.jpg" alt="Finesse App Store screenshot showing help with what to say" width="30%">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/d5/58/0f/d5580f13-a4ad-0cec-aaf5-82b6aed0edae/03-improve-how-you-sound.png/600x1300bb-60.jpg" alt="Finesse App Store screenshot showing feedback on voice delivery" width="30%">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource221/v4/91/2b/89/912b890e-bd7a-2cd5-e3de-9206ea3162c9/04-build-real-social-skills.png/600x1300bb-60.jpg" alt="Finesse App Store screenshot showing practice and lessons" width="30%">
</p>

## A conversation you can practice

Imagine a teammate asks you to take on another deadline. You want to help, but your week is already full. You could try “I can review it on Friday, but I can’t take the whole thing on this week.” Finesse lets you adjust the tone of your draft or practice saying it out loud and get feedback on your delivery.

## Engineering decisions

I built the mobile app in **React Native, Expo and TypeScript**, and the backend in **Python with FastAPI**. I took it through TestFlight and published it for [iPhone and iPad](https://apps.apple.com/us/app/finesse-social-coach/id6759268100).

The mobile app handles practice sessions, recording and progress. The backend handles conversation analysis, voice feedback and content checks. Supabase handles sign-in, and RevenueCat manages subscriptions.

### What happens if the connection drops?

Imagine finishing an exercise just as your train enters a tunnel. The app should remember the answer without telling you it's correct before it can check.

- The app keeps a local copy of previously loaded lessons and queues completed exercises when it can't reach the server.
- During sync, the app keeps the latest queued submission for each exercise and retries temporary failures.
- Answers that need grading stay pending. After syncing, the app refreshes progress from the server.

This offline behavior covers lesson practice. A new AI analysis still requires a connection.

### How do you tell a difficult conversation from a harmful request?

Someone asking how to say no to a loan request needs different help from someone asking how to pressure a friend into lending money. The word “money” alone tells you very little about intent.

I paired text checks with a moderation service. I wrote **61 automated test cases** to check both harmful requests and ordinary conversations that should go through.

| What the tests cover | Cases |
| --- | ---: |
| Variations in how the same text is written | 11 |
| Harmful patterns and harmless requests | 35 |
| Responses and errors from the moderation service | 5 |
| How the checks work together on user input | 10 |

These counts describe the test suite. Measuring accuracy on real conversations would require a separate evaluation.

### Where does a slow reply come from?

An average can hide the experience of someone who waits unusually long. I track the median response time for each backend operation alongside the 95th and 99th percentiles. If the 95th percentile rises while the median stays flat, I know to investigate the slower requests. I also track errors and AI costs so I can compare speed, reliability and cost when changing a feature.

---

[App Store and screenshots](https://apps.apple.com/us/app/finesse-social-coach/id6759268100) · [More of my work](https://github.com/danielbabalola)

The app and server source code are private.
