=== Veezi for WordPress ===
Contributors: daylesfordcinema
Tags: cinema, veezi, showtimes, film, elementor
Requires at least: 6.5
Tested up to: 7.0
Requires PHP: 8.2
Stable tag: 0.7.0
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Publishes a cinema's Veezi programme as WordPress content — films, sessions, posters and booking links.

== Description ==

Your cinema's programme already exists, in Veezi. This plugin reads it and turns
it into ordinary WordPress content, so your website follows the ticketing system
instead of being retyped from it every week.

Films become posts. Screenings become posts. Posters land in your media library.
Booking links point at your own Veezi checkout. From there you build the listings
with whatever page builder the site already uses — the plugin's own settings
screen carries only the decisions that need a human.

The integration is strictly read-only. Ticket sales, seat selection and payment
all stay in Veezi: the plugin links out to your own booking pages and never
handles a transaction.

= Getting started =

1. Activate the plugin.
2. In Veezi Back Office, go to Settings → Web and copy your access token.
3. In WordPress, go to Settings → Veezi, paste it in and press "Save settings".
   The page comes back naming the cinema you are connected to.
4. Press "Sync now", or wait — the programme syncs by itself every hour.

New "Films" and "Sessions" menus appear in the sidebar. If films are listed there
with their posters, everything after that is page building.

= What you can build =

Four listings, all from ordinary page-builder widgets bound to the fields this
plugin adds:

* Now Showing — a grid of the films you can buy a ticket for.
* What's on — every upcoming screening in order, grouped by day, for the visitor
  with a free Thursday rather than a film in mind.
* Coming Soon — films you have scheduled but not yet put on sale. Off until you
  turn it on; see below.
* A page for every film, at /film/its-name/, with its credits, screenings,
  synopsis and trailer.

Four importable starter templates ship with the plugin, one for each, with every
field already bound. There are links to them on Settings → Veezi. Import one and
restyle it rather than starting from an empty canvas.

= Fields you can bind =

Eleven entries appear in Elementor's dynamic-data picker under "Veezi Programme":
poster, runtime, classification, genre, cast and crew, trailer link, film title,
session time, availability, booking link, and a "nothing scheduled" sentence for
when the cinema is between seasons.

They read whichever record is being rendered, so the same card works inside a
loop and on a film's own page with nothing to configure, and duplicating a
template behaves exactly like the one you copied. All of them answer on both
kinds of record, so a row of a "what's on" listing can carry the poster, rating
and genre of the film it screens and not only its time.

Three carry controls: Session Time takes a date format, Cast and Crew takes a
role (director, screenwriter, producer or actor, or everyone), and Availability
takes the wording of its three badges.

A card also needs every time that film screens, which is a list inside a list:
loop widgets cannot nest and one field can offer only one value. So the plugin
ships one widget of its own, "Session Times", which lists a film's remaining
screenings with a booking link for each. A screening nobody can book stays in the
list, marked, with no link.

= Getting the order right =

Set every loop grid's sort to "Menu Order", ascending. The plugin numbers films
by when they next screen and screenings chronologically, and writes those numbers
into that field. Left on the default you get publication date, which for synced
content is whenever the sync happened to create the record — a meaningless order
that reports no error anywhere.

= Filtering sessions by date and weekday =

Elementor Pro can filter the What's on loop without ACF or custom query code.
Add a Taxonomy Filter widget, point Selected Loop Grid at the Sessions grid, and
choose "Session Dates". Add a second filter pointed at the same grid and choose
"Session Weekdays". The plugin derives both from each screening in the cinema's
own timezone and keeps their choices in calendar order.

The loop grid must have its source configured directly as Sessions. Elementor's
Taxonomy Filter does not work when the grid uses Current Query. The generated
terms are sync-owned like the sessions themselves and should not be edited by
hand.

= Now Showing =

