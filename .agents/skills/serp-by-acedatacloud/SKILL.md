---
name: serp-by-acedatacloud
description: Use Google SERP tools for structured web, image, news, video, local place, and map search with localization, time filters, and pagination.
license: Apache-2.0
---

# Google Search (SERP)

1. Use `serp_list_search_types` or `serp_get_usage_guide` for discovery. Use `serp_list_countries`, `serp_list_languages`, or `serp_list_time_ranges` to select supported filters.
2. Call `serp_google_search` with a query for web results. Use the `serp_google_images`, `serp_google_news`, `serp_google_videos`, `serp_google_places`, or `serp_google_maps` tool for the corresponding result type.
3. Apply relevant country, language, and freshness filters that the chosen tool accepts. Search returns results directly. Check current prices before running searches or adding pages to the request.
4. Summarize the returned results with source URLs and the search filters used. Indicate where the search returned fewer results than requested or returned an error.

See the [current service details](https://platform.acedata.cloud/services/serp).
