# Privacy Policy — GermsNach

**Last updated:** July 2026

GermsNach is a single browser extension for Germs.io with two features:

- **Visual customization** — lets you change the game's UI colors (borders, text, background, cell background) and, optionally, upload and share custom skins via login.
- **High Scores** — displays a personal high-score leaderboard for the Virus Feed and Self Feed game modes, directly in the game UI.

This document explains what data each feature collects, how it's used, and how it's stored.

---

## 1. Data stored locally on your device

The extension uses the browser's `chrome.storage.local` API for two purposes:

- **Visual preferences:** UI color, background color, cell background style, and menu zoom level. Never transmitted anywhere.
- **High Scores backup:** a local copy of your own best scores, used only as a fallback if the remote server is temporarily unreachable.

Both are stored only on your device and are deleted if you uninstall the extension.

## 2. Data processed via the optional Skin Panel (requires login)

If you choose to log in (via Discord or Google OAuth) to use the skin panel, the extension connects to a Supabase backend to provide the following features:

- **Account identification:** your Supabase user ID, and the username/avatar returned by the OAuth provider you choose.
- **Uploaded skins:** the skin name, image URL, and tags you submit.
- **Interactions:** likes, favorites, and reports you make on skins (linked to your user ID).
- **Saved nicknames:** custom nicknames you save for quick access in-game (max 5, per Row Level Security rules).

All of this data is protected by Row Level Security (RLS) on the backend: you can only read your own private data, and can only insert, update, or delete rows tied to your own account. Other users can see publicly-visible content you choose to publish (uploaded skins, like/favorite counts), but not your account identifiers.

We do not sell or share this data with third parties. We do not use it for advertising or tracking.

## 3. High Scores — Data collected

This feature does **not** require login and does **not** use Google or Discord OAuth sign-in — it never requests access to your email or any Google account data.

While you play Germs.io in **Virus Feed** or **Self Feed** mode, the extension reads the following information that is already visible on the game page:

- **Nickname:** the name you type into the game's own nickname field before playing. Used only as a display label on the leaderboard.
- **Game-provided identifier:** a short ID extracted from the public avatar image URL the game itself displays for your account. This is used only to prevent the same account from appearing twice on the leaderboard under different nicknames — it is not linked to your email, password, or any other Google account data, and no Google sign-in is performed by this feature.
- **Best mass (score) and time survived:** your highest recorded mass and how long you stayed alive, per game mode.

When you beat your own previous best in a supported mode, this information is sent to our Supabase backend and stored in a dedicated table. Submissions are only accepted through a restricted, rate-limited server-side function, which also rejects any submission that does not improve on your previous best for that mode. Direct write access to the underlying table is disabled — only this function can write to it.

**Data visibility:** the leaderboard is public — your nickname, best mass, and time survived for each mode are visible to anyone using the extension, similar to the game's own native rankings. We do not sell this data, share it with advertisers, or use it for tracking.

## 4. What we do NOT collect

- We do not collect browsing history outside of germs.io.
- We do not collect payment information.
- We do not use analytics or third-party tracking scripts.
- The extension does not collect your email address or require a Google/Discord account, except for the optional Skin Panel login described in Section 2.

## 5. Third-party services

- **Supabase** (database and, for the Skin Panel only, authentication provider) — see [Supabase's Privacy Policy](https://supabase.com/privacy).
- **Discord / Google OAuth** (Skin Panel login only) — governed by their respective privacy policies.
- **Imgur** (if you paste an image URL in the Skin Panel) — images are only referenced by URL, not uploaded by us.

## 6. Data deletion

- **Skin Panel data:** you can delete your uploaded skins, saved nicknames, likes, and favorites at any time from within the extension.
- **High Scores data:** to request removal of your leaderboard entry, contact us via the GitHub repository issues page with the game-provided identifier or nickname associated with the score.

To request full account data deletion, contact us via the GitHub repository issues page.

## 7. Changes to this policy

We may update this policy as the extension evolves. Changes will be reflected in this document with an updated "Last updated" date.

## 8. Contact

For questions about this policy, open an issue on the project's GitHub repository.
