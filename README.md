# QueueHawk

[Website](https://chetan864.github.io/queuehawk/) · [Watch it in one minute](https://youtu.be/goWLlzIzm0k) · [API](https://chetan864.github.io/queuehawk/api.html) · [Python package](https://pypi.org/project/queuehawk/)

**No more crowd at your counter.** Customers scan a QR code, get a token on their phone and sit down. Staff call the next person with one tap.

For clinics, salons, food stalls, service centres and any other place where people wait.

## How to use it

1. Open the [staff page](https://chetan864.github.io/queuehawk/staff.html), sign in with Google and type your place's name.
2. Print the QR code poster and stick it at the counter.
3. Customers scan it, type a name and get a token. There's no app to install.
4. Tap once to call the next person. Their page turns yellow: "It's your turn."

It also has a waiting room TV screen, several counters, waiting-time estimates, one-tap WhatsApp and SMS from your own phone, and reports.

## Prices

| | Free | Pro |
|---|---|---|
| Price | 0 | $3.99 a month or $39 a year (₹371 or ₹3,622 in India), plus tax |
| Tokens a day | 30 | 1,000 |
| Queues | 1 | 5 |
| People, with you | 2 | 10 |
| Appointments and API | No | Yes |
| Reports | 7 days | 90 days |

These prices are for the basic version. It can be customised to work with any database or system you use, priced separately. Support for very large numbers of customers can be added on request.

## What's in this repository

| Folder | What it is |
|---|---|
| The files here, `icons/`, `media/` and `vendor/` | The website and the app's pages |
| [`server/`](server) | The server: a Cloudflare Worker with a D1 database, its tests and setup steps |
| [`python/`](python) | The free `queuehawk` Python package for the API |

No passwords or keys are kept here.

Suggestions are welcome in [issues](https://github.com/chetan864/queuehawk/issues). The whole QueueHawk app is for sale; contact details are on the [website](https://chetan864.github.io/queuehawk/).
