# Google Search Console 配置

本工具为协议工具，通过 `auth.provider=google-ads` **沿用 Google Ads 共用 ADC**。

1. 完成 **Google Ads** 授权。  
2. 在 [Search Console](https://search.google.com/search-console) 用同一账号验证站点。  
3. 本工具配置 → **一键就绪（沿用 Ads）**（自动启用 Search Console API）。  
4. 若提示 scope 不足 → **补授权** → 完成后再试。  
5. 启用工具后调用 `gsc_sites` 验证。
