# PhoenixEvent: status

As of December 11, 2026, at commit 8b3d74a.

This is the one place the status is written. The specification says what
PhoenixEvent is and holds every ruling. `README.md` says how to run it. This
file says what is built, tested by the owner, deployed and waiting, and it is
brought up to date in every commit that changes any of those.

## In brief

The core path of the first release is built: an organization creates an
event, forms its board, people register and are approved, and they sign up
for stations. It is live on the shared droplet with test data. What remains
for the first release is the owner's test of the newest work, one deploy, and
specification v1.10.

## By roadmap phase

| Phase | Status |
| --- | --- |
| 0. Decisions | Every decision the first release needs is settled (specification 16B.3) |
| 1. Foundation | Complete. Built October 11, 2026 |
| 2. Accounts and roles | First-release features built and tested by the owner. Bodies and the event creation permissions come in a later release (16B.2, feature 10) |
| 3. Events, boards, stations, registration | First-release features built; the newest wait for the owner's test |
| 4. Public pages, media, themes | Themes (C5) built. The rest yet to start |
| 5. Payments | Yet to start |
| 6. Chat | Yet to start |
| 7. Release validation | Yet to start |

## Features

| Feature | Commit | Owner's test | On the droplet |
| --- | --- | --- | --- |
| Organizations and sign-in (A1 to A7, E1, E2) | ebe6866 | October 22, 2026 | Yes |
| Profile (A8, A9) | 6d09666 | October 27, 2026 | Yes |
| Organization home (O1), Members (O2), Officers (O8), Change roles (D5), E3 | a6b64a3 | November 1, 2026 | Yes |
| Members (O2): roles shown event by event | 2ad0d14 | December 3, 2026 | Yes |
| Policies (O3); Create, Edit and Delete event (S1) | de2f099 | November 30, 2026 | Yes |
| Event board (S7, S8), Appoint board member (D1), Removals, Deputy Board Chair, Replace chair (D2) for the Event Chair | de2f099, b4e79d0 | To confirm (Waiting for the owner, 4) | Yes |
| Event page (screen 1) | fbb43c8 | November 30, 2026 | Yes |
| Stations (feature 7) | e15c1bf | November 30, 2026 | Yes |
| Register for event, Approval queue (S4), My registrations, Event participants (feature 6) | e15c1bf | December 2 and 3, 2026 | Yes |
| Approval queue (S4): Sort by | c924077 | None recorded | Yes |
| Invitations (D6) | f02ba11 | Waiting | Yes |
| Themes (C5, feature 9) | a41cdce | Waiting | Yes |
| Join a station with approval (feature 11; screens 7, 8, 9) | 7c99120 | December 2 and 3, 2026 | Yes |
| Resigning a seat; Replace chair (D2) for a Station Chair; filling an open Station Chair seat (migration 000015) | 8b3d74a | Waiting | Waiting |

Each "November 30, 2026" rests on one record of that date: the owner had
tested every element of Phase 3 except registration.

## Deployed

- **Address.** `https://<organization>.phoenixevent.tomsherlock.space`; the
  general address is `https://phoenixevent.tomsherlock.space`. One wildcard
  certificate, which expires March 2, 2027 and renews on its own.
- **Build.** c924077, deployed December 3, 2026. The schema is at migration
  000014. The first deploy was November 30, 2026 (a41cdce); the addresses
  have answered since December 1, 2026.
- **Data.** The development test data: 3 organizations, 71 accounts, 9 events
  and 10 registrations, counted at the December 3 deploy. The test-account
  passwords stay as they are (the owner's ruling of December 2, 2026).
- **Email.** `phoenix@tomsherlock.space` through Rackspace, since December 2,
  2026.
- **Droplet.** Shared with The Mighty Queue and tomsherlock.space.

## Waiting for the owner

1. **His test.** Invitations (D6); Themes (C5); resigning a seat, Replace
   chair (D2) for a Station Chair and filling an open Station Chair seat.
2. **His word to deploy.** 8b3d74a, which carries migration 000015.
3. **Specification v1.10.** The draft in `docs/drafts/` holds the rulings
   since November 6, 2026 and waits to go through the claude.ai project.
   `docs/specification/` is at v1.09.
4. **To confirm.** Whether his tests of November 30, 2026 covered the Event
   board, Removals and the Deputy Board Chair. An earlier record had them as
   not yet tested, and his test of Appoint board member (D1) and Replace chair
   (D2) for the Event Chair had been put off until after the review below.
5. **The review of Replace chair (D2) for the Event Chair,** which he set for
   November 20, 2026. No outcome is recorded.
6. **Officers (O8) shows roles set to Private,** for the time being, by his
   ruling of November 1, 2026. Revisit after review.

## Yet to build

- **First release.** "Set up a requested organization member account" by the
  Event Administrator or Organization Administrator (4A.11), which the
  specification marks Open.
- **Later releases (16B.2).** Who may create an event (G1 to G5); waiting
  lists, with everyone without a spot going into the pool of unassigned
  participants until then; public event pages; announcements; labels and role
  titles; payments; chat; support access; added themes (D7).

## Documents that trail the rulings

- **Wireframes in the repository.** Redrawn December 11, 2026, sources and
  pictures: the menu strip on Organization home (O1); the titles Members (O2)
  and Officers (O8) wherever a screen names them (A8, A9, D6, O7); the Event
  board with the Board members card on the left, the Chair card on the right
  and the Deputy Board Chair card below it (S2, S7, S8); Appoint board member
  (D1) with all three roles. The redrawn pictures use the Inter typeface; the
  earlier ones used the Mac's system typeface.
- **The wireframe canvas at claude.ai** still shows the earlier drawings.
- **The visual roadmap at claude.ai** and the copy in `docs/roadmap/` both
  show December 11, 2026.
