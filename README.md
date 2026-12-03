# Jirav for ChatGPT

Lets ChatGPT work in the Jirav app (app.jirav.com) in the ChatGPT desktop app's built-in browser, using your own
signed-in session.

## What it does

- **Finds things directly.** Companies, dashboards, report packages and pages, plans, custom tables and drivers are
  looked up by name. ChatGPT doesn't click through menus.
- **Reads numbers accurately.** Values come from the page's own data, including collapsed rows and months scrolled
  out of view, with actual vs forecast, departments and data sources labelled.
- **Edits safely.** ChatGPT types plan and custom-table values and adds or edits drivers. It always says exactly
  what will change, asks first, refuses locked plans, and re-checks the result.

## Install

Step-by-step guide with videos: **[jirav-inc.github.io/chatgpt](https://jirav-inc.github.io/chatgpt/)**. In short, in
the **ChatGPT desktop app**:

**In a ChatGPT workspace (Business or Enterprise)**

1. A workspace admin adds Jirav once: in the workspace settings, **Marketplaces** → **Add** → **Import marketplace**,
   Source `https://github.com/Jirav-Inc/jirav-chatgpt-plugin`, then **Continue**. Under **Plugins** → **Jirav**, the
   installation policy decides who gets it: **Available** (each member installs it) or **Installed**.
2. Each member opens **Plugins** → the **Jirav** tab → **jirav** → **Install plugin**.
   Installed Jirav on your own before? **Plugins** → **Personal** → its **⋯** → **Uninstall**, so only the
   workspace's copy is left.

**On your own (personal account):** **Plugins** → **Add** → **Add a marketplace**, Source
`Jirav-Inc/jirav-chatgpt-plugin`, **Add marketplace**; then click **+** next to **jirav** under **Personal**.

## First use

- Use a **Work** chat: that's where Jirav works.
- In ChatGPT, open **Settings › Browser** and, at the bottom under **Developer mode**, turn on **Enable full CDP
  access** (ChatGPT marks it *Elevated risk*), then start a new chat. The plugin needs it to read Jirav's pages
  accurately.
- The first time ChatGPT works in Jirav, it asks to allow developer tools access on Jirav's pages (app.jirav.com,
  and signin.jirav.com while you sign in): allow it, or the plugin can't read Jirav.
- When ChatGPT asks, sign in to Jirav yourself in ChatGPT's browser (again after ChatGPT restarts).

## Updates

- **Workspace:** the workspace syncs Jirav from GitHub every day (an admin can press **Sync now** under Marketplaces),
  and members' apps pick it up within minutes.
- **On your own:** ChatGPT fetches the new version the next time the app starts.

## Try it

Start a new Work chat and ask, for example: "In Jirav, what's forecast OpEx for next quarter?"

## Support

[help.jirav.com](https://help.jirav.com/support-portal) · [Privacy policy](https://www.jirav.com/privacy-policy)
