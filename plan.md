# Is It Urgent? — תוכנית מאושרת

## דרישות המטלה ודפוסי המרצה

מחברת Python אחת ב־Google Colab עם קוד ותאי התקנה בתוכה, לפי [1-upload-examples](https://github.com/ronihorowitz/self-improving-agent/blob/main/1-upload-examples.ipynb) ו־[2-first-experiment](https://github.com/ronihorowitz/self-improving-agent/blob/main/2-first-experiment.ipynb).

1. להתקין langsmith, langchain, langchain-openai. לטעון OPENAI_API_KEY ו־LANGSMITH_API_KEY מ־Colab Secrets דרך userdata למשתני סביבה וליצור Client.
2. לקרוא messages.csv באמצעות csv.DictReader. ליצור maple-court-messages עם create_dataset ו־create_examples אם חסר. לכל דוגמה inputs עם message, שדות urgency ו־reply ב־outputs ו־split מהקובץ. להעלות 16 train ו־8 holdout. להשתמש רק ב־train לניתוח ולהערכה.
3. להגדיר סדר דחיפות יורד now > today > this_week > no_visit. שתי פונקציות Python מקבלות outputs ו־reference_outputs ומחזירות bool. urgency_match בודקת שוויון, not_too_late בודקת שהחלטת הסוכן דחופה לפחות כמו החלטת רות. לבדוק לפני הרצת ניסויים.

| סוכן | רות | urgency_match | not_too_late |
|---|---|---|---|
| today | today | 1 | 1 |
| now | this_week | 0 | 1 |
| this_week | now | 0 | 0 |
| no_visit | today | 0 | 0 |

4. להריץ תחילה always-now עם now ותשובה קבועה ללא מודל. לצפות ל־7/16 (0.44) ב־urgency_match ול־16/16 (1.00) ב־not_too_late.
5. להריץ genesis עם הטקסט המקורי של genesis_prompt.txt. הפונקציה make_agent(prompt) תחזיר פונקציה שמבצעת קריאה אחת להודעה דרך init_chat_model ו־with_structured_output עם Pydantic BaseModel, ארבע רמות ב־Literal לשדה urgency ומחרוזת reply.
6. בשני הניסויים להשתמש ב־client.evaluate עם שני המדדים, experiment_prefix מתאים, max_concurrency=4 ו־list_examples עם splits=["train"] בלבד. להמיר תוצאות לרשימה, לחשב ציונים לפי שם המדד ולהדפיס לכל טעות genesis את ההודעה, שתי ההחלטות וכיוון הטעות מתוך example ו־run. לוודא שמספר הטעויות שווה ל־16 פחות מספר ההתאמות.

## החלטות מימוש ותנאי עצירה

- להעלות את שני קובצי המקור ידנית ל־Colab. אם המאגר קיים, להשוות לקריאת המקור לפי תוכן, חלוקה וריבוי כולל כפילויות. עבור holdout לבצע בדיקת זהות אוטומטית בלבד ללא הצגת תוכן, ניתוח או הערכה. בהתאמה מלאה להשתמש במאגר הקיים. בכל פער או כשל אימות לעצור עם שגיאה ברורה. אין למחוק, לדרוס או להוסיף דוגמאות למאגר קיים.
- להגדיר את שם המודל במקום אחד הניתן לשינוי. המרצה השתמש ב־openai:gpt-6-luna. לפני genesis לאמת זמינות בחשבון ומחיר עדכני מול המקור הרשמי ולוודא שהמודל זול. לעצור אם אין אימות.

## הגשה

- מאגר GitHub ציבורי עם המחברת ופלטי ארבע הבדיקות, ציוני שני הניסויים ורשימת הטעויות, צילום מסך מ־LangSmith של שני הניסויים ושני המדדים, prompt.md ו־findings.md. לוודא התאמה לצילום והיעדר סודות גם בפלטים ובהיסטוריה.
- findings.md עד עמוד אחד עם טבלת ציונים, ספירת הקדמות ואיחורים, הטעות המדאיגה ביותר והסבר, לפחות שלושה כללים לא כתובים עם ציטוטים ממספר הודעות train לכל כלל, והמלצה לרות על עבודה בלילה ב־2–3 משפטים פשוטים.
- קישור Colab נגיש למרצה ובדיקת הרצה מסביבה חדשה עם שני הסודות וקובצי המקור.
