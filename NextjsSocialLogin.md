Of course! You've hit the exact pain point that many developers face with Facebook Login. The redirect URI issue is the most common hurdle. Let's break it down.

You are absolutely right; Facebook's app configuration can be tricky, and their developer interface changes often, making some video tutorials outdated.

### The #1 Problem: Redirect URI Whitelisting

The error means that the URL you are being redirected back to (e.g., `https://yourapp.com/api/auth/callback/facebook`) is **not explicitly listed** in your Facebook App's settings. Facebook will *only* redirect to pre-approved URLs for security reasons.

---

### Step-by-Step: Fixing Your Facebook App Configuration

Here’s exactly what you need to do:

#### 1. Get Your Exact Redirect URI
Your NextAuth callback URL for Facebook is always:
`[your-base-url]/api/auth/callback/facebook`

*   **In Development:** `http://localhost:3000/api/auth/callback/facebook`
*   **In Production:** `https://yourproductiondomain.com/api/auth/callback/facebook`

#### 2. Whitelist it in Facebook Developer Portal

1.  Go to [Facebook Developers](https://developers.facebook.com/) -> your app.
2.  In the left sidebar, go to **Products -> Facebook Login -> Settings**.
3.  **This is the most important step:** Find the field called **"Valid OAuth Redirect URIs"**.
4.  **Add both your development and production URLs** to this list, one per line:
    ```
    http://localhost:3000/api/auth/callback/facebook
    https://yourproductiondomain.com/api/auth/callback/facebook
    ```
5.  **Click "Save Changes"** at the bottom of the page.

#### 3. Ensure Your App is Public (Even in Dev Mode)

Even if your app is in "Development Mode," you need to explicitly add **Test Users** or make the app public to test logins from non-admin accounts.

1.  In the left sidebar, go to **Roles -> Test Users**.
2.  Click "Create Test User". You can create several.
3.  **Alternatively,** if you want to let anyone with a Facebook account log in (e.g., to test on a live production site), you have to make the app public:
    *   Go to **App Review -> Permissions and Features**.
    *   You will see a list of items like `email`, `public_profile`. Make sure they are all ** approved** (green checkmark).
    *   At the top of the page, there is a toggle to make the app **"Live"**. Switch it on. This makes it public.



---

### How to Know if Your Facebook App is Working

1.  **The Smoke Test:** Try to sign in on your site. If you get past the Facebook consent screen and are redirected back to your app without a URL bounce error, it's working!
2.  **Check the Network Tab:** Open your browser's Developer Tools (F12) and go to the "Network" tab. Attempt to sign in. You should see a successful `POST` request to `/api/auth/callback/facebook` with a status code of `200` or `302` (redirect).
3.  **Check NextAuth Logs:** Check your terminal (for dev) or your hosting platform's logs. NextAuth/Auth.js will often log descriptive errors here if something fails after the callback, like a missing email scope.

---

### Current Video Tutorials (As of Late 2023/Early 2024)

YouTube tutorials can be helpful for visual learners, but remember the UI might change. Search for these specific titles, as they are more likely to be recent:

*   **Search Query:** `"NextAuth.js v4 Facebook"` or `"Next.js 14 Auth.js Facebook provider"`
*   **Good Channels to Check:** They often have up-to-date content:
    *   The official [Next.js YouTube channel](https://www.youtube.com/c/Nextjs)
    *   [Lee Robinson](https://www.youtube.com/c/LeeRobinson) (Vercel CEO, very authoritative)
    *   [Josh tried coding](https://www.youtube.com/c/Joshtriedcoding)
    *   [Code with Antonio](https://www.youtube.com/c/CodewithAntonio)

---

### Recommendation: Try Discord Instead (Easier)

If Facebook continues to be a headache, **Discord** is famously one of the easiest providers to set up and is perfect for developer-centric communities or apps.

1.  **Create an Application:** Go to [Discord Developer Portal](https://discord.com/developers/applications)
2.  Go to your application -> **OAuth2 -> General**.
3.  **Copy the Client ID** and **click "Reset Secret"** to get a Client Secret.
4.  **Add Redirect:** In the same OAuth2 tab, add your redirect URI: `https://yourdomain.com/api/auth/callback/discord`
5.  **That's it.** The configuration is much simpler and more developer-friendly.

```javascript
// pages/api/auth/[...nextauth].js
import DiscordProvider from "next-auth/providers/discord";

export default NextAuth({
  providers: [
    DiscordProvider({
      clientId: process.env.DISCORD_CLIENT_ID,
      clientSecret: process.env.DISCORD_CLIENT_SECRET,
    }),
  ],
});
```

**Summary:** Double-check your **"Valid OAuth Redirect URIs"** in the Facebook Login settings. This fixes 95% of the issues. If it's still frustrating, switch to Discord for a much smoother setup experience.
