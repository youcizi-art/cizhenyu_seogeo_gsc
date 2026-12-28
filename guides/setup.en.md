# Google Search Console setup

Protocol tool. Reuses the **Google Ads shared ADC** via `auth.provider=google-ads`.

1. Finish **Google Ads** authorization.  
2. Verify the site in [Search Console](https://search.google.com/search-console) with the same account.  
3. This tool → Configure → **One-click ready (reuse Ads)** (enables Search Console API).  
4. If scopes are insufficient → **Re-authorize**, then retry.  
5. Enable the tool and call `gsc_sites`.
