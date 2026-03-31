# milium-sched

A client-side rotation scheduler for military base duty, built as a single HTML file with no dependencies.

**[Live Demo](https://mocraimer.github.io/milium-sched/)**

## Features

- **Team Management** — Organize personnel into 3 teams, add/remove/move members between teams, track drafted status
- **Rotation Scheduling** — Configure days off-base per team, start date, starting team, and minimum coverage threshold
- **Calendar View** — Month, 30-day, and 90-day views showing who's on-base and off-base, with per-day coverage counts and today-at-a-glance status panel
- **Team Extensions** — Extend a team's away-from-base rotation by 1-2 days directly from the calendar
- **Coverage Warnings** — Automatic alerts when on-base count drops below the configured minimum
- **Special Requests** — Blackout dates (hard constraints), on/off-base preferences per member with reasons (sick, civilian job, personal)
- **Manual Swaps** — Date-range swaps between members with smart swap suggestions
- **Import/Export** — JSON backup and restore of all scheduling data
- **Offline & Private** — All data stored in localStorage, no server required

## Getting Started

```bash
git clone https://github.com/mocraimer/milium-sched.git
cd milium-sched
```

Open `index.html` in any browser. No build step, no install.

## Tech

Single `index.html` file — HTML, CSS, and JavaScript. Dark theme, Hebrew RTL interface, works on mobile.

---

<div dir="rtl">

## עברית

מתזמן תורנות בסיס — כלי לניהול תורנויות שמריץ לגמרי בדפדפן, ללא צורך בשרת.

### יכולות

- **ניהול צוותים** — שלושה צוותים עם אפשרות להוסיף, להסיר ולהעביר חברים
- **תזמון תורנויות** — הגדרת ימים מחוץ לבסיס לצוות, תאריך התחלה, צוות מתחיל וסף כיסוי מינימלי
- **תצוגת לוח שנה** — תצוגות חודשית, 30 יום ו-90 יום עם ספירת נוכחים בבסיס ליום ופאנל סטטוס יומי
- **הארכת תורנות** — הארכת תקופת השהייה מחוץ לבסיס ב-1-2 ימים ישירות מלוח השנה
- **בקשות מיוחדות** — חסימות, העדפות בבסיס/מחוץ לבסיס, עם סיבות
- **החלפות ידניות** — החלפה בין חברי צוות עם הצעות חכמות
- **ייבוא/ייצוא** — גיבוי ושחזור נתונים ב-JSON
- **פרטי ומקומי** — כל המידע נשמר בדפדפן בלבד

### התחלה מהירה

```bash
git clone https://github.com/mocraimer/milium-sched.git
cd milium-sched
```

פתחו את `index.html` בדפדפן. אין צורך בהתקנה.

</div>
