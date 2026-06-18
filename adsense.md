# Skill: Google AdSense for Astro

## When to use
When building a content site, blog, or landing page on Astro where monetization via Google AdSense is planned. Covers integration, performance optimization, ad placements, and policy compliance.

## User Preferences
> Claude: when integrating AdSense, **always ask**:
> - What type of site? (blog, landing, docs, media)
> - What traffic is expected? (mostly mobile / desktop / mixed)
> - Is there EEA/UK traffic? (CMP required — see Privacy section)
> - Manual ad units or Auto Ads? (manual recommended for CLS control)
> - How many ad units per page? (recommendation: 3–5)
> - Is lazy loading needed for below-the-fold units?
> - Is analytics/GTM already in use? (affects script loading strategy)

---

## Basic Setup

### 1. ads.txt

The `public/ads.txt` file — AdSense requires it at the domain root:

```
google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0
```

> Astro automatically copies the contents of `public/` to the build root.

### 2. AdSense Script

Add to the `<head>` of the base layout:

```astro
<!-- src/layouts/BaseLayout.astro -->
<head>
  <!-- CMP script BEFORE AdSense (if there is EEA/UK traffic) -->
  <!-- <script src="https://consent.cookiebot.com/uc.js" data-cbid="..." async></script> -->

  <script
    async
    src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
    crossorigin="anonymous"
  ></script>
</head>
```

### 3. Environment Variable

Do not hardcode the publisher ID — move it to env:

```astro
---
const ADSENSE_CLIENT = import.meta.env.PUBLIC_ADSENSE_CLIENT;
const ADSENSE_ENABLED = import.meta.env.PUBLIC_ADSENSE_ENABLED === 'true';
---
```

```env
# .env
PUBLIC_ADSENSE_CLIENT=ca-pub-XXXXXXXXXXXXXXXX
PUBLIC_ADSENSE_ENABLED=true
```

> Render the script and ad units **only if** `ADSENSE_ENABLED === true` — to avoid breaking dev mode.

---

## Astro Components

### AdUnit — basic ad block

```astro
---
// src/components/ads/AdUnit.astro
interface Props {
  slot: string;
  format?: 'auto' | 'rectangle' | 'horizontal' | 'vertical' | 'fluid';
  responsive?: boolean;
  minHeight?: string;
  className?: string;
}

const {
  slot,
  format = 'auto',
  responsive = true,
  minHeight = '250px',
  className = '',
} = Astro.props;

const client = import.meta.env.PUBLIC_ADSENSE_CLIENT;
const enabled = import.meta.env.PUBLIC_ADSENSE_ENABLED === 'true';
---

{enabled && (
  <div
    class={`ad-wrapper ${className}`}
    style={`min-height: ${minHeight};`}
  >
    <ins
      class="adsbygoogle"
      style="display:block"
      data-ad-client={client}
      data-ad-slot={slot}
      data-ad-format={format}
      data-full-width-responsive={responsive ? 'true' : 'false'}
    ></ins>
  </div>
)}

{enabled && (
  <script is:inline>
    (adsbygoogle = window.adsbygoogle || []).push({});
  </script>
)}

<style>
  .ad-wrapper {
    background-color: transparent;
    margin: 2rem 0;
    display: flex;
    justify-content: center;
    align-items: center;
    overflow: hidden;
  }
</style>
```

### LazyAd — lazy-loaded ad unit (Intersection Observer)

For below-the-fold units — loads the ad when the user scrolls to it:

