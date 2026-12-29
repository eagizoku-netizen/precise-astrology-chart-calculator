# Precise Astrology Chart Calculator

An MCP server for Claude/Cursor users who work with astrology charts and
need the astronomy computed exactly, not approximated by a language model.

Give a birth date, time and place (or two people for synastry) and it
returns, computed with a real ephemeris:

- Natal chart: planetary positions to the arc-minute, houses, aspects with
  orbs, and retrograde flags
- Transits for a date range you choose, and synastry/composite aspects
  between two charts
- A saved chart token for each client or chart: keep it, pass it back next month and get this month's transits against that exact chart, plus what changed since last check. Nothing is stored server-side; the token is yours
- Every value as structured data Claude can then interpret with you,
  instead of Claude guessing positions it cannot calculate

Who Pro is for: astrologers, app builders and serious hobbyists who cast
charts weekly and need positions they can trust inside their AI workflow.
If you cast one chart occasionally, the free tier (or a free chart
website) is enough.

Free: 10 charts per month. Pro: $5/month or $50/year for 1,000
charts/month, cancel anytime. Works inside Claude or Cursor via MCP.

## FAQ

- Can't Claude just calculate my chart? Language models approximate
  planetary positions and are often wrong by degrees. This computes them
  from an ephemeris and hands Claude exact numbers to interpret.
- Does it interpret the chart for me? No. It returns precise positions,
  houses and aspects; interpretation stays with you and Claude.
- Which house systems? Placidus, Whole Sign and Equal, selectable per
  chart.
- Can I cancel? Yes, anytime; the free tier remains available.

## Limits, stated plainly

- Calculation only: no readings, no predictions, no compatibility scores.
- Birth time unknown means houses and Moon position are labelled
  approximate, never silently assumed.


## Use it

Hosted on MCPize: https://mcpize.com/mcp/precise-astrology-chart-calculator

Free: 10 calls/month. Pro: 1,000 calls/month, $5/month or $50/year.

Remote endpoint: `https://precise-astrology-chart-calculator.mcpize.run/mcp`
