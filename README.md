## Samuel Ngiri

I'm an IT graduate in Adelaide. I finished my Bachelor of IT at Flinders
University in July 2026 and I'm looking for work in IT support, systems, data
or software development, in Adelaide, regional SA or remote. Full-time,
part-time or contract are all fine, and I can start now. I can be trusted to
work on my own, and I work well in a team.

A lot of what I've learned about software came from running my own. Over the
last couple of years I've built four Rust services that I run in production.
The biggest is a media archive that stores
3.2 TB of source files in 325 GB (8.5 million objects). Behind it is a SQLite
database of 20 million rows, which has to take heavy writes during ingest and
still serve reads quickly. The other services are:

- a settlement system for a small operations team, which checks each payment
  against an external ledger before an order is marked paid
- a video pipeline that runs FFmpeg to turn uploads into HLS streams at four
  bitrates
- a dashboard to run it all from, and a maintenance daemon I wrote after a
  long-running server slowly ran out of disk and memory

Those repos are private because they run live services, but I'm happy to walk
through the code.

From October 2025 to February 2026 I worked in the ICT team at ACHA, across
Ashford, Flinders Private and The Memorial hospitals. I worked the ticket
queue, from P1 outages to P5 requests, and planned the cabling for an HR
office move (44 data points). I tracked
a network broadcast storm back to a looped cable. With the team, I built and
deployed a voice-to-PDF tool for clinicians that keeps no patient data.

Before Australia I was an IT technician in Nyeri, Kenya, from 2021 to 2023. I
repaired hardware, set up small-office networks and built websites for local
businesses, and spent three months in the county government's ICT directorate.

### Public repos

- [Heartbleed_Demo](https://github.com/ngir0003/Heartbleed_Demo): a lab I built for a cybersecurity unit. OpenSSL 1.0.1f is compiled from source behind stunnel, with a Flask app and an attacker container that reads session cookies out of server memory. Runs on x86 and ARM.
- [webScraping](https://github.com/ngir0003/webScraping) and [telegram_bot](https://github.com/ngir0003/telegram_bot): a scraper that pulls data from dynamic sites into SQLite and downloads the media, and a bot that posts the results to Telegram.
- [solana-trader](https://github.com/ngir0003/solana-trader): a Python client for the Jupiter v6 swap API, with retry and backoff around the RPC calls. The trading and backtesting system I built on it runs 338 automated tests.
- [Terranean Assault](https://github.com/MightyAttacker/Terranean-Assault): a Unity game we built as a team for a game development unit. I did gameplay programming.

### What I use

I use Rust (Axum, Tokio, sqlx) for anything that runs for a long time, Python
for data work and scripts, and a lot of SQL. I also know some C#, JavaScript
and Java from uni.

I run my own Linux servers with Docker Compose, an Apache reverse proxy and
WireGuard between the machines. I also run a mail server I set up from scratch
(SPF, DKIM and DMARC included). On the security side I've finished OverTheWire
Bandit and I'm working through TryHackMe and Hack The Box Academy.

You can email me at samuelngiri9@gmail.com or find me on
[LinkedIn](https://www.linkedin.com/in/samuel-ngiri-2278672aa/).
