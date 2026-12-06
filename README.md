# סקילים לקורס "וידאו עם AI" · AI Video Course Skills

**סקיל = הוראות קבועות ל־Claude.** זו תיקייה אחת עם קובץ `SKILL.md` שאומר ל־Claude איך לבצע משימה מסוימת צעד אחרי צעד, כל פעם באותה הדרך.
כאן יש 20 סקילים, אחד לכל מתנה שמקבלים בתגובה לריל של גבריאל. כל סקיל מדבר איתכם בעברית.

*A collection of 20 Claude skills (Hebrew-first) for AI video work: long videos, prompt remixing, Blender-to-Seedance, motion briefs, Hebrew voice tests, shot budgeting, code-built reels, model A/B tests, AI influencers, launch videos, short drama, finding first clients, faceless channels, code-built explainers and an Instagram content copilot, hook testing, explainer films with Lemo-Opuscar, Higgsfield Shorts Studio, Mangaka to anime and HeyGen avatar scripts.*

## הסקילים

| מילה בריל | סקיל | מה הוא עושה |
|---|---|---|
| ארוך | [`long-ai-video-pack`](skills/long-ai-video-pack) | מרעיון אחד לחבילה לסרטון AI ארוך: תסריט, דמויות, סגנון ופרומפט לכל סצנה |
| מאגר | [`prompt-remix`](skills/prompt-remix) | הופך פרומפט מהמאגר הציבורי לפרויקט שלכם, עם קרדיט ליוצר |
| וילה | [`blender-to-seedance`](skills/blender-to-seedance) | מכין סצנה ב־Blender כמו שצריך ל־Seedance, עם גיאומטריה ומצלמה נעולות |
| מושן | [`motion-brief`](skills/motion-brief) | שואל כמה שאלות וכותב בריף אנימציה מדויק |
| קרטזיה | [`hebrew-voice-test`](skills/hebrew-voice-test) | מכין טקסט לקריאה, משפטי בדיקה וטבלת ציונים להשוואת קולות בעברית |
| תקציב | [`shot-budgeter`](skills/shot-budgeter) | מחלק מודל לכל שוט לפי המחירים שלכם ומחשב עלות |
| מפעל | [`code-reel-factory`](skills/code-reel-factory) | מתכנן ומרנדר ריל שנבנה מקוד עם HyperFrames |
| קלינג | [`model-ab-test`](skills/model-ab-test) | בדיקה הוגנת בין שני מודלי וידאו עם טבלת ציונים ושורת עלות |
| כוכב | [`ai-influencer-builder`](skills/ai-influencer-builder) | בונה איתכם דמות AI קבועה ותוכנית פרקים |
| השקה | [`launch-brief`](skills/launch-brief) | בריף ועובדות מהאתר לפני שמריצים כלי סרטון השקה (למשל `/brag`) |
| דרמה | [`short-drama-5-steps`](skills/short-drama-5-steps) | פרק דרמה קצר בחמישה שלבים, עם דף דמות שנשאר עקבי |
| לקוח | [`first-client-funnel`](skills/first-client-funnel) | תוכנית ללקוחות ראשונים לסרטוני מוצר, בלי פנייה קרה אסורה |
| ערוץ | [`faceless-channel-planner`](skills/faceless-channel-planner) | בונה קובץ ערוץ אחד (`CHANNEL.md`) לערוץ יוטיוב בלי פנים |
| אטלס | [`code-explainer-video`](skills/code-explainer-video) | סרטון הסבר שנבנה מקוד, בסגנון שתדביקו לו |
| סוכן | [`instagram-content-copilot`](skills/instagram-content-copilot) | תוכנית שבועית לאינסטגרם, פענוח רילסים ותסריטים בקול שלכם. מכין בלבד, לא מפרסם |
| מוח | [`hook-brain`](skills/hook-brain) | בודק שלושה הוקים לאותו ריל ב־Virality Predictor של Higgsfield, בונה טבלת ציונים וגרף ובוחר הוק |
| הסבר | [`explainer-film`](skills/explainer-film) | מלווה סרטון הסבר ויראלי עם Lemo-Opuscar: בחירת סגנון, בקשה, תיקון לפי שנייה וסגנון משלכם |
| שורטס | [`shorts-studio-guide`](skills/shorts-studio-guide) | ריל עם הדמות והקול שלכם ב־Higgsfield Shorts Studio דרך Claude, עם המחיר לפני כל שלב בתשלום |
| מנגה | [`manga-to-anime`](skills/manga-to-anime) | מנגה ב־Higgsfield Mangaka, ואחר כך קטעי אנימה קצרים מהעמודים שבחרתם |
| פרזנטור | [`avatar-script`](skills/avatar-script) | תסריט קצר לאווטאר AI ב־HeyGen בקול שלכם, ורשימת בדיקה לצילום |

## איך מתקינים

1. **הורדה:** בעמוד [Releases](../../releases/latest) יש ZIP לכל סקיל, וקובץ אחד עם כולם (`all-skills.zip`).
2. **ב־Claude Code:** פותחים את ה־ZIP ומעתיקים את תיקיית הסקיל אל `~/.claude/skills/` (ב־Windows: `C:\Users\<השם שלכם>\.claude\skills\`). סוגרים ופותחים את Claude Code מחדש.
3. **ב־claude.ai:** מעלים את ה־ZIP של הסקיל מאזור ההגדרות של Skills (שמות התפריטים משתנים, ראו את התיעוד של Anthropic).
4. כותבים ל־Claude מה רוצים, למשל: "תריץ model-ab-test" או "תשתמש בסקיל long-ai-video-pack".

## חשוב לדעת

- הסקילים נבדקו על הנייר ובהרצות קצרות. **אף אחד לא הורץ מקצה לקצה עם קרדיטים אמיתיים.** מחירים ויכולות משתנים: קראו את המחיר על הכפתור לפני כל יצירה.
- קישור ההפניה ל־Higgsfield בסקילים הוא **קישור הפניה**: הקורס מקבל עמלה בלי עלות נוספת לכם. הסקילים מזכירים אותו פעם אחת, ורק כשצריך חשבון, ואומרים שזה קישור הפניה שלא עולה לכם דבר ועוזר ליוצר של הסקיל. אפשר גם להירשם ישירות בלי הקישור.
- סרטונים שנוצרו ב־AI, דמויות AI וקולות AI כדאי לסמן ככאלה. שכפול קול רק של קול שלכם או של מי שהסכים.
- `first-client-funnel` מסרב לכתוב מייל או SMS פרסומי קר לעסקים (בישראל, חוק התקשורת סעיף 30א). זה לא ייעוץ משפטי: כדאי לאמת עם עורך דין.
- אין כאן הבטחות הכנסה.

## רישיון וקרדיטים

הטקסט המקורי בסקילים הוא ברישיון [Apache-2.0](LICENSE). חלק מהסקילים מותאמים מסקילים ציבוריים אחרים (MIT, Apache-2.0, CC BY 4.0), והקרדיט והודעת הרישיון נמצאים בתוך כל סקיל, ובקובץ [NOTICE.md](NOTICE.md). לא מוכל כאן טקסט שאין עליו רישיון: סקילים של Higgsfield שפורסמו ללא רישיון מקושרים בלבד ולא מועתקים.
