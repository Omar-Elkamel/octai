# أوكتاى — الموقع والدفتر

- `index.html` — موقع الخدمة. فورم الطلب بيفتح واتساب، وبيسجّل الطلب في الدفتر لوحده.
- `ledger/index.html` — دفتر أوكتاى الخاص. بيفتح بحساب جوجل بتاعك بس.
- `firebase-config.js` — إعدادات Firebase والإيميل. ده الملف الوحيد اللي بيتعدّل.
- `firestore.rules` — قواعد الأمان. بتتلصق في Firebase Console.

## اللينكات بعد الرفع
- الموقع: https://omar-elkamel.github.io/octai/
- الدفتر: https://omar-elkamel.github.io/octai/ledger/

## ظبط Firebase (مرة واحدة)
1. Firebase Console > Add project > سمّيه octai.
2. Project settings > Your apps > Web (</>) > سجّل التطبيق، وانسخ قيم firebaseConfig في `firebase-config.js`، واكتب إيميلك في `OCTAI_ADMIN_EMAIL`.
3. Build > Authentication > Get started > Sign-in method > Google > Enable.
4. Authentication > Settings > Authorized domains > Add domain > `omar-elkamel.github.io`.
5. Build > Firestore Database > Create database > Production mode > اختار أقرب منطقة.
6. Firestore > Rules > الصق محتوى `firestore.rules`، وغيّر `ADMIN_EMAIL_HERE` لإيميلك بالحروف الصغيرة > Publish.

## ملاحظات
- قيم firebaseConfig مش سر، عادي تبقى في الكود. الحماية الحقيقية في `firestore.rules`.
- لو الإعدادات فاضية، الموقع بيشتغل عادي ويبعت على الواتساب بس.
