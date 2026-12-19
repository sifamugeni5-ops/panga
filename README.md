# Panga

Scheduled payments for Rwanda (RWF). Pay rent, electricity and water automatically from MTN Mobile Money.

## Files

- `index.html` is the login screen. Any 9-digit number works for now.
- `app.html` has Home, Activity, Profile and the schedule-a-payment flow.

## Run it

```bash
python3 -m http.server 3000
```

Then open `http://localhost:3000`. In GitHub Codespaces, open port 3000 from the **Ports** tab.

## Notes

- Payments are demo data, saved in the browser (localStorage) until the backend exists.
- Next step: backend for MTN Mobile Money pulls and payment schedules.
