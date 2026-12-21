---
title: "GitHub Pages Sitemap Stuck on \"Couldn't Fetch\": A Step-by-Step Diagnosis"
date: 2026-12-21
categories: [web]
tags: [github-pages, seo, search-console]
description: "When Search Console says \"Couldn't fetch\" for a sitemap on GitHub Pages, check these five things in order, using only your browser and Search Console. Includes which popular fixes don't work, and what's left once everything on your side checks out."
image: /assets/images/posts/github-pages-sitemap-couldnt-fetch/sitemap-report.png
---

You submit your GitHub Pages site's sitemap to Google Search Console. The status reads **Couldn't fetch**, and it stays that way.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/sitemap-report.png" alt="Search Console Sitemaps report showing /sitemap.xml with type Unknown, an empty Last read column, status Couldn't fetch, and 0 discovered pages." />
  <figcaption>Submitted, never read. The empty Last read column is what matters here.</figcaption>
</figure>

Search for this and you get a pile of possible causes and fixes. Most of them only apply to certain setups, and one of them can delete your sitemap. This post puts the checks in order, so you can work through them one by one and find out which case you're in. Every check uses only your browser and Search Console.

The short version:

- **Check your own side first.** Most causes are on the site, and each one takes a minute to rule out.
- **If "Last read" is still empty after several weeks and every check passes, you can't fix it from the site.** Resubmitting tricks don't change that.
- **Your two real options from there:** request indexing page by page, or move to a custom domain.

## The checks, in order

Start at the top. **Stop at the first "No"**: that's your problem, and the step with the same number below explains the fix. If every answer is "Yes", go to Step 5.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/checks-flowchart.png" style="width: 100%; max-width: 560px; margin: 0 auto;" alt="Flowchart. Starting from a sitemap that says Couldn't fetch, five yes-or-no checks run top to bottom: 1, does it open in a browser with status 200 and an XML type; 2, does Test live URL succeed with no redirect or block; 3, is the sitemap URL inside the property; 4, do the URLs in the sitemap use the real address; 5, was it submitted at least a few weeks ago. A No at checks 1 to 4 leads to Steps 1 to 4 respectively. A No at check 5 means it is still pending, so wait. Yes at every check leads to Step 5: the problem is on Google's side; request indexing by hand or move to a custom domain." />
</figure>

## Step 1: Does the file open in a browser?

Open your sitemap's address directly, for example `https://<user>.github.io/sitemap.xml`.

A working sitemap shows up as an XML tree, starting like this:

```xml
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://<user>.github.io/blog/some-post/</loc>
    <lastmod>YYYY-MM-DDT00:00:00+00:00</lastmod>
  </url>
  ...
</urlset>
```

Then check the status and content type. These steps are for Chrome; Edge and Firefox have the same tools in the same place.

1. Press **F12** to open DevTools.
2. Open the **Network** tab and reload the page.
3. Click the `sitemap.xml` row and open **Headers**.

Under **General** and **Response Headers**, look for these two lines:

```
Status Code:   200 OK
Content-Type:  application/xml
```

`text/xml` is fine too.

**If you get a 404, the file isn't being published.** Where to look depends on how the site is built:

- **Jekyll, built by GitHub Pages itself:** check that `jekyll-sitemap` is listed in the site config's plugins. It's one of the plugins GitHub Pages supports, but it only runs if you enable it. Also, Jekyll skips folders whose names start with `_`, so a hand-written sitemap placed in one never gets published.
- **Another generator (Hugo, Astro, Eleventy, …) deployed with GitHub Actions:** check that the build actually writes a sitemap into the folder you deploy, and that the deploy step uploads that folder.
- **Plain HTML, no generator:** the sitemap is a file you write and commit yourself. Make sure it's at the root of the published branch or folder.

**A word on `.nojekyll`.** You'll often see "add an empty `.nojekyll` file" suggested as a fix. That file tells GitHub Pages to skip Jekyll. It makes sense for sites that **don't** use Jekyll: plain HTML, or output from another generator that includes folders starting with `_`. On a site that **does** use Jekyll, it stops the whole build, and the sitemap goes away with everything else.

