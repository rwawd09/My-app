# أفق OFOQ

تطبيق ويب (PWA) لأسعار صرف العملات في المناطق السورية، مربوط بمشروع Firebase `ofoq-c7618`.

## الملفات
| الملف | الوظيفة |
|---|---|
| `index.html` | التطبيق كاملاً |
| `sw.js` | فتح التطبيق دون إنترنت |
| `firebase.json` | إعدادات النشر على Firebase Hosting |
| `android-icon/` | صور أيقونة تطبيق أندرويد |

## النشر على GitHub Pages
1. من المستودع: Settings ← Pages ← Deploy from a branch ← `main` و `/ (root)`.
2. في Firebase Console: Authentication ← Settings ← Authorized domains، أضف `USERNAME.github.io` (ضع اسم حسابك).

## النشر على Firebase Hosting
```
firebase deploy --only hosting --project ofoq-c7618
```

## الحماية (مهم قبل النشر)
رمز PIN ظاهر في الكود ولا يحمي البيانات. الحماية تكون من Firebase:

1. عطّل إنشاء الحسابات: Authentication ← Settings ← User actions.
2. اقصر الكتابة على المدير في قواعد Firestore، مع وضع UID المدير (يظهر في لوحة التحكم بعد الدخول):

```
function isAdmin() { return request.auth != null && request.auth.uid == "ADMIN_UID"; }
match /rates/{id}    { allow read: if true; allow write: if isAdmin(); }
match /ads/{id}      { allow read: if true; allow write: if isAdmin(); }
match /settings/{id} { allow read: if true; allow write: if isAdmin(); }
```

## لوحة التحكم
اضغط على الشعار 5 مرات متتالية، أو أضف `#admin` إلى آخر الرابط.
