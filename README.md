# InnVa: clients' paperwork entered into AutoCount, checked by people

InnVa is a data entry web app I built for an accounting firm in Malaysia. It reads the paperwork the firm's clients
send in. A reviewer checks each document, and the app enters it into that client's accounting software,
**AutoCount Accounting 2.2**.

It has been in use since September 2026.

[![Cover: A month of clients' paperwork, entered for you and checked by people. Click to watch the 1:29 walkthrough.](docs/images/video-cover.png)](https://trisglenanne9.github.io/innva/video.mp4)

🎬 **[Watch the 1:29 walkthrough](https://trisglenanne9.github.io/innva/video.mp4)** (narrated, with captions): the problem, how it is built (a hosted web app, a small service beside AutoCount, safe retries, work sign-in), then a short look at it working. Every company and invoice is made up.

> **About the code and the pictures.** The source is private: it was built for a client and holds their data. Every
> picture and the video come from a copy of the app filled with **made-up companies and invoices**, with stand-ins
> for the document-reading service and for AutoCount. I'm happy to walk through the code in an interview.

| | |
|---|---|
| 🖱️ **[Click through the app](https://trisglenanne9.github.io/innva/)** | a 22-screen walkthrough in your browser: click the highlighted button on each screen, as in the real app |
| 📐 **[Architecture](docs/ARCHITECTURE.md)** | where each part runs, how the two servers talk, how entries are sent safely, how documents are read, security, how changes are released |
| 📘 **[Operations guide](docs/GUIDE.md)** | how the firm uses it day to day, screen by screen, plus admin tasks and troubleshooting |
| 🔌 **[The AutoCount bridge](https://github.com/trisglenanne9/autocount-bridge)** | the small service that sits beside AutoCount and enters the documents: how it turns AutoCount's desktop software into a safe job worker that only ever calls out |

---

## The problem

Every month, the firm's clients send in a pile of paperwork: bills they received, invoices they sent out, receipts and
expense claims. Accountants typed every one of them by hand into each client's accounting software, such as AutoCount or
Xero. It was slow, repetitive work, and the costly mistakes were easy to miss: the same bill entered twice, or an amount
filed under the wrong category.

InnVa reads the documents, matches each one to the right supplier or customer, fills in the details, and stops those
mistakes before anything is entered. A person still approves everything.

## What it does

- **Reads whatever is uploaded.** PDFs, phone photos, ZIPs or a whole folder. The app works out what each document is
  (a supplier bill, a customer invoice, a staff claim or a payment slip) and pulls out who it is from or to, the dates,
  the numbers and every line. One PDF can hold several invoices.
- **Recognises the supplier or customer** from the client's own list in AutoCount, even with typos. A supplier AutoCount
  doesn't know yet can be created as part of entering the bill.
- **Fills in every line from history.** A saved rule comes first, then how this supplier was recorded before, and only
  then an AI suggestion. The screen says which one it used, and the reviewer makes the final call.
- **Stops mistakes before they happen.** Lines that don't add up, lines with no category, likely duplicates and credit
  notes entered as invoices all stop at the Post button, with the reason shown.
- **Enters it, then checks it.** Each entry is read back out of AutoCount and compared field by field with what was
  sent. That is the *Verified* mark.
- **Matches payments to the bills they pay.** A payment voucher or bank slip is matched by payee, amount and the invoice
  numbers printed on it. Once a person confirms, it is entered in AutoCount as a payment.
- **And more:** staying in step with AutoCount (its change log is checked every minute, so documents entered or edited
  there directly are known too), new client set-up that builds itself, cash book and journal drafts, bank statement
  checks, financial reports, Microsoft sign-in, access for each person to only their clients, and a full audit log.

## Architecture in one picture

InnVa is a web app hosted on a server, so the whole team opens the same live app in a browser, with nothing to install.
A small service sits beside AutoCount and enters the documents, and it only ever calls out, so nothing from the internet
can reach AutoCount. Staff sign in with their work accounts, and each person sees only the clients they are given.

AutoCount has **no web API**. Its only interface is a .NET library that must run on the machine where AutoCount is
installed. So the system is two programs on two machines:

```mermaid
flowchart LR
  U["Browser"] -->|HTTPS| CF["Cloudflare Tunnel"]
  CF --> S["<b>Web app</b> on a Windows VM<br/>Node.js + Express, 158 endpoints"]
  S --- DB[("SQLite<br/>queue, caches, audit log")]
  S -->|"reading"| M["Mistral"]
  S -->|"category suggestions"| G["Gemini"]
  B["<b>Bridge</b> on the AutoCount server<br/>C#, one per client"] -->|"outbound HTTPS long poll<br/>claim jobs, report results"| CF
  B --> A["AutoCount 2.2 SDK"] --> SQL[("SQL Server")]
```

**How the two servers talk.** Only the bridge (the small service beside AutoCount) calls between them, and only
**outwards**: it keeps one request waiting on the app. When a reviewer clicks Post, the app answers that waiting request
with the job straight away. The bridge enters it through AutoCount and reports back. Nothing can connect into the
AutoCount server, and the app server is only reachable through a secure tunnel.

**Why a retry can't enter a bill twice.** Every job carries its own unique key. The bridge writes each result to a local
history **before** reporting it, so if anything stops halfway, a retry replays the stored result instead of entering a
second invoice.

```mermaid
sequenceDiagram
  participant R as Reviewer
  participant App as Web app
  participant Br as Bridge
  participant AC as AutoCount
  Br->>App: long poll (already waiting)
  R->>App: Post
  App-->>Br: job + unique key
  Br->>AC: create purchase invoice
  AC-->>Br: PI-000123
  Br->>Br: record result first
  Br->>App: result
  App->>Br: read it back
  Br->>App: the invoice as AutoCount stored it
  App-->>R: Posted, verified
```

The full picture, including the deployment diagram, the job types, adding a new client and the security
model, is in **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**.

## Engineering highlights

- **Safe retries over an unreliable link:** every entry has a unique key, jobs that depend on each other run in order
  (create the supplier, then enter the invoice), and a job that stalls waits for a person instead of repeating.
- **Trust, then verify:** every entry is read back and compared, with comparison rules that avoid false alarms.
- **One verdict:** whether a document can be entered is decided in one place on the server and shown as it is.
- **People where it matters:** the firm's own history and rules come before any AI suggestion, and a person approves
  every entry.
- **Merging is deploying:** 205 test files run on every change, then a release that checks itself and rolls back
  automatically.

## Screens

**One invoice opened:** the document on the left, what was read on the right.

![Invoice details](docs/images/review-invoice.png)

**Line items, filled in from this supplier's history** (dark mode):

![Line items, dark mode](docs/images/review-lines-dark.png)

**Upload:** a made-up invoice read and ready to file.

![Upload, after reading](docs/images/upload-read.png)

**Posted, and checked against AutoCount:**

![Posted](docs/images/posted.png)

<details>
<summary>More screens</summary>

**Review queue**

![Review queue](docs/images/review-queue.png)

**Overview**

![Overview](docs/images/overview.png)

**Review queue, dark mode**

![Review queue, dark mode](docs/images/review-queue-dark.png)

**Invoice details, dark mode**

![Invoice details, dark mode](docs/images/review-invoice-dark.png)

**Line items, light mode**

![Line items](docs/images/review-lines.png)

</details>

## Tech stack

| Part | Built with |
|---|---|
| Web app | Node.js 24, Express 4, SQLite |
| Page | One HTML page in plain JavaScript, no framework and no build step; light and dark mode, adjustable text size |
| Reading | Mistral (reading the documents), Google Gemini (suggesting categories) |
| Bridge | C#, .NET Framework 4.8, AutoCount 2.2 SDK, one Windows service per client |
| Hosting | Windows server, Cloudflare Tunnel |
| Sign-in | Microsoft Entra ID (work accounts) and local passwords |
| Delivery | GitLab, automatic tests, automatic release and rollback |

## By the numbers

| | |
|---|---|
| Built | 14 Sep to 11 Nov 2026 (in production throughout) |
| Commits | 468 on the web app, 186 on the bridge |
| Changes merged | 128 |
| Web app | 158 HTTP endpoints, 31 tables, 66 modules, 205 test files |
| Bridge | 35 AutoCount document types behind one API |
| Reading cost | about RM 0.10 a document |

## Made by

**Christine Lee**, with **Claude Code** as an AI pair programmer.

The app server can't reach the AutoCount server, so the two halves were built to a written agreement about what each
side sends and what it expects back.
