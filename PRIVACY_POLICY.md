# Privacy Policy — NachGerms

**Last updated:** July 2026

NachGerms ("the extension") is a browser extension for Chrome, Edge, and Brave that customizes the visual interface of Germs.io (borders, background, cell background) and adds an optional custom skin panel. This policy explains what data the extension collects, how it's used, and how it's stored.

## 1. Data stored locally on your device

The following settings are stored using the browser's `chrome.storage.local` API and never leave your device unless you explicitly use the skin panel features described in section 2:

- UI color and background color preferences
- Cell background preference
- Menu zoom level
- Custom photo URL (if you set one in the money-square panel)

This data is not transmitted to any server and is deleted if you uninstall the extension.

## 2. Data processed via the optional Skin Panel (requires login)

If you choose to log in (via Discord or Google OAuth) to use the skin panel, the extension connects to a Supabase backend to provide the following features:

- **Account identification:** your Supabase user ID, and the username/avatar returned by the OAuth provider you choose.
- **Uploaded skins:** the skin name, image URL, and tags you submit.
- **Interactions:** likes, favorites, and reports you make on skins (linked to your user ID).
- **Saved nicknames:** custom nicknames you save for quick access in-game (max 5, per Row Level Security rules).

All of this data is protected by Row Level Security (RLS) on the backend: you can only read your own private data, and can only insert, update, or delete rows tied to your own account. Other users can see publicly-visible content you choose to publish (uploaded skins, like/favorite counts), but not your account identifiers.

We do not sell or share this data with third parties. We do not use it for advertising or tracking.

## 3. What we do NOT collect

- We do not collect browsing history outside of germs.io.
- We do not collect payment information.
- We do not use analytics or third-party tracking scripts.

## 4. Third-party services

- **Supabase** (database and authentication provider) — see [Supabase's Privacy Policy](https://supabase.com/privacy).
- **Discord / Google OAuth** (if you choose to log in) — governed by their respective privacy policies.
- **Imgur** (if you paste an image URL) — images are only referenced by URL, not uploaded by us.

## 5. Data deletion

You can delete your uploaded skins, saved nicknames, likes, and favorites at any time from within the extension. To request full account data deletion, contact us via the GitHub repository issues page.

## 6. Changes to this policy

We may update this policy as the extension evolves. Changes will be reflected in this document with an updated "Last updated" date.

## 7. Contact

For questions about this policy, open an issue on the project's GitHub repository.
