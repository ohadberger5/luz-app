# לו״ז – קורס השלמה לקצונה

אפליקציית לו״ז (PWA) שמתעדכנת אוטומטית אצל כל החיילים.

כתובת האפליקציה: https://ohadberger5.github.io/luz-app/

## קבצים

| קובץ | מה הוא עושה |
|---|---|
| `index.html` | האפליקציה עצמה |
| `schedule.json` | **הלו״ז**: כל הימים והפעילויות. זה הקובץ היחיד שמשתנה ביום־יום |
| `manifest.webmanifest` | שם, צבעים ואייקון להתקנה במסך הבית |
| `sw.js` | Service worker: תמיד מביא את הגרסה העדכנית מהרשת, ומציג עותק שמור רק כשאין קליטה |
| `icon-*.png`, `apple-touch-icon.png`, `favicon.png` | אייקונים |

## הפעלת GitHub Pages מהטלפון (פעם אחת)

1. בדפדפן (לא באפליקציית GitHub) נכנסים ל־`github.com/ohadberger5/luz-app`.
2. בתפריט ⋯ / ☰ בוחרים **Desktop site** (תצוגת מחשב). בטלפון ההגדרות מוסתרות בלי זה.
3. **Settings** ← בתפריט הצד **Pages**.
4. תחת **Build and deployment**: ‏Source = **Deploy from a branch**, ‏Branch = **main**, תיקייה = **/(root)** ← **Save**.
5. אחרי 1–2 דקות מופיעה למעלה הכתובת `https://ohadberger5.github.io/luz-app/`.

## עריכה מתוך האפליקציה (לסגל)

העריכה שומרת את `schedule.json` ישירות בריפו, ולכן צריך מפתח (token) פעם אחת לכל טלפון:

1. github.com ← תמונת הפרופיל ← **Settings** ← **Developer settings** ← **Personal access tokens** ← **Fine-grained tokens** ← **Generate new token**.
2. Repository access: **Only select repositories** ← `luz-app`.
3. Permissions ← Repository permissions ← **Contents: Read and write**.
4. תוקף: לפי הצורך (למשל עד סוף הקורס). מעתיקים את המפתח.
5. באפליקציה: למטה **כניסת סגל לעריכה** ← מדביקים ← **כניסה**. מעכשיו יש כפתור **עריכה**.

המפתח נשמר רק בטלפון שבו הודבק. מי שמחזיק אותו יכול לשנות את הריפו, אז נותנים אותו רק לסגל. אם מפתח דלף, מוחקים אותו באותו מסך ב־GitHub.

אחרי שמירה, השינוי מגיע לכל החיילים תוך דקה־שתיים: זה הזמן ש־GitHub Pages מפרסם מחדש. האפליקציה בודקת עדכונים כל דקה, וגם בכל פעם שפותחים אותה.

## אבטחת מידע

הריפו והאתר ציבוריים. מעלים רק מידע לא מסווג: בלי מיקומים רגישים, בלי פרטים מבצעיים ובלי פרטים אישיים.
