# LinX. Live in Xperience. — POC Specs

**Tagline:** It's not a coincidence. It's LinX.
**Goal:** a single-file, high-fidelity, interactive front-end POC. No backend, no auth, no real AI. All data is fictional and held in memory (resets on reload).

## 1. Product idea
LinX is a social network where the experience is the post. People discover moments, reuse concepts in their own city, join communities, and meet in real life. AI only suggests coincidences; humans decide (human in the loop). Participants are called **livers** (people who live an experience).

Objects:
- **Moment**: one event or experience (date, place, organiser, livers).
- **Concept**: a reusable idea (e.g. Food Running Club) with a permanent creator credit, editions, contributors and reach stats. Every concept is also a **community**.
- **Edition**: a local reuse of a concept (city, organiser, date, livers). Each edition has its own group chat inside the concept's community.
- **Community**: persistent identity of a concept, with an Announcements group plus one group per edition.

## 2. Design system
- Minimalist, content first, X/LinkedIn feel. ~90% black/white/grey. Violet is a rare accent.
- Tokens: violet `#7958D6`, text `#171717`, background `#FFFFFF`, secondary bg `#F5F5F5`, muted `#858585`, border `#EAEAEA`. Auto dark mode via `prefers-color-scheme`.
- Font: Inter / SF Pro. Line-style icons. Rounded cards (12–16px), no heavy shadows, no gradients.
- Wordmark: `LinX.` bold, tight letter-spacing, violet period. Primary buttons are black pills, not violet.
- Violet is used for: logo dot, active tab underline, unread badges, progress bar, contribution heatmap.
- Visuals: abstract inline-SVG illustrations per concept (route, circles, grid, waves, arcs) in muted palettes. No external images.

## 3. Layout modes (toggle in header: "Website view" / "App view")
- **App view (mobile-first):** column max 480px, sticky header (wordmark, bell, avatar), bottom nav: Home, Explore, Create (+), Messages, Profile.
- **Website view (>= 900px, LinkedIn-like):** full-width top bar (wordmark, search, centred nav with labels, bell, toggle, avatar). Grid: left profile card (225px), centre feed (max 555px), right rail (300px: world dot map + trending concepts). Feed posts are separate white cards on grey. Left column hides below 1100px. Sheets become centred modals. Default is Website view on wide screens.

## 4. Screens and behaviour
### Home (feed)
- Composer: "Share your last moment" + Post button, adds a post attached to the user's concept.
- Post (LinkedIn-style): author avatar, name, headline, time, Follow button; text; concept tag with "original by {creator}"; SVG visual; **reach strip** (countries, editions, livers, weekly growth %); counts (likes, comments, reuses) and **contributors avatar stack** (top 3); actions: Like, Comment (inline thread + input), **Organise**, Share.
- Under author: trust label ("In your circle" or "Trusted by {name}").

### Explore
- World dot-map "Scaling around the world"; ranked **Trending concepts** with growth % and reach.

### Concept page
- Visual, name, description, creator credit, Follow concept, **Organise this concept**.
- Stats: countries, editions, livers, concepts inspired; dot map.
- **Contributors** list (GitHub-style): avatar, name, bar proportional to contributions, labels Creator / Top contributor; tap opens profile.
- **Editions** list (city, organiser, date, livers) with Join. Joining adds the user to that edition's group in Messages.

### Organise flow (the core mechanic)
1. Tap Organise on a post or concept. Sheet: city, date, **Public / Private**.
2. Public: original creator is notified, you start immediately. Private: approval requested from the creator, you can prepare meanwhile.
3. Confirm: edition is added to the user's Re-organised list, concept edition and country counts increase, a group is created in Messages, user becomes a contributor (+3).
4. **Toolbox** screen with progress bar and checklist: Venue and route, Invitation page, Registration, Group chat, Budget and partners, Volunteers, Photo recap.

### Create (+)
Sheet with Moment, Concept, Community. **Concept** form (name, description) publishes: new concept, post in feed, appears on profile with the user as first contributor. Moment and Community forms may be placeholders.

### Messages (WhatsApp-like)
- One flat list sorted by recent activity mixing **direct messages, groups and communities**; filters: All, Direct, Groups, Communities. Rows: avatar, name, last message, time, unread badge.
- A community appears as one row (rounded-square avatar). Tapping it opens the **community page** listing its groups (Announcements first). Tapping a group opens the chat.
- Chat: header with back arrow, bubbles (own right/black, others left/white, sender name in groups), input + Send, Enter to send. Sending moves the chat to top.
- **New group**: "+ New group" row, optional name, pick people, creates a standalone group chat.
- Joining or organising an edition adds an edition group inside the concept's community (and Announcements if first time).

