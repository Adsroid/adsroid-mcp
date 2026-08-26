# Example: Meta Ads Campaign Build

A typical exchange showing campaign creation from a single prompt.

---

**You:**
I want to launch a Meta campaign for our new skincare line. Budget is €30/day, targeting women 25-45 interested in skincare and clean beauty, US only. Objective is conversions.

**Assistant:**
*(calls Business Context to pull the account's brand identity and positioning, then a Build tool to assemble the campaign)*

I put together a draft using your brand's existing positioning (clean, dermatologist-backed, no synthetic fragrance):

- **Campaign:** Skincare_Launch_Conversions — Objective: Conversions, €30/day
- **Ad set:** Women 25-45, US, interests: skincare, clean beauty, natural cosmetics — estimated reach ~2.1M
- **Ad:** single image placeholder + primary text drafted around your "clean ingredients, visible results in 2 weeks" angle

This is created in **paused** status so you can review before it spends anything. Want me to adjust targeting, swap in a different creative angle, or turn it on?

**You:**
Looks good, but widen the age range to 25-55 and turn it on.

**Assistant:**
*(calls a Manage tool to update targeting, then to activate the campaign)*

Updated: age range is now 25-55, estimated reach ~3.4M. Campaign is now **active**. I'll check back on performance in a few days — want a check-in scheduled, or should I just report if something looks off?

---

## What happened under the hood

- The assistant pulled **Business Context** before building anything, so the generated ad copy matched the account's actual brand voice rather than a generic template.
- Campaign creation used a **Build** tool and defaulted to a paused state — nothing went live without an explicit follow-up instruction.
- The follow-up used **Manage** tools to adjust and then activate, each against the specific campaign created moments earlier in the same conversation.