Under Settings → Veezi → Now Showing, set "How far ahead" to list films with a
session on sale within that many calendar days in the cinema's timezone. Enter
0 for today only or leave the field blank to include all dates. Save and press
"Sync now" to apply the change. Sessions on sale remain visible in What's on
and on film pages.

= Coming soon =

Veezi holds next season as well as this week. Sessions that are scheduled but not
yet selling are called planned, and no planned screening is ever published: a
planned session is not an announcement, and its time can still change.

Two controls on Settings → Veezi decide whether to talk about those films anyway —
whether to publish what is coming, and how far ahead to look, counted in whole
days in the cinema's own timezone and defaulting to a fortnight. A film with a
planned screening inside the horizon gets a published page and joins the Coming
Soon listing. Anything beyond the horizon waits, and appears when the horizon
reaches it.

What that never does is name a date. A coming-soon film carries no screening
times, no "next screening" and no booking link — it is poster, title, details and
"On sale soon" — because a date a visitor could plan around is exactly what the
cinema has not committed to yet. Dates appear when the sessions go on sale in
Veezi. At the next sync, the film leaves Coming Soon and joins Now Showing if
it has a session on sale within that listing's window.

Switching it on is an announcement, so the screen says so. It is reversible:
switch it off and the next sync takes it all back. A planned screening never
carries a booking link, because Veezi has none to give. And a film with anything
on sale is ineligible for Coming Soon, even if its on-sale dates are beyond
the Now Showing window.

= Keeping the programme up to date =

A sync runs hourly on WordPress's cron, so nobody has to remember anything, and a
host that drives that queue externally refreshes a site nobody has visited.
Settings → Veezi shows when the programme last synced and what that run did, when
the next one is due, and has a "Sync now" button for the last-minute change. Only
one sync runs at a time; anything arriving while one is going stands aside.

The Programme section shows sync duration, PHP CPU time where available,
request peak memory, queries, post writes and poster imports. Each sync attempts
one new poster download. WordPress cron picks up additional posters one at a
time through veezi_import_poster. The settings page shows how many are waiting.

= If Veezi is unreachable =

An outage at the ticketing provider does not blank the website. Every feed is
fetched before anything is written, so a failed or partial fetch stops the run and
leaves the last good programme published, ordered and complete. A visitor sees
nothing amiss; the failure is written to the server's error log and raised as an
admin notice, so the cinema finds out before a customer does. The notice goes away
by itself on the next run that works.

= Showtimes and timezones =

Veezi reports showtimes with no timezone on them. The plugin reads them in the
cinema's own timezone, which it learns from the Veezi account, so showtimes are
right even on a WordPress install whose timezone is unset or wrong. Everything
else dated on the site follows the site's timezone, so when the two disagree you
get an admin notice naming both.

= Posters =

Artwork is copied into the media library and set as the film's featured image, so
WordPress makes its own sizes from it and the cinema can reuse it in a newsletter
without going back to the ticketing system. Veezi serves one full-resolution
poster and the only smaller variant it offers is a box-office thumbnail, so
linking to the originals would cost a visitor several megabytes a page view.

= Deactivating and deleting =

Deactivating takes the scheduled sync off the queue and leaves everything else
alone. Deleting removes what the plugin configured itself with — the access token
above all — and leaves the films, sessions and posters it published, since those
have public addresses and sit in the media library like any other content.

== Installation ==

1. Upload the plugin zip under Plugins → Add New → Upload Plugin, or copy the
   folder into wp-content/plugins/.
2. Activate it.
3. Go to Settings → Veezi and paste the access token from Veezi Back Office
   (Settings → Web).
4. Press "Save settings". The screen names the cinema you are connected to.

Requires WordPress 6.5 and PHP 8.2. Elementor is free and does most of what is
described here; the loop grid and the theme builder are Elementor Pro features.

== Frequently Asked Questions ==

= Does this sell tickets? =

No. Ticket purchase, seat selection and payment stay in Veezi. The plugin renders
booking links that take a visitor to your own Veezi checkout.

= Is any sales data published? =

