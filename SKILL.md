# LinkedIn Social Listening — Keyword Complaint Scanner

## Description

Accepts a **list of search keywords** and a **list of complaint/alert keywords**. For each
keyword, navigates directly to a pre-filtered LinkedIn search URL that has Posts, Past 24 hours,
and Latest sort all encoded in the URL — no DOM filter clicking at any point. Loads all posts,
**expands every "…more" button to reveal hidden content**, scans for complaint keywords,
extracts full post and author profile details, waits a cooldown,
then moves to the next keyword. After all keywords are done, compiles a grouped and master report.

---

## Inputs Required from User

| Input                  | Value                                              |
|------------------------|----------------------------------------------------|
| **Search keywords**    | `["bajaj finance", "bajaj finserv", "bajaj emi"]`  |
| **Complaint keywords** | `["fraud", "scam", "refund", "worst", "sue", ...]` |
| **Filters**            | All hardcoded in URL — Posts, Past 24 hours, Latest|

---

## Key Insight: All 3 Filters Live in the URL

LinkedIn encodes every filter as a URL parameter. By navigating directly to the right URL,
all three filters are applied instantly — no clicking, no waiting for reloads, no filter
state getting lost between steps.

| URL component                          | What it does                          |
|----------------------------------------|---------------------------------------|
| `/search/results/content/`             | Posts filter — locks results to posts |
| `origin=FACETED_SEARCH`                | Tells LinkedIn filters came from UI   |
| `sortBy=%5B%22date_posted%22%5D`       | Latest sort — `["date_posted"]`       |
| `datePosted=%5B%22past-24h%22%5D`      | Past 24 hours filter — `["past-24h"]` |

**URL template (copy exactly — only replace the keyword):**

```
https://www.linkedin.com/search/results/content/?keywords=ENCODED_KEYWORD&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D
```

**Encoding the keyword:**

```javascript
const keyword   = "bajaj finance";
const encoded   = encodeURIComponent(keyword); // → "bajaj%20finance"
const searchUrl = `https://www.linkedin.com/search/results/content/?keywords=${encoded}&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`;
```

**Pre-built URLs for common keywords:**

| Keyword           | URL                                                                                                                                                         |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| bajaj finance     | `https://www.linkedin.com/search/results/content/?keywords=bajaj%20finance&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`     |
| bajaj finserv     | `https://www.linkedin.com/search/results/content/?keywords=bajaj%20finserv&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`     |
| bajaj allianz     | `https://www.linkedin.com/search/results/content/?keywords=bajaj%20allianz&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`     |
| bajaj emi         | `https://www.linkedin.com/search/results/content/?keywords=bajaj%20emi&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`         |
| BHFL              | `https://www.linkedin.com/search/results/content/?keywords=BHFL&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`               |

---

## Master Loop — One Keyword at a Time

Initialise the results store before the loop starts:

```javascript
const allResults = {}; // { keyword: [ ...matchedPosts ] }
```

For **each keyword** in the list, run Steps 1–7 fully before moving to the next.

---

## Per-Keyword Workflow

---

### Step 0 — Cooldown Before Starting (skip for first keyword)

```javascript
// 60–90 second randomised wait between keywords
const cooldown = 60000 + Math.random() * 30000;
await new Promise(r => setTimeout(r, cooldown));
console.log(`Waiting ${Math.round(cooldown / 1000)}s before next keyword...`);
```

> ⚠️ Never skip. URL navigation is fast — the cooldown prevents LinkedIn from flagging
> the session for rapid successive requests.

---

### Step 1 — Navigate to Pre-Filtered Search URL

Build the URL and open it with `openwork_browser_open_url`. All three filters
(Posts, Past 24 hours, Latest) are already encoded — no additional clicks needed.

```javascript
const keyword   = "CURRENT_KEYWORD";
const encoded   = encodeURIComponent(keyword);
const searchUrl = `https://www.linkedin.com/search/results/content/?keywords=${encoded}&origin=FACETED_SEARCH&sortBy=%5B%22date_posted%22%5D&datePosted=%5B%22past-24h%22%5D`;

// → openwork_browser_open_url with url: searchUrl
```

Wait **5 seconds** after navigation for the page to fully render.

---

### Step 2 — Verify Page Loaded + Check for Login Wall

Run all checks before proceeding.

```javascript
const url        = window.location.href;
const onSearch   = url.includes("/search/results/content/");
const hasContent = document.body.innerText.toLowerCase().includes("feed post")
                || document.querySelectorAll("[data-view-name*='search']").length > 0;

