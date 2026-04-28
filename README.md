# Automation Templates

Production-ready n8n workflow templates by [Osman Iskander](https://github.com/iskandory).

## Templates

| Name | Type | File |
|------|------|------|
| Invoice Agent | n8n | [`templates/invoice-agent.json`](templates/invoice-agent.json) |
| UGC Ads — Veo & Sora | n8n | [`templates/ugc-ads-veo-sora.json`](templates/ugc-ads-veo-sora.json) |

## Usage

1. Click any template above
2. Click the **Raw** button on GitHub, then save the file
3. In n8n: **Workflows → Import from File** → select the downloaded `.json`
4. Replace `YOUR_CREDENTIAL_ID`, `YOUR_SHEET_ID`, etc. with your own values
5. Activate the workflow

## Note on Sanitization

All credential references, webhook IDs, and resource IDs (Google Sheets, Drive, etc.) have been replaced with placeholders like `YOUR_SHEET_ID`. You'll need to wire up your own credentials and resources after import.

## License

MIT — use, modify, and ship freely.
