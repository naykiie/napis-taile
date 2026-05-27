# napis-taile

> A focused adblock filter list for popular Nepali news websites — blocking ads, trackers, popups, and layout-breaking ad slots while keeping the reading experience intact. The philosophy behind this is MY Device, My Rule & dude i was fed up seeing 100 ads for a 2 mins of article and unwanted redirects.

---

## What It Does

**napis-taile** (नपिस-ताइले) targets ads and tracking scripts specifically found on Nepali news sites. Most mainstream filter lists cover global ad networks but miss Nepal-specific ad servers, CDN-hosted ad images, and site-local layout elements. This list fills that gap.

**Covered sites:**
- [ekantipur.com](https://ekantipur.com)
- [ratopati.com](https://ratopati.com)
- [onlinekhabar.com](https://onlinekhabar.com)
- [setopati.com](https://setopati.com)
- [techpana.com](https://techpana.com)

---

## What Gets Blocked

| Category | Examples |
|---|---|
| Nepal ad networks | `reachableads.com`, `adalytics3.prixacdn.net` |
| Global trackers | Facebook pixel, ShareThis, Google Ad Services, DoubleClick |
| CDN-hosted ad images | Ekantipur, Ratopati, Setopati, Onlinekhabar ad upload paths |
| Ad layout elements | Sponsored banners, sidebar ad slots, ad grid frames |
| Popups & modals | Skip banners, newsletter popups, cookie consent overlays |
| Scroll locks | Restores page scroll after modal JS freezes the body |

---

## Installation

This is a standard Adblock Plus–compatible filter list. It works with any extension that supports the ABP 2.0 format. Everytiime I refer to Raw url, i mean this specific URL: https://raw.githubusercontent.com/naykiie/napis-taile/refs/heads/main/list.txt

### Brave Browser 

1. settings 
2. go to shields -> content filtering 
3. search for add custom list -> clck on enter raw url -> paste the raw url of filter.txt

### uBlock Origin (recommended)

1. Open uBlock Origin dashboard → **Filter lists** tab
2. Scroll to the bottom → click **Import...**
3. Paste the raw URL to `filter.txt` from this repo
4. Click **Apply changes**

### Adblock Plus

1. Open Adblock Plus options → **Advanced** tab
2. Under **My filter list**, click **Add a filter list**
3. Paste the raw URL to `filter.txt`

### Manual (any extension)

1. Download `filter.txt` from this repo
2. In your extension, look for **"Load from file"** or **"Import custom filters"**
3. Select the downloaded file

---

## Filter Structure

The list is divided into clearly labelled sections:

```
1. Network Blocks — Trackers & Ad Networks     (global ad/tracker domains)
2. Network Blocks — Site-Specific CDN Ads      (CDN paths serving ad images)
3. Cosmetic Blocks — Ekantipur                 (hide ad layout elements)
4. Cosmetic Blocks — Ratopati                  (hide ad layout elements)
5. Cosmetic Blocks — Onlinekhabar              (hide ad layout elements)
6. Cosmetic Blocks — Setopati                  (hide ad layout elements)
7. Cross-Site Generic Ad Selectors             (shared rules for all four sites)
8. Modal, Popup Removal & Scroll Restoration   (fix scroll lock, hide overlays)
9. Aggressive / Experimental                   (disabled by default, test first)
```

---

## Experimental Rules

Section 9 contains rules that are commented out by default because they may hide non-ad content (e.g. related articles in a sidebar). To enable one:

1. Open `filter.txt` in a text editor
2. Remove the leading `!` from the rule you want to activate
3. Reimport or refresh the list in your extension

---

## Contributing

If you find an ad element that isn't blocked, or a rule that's breaking page layout, please open an issue with:

- The site URL where the problem occurs
- A screenshot or description of what's visible / broken
- The CSS class or element name if you can find it (right-click → Inspect)

Pull requests are welcome — keep new rules grouped by site and add a short comment explaining what each rule targets.

---

## Notes

- **"bigyaapan"** (विज्ञापन) is the Nepali word for advertisement — you'll see it used in Setopati's class names and CDN paths throughout the list.
- This list does **not** block paywalls or subscription prompts, only advertisements and tracking scripts.
- Rules are tested against the desktop versions of these sites. Mobile layouts may differ, we will gradually update if you have any website in your head or any where you feel its broken open an issue.

---

## License

MIT — free to use, modify, and redistribute.
