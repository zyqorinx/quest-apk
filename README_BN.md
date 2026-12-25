# OLYMPUS QUEST — বাংলা নির্দেশিকা

১. `olympus-quest-complete.zip` ফাইলটি ফোনে ডাউনলোড করে আনজিপ করুন।
২. GitHub-এ নতুন Repository তৈরি করে ভেতরের সব ফাইল ও `.github` ফোল্ডার আপলোড করুন।
৩. `app/build.gradle.kts` ফাইলে `DISCORD_CLIENT_ID` এর জায়গায় আপনার Discord Application-এর Public Client ID বসান (Client Secret কখনোই বসাবেন না)।
৪. Discord Developer Portal-এ Redirect URI হিসেবে `olympusquest://oauth/callback` যোগ করুন।
৫. GitHub-এর **Actions** ট্যাবে গিয়ে **Build OLYMPUS QUEST Debug APK** চালান এবং **Artifacts** থেকে APK ডাউনলোড করুন।
