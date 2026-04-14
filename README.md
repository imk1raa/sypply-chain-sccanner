# sypply-chain-sccanner
#  Supply Chain Security Scanner

סורק אבטחה לשרשרת האספקה של ספריות Python.
פרויקט סמינר בסייבר – ניהול סיכונים בשרשרת האספקה.

---
# סריקת demo (לדמו בהצגה)
python main.py demo_requirements.txt

# סריקת הספריות של הפרויקט
python main.py --installed

## 9 שכבות הגנה

| # | בדיקה | מה מזהה |
|---|-------|---------|
| 1 | CVE Check | חולשות ידועות (OSV + cve.org) |
| 2 | Typosquatting | שמות מזויפים (Levenshtein Distance) |
| 3 | Hash Check | תקינות קובץ (SHA256) |
| 4 | Static Analysis | קוד זדוני (SAST + Taint Analysis) |
| 5 | Package Age | ספריות חדשות/לא פעילות |
| 6 | Dependencies | תלויות עקיפות נגועות |
| 7 | URL Check | מראות PyPI מזויפות |
| 8 | Maintainer Check | השתלטות על חשבון |
| 9 | License Check | רישיון שגוי/מסוכן |

---

## התקנה

```bash
pip install requests
```

---

## הרצה

```bash
# סריקת requirements.txt
python main.py requirements.txt

# סריקת קובץ לדוגמה
python main.py demo_requirements.txt

# סריקת כל הספריות המותקנות
python main.py --installed
```

---

## פלט

הסריקה מייצרת:
- סיכום מפורט בטרמינל
- קובץ `scan_report.json` עם כל הממצאים

---

## מבנה הפרויקט

```
supply-chain-scanner/
├── main.py
├── requirements.txt
├── demo_requirements.txt
└── scanner/
    ├── vulnerability_scanner.py
    ├── typosquatting_detector.py
    ├── hash_checker.py
    ├── static_analyzer.py
    ├── package_age_checker.py
    ├── dependency_checker.py
    ├── url_checker.py
    ├── maintainer_checker.py
    ├── license_checker.py
    └── report_generator.py
```

---

## טכנולוגיות

- **OSV API** – מסד נתונים של Google לחולשות
- **cve.org API** – מקור רשמי של MITRE
- **PyPI API** – Hash רשמי ופרטי ספרייה
- **Python AST** – ניתוח קוד סטטי
- **Levenshtein Distance** – זיהוי שמות מזויפים
- **SHA256** – טביעת אצבע דיגיטלית
