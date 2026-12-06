# FROSTBYTE 2027

Website for FROSTBYTE, a free two-week online healthcare AI hackathon for students in grades 6–12.

Live at https://www.frostbytehacks.org. The whole site is `index.html`; pushes to `main` deploy through Vercel.

## Updating the site

Everything that changes lives in one block near the bottom of `index.html`, marked `EDIT HERE`:

- `CONFIG`: dates, registration/Devpost/Discord links and emails (`contact` for general questions, `sponsor` for sponsorship).
- `SPONSORS`: one line per sponsor. `tier: 'title'` is the featured spot, `tier: 'prize'` goes in the logo grid. Put logos in the repo root.
- `PRIZES`: what each place gets and who sponsors it. The "up to $X" total is calculated from this list.
- `SCHEDULE`, `SPARKS`, `JUDGES`, `ORGANIZERS`: the schedule cards, the six spark ideas and the People tabs. Judge photos go in `judges/`.

Contact: aravparikh@frostbytehacks.org
