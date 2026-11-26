# CampusVoice

CampusVoice is a local, front-end demonstration of a student complaint management system. It includes public pages, student and staff/admin demo portals, complaint submission, tracking, notifications, and local activity updates.

## Project Structure

```text
Dadhas Birthday/
├── index.html                    # Main application markup
├── README.md                     # Project documentation
├── assets/
│   ├── css/
│   │   └── styles.css            # Tailwind-generated and custom application styles
│   └── js/
│       └── app.js                # Views, interactions, routing, and demo state
└── CampusVoice_Email_Phone_Login.html  # Original monolithic source file
```

## Run Locally

No build tools or dependencies are required.

1. Open `index.html` directly in a browser, or
2. Start a local static server:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Demo Accounts

The sign-in screen supports three demo roles:

- **Student** — submit, track, and manage practice complaints
- **Staff** — view assigned complaints and update status
- **Administrator** — access analytics, complaint management, departments, and announcements

You may enter a fictional email address or phone number. No OTP, SMS, authentication provider, or external service is used.

## Features

- Responsive public homepage
- Email or phone demo sign-in
- Multi-step complaint submission
- Complaint status timeline and tracking
- Staff complaint updates
- Admin analytics and queue views
- Notifications and announcements
- Local messages and feedback
- Light and dark themes

## Data and Privacy

All application state is held in memory in the browser. It is reset on refresh or sign-out. The demo does not send, verify, or persist real personal information.

Use fictional names, addresses, contacts, complaints, and evidence only.

## Browser Support

Use a modern browser with support for:

- HTML `<dialog>`
- CSS custom properties
- ES2020+ JavaScript
- Hash-based navigation

## Original File

`CampusVoice_Email_Phone_Login.html` remains in the project as the original monolithic reference file. `index.html`, `assets/css/styles.css`, and `assets/js/app.js` are the separated application files.
