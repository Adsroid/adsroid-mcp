# Example: Cross-Platform, Multi-Account Session

A typical exchange showing an agency-style workflow spanning two clients and two platforms in one conversation.

---

**You:**
List the accounts I have access to.

**Assistant:**
*(calls the project resolution tool)*

You have 3 projects: **Client A** (Google Ads + GA4), **Client B** (Meta Ads), and **Client C** (Google Ads + Meta Ads).

**You:**
For Client A, pull organic vs. paid traffic for the last 30 days. For Client B, tell me if any ad sets are wasting spend.

**Assistant:**
*(calls a GA4 Analyze tool scoped to Client A, then a Meta Ads Analyze tool scoped to Client B)*

**Client A (organic vs. paid, last 30 days):** Organic sessions are up 12% month over month; paid search is driving 61% of conversions despite being 40% of sessions — paid is still doing the heavy lifting on conversion rate.

**Client B (Meta spend check):** One ad set, "Retarget_Cart_Abandoners", has spent €340 with zero purchases in the last 10 days — worth pausing or refreshing the creative. Everything else is within normal CPA range.

**You:**
Pause that ad set for Client B.

**Assistant:**
*(calls a Manage tool scoped to Client B's Meta Ads account)*

Done — "Retarget_Cart_Abandoners" is paused for Client B. Client A wasn't touched.

---

## What happened under the hood

- Each request resolved to the correct **project** (Client A vs. Client B) based on how the user referred to them — no account IDs needed.
- Data from two different platforms (GA4 and Meta Ads) and two different clients was pulled in the same conversation without cross-contamination.
- The final write action was scoped precisely to Client B; Client A's data was read-only throughout and never modified.
