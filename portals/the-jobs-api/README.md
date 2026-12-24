# The Jobs API

[The Jobs API](https://thejobsapi.com) collects jobs from employer career sites and hiring systems. Dossier uses the [job search API](https://thejobsapi.com/docs/jobs) to fetch up to 20 postings per page, including full descriptions, original links and pay when the employer provides it.

To try the data without a key, use the [free US sample portal](../the-jobs-api-sample/) instead. Enable only one of the two portals to avoid duplicate results.

- **Terms:** [Terms of service](https://thejobsapi.com/terms). Keep the link to the original posting.
- **Countries:** AU, CA, DE, GB, US
- **Kinds of work:** any
- **Access:** Official API
- **Key:** [Sign up](https://thejobsapi.com/sign-up) and create a key on the [API keys page](https://thejobsapi.com/dashboard/keys). Enter it in Dossier's API key field. The [14-day trial](https://thejobsapi.com/pricing) includes 10,000 jobs and 10,000 requests without a card. Continued use requires a paid plan.
- **Credit:** Dossier shows “Jobs by The Jobs API” with a link to [thejobsapi.com](https://thejobsapi.com). The terms do not require attribution.

In **Where**, enter a city and region such as `Austin, TX`. There is no distance filter. **Posted within** uses the date The Jobs API first saw a posting. The three-day option requests a week, the closest available window that includes all three days.

Test connection, Search and Show more each use one request. Every returned job counts toward the [plan limits](https://thejobsapi.com/docs/errors).