const loginWall  = document.body.innerText.toLowerCase().includes("sign in")
                && document.body.innerText.toLowerCase().includes("join now");
const captcha    = /verify you're human/i.test(document.body.innerText)
                || document.querySelector("[data-test-id='captcha']") !== null;

const noResults  = /no results found|0 results/i.test(document.body.innerText);

// Confirm all 3 filter pills are present in page text
const hasPostsFilter = /\bposts\b/i.test(document.body.innerText);
const hasLatest      = /\blatest\b/i.test(document.body.innerText);
const hasDate        = /past 24 hours/i.test(document.body.innerText);
const filtersOk      = hasPostsFilter && hasLatest && hasDate;

return { onSearch, hasContent, loginWall, captcha, noResults, filtersOk };
```

**Decision table:**

| Condition        | Action                                                                     |
|------------------|----------------------------------------------------------------------------|
| `loginWall`      | Stop. Notify user: "⚠️ LinkedIn login wall — please log in then continue." |
| `captcha`        | Stop. Notify user: "⚠️ CAPTCHA detected — please solve it then continue."  |
| `noResults`      | Log "No results for [keyword]", skip to next keyword                       |
| `!onSearch`      | Wait 5 more seconds, retry verification once                               |
| `!filtersOk`     | Re-navigate to the same URL, retry once — URL already has all filters      |
| All clear        | Proceed to Step 3                                                          |

> If `filtersOk` is false after a retry, **re-navigate to the same URL** rather than
> trying to click filters. The URL already has all filters encoded — reloading it is
> always sufficient to restore filter state.

---

### Step 3 — Load All Results (Scroll + "Load more" until the "Load more" button disappears)

**⚠️ CRITICAL: Do NOT run this as a single `browser_eval` — CDP will time out on the async loop.**
Run it as an **agent-side loop** (separate tool calls per iteration):

```
AGENT LOOP:
  1. browser_eval → check if "Load more" button exists
     (Array.from(document.querySelectorAll("button")).find(b => b.textContent.trim() === "Load more"))
  2. If NO button → BREAK loop, proceed to Step 3B
  3. If YES → browser_eval → scroll to bottom + click it:
     window.scrollTo({ top: document.body.scrollHeight, behavior: "smooth" });
     Array.from(document.querySelectorAll("button")).find(b => b.textContent.trim() === "Load more")?.scrollIntoView({behavior:"instant", block:"center"});
     Array.from(document.querySelectorAll("button")).find(b => b.textContent.trim() === "Load more")?.click();
  4. Wait 4–6 seconds
  5. browser_eval → count posts: (document.body.innerText.match(/feed post/gi) || []).length
  6. If count hasn't changed for 3 iterations → BREAK (stalled)
  7. Go to step 1

✅ VERIFICATION (required before moving on):
  browser_eval → Array.from(document.querySelectorAll("button")).some(b => b.textContent.trim() === "Load more")
  Result must be: false
  If true → you DID NOT finish Step 3. Resume the loop.
```

Reference implementation of the check:
```javascript
JSON.stringify({
  hasLoadMore: Array.from(document.querySelectorAll("button")).some(b => b.textContent.trim() === "Load more"),
  postCount: (document.body.innerText.match(/feed post/gi) || []).length,
  bodyLength: document.body.innerText.length
})
```

---

### Step 3B — Expand All "…more" Buttons (Critical)

LinkedIn truncates long posts with a **"…more"** button. Complaint/alert content may be
hidden behind it. Before scanning, find every "…more" button on the page and click them
all — repeat until zero remain.

**⚠️ CRITICAL: Do NOT run this as a single `browser_eval` — CDP will time out.**
Run it as an **agent-side loop**:

```
AGENT LOOP:
  1. browser_eval → find & click ALL "…more" buttons at once:
     Array.from(document.querySelectorAll("button"))
       .filter(b => b.textContent.trim() === "… more")
       .forEach(b => { b.scrollIntoView({behavior:"instant",block:"center"}); b.click(); })
  2. browser_eval → count remaining:
     Array.from(document.querySelectorAll("button")).filter(b => b.textContent.trim() === "… more").length
  3. If count > 0 → go to step 1 (buttons that appeared after expansion)
  4. If count === 0 → proceed to Step 4

✅ VERIFICATION (required before moving on):
  browser_eval → Array.from(document.querySelectorAll("button")).filter(b => b.textContent.trim() === "… more").length
  Result must be: 0
  If > 0 → you DID NOT finish Step 3B. Resume the loop.
