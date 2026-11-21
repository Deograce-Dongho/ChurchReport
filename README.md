# ChurchReport

**A web application that helps a church community plan Sunday services, track attendance and produce printable reports.**

ChurchReport replaces paper lists and spreadsheets with one place where a church team can write the weekly service report, keep its list of members and visitors up to date, record who attended in person or online, and turn all of it into statistics and PDF reports.

![ChurchReport dashboard](docs/screenshots/dashboard.png)

> Screenshots use fictitious demo data.

## Features

- **Secure sign-in** – email and password authentication with Appwrite; every page except the login is protected.
- **Dashboard** – last service at a glance, member count, average attendance against a target, and an attendance trend chart for the latest services.
- **Sunday Report** – record the date, preacher, sermon title and key points with a rich-text editor, then mark each person as present in person or online.
- **Members & Visitors** – add, edit, search and filter people; see each person's attendance rate and regularity level (Faithful, Regular, Occasional, Rare, Never present) for a chosen period; export the list as PDF or CSV.
- **Statistics** – choose a period (last 3 or 6 months, quarter, semester, year or a custom range) to see services held, total and average attendance, in-person vs. online split, and members vs. visitors.
- **Print Report** – preview a service report and download or print it as a formatted PDF.

| Statistics | Members & Visitors |
| --- | --- |
| ![Statistics page](docs/screenshots/statistics.png) | ![Members page](docs/screenshots/members.png) |

## Tech Stack

| Area | Technology |
| --- | --- |
| Front end | React 19, React Router 7 |
| Build tool | Vite |
| Styling | Tailwind CSS v4, Lucide icons |
| Back end | Appwrite (authentication and database) |
| Charts | Recharts |
| Rich text | TipTap, sanitised with DOMPurify |
| PDF export | jsPDF, jspdf-autotable (loaded on demand) |
| Code quality | oxlint |
| Hosting | Vercel |

## Getting Started

### Prerequisites

- Node.js 20 or newer
- pnpm (or npm)
- An [Appwrite](https://appwrite.io) project with a database containing three tables: `members`, `services` and `attendance`

### Installation

```bash
git clone https://github.com/Deograce-Dongho/ChurchReport.git
cd ChurchReport
pnpm install
```

Create a `.env` file in the project root:

```env
VITE_APPWRITE_ENDPOINT=https://<region>.cloud.appwrite.io/v1
VITE_APPWRITE_PROJECT_ID=<project id>
VITE_APPWRITE_DATABASE_ID=<database id>
VITE_APPWRITE_MEMBERS_TABLE_ID=<members table id>
VITE_APPWRITE_SERVICES_TABLE_ID=<services table id>
VITE_APPWRITE_ATTENDANCE_TABLE_ID=<attendance table id>
```

Then start the development server:

```bash
pnpm dev
```

### Test data (optional)

`scripts/seed-members.mjs` creates or removes test people in the members table. The instructions are at the top of the script. It needs a server API key, which must never be committed or given a `VITE_` prefix.

## Project Structure

```text
src/
├── components/   Reusable UI (sidebar, charts, rich-text editor, pickers)
├── layouts/      Dashboard layout with navigation
├── lib/          Appwrite client, data services, auth context, periods
│   └── pdf/      PDF generation for reports, members and statistics
├── pages/        Login, Dashboard, Sunday Report, Members, Statistics, Print Report
├── App.jsx       Routes
└── main.jsx      Entry point
```

## Roadmap

- Role-based access (for example administrator and secretary)
- Automated tests
- Multilingual interface (English, French, German)

## Author

Developed by **Deogrâce Dongho**, Applied Computer Science student at Hochschule Mainz.
GitHub: [@Deograce-Dongho](https://github.com/Deograce-Dongho)

## License

This is a personal project. A license will be added once the distribution terms have been decided.
