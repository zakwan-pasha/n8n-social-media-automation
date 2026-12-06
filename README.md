# Social Media Automation (n8n)

Automated workflows that prepare and publish video-based content to social media platforms.

## What it does
- Prepares video-based content for publishing
- Publishes content automatically through platform integrations
- Runs on a self-hosted n8n instance

## Tech stack
- n8n (workflow automation)
- VPS hosting
- Cloudflare (DNS, HTTPS)
- Social platform API integrations

## Setup overview
1. Deploy n8n on a VPS.
2. Point a domain to the VPS using Cloudflare DNS and enable HTTPS.
3. Import the workflow JSON into n8n.
4. Add your own credentials for each connected platform.

## Notes
- Credentials are not included. Add your own API keys in n8n.
