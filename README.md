# Hitchen HQ

The Hitchen family app: work days and call-outs, Viki's shifts and overtime pay, bills, budget, savings goals and the car. It installs on a phone's home screen and keeps working offline with the last saved copy.

## How it works

- `index.html`: the whole app.
- `manifest.webmanifest`, `sw.js`, `icons/`: what makes it installable as an app (PWA).
- Data lives in the Supabase project **hitchen-hq**, in one table called `docs`. Only signed-in family accounts (listed in the `allowed_users` table) can read or change it. This repository holds code only, no family data.

## Install on a phone

1. Open the GitHub Pages address in Safari (iPhone) or Chrome (Android).
2. iPhone: Share → Add to Home Screen. Android: menu → Install app.
3. Open it from the home screen and sign in with your username and password. Change your password any time in Settings (the gear icon).

## The girls

Family → Aalish / Grayse: Isle of Man school term dates (public DESC dates in `SCHOOL_YEARS` in `index.html`; add next year's each summer), activities with drop-off and pick-up, childcare gaps (days the girls are off school while both parents work, with who's covering), pocket money and phone, jobs and stars, savings pots, achievements and reports, and height and weight. "Hand her the phone" opens her own corner (jobs, savings, wishes); press and hold at the bottom to leave it. Their figures live in the private database (`kids/<name>`, `state/cover`), never in this repository.

## Dinners

Money → This month → Dinners plans the week's tea, saves meals with their ingredients, adds them to the shopping list and compares the cost with the week's food shop (`meals/main`).

## Year in review

Settings → Year in review, and on Home from mid-December to January: swipe through the family's year.

## Chris's hours

Family → Chris → Hours & leave shows Chris's hours balance (Saturdays in, minus time short), holiday left and a link to the report for his manager. Tap Log time to add a Saturday or a short day. The figures are stored in the private database as `state/hours`, never in this code.

## Car trips

Export your journeys from the Land Rover app (each export holds up to 300 trips, so do a few) and tap Import car trips on Chris → Hours & leave. Duplicates are ignored. The import fills in work days on the calendar, adds Saturdays and short days to the hours balance, lists weekdays the car didn't go to work so you can say what they were, and keeps a day-by-day car log. The work location and the log are stored privately (`settings.chrisWork`, `state/carlog`). Car → Fuel and costs shows what the driving really costs from that log. The Sunday evening notification on the first Sunday of the month gives Chris his hours balance and nudges for a new export when the log is a month old.

## Holiday plans

A suggested holiday plan (`state/leaveplan`) shows on Leave → Chris for its year, with a year-at-a-glance strip and a Book button for each block.

## Trip drive plans

A trip can carry `drive` (day-by-day legs) and `alerts`; they show as The drive on the trip, with a fuel estimate.

## Trip photos

Every stop on The route (and every day in Day by day) has **Add photos**, which picks one or more pictures from the phone, and a **🔎** link for each place that opens a Google Images search, so you can save a picture to the phone and then add it. Photos are shrunk, stored privately in `family-files` (`trips/…`) and listed on the trip as `legPhotos` (keyed by stop or day id, so moving stops or editing a day never loses them). Tap a photo to see it full size or delete it.

## The girls' week

Each girl's page has a week planner. Add every-week things (clubs, PE, swimming, music lessons, with what to take) and one-off days (tests, school trips, shows, non-uniform days). The evening notification lists tomorrow's tests and trips and what to pack, and skips term-time clubs in the holidays.

## Ask

The sparkle button at the top asks a question in plain English. The `ask` edge function reads the family's data with your own sign-in and sends it with the question to Claude. It needs an Anthropic API key, added once in the Ask sheet and kept server-side in `app_secrets`; set a monthly spending limit in the Anthropic Console.

Ask can also add things. Tap the camera to snap a school letter, rota, appointment card or bill, or type an instruction starting with a word like "Add". Claude (Haiku, the cheap model) reads it and shows a checklist of changes; nothing is saved until you tap Add. It can add the girls' events and weekly activities, work days for Chris or Viki, shopping list items, bills and dinners.

## Holiday price watch

Treats → Holidays shows the price watch (`state/pricewatch`): a list of places for each trip, with the cheapest price at each check and a trend line. A weekly scheduled check adds new prices and writes a price-drop alert, which the evening notification sends.

## Viki's pay

Her pay rates are stored only in the private database (never in this repository) and can be changed in the app: Work → Viki → Viki's rates → Edit. On call and call-outs are paid on the 25th of the following month. The on-call claim table follows the layout of her claim form.

## Google Calendar

Home shows the next 7 days from linked Google Calendars. Add links in Settings → Google Calendar links, using each calendar's "Secret address in iCal format". The links are stored in the private database. The Supabase Edge Function `calendar` (source in `supabase/functions/calendar/`) reads them; only signed-in family members can use it.

## Notifications

Each phone turns them on in Settings (on an iPhone the app must be added to the Home Screen first). The Supabase Edge Function `notify` (source in `supabase/functions/notify/`) is called every hour by a `pg_cron` job and sends at 7am, 7pm and Sunday 7pm Isle of Man time. Each phone can also turn on the girls' reminders: pocket money day, clubs, school holidays and back to school, childcare gaps, dinners and measuring. Push keys and the cron secret live in the `app_secrets` table, which the app can't read.

## Documents

Car documents are stored in the private Supabase Storage bucket `family-files`, readable only by the family. Once opened they're kept on the phone for offline use.

## Money check