**If you get 200 but the browser shows a normal web page,** you're being served a page, not the sitemap. Check the address.

## Step 2: Can Google fetch it?

What your browser gets isn't always what Google gets. Search Console can fetch the file as Google does:

1. Paste the sitemap's address into the **URL Inspection** bar at the top of Search Console.
2. Click **Test live URL**.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/live-test-result.png" alt="Search Console URL Inspection Live Test tab for the sitemap URL, with a green check reading URL is available to Google, and Page availability showing Page can be indexed." />
  <figcaption>"URL is available to Google" means the fetch worked. You don't need to click Request indexing for the sitemap itself.</figcaption>
</figure>

To see the details, click **View tested page**, open the **More info** tab, and check **HTTP response**. Look for the same two things your browser got:

```
HTTP/1.1 200 OK
Content-Type: application/xml
```

**If the test reports a redirect,** you submitted an address other than the one the site is served from. Common examples are `http` instead of `https`, or the `github.io` address on a site that already uses a custom domain. You can also spot this in the browser: if the address bar changes after the page loads, it was redirected. Submit the final address instead.

Also open `/robots.txt` on your site and make sure no `Disallow` line covers the sitemap. A file like this is fine:

```
Sitemap: https://<user>.github.io/sitemap.xml
```

It blocks nothing, and the `Sitemap` line points crawlers to the sitemap. (`jekyll-sitemap` generates exactly this file if your site doesn't have its own `robots.txt`.)

## Step 3: Is the URL inside the property?

Search Console only reads sitemaps that sit inside the property they're submitted under. The **Add a new sitemap** box on the Sitemaps page shows the property's address in front of the input field. Whatever you type is added to the end of that address.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/add-sitemap-prefix.png" alt="The Add a new sitemap box in Search Console, with the property URL shown as a fixed prefix in front of the input field." />
  <figcaption>The fixed part in front of the field is the property. The sitemap has to live under it.</figcaption>
</figure>

- On a `github.io` address, the property is a **URL prefix** property. A Domain property needs DNS access, which you don't have for `github.io`.
- The property and the sitemap must both use `https://`.
- **User or organization sites** (`<user>.github.io`) serve from the root. The sitemap is `<user>.github.io/sitemap.xml`.
- **Project sites** serve from a subpath, `<user>.github.io/<repo>/`. The sitemap is `<user>.github.io/<repo>/sitemap.xml`, and the property has to cover that path.

## Step 4: Do the URLs inside point to the real site?

Go back to the sitemap you opened in Step 1 and read a few `<loc>` entries. They should start with your site's public address.

If they say `localhost`, `http://`, or the wrong domain, the generator was given the wrong base URL. For example:

- Jekyll: `url`, plus `baseurl` for project sites
- Hugo: `baseURL`
- Astro: `site`, plus `base` for project sites

## Step 5: Every check passes, but "Last read" stays empty

At this point the sitemap opens with status 200 and an XML content type, Google's live test fetches it successfully, the URL is inside the property, and the URLs in the sitemap are correct. And the Sitemaps report still looks like the screenshot at the top of this post.

Before you decide it's stuck:

- **"Couldn't fetch" right after submitting is normal.** It often clears up within a few days. Give it a few weeks.
- **Check that "Last read" is empty.** If there's a date there, Google did read the file. That's a different problem, and clicking the sitemap's row in the report shows what went wrong.

If "Last read" is still empty after several weeks, you're seeing a pattern that's widely reported for `*.github.io` sites, including in Google's own help forum. Google can fetch the file when you ask it to, as the live test shows, but it never reads it as a sitemap. The usual follow-up is that the same sitemap started working right after the site moved to a custom domain.

Some background that helps here: `github.io` is on the Public Suffix List, so Google treats every `<user>.github.io` as its own separate site. It doesn't inherit any of GitHub's reputation, and it starts from zero like any new domain.

Either way, **nothing you change in the repository will fix it at this stage.**

## Fixes that don't help

| Suggested fix | Why it doesn't help |
|---|---|
| Resubmit with a query, e.g. `sitemap.xml?v=2` | Google treats it as a new URL, but on an affected site, new sitemap URLs tend to get stuck the same way. So does submitting a second sitemap, such as an RSS or Atom feed. |
| Resubmit with a trailing slash, `sitemap.xml/` | GitHub Pages returns **404** for that path, so there's nothing to fetch. |
| Add `.nojekyll` | Only relevant if Jekyll is breaking your output (Step 1). It does nothing for a file that's already served correctly. |
| Ping Google with the sitemap URL | Google retired the sitemap ping endpoint in 2023. |
| Google Indexing API | Google only allows it for job postings and livestream pages. |
| IndexNow | Bing and some other search engines support it. Google doesn't. |
| Run Test live URL again | It already succeeds. A successful live test doesn't make Google read the sitemap. |

You can confirm the trailing-slash one in your browser. Opening `sitemap.xml/` gives GitHub Pages' standard 404 page:

```
404
File not found

The site configured at this address does not
contain the requested file.
```

## What's left

### Option A: Request indexing by hand

**1. Inspect the page.** Paste the page's URL (not the sitemap's) into **URL Inspection** at the top of Search Console. If it says **URL is not on Google**, click **Request indexing** at the bottom right of the result card.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/request-indexing.png" alt="Search Console URL Inspection result reading URL is not on Google, with Page indexing showing Crawled - currently not indexed, and a Request indexing link at the bottom right of the result card." />
  <figcaption>Request indexing sits at the bottom right of the result card.</figcaption>