```astro
---
// src/components/ads/LazyAd.astro
interface Props {
  slot: string;
  format?: string;
  minHeight?: string;
  rootMargin?: string;
}

const {
  slot,
  format = 'auto',
  minHeight = '250px',
  rootMargin = '300px 0px',
} = Astro.props;

const client = import.meta.env.PUBLIC_ADSENSE_CLIENT;
const enabled = import.meta.env.PUBLIC_ADSENSE_ENABLED === 'true';
---

{enabled && (
  <div
    class="lazy-ad-slot"
    data-ad-client={client}
    data-ad-slot={slot}
    data-ad-format={format}
    data-root-margin={rootMargin}
    style={`min-height: ${minHeight}; margin: 2rem 0; display: flex; justify-content: center; align-items: center;`}
  ></div>
)}

{enabled && (
  <script is:inline>
  (function() {
    document.addEventListener('DOMContentLoaded', function() {
      var slots = document.querySelectorAll('.lazy-ad-slot');
      if (!('IntersectionObserver' in window)) {
        slots.forEach(function(s) { pushAd(s); });
        return;
      }
      var observer = new IntersectionObserver(function(entries) {
        entries.forEach(function(e) {
          if (e.isIntersecting) {
            pushAd(e.target);
            observer.unobserve(e.target);
          }
        });
      }, { rootMargin: slots[0] && slots[0].dataset.rootMargin || '300px 0px' });
      slots.forEach(function(s) { observer.observe(s); });
    });

    function pushAd(container) {
      var ins = document.createElement('ins');
      ins.className = 'adsbygoogle';
      ins.style.display = 'block';
      ins.setAttribute('data-ad-client', container.dataset.adClient);
      ins.setAttribute('data-ad-slot', container.dataset.adSlot);
      ins.setAttribute('data-ad-format', container.dataset.adFormat);
      ins.setAttribute('data-full-width-responsive', 'true');
      container.innerHTML = '';
      container.appendChild(ins);
      (adsbygoogle = window.adsbygoogle || []).push({});
    }
  })();
  </script>
)}
```

> `rootMargin: '300px 0px'` — starts loading 300px before entering the viewport so the ad has time to render before the user sees it.

---

## Ad Placement Strategy

### Optimal layout for a blog / content site

```
┌──────────────────────────────────────┐
│  HEADER / NAV                        │
├──────────────────────────────────────┤
│  Article title                       │
│  First paragraph                     │
│  Second paragraph                    │
├──────────────────────────────────────┤
│  ┌────────────────────────────────┐  │
│  │  AdUnit #1 (above the fold)   │  │  ← loads immediately
│  │  slot="after-intro"           │  │
│  └────────────────────────────────┘  │
├──────────────────────────────────────┤
│  Main content...                     │
│  ...                                 │
│  ...                                 │
├──────────────────────────────────────┤
│  ┌────────────────────────────────┐  │
│  │  LazyAd #2 (mid-content)      │  │  ← lazy loaded
│  │  slot="mid-article"           │  │
│  └────────────────────────────────┘  │
├──────────────────────────────────────┤
│  Continued content...                │
│  ...                                 │
├──────────────────────────────────────┤
│  ┌────────────────────────────────┐  │
│  │  LazyAd #3 (after-content)    │  │  ← lazy loaded
│  │  slot="after-article"         │  │
│  └────────────────────────────────┘  │
├──────────────────────────────────────┤
│  Comments / Related posts            │
│  FOOTER                              │
└──────────────────────────────────────┘
```

### Example article layout with ads

```astro
---
// src/layouts/BlogPost.astro
import BaseLayout from './BaseLayout.astro';
import AdUnit from '../components/ads/AdUnit.astro';
import LazyAd from '../components/ads/LazyAd.astro';
---

<BaseLayout title={title}>
  <article class="prose">
    <h1>{title}</h1>

    <!-- Intro (2-3 paragraphs) -->
    <Fragment set:html={introHtml} />

    <!-- Unit #1: above the fold -->
    <AdUnit slot="1234567890" format="auto" minHeight="250px" />

    <!-- Main content -->
    <Fragment set:html={contentHtml} />

    <!-- Unit #2: mid-content (lazy) -->
    <LazyAd slot="0987654321" format="auto" minHeight="250px" />

    <!-- Additional content if any -->
    <Fragment set:html={extendedHtml} />

    <!-- Unit #3: after-content (lazy) -->
    <LazyAd slot="1122334455" format="auto" minHeight="280px" />
  </article>
</BaseLayout>
```

### Placement table

| Position | Component | Loading | min-height | Why |
|---|---|---|---|---|
| After 1-2 paragraphs | `AdUnit` | Immediate | 250px | Highest viewability, above fold |
| Middle of article | `LazyAd` | Lazy | 250px | User is already engaged |
| After article | `LazyAd` | Lazy | 280px | Finishers — most engaged segment |
| Sidebar (desktop) | `AdUnit` | Immediate | 600px | Only if the layout has a sidebar |

