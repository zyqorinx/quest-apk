# OLYMPUS QUEST — Real Discord Quest Companion

Complete Jetpack Compose Android project using official Discord OAuth2 Authorization Code + PKCE, `GET /users/@me`, `EncryptedSharedPreferences`, `WorkManager`, and GitHub Actions (`assembleDebug`).

## Official Discord API Reality
- **User Identity (`GET /users/@me`)**: Officially supported via OAuth2 PKCE (`identify` scope).
- **Quest List & Automated Quest Completion**: Discord does **not** expose a public third-party REST or Gateway API for fetching user Quests or submitting Quest completion. When `AUTHORIZED_QUEST_BACKEND_URL` is blank, the app explicitly surfaces the official Discord Quests portal (`https://discord.com/discovery/quests`) instead of faking Quest data.