No, and it is designed not to be. The API returns seat counts and price card
names alongside the programme, and the plugin discards them as it reads rather
than storing them, keeping only "sold out" and "few tickets left", which is all a
visitor needs. Every API call is made server-side, so the access token — which
can read those figures — never reaches a browser.

= Will it work with my theme? =

The plugin produces content, not layout. Nothing about it is tied to a particular
theme.

= Do I need Elementor Pro? =

Not for the fields, the Session Times widget or the film records themselves,
which all work with free Elementor. The loop grid — which is what turns those
into a listing — and the theme builder are Pro features.

= I am connected but no films appear. =

Check Sessions in the sidebar. If there are drafts there but nothing published,
everything you have scheduled is planned rather than on sale. See "Coming soon"
above.

= My films are in a strange order. =

Set the loop grid's sort to "Menu Order", ascending. See "Getting the order
right" above.

= Only six films are showing. =

That is Elementor's "Items Per Page", which defaults to six. Raise it.

= Can I use this outside Australia and New Zealand? =

Yes. Veezi issues an account against one regional endpoint and the plugin
defaults to the Australia/New Zealand one; a one-line filter points it elsewhere.
The plugin's README has the snippet.

= Can I edit the films and sessions it creates? =

No — the next sync will write over your changes. Change it in Veezi instead.

== Changelog ==

= 0.7.0 =
* Reduced taxonomy updates and historical film writes during sync.
* Batched film and session lookups for Elementor grids.
* Limited poster resizing and moved additional downloads to the
  veezi_import_poster cron hook after the first download per sync.
* Added sync performance and pending poster counts to Settings → Veezi.

= 0.6.0 =
* Added: an optional calendar-day cutoff for the Now Showing film grid. Existing
  sites keep all dates eligible until a cutoff is set. Bookable sessions remain
  visible in What's on and on film pages.

= 0.5.0 =
* Added: sessions are classified by their exact date and weekday in the
  cinema's timezone, so Elementor Pro's Taxonomy Filter can narrow the What's
  on grid without ACF or custom query code.
* Added: generated date choices appear chronologically and weekday choices run
  Monday through Sunday. Dates no session uses any more are removed after a
  successful sync.

= 0.4.0 =
* Fixed: no planned screening is published, so no date the cinema has not
  committed to appears anywhere on the site. Coming-soon publication reaches the
  film — poster, title, details, "On sale soon" — and stops there.
* Changed: the chronological "what's on" listing is no longer affected by the
  coming-soon setting. It holds what can be bought, whichever way that is set.
* Changed: a coming-soon film's page and card no longer name its planned dates,
  and carry no "next screening" or session count. Dates appear when the sessions
  go on sale in Veezi.
* Fixed: the "On sale soon" wording on a coming-soon card now comes from the film
  being coming soon rather than from one of its screenings, which it no longer
  has any published one of.

= 0.3.0 =
* Changed: poster, runtime, classification, genre, cast and crew and trailer
  link now resolve on a screening as well as on a film, reading the film that
  screening is of. A row of a "what's on" listing can carry the poster and the
  details rather than only a time and a booking link.

= 0.2.0 =
* Fixed: Sessions can now be chosen as the source of a loop grid, so the
  chronological "what's on" listing can be built. It could not be before —
  the post type was missing from the builder's Source control, and a listing
  built over Films instead shows only each film's next screening.
* Added: a `veezi_now` filter for the moment the front end treats as the
  present, which is what decides whether a screening has begun.

= 0.1.0 =
* Syncs films and screenings from Veezi hourly, with posters copied into the
  media library and booking links attached.
* Showtimes read in the cinema's own timezone, not the site's.
* Eleven dynamic fields and a Session Times widget for building listings.
* A page for every film, which keeps working after its season ends.
* A chronological "what's on" listing, grouped by day.
* Coming Soon, off by default, with a configurable horizon.
* Four importable starter templates.
* Settings screen with a connection test, sync status and a "Sync now" button.