---

## What is critical for ads to work correctly

### 1. ads.txt at the domain root

Without it, AdSense **will not show ads**. The file must be reachable at `https://yourdomain.com/ads.txt`.

```
public/ads.txt → https://yourdomain.com/ads.txt  ✅
```

### 2. Content for the crawler

The AdSense bot analyzes page text for ad targeting. Astro generates static HTML — this is **ideal** for the crawler, it sees content without executing JS.

Rules:
- Each page must have unique, original text (minimum 300-500 words)
- Do not add AdSense to empty pages, stub pages, login screens
- Block in robots.txt only what is truly needed — do not block the ad crawler

### 3. AdSense policies — what gets you banned

| Prohibited | Why |
|---|---|
| Too many ads above the fold | "Top Heavy" algorithm demotes in search |
| Intrusive interstitials / vignette | Google penalizes for blocking content |
| Adult content, weapons, drugs | Account ban |
| Clicking your own ads | Account ban |
| Asking users to click ads | Account ban |
| More than 3 ad units + Auto Ads | Density too high |
| Hiding ads (display:none → show) | Policy violation |

### 4. Meta tags for correct targeting

```astro
<head>
  <title>{title} — Site Name</title>
  <meta name="description" content={description} />
  <meta name="keywords" content={keywords} />
</head>
```

AdSense uses `<title>` and `<meta name="description">` to understand the page topic. Unique title + description on every page = more relevant ads = higher CPM.

---

## Performance (Core Web Vitals)

Ads are the main source of CWV degradation. Here's how to minimize it:

### CLS (Cumulative Layout Shift) — the main problem

**Cause**: the ad loads into an empty container and shifts content.

**Solution**: always set `min-height` on the wrapper:

```css
.ad-wrapper {
  min-height: 250px;          /* reserve space */
  background: transparent;    /* or #f5f5f5 as placeholder */
}
```

| Ad size | min-height |
|---|---|
| Responsive auto | 250px |
| Leaderboard (728x90) | 90px |
| Medium rectangle (300x250) | 250px |
| Large rectangle (336x280) | 280px |
| Mobile banner (320x100) | 100px |

### LCP (Largest Contentful Paint)

- The ad must not be the largest element in the viewport
- The hero image must have `fetchpriority="high"`
- The AdSense script loads `async` — does not block parsing

### INP (Interaction to Next Paint)

- Limit the number of units (3–5 per page)
- Lazy load below-the-fold units
- Do not use Auto Ads unless necessary (they scan the DOM and inject scripts dynamically)

### Script loading strategy

| Approach | Pros | Cons | Recommendation |
|---|---|---|---|
| `async` in `<head>` | Simplicity | Can slightly slow FCP | For landings with 1-2 units |
| Deferred (on load) | Does not block render | Ads appear with delay | For blogs / content sites |
| Partytown (Web Worker) | Best INP | Unstable with AdSense | Not recommended for AdSense |

**Recommendation**: standard `async` for most cases, deferred loading if CWV metrics are critical.

---

## Privacy / GDPR / CMP

### Mandatory since January 2024

Google requires a **Google-certified CMP** (Consent Management Platform) with **IAB TCF v2.3** integration for traffic from EEA and UK.

### Loading order

```astro
<head>
  <!-- CMP loads BEFORE AdSense -->
  <script src="https://consent.cookiebot.com/uc.js" data-cbid="YOUR-ID" async></script>

  <!-- AdSense after CMP -->
  <script async src="...adsbygoogle.js?client=..." crossorigin="anonymous"></script>
</head>
```

### Google-certified CMPs (incomplete list)

- Cookiebot
- CookieYes
- OneTrust
- iubenda
- UniConsent

> If the user has not consented — **non-personalized (limited) ads** are shown instead of targeted ones. The CMP passes the required signals automatically.

---

## Ad Density and UX

### The 70/30 rule

At least 70% of the page area should be content, at most 30% ads.

### Number of units

| Page type | Units | Layout |
|---|---|---|
| Article (2000+ words) | 4-5 | after-intro + 2 in-content + after-content + sidebar |
| Article (800-2000) | 3 | after-intro + mid-content + after-content |
| Home page | 1-2 | after hero / in the post list |
| Landing | 0-1 | only if it does not hurt conversion |

