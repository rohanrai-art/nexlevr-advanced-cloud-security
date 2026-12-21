# Nexlevr Cloud Security Internship — Advanced Track

## Quest 1: Hosting Plan for a Startup (LocalCart)
**Mock Startup:** *LocalCart* — B2C web app for local grocery/store ordering (~5,000 MAU, ~20 GB media storage, 10–15 team email inboxes).

### Options Comparison
| Component | Option A: Budget / Serverless | Option B: Balanced PaaS |
|---|---|---|
| Marketing Website | Cloudflare Pages / GitHub Pages ($0) | Vercel Pro ($20/mo) |
| Web App / API | Render Free / Railway Hobby ($5/mo) | DigitalOcean App Platform ($12–$24/mo) |
| Database (PostgreSQL) | Supabase Free / Neon ($0–$19/mo) | Managed PostgreSQL ($15/mo) |
| File Storage (20–50 GB) | Cloudflare R2 ($0–$1/mo, zero egress) | AWS S3 + CloudFront ($5–$10/mo) |
| Custom Email (10 users) | Zoho Mail Lite ($10/mo) | Google Workspace ($60–$72/mo) |

### Monthly Cost Breakdown
| Component | Recommended (Hybrid) | AWS Equivalent |
|---|---|---|
| Website & CDN | Cloudflare Pages ($0) | S3 + CloudFront ($5) |
| App / API Server | Railway Hobby ($5–$10) | ECS Fargate ($35) |
| Database (Postgres) | Supabase Pro ($25) | RDS db.t3.micro ($20) |
| File Storage | Cloudflare R2 ($1) | S3 + Egress ($8) |
| Business Email (10x) | Zoho Mail Lite ($10) | Google Workspace ($60) |
| Domain & DNS | Cloudflare Registrar ($1/mo) | Route 53 ($2/mo) |
| **Total / Month** | **$42 – $47 / mo** | **$130 / mo** |

### Security & Operational Risks
- **Vendor Lock-in:** Mitigate with standard PostgreSQL and Dockerized backend API.
- **Unexpected Egress Bills:** Mitigate with Cloudflare R2 (zero egress fees) and Cloudflare WAF/CDN.
- **Data Loss / Downtime:** Mitigate with daily automated pg_dump backups to an isolated R2 bucket.
- **Credential Leaks & Email Spoofing:** Enforce SPF, DKIM, DMARC records and store secrets in GitHub/platform secrets.

### Recommendation
Deploy the **Hybrid Serverless Stack ($42–$47/mo)**: Cloudflare Pages + Railway + Supabase Pro + Cloudflare R2 + Zoho Mail Lite. Saves ~65% over AWS while remaining maintainable by a small engineering team.

## Quest 2: Automatic Deploys and Backups
Implemented via GitHub Actions workflows in `.github/workflows/`:
- `deploy.yml`: Automated test/build and safe main-branch deployment pipeline.
- `backup.yml`: Scheduled daily PostgreSQL backup with 30-day artifact retention.
