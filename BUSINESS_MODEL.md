# Business Model

Students and staff should get basic route and timetable information free. Money would come from organisations that run transport, such as the university transport unit or private shuttle operators.

## Model 1: Open-core

The core (routes, stops, timetables) is open source. Extras for operators, such as usage reports and fleet dashboards, are sold under a commercial licence.

- Revenue: subscriptions for the extras.
- Strength: income can grow without charging riders.
- Risk: contributors may feel useful features are being held back.

## Model 2: Managed SaaS and support

All the software is open source. We host and maintain it for universities that pay a subscription, with training and support.

- Revenue: setup fees and yearly subscriptions per university.
- Strength: universities need no server team, and nothing is locked away.
- Risk: hosting and support are continuous costs.

## Nigerian universities

- Price per university per academic session, in naira, to match how budgets are planned.
- Allow self-hosting, for universities that must keep data on campus.
- Keep the mobile client light and able to show saved timetables offline, because mobile data costs money and networks can be weak.
- Start with a pilot at FUT Minna before offering it elsewhere.

## Recommendation

Start with managed SaaS and support. A campus project first needs users and contributors, and keeping all features open makes both easier to win. Open-core can be reconsidered if operators ask for features that riders do not need.

## IP protection

- Release the code under Apache License 2.0, which permits reuse, requires notices to be kept and includes a patent grant.
- Contributors keep their copyright and license their work under the same terms.
- The project name and logo are not licensed with the code (Apache 2.0, section 6).
- Never commit passwords, keys or operators' private data.

## Community trust

- Features released in the open core stay open.
- Decisions are discussed in public issues and pull requests.
- Anyone can export route and timetable data as CSV or JSON.
- Riders' personal data is not sold.
- Any change to the licence or pricing is announced in advance.
