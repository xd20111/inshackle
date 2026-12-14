# ☠ Inshackle — *Here Lies a Ghost* ☠

> *"It was born in the back rows of a college lecture hall, in the golden-dark age when
> Instagram's gates were still made of glass. For a while, it walked through walls.
> Then the walls learned its name."*

**Status: `DEAD` — archived relic. Does not run. Kept as a tombstone.**

![Inshackle v2.0 banner and menu](assets/inshackle-banner.png)

Inshackle (v1.0, ~2019) was a single Bash script that spoke to Instagram in a language the
app was never supposed to hear — its **private mobile API**. It tracked who unfollowed you,
pulled down stories, saved posts, follower and following lists, profile data. It was a
student's weapon forged out of curiosity and too many late nights.

Today it is a corpse. This repo is its grave marker. Read on if you want the story of what it
could do — and how it died.

---

## ⚔️ Its arsenal (every feature it once had)

| # | Feature | What it did in its prime |
|---|---------|--------------------------|
| 01 | **Unfollow Tracker** | Took a snapshot of an account's followers, then on the next run compared the new list to the old one and named everyone who had walked away. |
| 02 | **Increase Followers** | Followed a fixed list of ~23 celebrity accounts, waited 60 seconds, unfollowed them all, and looped forever — hoping the noise would pull strangers in. |
| 03 | **Download Stories** | Pulled the current story reel (photos and videos) of your account or any account you could see. |
| 04 | **Download Saved Content** | Crawled your whole "Saved" collection page by page and downloaded every image and video. |
| 05 | **Download Following List** | Paged through an account's following list and saved every username to a backup file. |
| 06 | **Download Followers List** | Paged through an account's followers and saved every username, plus the raw API responses. |
| 07 | **Download Profile Info** | Dumped an account's full profile data and downloaded its profile pictures. |
| 08 | **Activate Unfollower** | Backed up your following list, then unfollowed every account on it one by one, stopping at the first error. |
| — | **Session reuse** | Saved the login cookie per user (`cookie.<username>`) so it never had to ask for the password twice. |

Every one of these is dead now. The menu still opens — and then the gates stay shut.

---

## ⚰️ How it died (the post-mortem)

Nothing lasts in the dark. Instagram grew up, grew teeth, and came hunting.

- **The secret key rotted.** The hardcoded `ig_sig` key and `ig_sig_key_version=4` belong to
  a 2018 version of the app. Instagram changed how requests are signed years ago. Every
  signed call Inshackle makes now dies at the door — rejected, unsigned, unwanted.
- **The doors were bricked up.** `/api/v1/accounts/login/`, the `si/fetch_headers` CSRF
  trick, and the other private endpoints no longer answer the way the script expects.
- **The graves were emptied.** The `profilePage_[0-9]*` marker it dug for in profile HTML is
  gone. The scraping returns nothing but silence.
- **The guards never sleep.** Even if the signing were resurrected, modern Instagram hunts
  automation relentlessly. Anything that moved like Inshackle would be flagged and buried.

So it sits here, cold. A beautiful, broken thing from a wilder internet.

---

## 🕯️ Why keep a dead tool?

Because it's history. This repo is preserved as a **portfolio artifact and a tombstone** — a
record of a college project that once reverse-engineered a private API and won, before the
platform closed the door forever. It is **not maintained**, **does not work**, and is **not
meant to be used against Instagram** today. Study it. Learn from it. Don't deploy it.

---

## 🔥 Calling all gravediggers

**If anyone out there dares to bring this back to life — let's do it.**

Fork it. Open an issue. Reach out. If you want to resurrect Inshackle — or build something new
and *legitimate* on top of its bones (think the official Instagram Graph API, for your own
account, within the rules) — the torch is yours to carry. The old magic is dead, but the
curiosity that made it never has to be.

---

## 📜 Credits & License

- Published, maintained and laid to rest by **@xd20111** — instagram.com/xd_20111
- v2.0 banner and archive by **@xd20111**
- Based on original code by @linux_choice, under GPLv3
- Released under the terms in [`LICENSE`](LICENSE) (GPLv3).

*Rest in pieces, Inshackle. 2019 – whenever Instagram rotated that key.* ☠
