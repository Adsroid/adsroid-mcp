# Example: Google Ads Performance Audit

A typical exchange between a user, their AI assistant, and Adsroid MCP.

---

**You:**
Give me a performance overview of all my campaigns this month, and flag any that are underperforming.

**Assistant:**
*(calls an Analyze tool to pull account-wide campaign metrics for the current month)*

I retrieved data for 8 active campaigns. Two are flagging: **Generic_Keywords** has a CPA of €94.20 against your €40 target, and **Display_Retargeting** hasn't delivered a conversion in 14 days. Want me to pause them or adjust bids first?

**You:**
Pause Generic_Keywords and lower the target CPA on Display_Retargeting to €55.

**Assistant:**
Before I proceed — here's exactly what I'll do:

1. Pause campaign **Generic_Keywords** (ID 982341)
2. Update **Display_Retargeting** target CPA: €40 → €55

Confirm to apply both changes.

**You:**
Confirmed.

**Assistant:**
*(calls Manage tools to apply both changes)*

Done. Generic_Keywords is paused and Display_Retargeting's target CPA is now €55. I'll flag it again if it hasn't recovered within a week.

---

## What happened under the hood

- The first request used a read-only **Analyze** tool — no confirmation needed.
- The second request used **Manage** tools that change live campaign settings — the assistant stated the exact changes and waited for confirmation before calling them.
- Both requests resolved automatically to the correct Google Ads account without the user specifying an account ID, based on the project already established earlier in the conversation.