</figure>

**2. Wait for the test.** Google first tests the live page. This takes a minute or two. Let it finish rather than clicking Cancel.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/request-indexing-testing.png" alt="Search Console dialog reading Testing if live URL can be indexed, with a progress bar, the note This might take a minute or two, and a Cancel button." />
</figure>

**3. Done.** The card now shows **Indexing requested**. It keeps saying "URL is not on Google" until Google actually indexes the page, which can take days.

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/request-indexing-done.png" alt="Search Console URL Inspection card still reading URL is not on Google, now with a check mark and Indexing requested at the bottom right, next to a Request again link." />
</figure>

Repeat for each page you want indexed.

There's a daily limit per property. Google doesn't publish the number, but it's commonly reported as around 10 URLs. Go over it and you get this:

<figure>
  <img src="/assets/images/posts/github-pages-sitemap-couldnt-fetch/request-indexing-quota.png" alt="Search Console dialog titled Quota Exceeded, reading: Sorry, we couldn't process this request because you've exceeded your daily quota. Please try submitting this again tomorrow. A Dismiss button is below." />
  <figcaption>Nothing is wrong with the page. Try the same request again the next day.</figcaption>
</figure>

The limit is still enough for a small site that adds a few pages a month. Pages that are linked from your other pages will also be found by normal crawling eventually, just more slowly.

### Option B: Move to a custom domain

This is the fix most reports point to. GitHub Pages supports it directly: buy a domain, add the DNS records, and enter it under the repository's **Settings → Pages → Custom domain**. After that, the old `github.io` address redirects to the new domain with a 301.

Things to know before you move:

- **The domain costs money,** typically around $10–15 a year for a `.com`. GitHub doesn't sell domains, so you'll need a registrar.
- **Search reputation mostly starts over.** On a new site there's little to lose, so moving early costs less than moving late.
- **Update hard-coded URLs:** the generator's base URL, canonical tags, and Open Graph tags. A canonical tag still pointing to `github.io` tells Google that the old address is the real one.
- **Add a Domain property in Search Console** (verified through DNS), and submit the sitemap there. The Change of Address tool in the old property tells Google that the site has moved. It only works for a site at the root of its address, so it's available for user and organization sites but not for project sites.
- **If you publish apps:** when your store listing names this site as the developer website, ad networks look for `app-ads.txt` on that domain. Don't count on them following a redirect to a different domain. Change the listing to the new domain.

## Summary

Work through Steps 1–4 first. Each takes a minute, and most sitemap problems turn out to be one of them. If every check passes and "Last read" is still empty after several weeks, stop trying resubmission tricks. Either request indexing by hand, or move to a custom domain.
