# cizhenyu_seogeo_gsc

Google Search Console MCP for 磁帧鱼 Deploy（协议工具，`id: gsc`）。

鉴权：Deploy `auth.provider=google-ads` → 共用 `ads_adc.json`。  
**不再使用**独立 GSC 向导。

## Secrets

Deploy 注入：

- `GOOGLE_APPLICATION_CREDENTIALS` → `credentials/google/ads_adc.json`
- `CIZHENYU_AUTH_DIR`

## Run

```bash
python server.py
```