Money → Money check (and the card at the top of Home) answers one question: will the money last until payday? It takes the bank balance (typed in with Update balance, read from screenshots, or the last one on the bank payments), takes off only what is really still to come (bills the bank has not taken, Zilch not taken, food shops still to do, the last days of everyday budgets; each one is listed with a Done tick), and shows what's spare: green, amber (under £100 spare) or red (short). The page also ticks each bill off against the bank, shows each day-to-day budget against what was really spent, lists spending that has no line in the plan (tap one, then Add to the plan), totals what Zilch costs, lists every subscription with its last payment, and charts how the balance runs down after each payday. The latest balance and summary live in `state/bank`; the `moneycheck` function (source in `supabase/functions/moneycheck/`, called hourly by `pg_cron`) reads it and sends a 7am warning when it's amber or red (the "money" notification setting). The same page shows this week's spending money (weeks run Friday to Thursday), a Can we afford it? check, streaks, the cushion (a small never-touch pot, kept in `state/bank.cushion`), and after each payday a review of the month just gone with one-tap moves of under-budget money into the holiday pot. `moneycheck` also reminds on payday and Fridays and sends a Sunday 8pm summary of the week. How lines are matched to bank payments is in `MC_FIXED` and `MC_BUDGET` in `index.html`.

**Your own list.** On the Money check page, "Make our own list from this" turns what the app is counting into a list the family owns (`state/paylist`): tick a thing once it has come out of the bank or isn't happening and it stops counting, answer "Still to pay" or "Paid or not needed" for anything marked not sure, tap a name to change the amount or date, and add anything that's missing. While the current pay month has a list, Money check, the card on Home and the morning warning all use it in place of the worked-out one; "Use the app's own list" removes it. The list belongs to one pay month, so after payday the app goes back to working it out.

Things on the plan that are paid with Zilch (a Zilch purchase marked as money in, typed-in Zilch payments with the full price they covered, or a money-in line called "Paid with Zilch") only count for the part Zilch takes from the bank that month: the rest shows as "Going on Zilch, not the bank" and comes off what's still to go out. Add a purchase (the + button, Something we bought) can also be put on Zilch: pick Put it on Zilch and whose Zilch it is, and the app adds it as a Zilch purchase, so its payments show under Zilch repayments in the months Zilch takes them and the limit check still works. Changing or deleting the purchase changes the Zilch purchase with it. Christmas and birthday plans are their own budget, Presents and Christmas: a present ticked as bought in the list counts as bought, and in a month with presents due, Shopping payments (Amazon, eBay and the like) and anything filed as "Christmas and presents" count against it instead of showing as unplanned.

## Bank statements

**Import from Nationwide** (Money check → Keeping this up to date → Import, or the Spending page) reads the CSV from Nationwide's internet bank: open the joint current account, pick the dates under Transactions, tap Download transactions. It adds only the transactions the app doesn't already have (same day, amount and direction), so overlapping dates are fine and nothing is ever deleted. Each payee gets the category it already has in the loaded statements; new payees use the rules in `NW_RULES`, and every category can be changed before importing. The Balance column fills in each day's closing balance, which keeps Money check up to date. A file from a savings account, or from a different account to the first one imported, is refused. `node tests/nwimport.test.mjs` checks it with made-up figures.

Money → Budget → Import statement is the older import into the Budget's own spending list.

## Backups

Settings → Download a backup saves everything in the app as one file (on a phone it opens the share sheet, so it can go to iCloud Drive or Google Drive). Do it every so often and before big changes.

## Yearly update

Each March, after the Manx budget, the app needs that tax year's income tax and NI figures (`IOM_YEARS` in `index.html`), the next year's official bank holidays including TT race day (`BANK_HOLS`), and Viki's confirmed pay award (in the private database). Home shows a notice when any of these are missing. Years without official bank holidays use the fixed rules, without TT day.

## Checks

`node tests/pay.test.mjs` checks the take-home, pension, NI and tax engine, pay rises, paydays and bank holidays against the Isle of Man rules, using made-up figures. `node tests/nwimport.test.mjs` checks the Nationwide import. GitHub runs both on every push (Actions → Pay rules check).

## Usernames

Sign-in uses a username and password. Behind the scenes each username is stored as `<username>@hitchen.example.com`; that address is never emailed. Current accounts: `chris`, `viki`.

## Adding someone

In Supabase, open the SQL editor for the hitchen-hq project and run (swap in their username and a temporary password):

```sql
do $$
declare uname text := 'newname'; pw text := 'temporary-password'; uid uuid := gen_random_uuid(); em text;
begin
  em := uname || '@hitchen.example.com';
  insert into public.allowed_users (email) values (em);
  insert into auth.users (instance_id, id, aud, role, email, encrypted_password, email_confirmed_at,
    raw_app_meta_data, raw_user_meta_data, created_at, updated_at,
    confirmation_token, recovery_token, email_change_token_new, email_change)
  values ('00000000-0000-0000-0000-000000000000', uid, 'authenticated', 'authenticated', em,
    extensions.crypt(pw, extensions.gen_salt('bf')), now(),
    '{"provider":"email","providers":["email"]}', jsonb_build_object('username', uname), now(), now(), '', '', '', '');
  insert into auth.identities (provider_id, user_id, identity_data, provider, created_at, updated_at, last_sign_in_at)
  values (uid::text, uid, jsonb_build_object('sub', uid::text, 'email', em, 'email_verified', true), 'email', now(), now(), now());
end $$;
```

To reset a forgotten password: `update auth.users set encrypted_password = extensions.crypt('new-password', extensions.gen_salt('bf')) where email = 'chris@hitchen.example.com';`

## Updating the app

Edit `index.html`, then bump the `CACHE` name in `sw.js` (for example `hitchen-hq-v2`) so installed copies pick up the change.
