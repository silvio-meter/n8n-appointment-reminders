# Appointment Reminders for Small Businesses (n8n)

A self-hosted n8n workflow that sends a polite reminder the day before a booked appointment. It reads rows from a Google Sheet, emails the client by Gmail, and writes the result back to the same row so nobody is reminded twice.

If an appointment for tomorrow has no valid email, the workflow does not guess. It emails the owner and marks the row `ZA PROVJERU` for a person to check.

## How it works

1. **Schedule Trigger** runs every day at 09:00 in `Europe/Zagreb`. **Manual Trigger** lets you click **Execute workflow** in the editor, or run `n8n execute --id=<workflow-id>` from the CLI, to run it once immediately.
2. **Ucitaj termine** reads every row from the Google Sheet tab `Termini`.
3. **Filtriraj sutrasnje termine** keeps only rows where all of this is true:
   - `datum` is tomorrow (computed in `Europe/Zagreb`, as `YYYY-MM-DD`)
   - `status` (trimmed, lowercase) is `zakazano`
   - `podsjetnik_poslan` (trimmed, uppercase) is not `DA` and not `ZA PROVJERU`
   It then checks the `email` format, sets `kontakt_valjan` to `true` or `false`, and (when the email is valid) builds a short formal Croatian reminder (`Vi`) with the client name, service, date (`DD.MM.YYYY.`), time (`HH:MM`) and the business name.
4. **Ima li valjan email?** splits the work in two:
   - If the email is valid, **Posalji podsjetnik** sends the Gmail message to the client, then **Oznaci kao poslano** updates that row (`podsjetnik_poslan = DA`, `poslano_u` = the time in `Europe/Zagreb`).
   - If the email is missing or invalid, **Obavijest za provjeru** emails `YOUR_OWNER_EMAIL` with the appointment ID, client name, time and the reason, then **Oznaci za provjeru** updates that row (`podsjetnik_poslan = ZA PROVJERU`, `napomena = Nedostaje ili nije ispravan email`).
5. Rows already marked `DA` or `ZA PROVJERU`, and rows that are not tomorrow, are left untouched. That is what stops a second reminder.

The Google Sheets update nodes always read `id_termina` from **Filtriraj sutrasnje termine**, not from the Gmail output. Gmail send replaces the item JSON with its own response, so a later node must not rely on `$json.id_termina`.

## Sample data

The files in `samples/` are clearly fictional and labelled `PRIMJER / TESTNI PODACI`. They are not real appointments. The names and `@example.com` addresses are placeholders.

The sample dates treat **30.11.2026.** as "today", so **01.12.2026.** is tomorrow and **03.12.2026.** is three days later. When you test this live, change those dates in the sheet so that "tomorrow" is the real next day in `Europe/Zagreb`.

- `samples/termini-primjer.csv`: five starting rows to paste into the `Termini` tab.
  - `T-001` and `T-002`: valid appointments tomorrow (`zakazano`, `podsjetnik_poslan = NE`). The workflow should email the client and set `DA`.
  - `T-003`: tomorrow, but `podsjetnik_poslan = DA` already. Skipped, to show that a reminder is never sent twice.
  - `T-004`: tomorrow, with an invalid email. The owner gets an alert and the row becomes `ZA PROVJERU`.
  - `T-005`: a valid appointment three days later. Skipped, because the date is not tomorrow.
- `samples/primjer-izlaza.csv`: the same five rows after a run at 09:00 on 30.11.2026. In a live test, `poslano_u` will be the actual run time.

`@example.com` addresses will not reach a real inbox. For an end-to-end test, temporarily put your own address in `T-001` and `T-002`, and your owner address in `YOUR_OWNER_EMAIL`.

## Run it yourself

1. Start n8n with Docker:
   ```
   docker run -d --name n8n -p 5678:5678 -e GENERIC_TIMEZONE=Europe/Zagreb -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```
2. Open http://localhost:5678 and import `workflow.json`.
3. Create a Google Sheet with a tab named `Termini` and this exact header row:
   ```
   id_termina, ime, email, usluga, datum, vrijeme, status, podsjetnik_poslan, poslano_u, napomena
   ```
   Paste the rows from `samples/termini-primjer.csv` (and adjust the dates if you are not testing against 01.12.2026.).
4. Add your own credentials and replace the placeholders:
   - Google Sheets OAuth account. Put the spreadsheet ID in `YOUR_GOOGLE_SHEET_ID` (in **Ucitaj termine**, **Oznaci kao poslano** and **Oznaci za provjeru**).
   - Gmail OAuth account (used to email the client and the owner).
   - Put your own review address in `YOUR_OWNER_EMAIL` in **Obavijest za provjeru**.
   - Put the visible business name in `YOUR_BUSINESS_NAME` at the top of **Filtriraj sutrasnje termine**.
5. Click **Execute workflow**. You do not have to wait until 09:00. Check the `Termini` tab against `samples/primjer-izlaza.csv`, and check the sent Gmail messages.

To run every morning automatically, save and publish the workflow.

## Optional production changes

This demo uses Gmail so you can test it without a paid SMS account. In production you can swap **Posalji podsjetnik** for an SMS node (Twilio, Infobip or similar). Add a `telefon` column, keep the same filter and the same `DA` / `ZA PROVJERU` write-back, and send the text of `poruka` as the SMS body.

You can also replace the sheet with a Google Calendar trigger or a Calendar read, if that is where you already keep appointments. The reminder text, the idempotency flag and the owner alert can stay the same.

## Tools

n8n (self-hosted, Docker), Schedule Trigger, Google Sheets, Code nodes, If logic, Gmail.

## Author

Silvio Meter, LOGOSOM, Osijek, Croatia. [LinkedIn](https://www.linkedin.com/in/silviometer/)
