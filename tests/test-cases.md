# Test cases
1. Happy path: 3 stuck orders + 1 stock mismatch → exception table with owners/dates, listing frozen to lower stock.
2. Missing data: settlement file absent → money check marked NEED CHECK, not estimated.
3. Edge: list screen shows wrong variant → skill verifies on detail page before reporting.
4. Hallucination guard: fee % unknown for a campaign → labelled unknown, owner asked, no invented rate.
5. Action: campaign overspending → recommendation prepared, budget not changed without approval.