### Distance between units

At least **2-3 paragraphs** of content between ad units. Units should not appear back to back.

### The density paradox

Too many ads reduce total revenue:
- Higher bounce rate → fewer pageviews
- Worse UX → fewer return visitors
- Google "Top Heavy" → lower positions → less traffic

**Start conservative (2-3 units), add gradually, tracking both revenue and UX metrics.**

---

## Viewability

Viewability = 50% of the ad's pixels are visible for at least 1 second. Higher viewability = higher CPM.

### Target metrics

| Level | Viewability |
|---|---|
| Minimum | 50% |
| Good | 60% |
| Excellent | 70%+ |

### How to improve

1. **Above-the-fold unit** — the most important, highest viewability
2. **Lazy loading below the fold** — the ad loads when the user is near
3. **Sufficient container height** — small units may not reach 50% visibility
4. **Do not hide ads** — no `display:none`, `opacity:0`, `visibility:hidden`
5. **Monitor Active View** in the AdSense dashboard

---

## Debugging: why ads are not showing

| Problem | Cause | Solution |
|---|---|---|
| Empty units | No `ads.txt` | Put in `public/ads.txt` |
| Empty units | Ad Blocker in browser | Disable for testing |
| Empty units | Account under review | Wait 1-4 weeks |
| Empty units | Not enough content | Add text, unique title |
| Irrelevant ads | Bad title/description | Unique meta on every page |
| Layout shift | No min-height | Set min-height on the wrapper |
| Slow loading | Auto Ads enabled | Switch to manual units |
| Not shown in dev | localhost is blocked | Test on a deploy or disable the blocker |

### Verification checklist

```
1. ads.txt reachable: https://domain.com/ads.txt              ✅/❌
2. AdSense script in <head> (async, crossorigin)              ✅/❌
3. publisher ID matches in script and in <ins>                ✅/❌
4. (adsbygoogle = window.adsbygoogle || []).push({}) after    ✅/❌
5. Ad Blocker disabled                                         ✅/❌
6. Account approved (not under review)                         ✅/❌
7. Enough text on the page                                     ✅/❌
8. min-height set on containers                                ✅/❌
9. <title> and <meta description> unique                      ✅/❌
10. robots.txt does not block Googlebot                        ✅/❌
```

---

## File structure

```
src/
├── components/
│   └── ads/
│       ├── AdSenseHead.astro    # Script for <head>
│       ├── AdUnit.astro         # Regular unit (above fold)
│       ├── LazyAd.astro         # Lazy unit (below fold)
│       └── ConsentBanner.astro  # CMP banner (if needed)
├── layouts/
│   └── BlogPost.astro           # Layout with built-in units
public/
├── ads.txt                      # Required!
└── robots.txt                   # Do not block the crawler
.env                             # PUBLIC_ADSENSE_CLIENT, PUBLIC_ADSENSE_ENABLED
```

---

## Environment variables

```env
# AdSense
PUBLIC_ADSENSE_CLIENT=ca-pub-XXXXXXXXXXXXXXXX
PUBLIC_ADSENSE_ENABLED=true

# CMP (if there is EEA/UK traffic)
PUBLIC_COOKIEBOT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

---

## Integration checklist

- [ ] AdSense account created and approved
- [ ] `public/ads.txt` added with the correct publisher ID
- [ ] AdSense script added to the `<head>` of the base layout
- [ ] Publisher ID moved to an env variable
- [ ] `AdUnit` component created
- [ ] `LazyAd` component created
- [ ] Units placed in layouts (after-intro, mid-content, after-content)
- [ ] `min-height` set on all ad containers
- [ ] Unique `<title>` and `<meta description>` on every page
- [ ] CMP installed (if EEA/UK traffic)
- [ ] Ad Blocker disabled, ads visible in production
- [ ] Core Web Vitals checked after adding (Search Console)
- [ ] Viewability tracked in AdSense (Active View)
- [ ] `robots.txt` does not block Google crawlers

---

## Related Skills

- **[architecture.md](./architecture.md)** — stack, monorepo, Docker
- **[deploy.md](./deploy.md)** — server deployment