```

> ⚠️ **Why this matters:** On LinkedIn, posts from non-connections or posts with long text
> are truncated by default. If you skip this step, the complaint keyword scanner in Step 4
> will only see the first few lines of each post and may miss grievance content hidden
> below the fold. Always expand **all** posts before scanning.

**Edge case — no "…more" buttons found:**
If all posts are already fully visible (short posts, or all from connections), the loop
exits immediately. Proceed to Step 4 without delay.

---

### Step 4 — Scan Posts for Complaint/Alert Keywords

Split page text by `"Feed post"` and check each section against the alert keyword list.

```javascript
const body     = document.body.innerText;
const sections = body.split(/feed post/i);

// Merge user-provided complaint keywords with this default list
const alertKeywords = [
  "complaint", "concern", "incident", "fraud", "scam",
  "harass", "grievance", "escalat", "refund", "lawsuit",
  "abuse", "threat", "intimidat", "unfair", "cheat",
  "worst", "terrible", "sue", "ombudsman", "consumer court",
  "cheated", "pathetic", "disgusting", "negligence", "loot",
  "robbed", "helpless", "no response", "ignored", "disappointing"
];

const matchedSections = sections
  .map((s, i) => ({ index: i, text: s }))
  .filter(({ text }) => {
    const lower = text.toLowerCase();
    return alertKeywords.some(k => lower.includes(k));
  });

return `Found ${matchedSections.length} matching posts`;
```

---

### Step 5 — Extract Full Details for Each Matching Post

For each matched post section:

#### a. Get Post Link

1. Find the 3-dots menu: `aria-label` containing `"Open control menu for post by [name]"`.
2. Click it → click **"Copy link to post"**.
3. Read clipboard: `await navigator.clipboard.readText()`.
4. If clipboard is blocked, extract from DOM anchor:

```javascript
const postAnchors = Array.from(
  document.querySelectorAll("a[href*='/posts/'], a[href*='/feed/update/']")
);
const postUrl = postAnchors.length > 0 ? postAnchors[0].href : "unavailable";
```

#### b. Extract Post Content

From the post section text, capture:
- Author name and headline
- Timestamp
- Full post body
- Hashtags
- Reaction count and comment count

#### c. Visit Author Profile

1. Click the author's `<a href="/in/...">` link.
2. Wait **4 seconds** for the profile page to load.
3. Capture profile URL, connections, and followers:

```javascript
const profileText   = document.body.innerText;
const connectMatch  = profileText.match(/(\d[\d,+]+)\s*connections?/i);
const followerMatch = profileText.match(/(\d[\d,+.KkMm]+)\s*followers?/i);

const connections = connectMatch  ? connectMatch[1]  : "unavailable";
const followers   = followerMatch ? followerMatch[1] : "unavailable";
const profileUrl  = window.location.href;
```

4. Wait **2 seconds** before navigating back.

#### d. Return to Search Results

```javascript
window.history.back();
await new Promise(r => setTimeout(r, 3500));
```

If filter state is lost after `back()`, re-navigate to the same pre-filtered URL from Step 1.
No need to re-click any filters — just re-open the URL.

> ⚠️ Wait **2–3 seconds between visiting each profile** to avoid session flags.

#### e. Store Result

```javascript
allResults[keyword] = allResults[keyword] || [];
allResults[keyword].push({
  author     : "...",
  profileUrl : "...",
  connections: "...",
  followers  : "...",
  postLink   : "...",
  type       : "Complaint / Concern / Incident",
  summary    : "One-line description of what the post is about"
});
```

---

### ✅ Per-Keyword Completion Checklist (MANDATORY — do not skip)

Before leaving a keyword, confirm ALL of the following. If any check returns the wrong answer, **do not proceed** until it is fixed.

| # | Check | Tool | Expected |
|---|-------|------|----------|
| 1 | "Load more" button is gone | `browser_eval` — check: `Array.from(document.querySelectorAll("button")).some(b => b.textContent.trim() === "Load more")` | `false` |
| 2 | "…more" buttons are gone | `browser_eval` — count: `Array.from(document.querySelectorAll("button")).filter(b => b.textContent.trim() === "… more").length` | `0` |
| 3 | Keyword scan completed | Stored in `allResults[keyword]` | Array present |
| 4 | Cooldown observed | 60–90s wait before next keyword (skip for first keyword) | Done |

Only when all 4 pass, proceed to the next keyword.

---

### Step 6 — Keyword Complete → Log + Cooldown

```javascript
console.log(`✅ "${keyword}" done. Found ${allResults[keyword].length} complaints. Cooling down...`);

