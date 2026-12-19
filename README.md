# Kyberscorpion — All-In-One Digital Services

**Version 2.0 development build** — premium dark navy, electric-blue and gold technology ecosystem.

## Run locally in Kali / WSL

```bash
cd ~/Projects/kyberscorpion-mvp/kyberscorpion
python3 -m http.server 8000
```

Open `http://localhost:8000` in your browser. Stop the server with `Ctrl+C`.

## Workspaces

- Overview — animated welcome and global service landing page.
- IT Services — custom website/software work, cybersecurity analysis, authorised penetration testing, port scanning, AI automation, data entry/spreadsheets, graphic design and computer support.
- Skills & Gigs — register any skill, publish gigs and discover talent.
- Professional Network — professional profiles and community feed preview.
- AI Work Centre — assistant interface and focused work entry points.
- Financial Audit — PDF statement intake interface with payment-gated workflow explanation.
- Micro-Tools — searchable tool catalogue with required input guidance.
- Training Academy — technology-only learning pathways and Group of Genius concept.
- Community — discussions, showcases and announcements.

All workspace links navigate to their matching page sections.

## Browser-functional utilities in this build

- CSV Duplicate Remover — parses CSV rows, removes duplicate rows and downloads a cleaned CSV locally.
- Split-Bill Calculator — calculates equal shares.
- Tax/VAT Column Calculator — calculates a tax amount and gross total for a supplied rate.
- Image Resizer — resizes an image locally in the browser and downloads the PNG.
- Phone/Email Formatter — trims CSV fields and lowercases email values.

Other micro-tools collect the task-specific requirements and route an enquiry to the company WhatsApp number. They are not falsely labelled as automated processing until their processing services are connected.

## Business details

- Business: Kyberscorpion — All-In-One Digital Services
- Global service coverage; request country/location matching is a production integration.
- Registered business location: Imperial House, 15 Kingsway, London WC2B 6UN, United Kingdom.
- WhatsApp: https://wa.me/447345065788
- Flight, hotel and food booking are excluded from this technology-focused build.

## Critical production work still required

This is a front-end development build, not yet a live payment, financial-audit, identity-verification or marketplace platform. Do not advertise those workflows as operational until a secure backend and integrations have been deployed and tested.

1. **Admin portal:** the seven-click logo gesture opens the restricted entry notice. Authentication must be implemented server-side with a password hash, MFA, rate limiting, secure sessions and audit logs. Never put the supplied admin password in HTML, JavaScript, a ZIP or a public repository. Because it was shared in chat, rotate it before production use.
2. **Payments and payout:** configure up to five receiving accounts in a protected admin database. Use Paystack/Flutterwave or another regulated payment processor where available. A screenshot or WhatsApp message is not proof of settlement. Verify payment server-side before issuing a single-use, expiring, order-bound access code. Do not rely on IP address alone; mobile IPs change and can be shared. Marketplace escrow and worker payouts require a compliant provider.
3. **Financial statement audit:** statements are highly sensitive. Add encrypted private storage, strict staff permissions, consent, malware scanning, PDF extraction/OCR, transaction categorisation, human review, deletion/retention controls and secure report delivery. Do not send statements to WhatsApp. This service is financial analysis support, not a statutory audit or regulated financial advice.
4. **KYC:** connect a reputable identity-verification provider for country-specific ID checks. Obtain explicit consent and comply with privacy/data-protection rules. Do not store raw identity documents in browser storage or WhatsApp.
5. **Micro-tools:** add backend workers/queues and real processing for transcription, translation, spreadsheet processing, monitoring, reminders, document generation and other server-dependent tools. Add tests, upload limits, virus scanning and downloadable outputs.
6. **AI assistant:** connect a model API through the backend only. Keep API keys out of frontend code. Add usage limits, abuse controls, privacy settings and WhatsApp human escalation.
7. **Profiles, gigs, media and ads:** add user accounts, moderation, secure media storage, upload validation, admin publishing and up to ten sponsored placements. Persist likes and comments in the database.
8. **Geolocation:** ask for permission, reverse-geocode only after consent, offer manual country selection, and localise available services without silently collecting location.
9. **JAMB / WAEC / NECO:** provide registration/checking only through authorised official or accredited integrations. Never collect candidates' exam passwords or impersonate official portals.
10. **Deployment:** use a persistent host with a custom domain, HTTPS, backups, monitoring and a production database. A free static host can preview this front end but cannot run the secure workflows above by itself.

## Suggested production stack

- Frontend: Next.js + TypeScript.
- Backend: FastAPI or Next.js server routes.
- Database: PostgreSQL.
- Authentication: secure server sessions; MFA for admins.
- Payments: Paystack / Flutterwave plus a compliant marketplace payout solution.
- Private file storage: encrypted S3-compatible storage and short-lived signed URLs.
- Background processing: job queue for audio, video, PDF and spreadsheet work.
- AI: server-side model gateway.
- Messaging: WhatsApp Business Platform.
