<p align="center">
  <a href="https://wordpress.org/plugins/kaicalls-ai-intake/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KaiCalls/kaicalls-wordpress/main/assets/hero-dark.webp">
      <img src="https://raw.githubusercontent.com/KaiCalls/kaicalls-wordpress/main/assets/hero-light.webp" alt="KaiCalls. Send website leads to Kai. Visitors fill in a form. Kai can follow up by text, email or phone." width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://wordpress.org/plugins/kaicalls-ai-intake/"><img src="https://img.shields.io/wordpress/plugin/v/kaicalls-ai-intake?style=flat-square&color=2563EB&label=wordpress.org" alt="WordPress.org version"></a>
  <img src="https://img.shields.io/badge/WordPress-5.8%2B-111827?style=flat-square" alt="WordPress 5.8 or newer">
  <img src="https://img.shields.io/badge/license-GPL--2.0--or--later-111827?style=flat-square" alt="GPL 2.0 or later">
</p>

The official KaiCalls plugin for WordPress. It adds a lead form to your site. Each lead goes straight to KaiCalls, and Kai can follow up by text, email or phone, the way you've set him up.

## Install

1. In WordPress, go to **Plugins**, then **Add New Plugin**.
2. Search for **KaiCalls AI Intake**. Install and activate it.
3. Open **Settings**, then **AI Intake**. Paste your Public Key and Secret Key from the WordPress page in your KaiCalls dashboard.
4. Click **Save & Test Connection**.
5. Add `[kaicalls_ai_intake_form]` to any page.

Send yourself a test lead. It should show up in KaiCalls and in the **Recent AI Intake Leads** box on your WordPress dashboard.

Rather upload a file? [Download the latest version](https://downloads.wordpress.org/plugin/kaicalls-ai-intake.zip).

## Already have a form?

Keep it. Have it post to KaiCalls from your server:

```bash
curl -X POST https://www.kaicalls.com/api/v1/wordpress/intake \
  -H "Authorization: Bearer $WP_PUBLIC_KEY:$WP_SECRET_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","phone":"+15125551234","message":"Need a quote"}'
```

Never put the Secret Key in a page or in browser code.

## What gets sent

Nothing until you add your keys. After that, only to KaiCalls:

| When | What |
|---|---|
| You test your keys | The two keys |
| A visitor sends the form | Name, email, phone if given, and message |
| The dashboard box loads | The keys, to look up recent leads |
| Any page loads, from version 1.1.0 | A KaiCalls script runs. It sends visit details, and other forms on the page that include an email or phone |

## In this repo

The plugin is in [`kaicalls-ai-intake/`](kaicalls-ai-intake). Release notes for WordPress.org are in [SUBMISSION.md](SUBMISSION.md).

Building something custom? Use the [JavaScript](https://github.com/KaiCalls/kaicalls-js) or [Python](https://github.com/KaiCalls/kaicalls-python) SDK. Connecting an AI assistant? Use [kaicalls-mcp](https://github.com/KaiCalls/kaicalls-mcp).

Questions? Email [support@kaicalls.com](mailto:support@kaicalls.com). [Privacy](https://www.kaicalls.com/privacy-policy) · [Terms](https://www.kaicalls.com/terms-of-service)