const cooldown = 60000 + Math.random() * 30000;
await new Promise(r => setTimeout(r, cooldown));
```

---

## Final Step — Compile All Results

```markdown
## ✅ LinkedIn Social Listening — Full Report

**Keywords searched:** bajaj finance, bajaj finserv, bajaj emi
**Filters applied:** Posts | Past 24 hours | Latest (all via URL)
**Total complaints found:** N

---

### 🔍 Keyword: "bajaj finance"

| # | Author | Profile | Connections | Followers | Post Link | Type | Summary |
|---|--------|---------|-------------|-----------|-----------|------|---------|
| 1 | Name | [Profile](url) | 500+ | 1.2K | [Post](url) | Complaint | Brief... |

---

### 🔍 Keyword: "bajaj finserv"

| # | Author | Profile | Connections | Followers | Post Link | Type | Summary |
|---|--------|---------|-------------|-----------|-----------|------|---------|
| 1 | Name | [Profile](url) | 300 | 450 | [Post](url) | Concern | Brief... |

---

### 📋 Master Compilation (All Keywords Combined, Deduped by Post URL)

| # | Keyword | Author | Profile | Post Link | Type | Summary |
|---|---------|--------|---------|-----------|------|---------|
| 1 | bajaj finance | Name | [Profile](url) | [Post](url) | Complaint | Brief... |
| 2 | bajaj finserv | Name | [Profile](url) | [Post](url) | Concern | Brief... |
```

Deduplicate the master table by post URL. If the same post appears under multiple keywords,
keep the first occurrence and note other matching keywords in the Summary column.

---

## Delay Reference

| Action                                  | Delay                          |
|-----------------------------------------|--------------------------------|
| After `openwork_browser_open_url`       | 5 seconds                      |
| After verification retry                | 5 seconds                      |
| Between "Load more" clicks (Step 3)     | 4–6 seconds (randomised)       |
| **Between "…more" clicks (Step 3B)**    | **2–3 seconds (randomised)**   |
| Between visiting each author profile    | 2–3 seconds                    |
| After `history.back()` from profile     | 3.5 seconds                    |
| **Between keyword searches (Step 0/6)** | **60–90 seconds (randomised)** |

> Filters no longer need their own delays — they are applied instantly via the URL.

---

## Error Handling

| Situation                         | Action                                                                        |
|-----------------------------------|-------------------------------------------------------------------------------|
| LinkedIn login wall               | Stop. Notify user. Wait for confirmation before continuing.                   |
| CAPTCHA detected                  | Stop. Notify user. Wait for confirmation before continuing.                   |
| Page doesn't load after 2 retries | Skip keyword, log error, move to next                                         |
| 0 results for keyword             | Log "No results for [keyword]", move to next                                  |
| "Load more" never appears         | Assume all results loaded, proceed to Step 3B                                 |
| No "…more" buttons found          | All posts already fully visible — proceed to Step 4                           |
| "…more" button click doesn't expand content | Log warning, continue to next "…more" button                        |
| Profile page doesn't load         | Log "unavailable" for connections/followers, continue                         |
| Clipboard blocked                 | Use DOM anchor fallback to extract post URL                                   |
| Filter pills missing after load   | Re-navigate to the same pre-filtered URL — do not click filters manually      |
| Filter state lost after `back()`  | Re-navigate to the same pre-filtered URL from Step 1                          |

---

## Notes

- **All 3 filters are in the URL** — never click Posts, Date posted, or Sort by manually.
- **Re-navigating to the URL always restores filter state** — use it as the recovery mechanism
  for any situation where filters appear to be missing.
- **Step 3B is mandatory** — LinkedIn truncates all non-connection posts with "…more".
  Scanning without expanding first will miss hidden complaint content.
- Always randomise delays — fixed delays are easier for LinkedIn to detect.
- Prefer `browser_eval` over `browser_snapshot` for all DOM interactions.
- The `allResults` object must persist across all keyword iterations — compile only at the end.
- Complaint keywords are case-insensitive — always `.toLowerCase()` before matching.
- If a post matches multiple searched keywords, deduplicate by post URL in the master table.
- The "…more" expansion loop terminates when no more "…more" buttons remain in the DOM.
  It is safe to run even if no truncation exists — it simply exits immediately.
- **Agent-side loops, not browser-side loops** — Step 3 and Step 3B use separate `browser_eval`
  calls per iteration (controlled by the agent), NOT a single `async/await` eval. CDP has a
  timeout that kills long-running async scripts.
- **Per-Keyword Checklist is mandatory** — run it every keyword. If any check fails, fix it
  before moving on. Do not skip or shortcut.
