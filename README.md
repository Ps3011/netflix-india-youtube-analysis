# netflix-india-youtube-analysis

# Netflix India YouTube Channel Analysis

An analysis of 5,197 videos from Netflix India's YouTube channel (May 2016 to 20 Dec 2024), built in Power BI. It answers 12 research questions from the AtliQ Social Media Analytics Team and adds recommendations for a client.

## Key findings

- **A few hits carry the channel.** The top 10% of videos bring about 80% of all views. Median views per video are 221K, against an average of 2.16M.
- **Kids' animation stands out.** Under 1% of videos, but about 21% of views (almost all Mighty Little Bheem).
- **Longer videos do better.** Median views peak at 10 to 30 minutes (about 639K). Videos up to 1 minute are weakest (about 105K).
- **Hour matters more than day.** 10 AM IST has the best median views (about 616K). Day of week matters little.
- **Tag count has no link to views** (correlation 0.01). Views and comments are strongly linked (0.80).

## What is in this repo

| File | What it is |
|---|---|
| `Netflix_India_dashboard.pbix` | Power BI dashboard (8 pages). Open with Power BI Desktop. |
| `Netflix_India_Dashboard_and_Summary.pdf` | Dashboard pages plus a one-page summary of the answers. |

## Dashboard pages

1. Channel Overview
2. Content Performance
3. Audience & Publishing Insights
4. Titles & Tags
5. Keywords
6. Frequency & Distribution
7. Themes
8. Top Video & Recommendations

## Approach

- Cleaned the data in Power Query. Kept 64 videos whose IDs were corrupted to "#NAME?" and excluded one upcoming video with zero views.
- Created columns for duration (seconds), tag count, short vs long (60 seconds), duration bands, title length, views bands, publish day and hour (IST) and a keyword-based theme.
- Used medians because a few viral videos skew averages.
- Split tags and title words into separate tables to find the most used keywords.

## Limitations

- One large brand, so findings may not transfer directly to a smaller channel.
- Results show association, not cause.
- Themes are based on title keywords and are approximate.
- No thumbnails, watch time or traffic-source data.

## Tools

Power BI, Power Query, DAX

## Author

Priyanka Singh
[LinkedIn](https://www.linkedin.com/in/priyankasingh-data)
