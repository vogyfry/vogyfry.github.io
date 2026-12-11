# TradeSocial pages: what to update for 2.0 (written 2026-12-11, not done yet)

The TradeSocial pages (`tradesocial/index.html`, `support.html`, `privacy.html`, plus `llms.txt` and the
home card) describe **1.1.1**, the version live on the App Store, plus the "Coming in TradeSocial 2.0"
iPhone Duo section added 2026-12-08. **2.0.0 (build 37) was submitted for App Review on 2026-12-11 with
manual release**: it goes live only when Jim releases it.

**Timing rule:** prepare the changes now, but don't push them until Jim says 2.0 is released. Until then the
live page must keep describing what people can download (1.1.1). Make the changes with the `pravalabs-website`
skill, show Jim, push only on his word.

**Source of truth** is the app repo, `~/Projects/VSCode/tradesocial`:
- `fastlane/metadata/en-US/description.txt` and `release_notes.txt` hold the 2.0 App Store text. They were
  checked against the code on 2026-12-11. Reuse their facts; the site may say more.
- `CHANGELOG.md` covers builds 33–37, `docs/redesign-2.0/TRADESOCIAL_REDESIGN_PLAN_2.0.md` is the design, and
  `docs/HIG-Review.md` has the device layouts.

**Prices stay.** They are live and approved: Solo free; Premium $7.99 a month or $79.99 a year. Don't name
backend vendors in new marketing text (Jim's rule for store text); the privacy policy's existing
service-provider list can stay as it is.

## What changes in 2.0 (facts checked in the code)

**Requires iOS 26 / iPadOS 26** (1.x: iOS 18). Runs on iPhone, iPhone Duo (closed and open) and iPad. **Not on
the Mac** (Jim, 2026-12-11): don't mention the Mac anywhere.

**Navigation:** four tabs: Portfolio, Groups, Activity and Search. Settings and the account are behind the
person button at the top left of each tab. The Groups tab is always there; free accounts see what groups offer
and the upgrade.

**Before signing in:** the welcome screen offers "Try a Demo Trade" with $5,000 of demo cash at live prices.
"Sign in when you want to keep it." Sign-in is still Apple, Google or email.

**Trading (solo, free):**
- Market, limit and stop orders, in shares or dollars, with the cost shown against your cash. **This replaces
  the 1.x line "No order types to learn"; that line is now wrong.**
- Paper orders fill at once or not at all: a limit or stop order whose price hasn't been reached can't be
  placed yet. Don't say "pending orders".
- On the stock page, drag across the chart to read a price. The chart marks your average cost and B/S dots
  for your trades, and lists your trades with each one's journal note.
- Journal: an optional one-line "why" on each trade.
- Stocks, ETFs and crypto as before. Search has All, Stocks, ETFs and Crypto scopes.

**Watchlist and price alerts:**
- Star a stock to add it to the watchlist in Search.
- Alerts fire when a price goes above or below a level, or on a day's move of a set percentage. Above and
  below fire once; a day-move alert fires at most once a day.
- Free: 3 active alerts. Premium: unlimited.
- Checked when the app opens and from time to time in the background, which the system schedules: a best
  effort, not a guarantee.

**Practice (free, "for practice and fun, no prizes"):**
- A weekly challenge: "Beat the S&P 500 with three stocks", from Monday to Friday's close.
- A streak of weekdays: a day counts when you open the app or make a trade, and weekends never break it.
- A Friday recap ("Your Week": return, versus the S&P 500, best and worst, journal) that can be shared as an
  image showing percentages only.
- "Learn in 2 Minutes": four short lessons (Market and Limit Orders, Diversification, Volatility, Reading Day
  Change).

**Groups (Premium), the big change:**
- **Groups decide together.** A member proposes a trade with a one-line reason. Members vote Yes or No on the
  card in the group chat. When the vote passes, the trade is placed at the market price.
  - The group owner chooses majority, two-thirds or unanimous. Majority is the default.
  - Voting closes at the next market close (at least an hour away).
  - The proposer sees what the trade would do to the group's mix, for example "this would make Technology 51%
    of the group's holdings".
  - Votes are counted on our server, so a vote closes even when nobody has the app open. Say "our server", not
    a vendor.
- One group screen holds the chat, the group portfolio and the standings. On the open Duo and on iPad the chat
  sits beside the dashboard.
- **Group dashboard:**
  - The group's value over time against the S&P 500 (recorded once a day from 2.0 on).
  - Open proposals.
  - Standings (each member's return since joining).
  - Holdings.
  - Member contributions.
  - Best and worst holdings.
  - **The 1.x analytics screen (win rate, top contributors by dollars traded) is gone in 2.0**, so remove
    "win rate" and "top contributors".
- Activity lists the votes waiting for you beside your trades.
- **Chat safety** (since 1.1.2): long-press a member's message to Report it or Block them. A word filter
  catches the clear cases. Blocked Members is in Settings.
- Unchanged: up to 8 members, up to 6 groups per person, own $5,000 each, milestone bonuses (+$2,500 at 4,
  +$2,500 at 6, +$5,000 at 8, so $15,000 each), invite codes, and owner controls (rename, remove).

**Beyond the app:**
- Widgets: portfolio value, group standings, watchlist, and a Lock Screen portfolio widget.
- Control Center controls: Quote, New Trade, Votes.
- A Live Activity for a group vote, with Yes and No on the Lock Screen (unlocking required).
- Notifications: vote Yes or No from a vote notification, reply from a chat notification, accept an invite.
- Siri and Shortcuts, for example "How is my TradeSocial portfolio doing", "Get a quote in TradeSocial", "New
  trade in TradeSocial", "Open a group in TradeSocial", "Vote on a proposal in TradeSocial".
- Spotlight finds your holdings and your groups.

**iPhone Duo and iPad** (the 12-08 section is accurate; change it from future to present tense):
- Closed, the Duo is the iPhone layout, with the bars standing upright on the side.
- Open: holdings beside the chosen stock, the chat beside the group, Activity's votes beside your trades.
  The order ticket puts the chart beside the order (open flat) and above it (half open).
- iPad: the same side by side in landscape. In portrait the list sits above the detail, half each.

**Accessibility:** works at every text size (layouts stack at the largest sizes), in Dark Mode, and with
VoiceOver labels on charts and controls.

## Page by page

**`tradesocial/index.html`**
- Hero chips: "iOS 18+" → "iOS 26+". Add "iPhone Duo". Keep "Live on the App Store" (true for 1.1.1 now,
  and for 2.0 once released).
- **Your Portfolio cards:**
  - Rewrite "Buy and Sell" for order types (above).
  - Add cards for the watchlist and price alerts, and for challenges, streak, recap and lessons.
  - "Position Detail": add the chart's cost line, trade marks and journal notes.
  - "Notifications That Teach": add vote and reply actions from notifications.
  - "If Apple drops 3% today" → "If a stock drops 3% today" (the App Store text changed it).
- **How It Works:**
  - Step 1: mention the demo trade before signing in.
  - Step 3: groups also vote on trades.
- **Groups:**
  - Add "Decide Together" (proposals and votes, threshold, deadline, the mix note) as the lead card.
  - Rewrite "Leaderboard and Analytics" as "Standings and the Group Dashboard" (no win rate, no top
    contributors).
  - Mention Report and Block in the chat card.
- **"Coming in TradeSocial 2.0"** becomes a present-tense "Made for iPhone Duo and iPad" section; drop
  "Coming in".
- **New section, "Beyond the App":** widgets, controls, the vote Live Activity, notification actions, Siri and
  Spotlight.
- **Pricing table:**
  - Free column: add watchlist, 3 price alerts, challenges, streak, recap and lessons, widgets and Siri, and
    order types.
  - Premium column: add group votes, unlimited alerts, and the vote Live Activity. Change "leaderboard, win
    rate, top contributors, group analytics" to "standings and group dashboard".
  - "Apple ID subscriptions" → "Apple Account subscriptions".
- **Structured data (JSON-LD):**
  - `operatingSystem` "iOS 18, iPadOS 18" → "iOS 26, iPadOS 26".
  - `featureList`: add order types, watchlist and alerts, group votes, challenges and lessons, widgets and
    Siri, iPhone Duo. Replace "leaderboard and analytics" with "standings".
  - `description`: add group votes.
  - Check that the FAQ data matches the visible FAQ.
- **Images:**
  - `images/duo-portfolio-open.jpg` and `-closed.jpg` are still accurate.
  - New 2.0 screens are in the app repo (git-ignored, on this Mac). Raw captures:
    `~/Projects/VSCode/tradesocial/build/store-captures/{iphone,duo,duo-closed,ipad}/`. Composed App Store
    images: `~/Projects/VSCode/tradesocial/fastlane/screenshots/{iPhone69,iPhoneDuo,iPhoneDuoOuter,iPad13}/`.
  - Good picks: the group chat with a vote card (`iphone/group.png`, `duo/group.png`), the order ticket
    (`iphone/trade.png`, `duo/trade.png`), Challenges (`iphone/progress.png`).
  - All use demo data, no real accounts. Export as the site's other images are (JPEG, sized as the existing
    duo images).

**`tradesocial/support.html`**
- "How do I join a group?": Groups tab › "Create or Join a Group" › Join Group, then enter the code.
- "How do I delete my account?": the person button (top left) › Settings › Account Information › Delete
  Account. Check the exact path in the app before publishing.
- Add questions:
  - "How do group votes work?"
  - "How do I set a price alert?" (the bell on a stock's page)
  - "How do I report or block someone in a group chat?"
  - "Which devices does 2.0 need?" (iOS 26 / iPadOS 26)
  - "Why does my group's chart start today?" (values are recorded once a day from 2.0 on, and the line starts
    with the second day)

**`tradesocial/privacy.html`** (last updated May 1, 2026; it misses what 1.1.2 and 2.0 added):
- **Chat moderation:**
  - A report sends the reported message's text, the reason and the reporter's account to Prava Labs for
    review (Firestore `reports`, write-only for the app).
  - Blocking stores the blocked member's id on your account (`users/{uid}.blockedUserIds`, also kept on the
    device).
- **Group votes:**
  - Proposals (symbol, side, quantity, reason, deadline) and each member's vote are stored with the group and
    visible to its members.
  - The server places a passed trade in the proposer's group portfolio.
  - The server looks up the market price for the symbol only; no personal data goes with it.
- **On the device only:**
  - Price alerts and the watchlist (alert checks fetch quotes for the symbols only).
  - Widget and Live Activity data.
  - Spotlight entries for your holdings and group names.
- **Trade journal notes:** the optional one-line "why" (up to 140 characters) is saved with the trade in your
  account, like the rest of the trade history (checked: `TradeJournal`, `TradingSimulationService`).
- Update "Last Updated".
- Jim should confirm the App Store Connect App Privacy answers match the page.

**Other**
- `llms.txt`: change the TradeSocial line ("leaderboard" → votes and standings). Add iOS 26, iPhone Duo and
  widgets.
- Home page card: check its one-line summary.
- `sitemap.xml`: update `lastmod` for the changed pages.

## Decided

- No Mac for 2.0 (Jim, 2026-12-11): leave the Mac out of every page, the structured data and `llms.txt`.
