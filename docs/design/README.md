# HR System redesign (v2)

Design for BRD v2 (`docs/brd/BRD-HR-System.md`). The live, editable canvas is in Claude Design: [HR System redesign](https://claude.ai/artifact/4TMfJXpGRWjoGnnnigXnfb). The images here are exports of that canvas. Names, numbers, and dates on the screens are sample data.

## Visual identity: Garage Amber

![Visual identity](00-visual-identity.png)

| Token | Value | Use |
|---|---|---|
| Asphalt | `#15191E` | Sidebar, text, dark surfaces |
| Amber | `#F2A900` | Primary action, focus, alerts |
| Teal | `#0E7C74` | Links, positive figures, charts |
| Concrete | `#F4F5F7` | Page ground; cards are white |
| Headings | Space Grotesk 600/700 | Titles and numbers |
| Body | Inter | Everything else |
| Arabic | IBM Plex Sans Arabic | Arabic screens, right to left |

Principles: act on the exception, branch first, and show the rule when the law blocks an action.

## Web app

| Screen | BRD section | File |
|---|---|---|
| Overview: owner dashboard | 5, 33 | `web/01-overview.png` |
| Employees | 11 | `web/02-employees.png` |
| Employee profile (driver) | 11, 31 | `web/03-profile.png` |
| Attendance and shifts | 24 | `web/04-roster.png` |
| Leave | 23 | `web/05-leave.png` |
| Payroll run | 25 | `web/06-payroll.png` |
| Driver compliance | 31 | `web/07-drivers.png` |
| Fines and damage | 32 | `web/08-fines.png` |

The sidebar is regrouped as Hire, People, Time, Pay, and Compliance, with counts on items that need action.

Every web screen opens with a one-line **AI summary** (BRD section 33.1). On Overview it replaces the attendance chart and comes with shortcuts to the actions it mentions.

## Employee mobile app (section 27)

Six screens, each in English (`mobile/en/`) and Arabic, right to left (`mobile/ar/`): home with geofenced clock-in, clocked-in confirmation, leave request, payslip, my requests, and the points wallet (BRD section 33.2).

The app uses a grid, not stacked cards: Home is an icon grid of services (leave, advance, shift swap, letter, payslip, shifts, papers, requests), and lists are plain rows. Home and the payslip each start with a one-line AI summary for the employee.

## Not designed yet

Jobs, candidates, interviews, onboarding and offboarding keep their v1 screens until they are redrawn in the new identity. Contracts, loans, performance, training, reports, settings, and the remaining mobile screens (roster, shift swap, advance request, profile) are still to design.

## Source

`source/` holds the canvas files (`.dc.html` artboards and `canvas.json`) as a backup. Edit the design on the canvas, not here.