### Profile
- Cover visual, avatar, name, headline, followers / following, Follow or Edit.
- Stats: created, re-organised, participated, people reached.
- **Trust (gens de confiance):** "Trusted by N people", Trust toggle (adds to your circle), Vouch (short note from a shared experience; adds to circle); list of vouches with voucher names, "(your circle)" marker.
- **Contributions heatmap (GitHub-style):** current year, 50 weeks x 7 days, violet in 5 levels scaled to the person's own busiest day (0 = none, the max day = darkest, levels = quarters of that max, like GitHub). Header "N contributions in {year}". Hover tooltip shows **only** "N contributions on {Weekday, D Month}". Click a day: outlined cell and a panel with that day's contributions (Organised, Joined, Shared photos, Vouched, Commented, each linking to its concept; "+N more" beyond 6). "Contributes to" list below.
- User actions add real contributions today: join +1, organise +3, post +1, vouch +1.
- Tabs: Created, Re-organised, Participated (lists with concept visual).

## 5. Seed data (fictional)
- People: Léa Moreau (you), Alex Martin, Sarah Laurent, Thomas Bernard, Emma Dubois (with followers, headlines, trust counts, vouches).
- Concepts: Food Running Club, Just Dance Gatherings, Community AI Workshops, The Félix Club, Sunrise Swim Club, each with reach stats, editions and contributors.
- Messages: community groups (Announcements + edition groups), 3 direct chats, unread badges.
- Heatmap: deterministic pseudo-random data per person (seeded), different activity level per person.

### Generathon (real concept, recurring)
- Concept **Generathon**, creator **Roland Sosin**, monthly AI content hackathon in Paris. Site: https://generathon.tech/
- Past editions: #1 1-2 Aug 2026, #2 26-27 Sep 2026, #3 31 Oct-1 Nov 2026, #4 5-6 Dec 2026 (https://generathon.tech/editions/generathon-4).
- Next edition **Generathon #5, "Nouvelle annee, nouvelle vie"**, 9-10 Jan 2027, Paris, 80 places, on validation. Event page (French) with full description, rules, practical info and programme; links to https://generathon.tech/participer and https://generathon.tech/editions/generathon-5.
- **Participer** puts the user on a waiting list ("En attente"); the organiser validates in an "organiser view" on LinX. Validation adds the user to the Generathon community group chat. Users should also register on the Generathon site in parallel.

- **Locked concept:** Generathon is protected. Organise buttons read "Ask to organise" until validated. Asking opens a sheet that sends a **message request** to Roland Sosin (a DM marked "Message request - pending", sending disabled until accepted). In the organiser view Roland can Accept (user becomes ambassador, DM becomes normal with a welcome message, Organise flow unlocks) or Decline (request removed).

## 6. Principles to respect
- Human in the loop: AI suggestion card ("You have experiences in common with Sarah") with Say hello and Dismiss; nothing automatic.
- Privacy by design: per-experience visibility (Everyone, Connections, Close Friends, Only me); public vs private organising.
- Credit stays with the original creator; concepts can branch with no single definitive version.
- Value contribution, not popularity.

## 7. Technical constraints
- One self-contained HTML file: inline CSS + vanilla JS, no framework, no CDN, no network calls, no localStorage. State in one in-memory object; re-render function after each action.
- Responsive and accessible: focus outlines, aria-labels on icon buttons, readable contrast.
- Fictional names and figures only; label them as illustrative.

## 8. Acceptance checklist
- [ ] Wordmark `LinX.`, neutral palette, violet only as listed.
- [ ] App/Website toggle works and layouts match section 3.
- [ ] Post: like, comment, organise, share, follow work; reach strip and contributors stack visible.
- [ ] Organise flow (public/private) creates edition, group chat, contribution, toolbox.
- [ ] Concept publish works end to end.
- [ ] Messages: flat list, filters, community page, chat, new group.
- [ ] Profile: trust/vouch, violet heatmap with hover count+day only, click-for-detail panel, tabs.
- [ ] Contributors list on concept pages.

## 9. Deployment (static)
GitHub Pages: put the file at the repo root as `index.html`, enable Pages on the default branch.
