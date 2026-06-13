[Dice Com Jobs Scraper](https://apify.com/lexis-solutions/dice-com-jobs-scraper?fpr=data)

## What does Dice.com US Tech Jobs Scraper do?

---

![banner](https://images.apifyusercontent.com/sz_bP6Pj4OWuZEEcIgnX6mHPLtNQfETq0WluCh_VFXg/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9EZjR5MnFzQi9TY3JlZW5zaG90LTIwMjYtMDMtMjgtYXQtMS01MC0yOS1QTS5wbmc.webp)

---

Dice.com US Tech Jobs Scraper will allow you to easily extract job listing data from [https://www.dice.com/](https://www.dice.com/), the premier career site for tech professionals.

## Why use Dice.com US Tech Jobs Scraper?

If you're in the tech industry, [https://www.dice.com/](https://www.dice.com/) is one of the best places to find jobs in your field. You can either browse jobs there yourself or you can use our powerful scraper to get the exact data you need. With Dice.com US Tech Jobs Scraper, you can:

- Find detailed info about job listings
- Extract salaries, location, description and other details
- Use the data for market research, analysis, job matching, and tracking of employers offering remote work

## How to use Dice.com US Tech Jobs Scraper

It's easy to use Dice.com US Tech Jobs Scraper. Just follow these few steps and you'll get your data in a few minutes.

1. Click on **Try for free**.
2. Enter the **keywords** you want to search for, max results, and other **parameters**.
3. Click on **Run** and wait for the data to be extracted.
4. Download your data in **Excel**, **CSV**, or **JSON** format.

## How much will scraping Dice.com US Tech Costs?

When it comes to scraping, it can be challenging to estimate the resources needed to extract data as use cases may vary significantly. That's why the best course of action is to run a test scrape with a small sample of input data and limited output. You’ll get your price per scrape, which you’ll then multiply by the number of scrapes you plan to do.

[Video](https://www.youtube.com/embed/-wyz2iscZ30?enablejsapi=1&rel=0)

## Input

The actor accepts the following input parameters:

- `startUrls` (array, required) - Dice.com search or job detail URLs to scrape.

- Search URLs: `https://www.dice.com/jobs?q=software+engineer&location=new+york`
- Job detail URLs: `https://www.dice.com/job-detail/{id}`
- `maxItems` (integer, optional) - Maximum number of job listings per start URL. Default: 5.
- `proxyConfiguration` (object, optional) - Proxy configuration settings.

Example:

```
{
  "startUrls": [
    {
      "url": "https://www.dice.com/jobs?q=software+engineer&location=United+States&radius=30&radiusUnit=mi&language=en"
    }
  ],
  "maxItems": 5,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

## Result example

```
{
  "url": "https://www.dice.com/job-detail/41ee29a0-b369-4b80-8d5f-2142007664c9",
  "id": "41ee29a0-b369-4b80-8d5f-2142007664c9",
  "datePosted": "2026-03-27T18:51:36.000Z",
  "dateUpdated": null,
  "lastApplicationDate": "2026-04-27T18:51:36.000Z",
  "title": "Frontend Developer React",
  "companyName": "Tranzeal, Inc.",
  "companyLogo": "https://d3qscgr6xsioh.cloudfront.net/clyUkj6dRhC63Vcr99YY_7394b710859153c558f775e644af9fe7.jpg?format=webp",
  "companyPageUrl": "https://www.dice.com/company/10439527",
  "description": "Title- FRONTEND DEVELOPER. Location- Sunnyvale, CA (Onsite). Contract to Hire...",
  "descriptionHtml": "<p>Title- FRONTEND DEVELOPER</p>...",
  "location": "94087, Sunnyvale, CA, US",
  "contractType": "CONTRACTOR",
  "country": "US",
  "salaryRaw": "Depends on Experience",
  "salaryRawUnit": "USD",
  "skills": [
    "react",
    "node",
    "reactjs",
    "nodejs",
    "type script",
    "typescript"
  ],
  "locationDetail": {
    "city": "Sunnyvale",
    "state": "CA",
    "postalCode": "94087",
    "country": "US"
  },
  "easyApply": true,
  "willingToSponsor": false,
  "employerType": "Direct Hire",
  "workFromHomeAvailability": "FALSE"
}
```

## Tips for scraping job postings on Dice.com

- Use specific job titles, locations, or company names to narrow down your search.
- Check the website regularly for new job postings, as they can change frequently.
- Use the data to track trends in the job market and to identify employers that frequently post openings.

## Is it legal to scrape job postings on Dice.com?

Please ensure that you comply with Dice.com's terms of service when scraping job postings from their website. You should also be aware of any legal restrictions that may apply to web scraping in your jurisdiction.

## Notes and Limitations

- The actor relies on the structure of the Dice.com website. If the website structure changes, the actor may need to be updated.
- Ensure you comply with the terms of service of Dice.com when using this actor.
- For large-scale scraping, use Apify's proxy services to avoid IP blocking.

## Want to scrape other job boards?

You can use the other dedicated Job Scrapers if you want to scrape specific job posting websites. Each of them is built particularly for the corresponding website, ensuring fast and efficient data extraction. Check them out:

| 🇬🇧 [Reed.co.uk Scraper](https://apify.com/lexis-solutions/reed-co-uk-scraper) | 🇬🇧 [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper) | 🇩🇪 [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper) |
| --- | --- | --- |
| 🇫🇷 [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper) | 🇳🇱 [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper) | 💡 [Request a custom job board scraper](mailto:scraping@lexis.solutions) |

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us on our [website](https://www.lexis.solutions/?ref=apify-profile), [Email](mailto:scraping@lexis.solutions), or [LinkedIn](https://www.linkedin.com/company/lexis-solutions).