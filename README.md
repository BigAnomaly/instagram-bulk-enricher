[Instagram Bulk Enricher](https://apify.com/instaprism/instagram-bulk-enricher?fpr=data)

Transform a simple list of usernames into a rich database with emails, phones, follower counts, business categories, and more. Your leads, supercharged.

## No Login Required

**Your Instagram account stays safe.** This Actor:

- Does NOT require your Instagram login or cookies
- Uses our own infrastructure to fetch data
- Zero risk of account suspension for you
- Works with any public Instagram profile

Unlike browser extensions or tools that use your account, we handle all scraping server-side. Your credentials are never needed.

## Processing Time

This actor fetches complete profile data for each username, which takes longer than simple conversions:

| Volume | Processing Time |
| --- | --- |
| 100 usernames | 5-10 min |
| 1,000 usernames | 30-60 min |
| 10,000 usernames | 4-8 hours |

Results stream continuously - start using your enriched data while the rest processes.

## Why Bulk Enricher?

You already have a list of Instagram usernames. Now add the data that actually matters for outreach, analysis, and targeting:

- Contact info (emails, phones, websites)
- Audience size (followers, following)
- Account type (business, creator, personal)
- Category and niche
- Verification status

## Input

| Field | Type | Description |
| --- | --- | --- |
| `usernames` | array | Instagram usernames to enrich (required) |
| `extractEmails` | boolean | Extract email addresses (default: true) |
| `extractPhones` | boolean | Extract phone numbers (default: true) |

**Example input:**

```
{
    "usernames": ["nike", "adidas", "fitness_pro", "local_bakery"],
    "extractEmails": true,
    "extractPhones": true
}
```

## Output

Full profile data for each username:

```
{
    "position": 1,
    "userId": "13460080",
    "username": "nike",
    "fullName": "Nike",
    "biography": "Just Do It.",
    "email": "social@nike.com",
    "phone": "+1234567890",
    "website": "nike.com",
    "followers": 300000000,
    "following": 150,
    "postsCount": 1200,
    "isBusiness": true,
    "isVerified": true,
    "category": "Clothing Brand",
    "profilePicUrl": "https://..."
}
```

## Enrichment Fields

| Field | Description |
| --- | --- |
| `userId` | Permanent numeric ID |
| `username` | Current username |
| `fullName` | Display name |
| `biography` | Bio text |
| `email` | Public email (if available) |
| `phone` | Public phone (if available) |
| `website` | External URL |
| `followers` | Follower count |
| `following` | Following count |
| `postsCount` | Total posts |
| `isBusiness` | Business account flag |
| `isVerified` | Blue checkmark |
| `category` | Business category |

## Use Cases

| Your Source | What You Get |
| --- | --- |
| Spreadsheet of leads | Enriched contacts with emails for outreach |
| Competitor followers export | Qualified leads with follower counts |
| Event attendee list | Full profiles for personalized follow-ups |
| Influencer shortlist | Complete stats for campaign planning |
| CRM username field | Rich data to fill other fields |

## Tips for Best Results

1. **Start with clean usernames** - Remove @ symbols and spaces
2. **Process in batches** - For 10K+ usernames, run multiple jobs
3. **Stream results** - Enable dataset streaming to start working immediately

## Output Format

Export as JSON or CSV. CSV is perfect for importing directly into spreadsheets or CRMs.

## Integrations

Export your data to:

- **Google Sheets** - Direct integration, auto-sync results
- **Zapier / Make (Integromat)** - Trigger workflows when scrape completes
- **Webhooks** - Get real-time notifications
- **API** - Programmatic access via Apify API
- **Download** - JSON / CSV / Excel files

## Support

Telegram: @taskforceorange

## Need Custom Solutions?

Looking for **custom scraping**, **higher limits**, or **dedicated infrastructure**?

📩 **Contact us:**

- **Telegram:** [@taskforceorange](https://t.me/taskforceorange)
- **Website:** [social-swarm.com](https://social-swarm.com)

We offer:

- Custom actor development
- Enterprise-grade scraping solutions
- Dedicated proxy infrastructure
- White-label integrations
- Priority support

---

*Built with ❤️ by the InstaPrism team*