# دليل محاكاة تطبيق تِلاد شاشة شاشة

هذا الملف يصف التطبيق كما هو في النسخة 2026.12.30.2. القياسات مأخوذة من التطبيق نفسه على شاشة 390×844. الألوان المكتوبة في الجداول للوضع الفاتح، والليلي في جدول الألوان وفي الصور.

التطبيق الحي: https://abdulrahmany-sketch.github.io/tilad/

## القواعد الثابتة

- شاشة لا توجد هنا لا توجد في التطبيق. لا تضف قسمًا أو زرًا أو نصًا أو لونًا أو خطًا من عندك.
- أي تغيير كبير في الشكل يُعرض على صاحب التطبيق اقتراحات أولًا، ولا يُنفَّذ ولا يُنشر إلا بموافقته.
- لا يتغير حرف ولا تشكيل ولا عدد تكرار في الآيات والأذكار والأحاديث. النصوص في `texts/01-adhkar-84.md` هي المرجع.
- الأذكار الضعيفة وبلا المصدر تبقى مكانها وبدرجتها.
- الاسم «تِلاد» بالكسرة. الأيقونة محراب بمدخل طوبي، بلا مصحف ولا سبحة ولا حرف.
- الرقعة للعناوين الرئيسية فقط، وIBM Plex Sans Arabic لباقي الواجهة، وAmiri Quran للنص الديني.
- الألوان بني ورملي وطوبي من الأغمق فوق إلى الأفتح تحت. لا أخضر ولا ذهبي إلا علامات المصحف.
- زر «→ رجوع» فوق في كل شاشة فرعية وثابت مع التمرير. «السابق» و«التالي» في الصباح والمساء فقط.
- اليوم والليلة من الاستيقاظ إلى النوم، وكل صفوفها بلون واحد.
- كل ذكر تحته: الملاحظة، ثم الفضل إن وُجد، ثم الدرجة والمصدر، ثم الأزرار ومنها المشاركة.
- صورة المشاركة فيها الدعاء والفضل والدرجة والمصدر، وتحتها اسم تِلاد.
- لا ضغط نفسي ولا منافسة ولا رسائل ذنب. ولا زر لا يعمل.
- مفاتيح التخزين القديمة لا تتغير حتى لا تضيع بيانات المستخدمين.
- نافذة معنى الاسم بالفصحى كما هي. باقي الرسائل بصياغتها الحالية حتى يقرر صاحب التطبيق.

## الألوان

| الاستعمال | المتغير | قبل (الملف الأصلي) | الفاتح الآن | الليلي الآن |
|---|---|---|---|---|
| خلفية الصفحة | --bg | #f6f1e7 | #E8E1D5 | #141210 |
| خلفية ثانية | --bg2 | #efe7d6 | #DED5C6 | #181613 |
| البطاقات | --card | #fffdf7 | #F3EDE3 | #1E1B18 |
| بطاقات القرآن | --card-quran | #fbf6ea | #F5F0E6 | #1F1C19 |
| النص | --ink | #26302b | #26221F | #E0D9CD |
| النص الثانوي | --muted | #6e7a70 | #544D45 | #A59C8E |
| الحدود | --line | #e3d9c6 | #D3C9B8 | #332E29 |
| حدود خفيفة | --line-soft | #ece2cf | #DED5C6 | #292521 |
| حدود الأزرار | --edge | جديد | #C9B5A2 | #463C34 |
| اللون الأساسي | --brand | #0b3d2e | #35302B | #544A42 |
| الأساسي الأفتح | --brand-2 | #0e5a41 | #463F39 | #5C5249 |
| نص بني | --brand-ink | جديد | #3F3832 | #D2C9BA |
| أغمق بني | --brand-deep | #06261c | #2A2622 | #141210 |
| بني خفيف | --brand-soft | #e7f0e9 | #DACFBE | #2C2723 |
| الطوبي | --accent | #b08d4c | #A2543F | #C9836C |
| الطوبي الغامق | --accent-strong | #8f6f2e | #783724 | #DFA28C |
| الطوبي الخفيف | --accent-soft | #f3ead3 | #EADACB | #33271F |
| الطوبي الفاتح | --accent-light | #e8cd96 | #EDB7A2 | #EDB7A2 |
| لفظ الجلالة | --allah | #8f6f2e | #783724 | #DFA28C |
| تدرج المصحف: أعلى | --t1a | جديد | #463E37 | #423A33 |
| تدرج المصحف: أسفل | --t1b | جديد | #373029 | #352F29 |
| تدرج الأذكار: أعلى | --t2a | جديد | #D3C5B1 | #2B2723 |
| تدرج الأذكار: أسفل | --t2b | جديد | #DCD0BE | #272320 |
| تدرج المواقيت: أعلى | --t3a | جديد | #E4D8C7 | #24201D |
| تدرج المواقيت: أسفل | --t3b | جديد | #EBE2D4 | #201D1A |
| شريط الأدوات | --toolbar | rgba(255,253,247,.93) | rgba(243,237,227,.94) | rgba(27,24,21,.94) |
| شريط التنقل | --nav | rgba(8,44,33,.97) | rgba(42,38,34,.97) | rgba(42,38,34,.97) |
| الظل | --shadow | 0 6px 22px rgba(38,48,43,.06) | 0 2px 10px rgba(63,57,52,.04) | 0 4px 18px rgba(0,0,0,.2) |
| الظل الكبير | --shadow-lg | 0 18px 44px rgba(11,61,46,.20) | 0 10px 30px rgba(63,57,52,.12) | 0 14px 36px rgba(0,0,0,.36) |
| الإتمام | --done-green | جديد | #0a5a38 | #5cc98d |
| حجم نص الذكر | --fs | 1.32rem | calc(min(clamp(1.02rem, .86rem + .8vw + .3vh, 1.34rem), 5.2vh) * 1) | calc(min(clamp(1.02rem, .86rem + .8vw + .3vh, 1.34rem), 5.2vh) * 1) |

## الخطوط

| المكان | الخط |
|---|---|
| اسم تِلاد في الرئيسية | Aref Ruqaa 700 |
| المداخل الثلاثة في الرئيسية وعناوين الصفحات | Aref Ruqaa 700 مكبّر 122% (Tilad Ruqaa) |
| أسماء السور داخل القراءة | Aref Ruqaa |
| القوائم والأزرار والإعدادات والمواقيت والفهرس | IBM Plex Sans Arabic 600 أو 700 |
| الشرح والمصادر | IBM Plex Sans Arabic 400 أو 500 |
| الآيات والأذكار والأثر | Amiri Quran 400 |

## الرئيسية والقائمة

### 01. الرئيسية

- الغرض: أول شاشة. ثلاثة مداخل فقط: المصحف، والأذكار، ومواقيت الصلاة.
- يُفتح من: فتح التطبيق، أو زر البيت من أي شاشة.
- الرجوع: لا يوجد زر رجوع.
- السلوك: شريط الأذكار يعرض تقدم أذكار الصباح والمساء. سطر المواقيت يعرض الصلاة القادمة والعد التنازلي حيًا.
- الصور: screens/01-home--ar.webp، screens/01-home--dark.webp، screens/01-home--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 7، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 16، 38×22 |  |
| 3 | زر | English | العربية | يبدّل اللغة | IBM Plex Sans Arabic 13.6px / 600 | #26221F | #F3EDE3 | 10، 48، 67×40 | 999px |
| 4 | عنوان | تِلاد | Tilad |  | Aref Ruqaa 54.6px / 700 | #35302B | #E8E1D5 | 158، 187، 75×71 |  |
| 5 | زر | ؟ | ? | نافذة معنى الاسم | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #E8E1D5 | 114، 195، 44×44 |  |
| 6 | نص | ؟ | ? |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 123، 205، 25×25 | 50% |
| 7 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 16.32px / 600 | #783724 | #E8E1D5 | 22، 258، 347×29 |  |
| 8 | زر | المصحف ‹ | Quran ‹ | المصحف: الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #FBF8F2 | #463E37 شفافية 55 | 12، 326، 367×118 | 24px |
| 9 | نص | المصحف | Quran |  | Tilad Ruqaa 20.48px / 700 | #FBF8F2 | #463E37 شفافية 55 | 52، 370، 241×31 |  |
| 10 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #EDB7A2 | #463E37 شفافية 55 | 31، 373، 7×24 |  |
| 11 | زر | الأذكار ‹ | Adhkar ‹ | الأذكار | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #D3C5B1 شفافية 220 | 12، 458، 367×118 | 24px |
| 12 | نص | الأذكار | Adhkar |  | Tilad Ruqaa 20.48px / 700 | #26221F | #D3C5B1 شفافية 220 | 52، 491، 241×31 |  |
| 13 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #D3C5B1 شفافية 220 | 31، 505، 7×24 |  |
| 14 | زر | مواقيت الصلاة الصلاة الجاية — العصر ٢:٠٣:٠٠ ‹ | Prayer times Next prayer: Asr 2:03:00 ‹ | مواقيت الصلاة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #E4D8C7 شفافية 235 | 12، 590، 367×118 | 24px |
| 15 | نص | مواقيت الصلاة | Prayer times |  | Tilad Ruqaa 20.48px / 700 | #26221F | #E4D8C7 شفافية 235 | 52، 611، 241×31 |  |
| 16 | نص | الصلاة الجاية — العصر | Next prayer: Asr |  | IBM Plex Sans Arabic 16px / 700 | #783724 | #E4D8C7 شفافية 235 | 104، 657، 172×26 |  |
| 17 | نص | ٢:٠٣:٠٠ | 2:03:00 |  | IBM Plex Sans Arabic 16px / 700 | #783724 | #E4D8C7 شفافية 235 | 52، 657، 43×26 |  |
| 18 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #E4D8C7 شفافية 235 | 31، 637، 7×24 |  |
| 19 | زر | ثبّت التطبيق على جهازك | Install the app on your device | خطوات التثبيت: كمبيوتر | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #E8E1D5 | 12، 771، 367×46 | 16px |
| 20 | نص | ثبّت التطبيق على جهازك | Install the app on your device |  | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #E8E1D5 | 123، 784، 118×20 |  |

### 02. نافذة معنى الاسم

- الغرض: تشرح معنى تِلاد وأثره وصلته بالهوية.
- يُفتح من: علامة «؟» بجانب الاسم في الرئيسية.
- الرجوع: «→ رجوع» فوق، أو الضغط خارج النافذة، أو رجوع الجهاز. يعود إلى الرئيسية.
- السلوك: تصعد من أسفل الشاشة في 0.28 ثانية، وعلى التابلت تظهر في الوسط.
- الصور: screens/02-name-sheet--ar.webp، screens/02-name-sheet--dark.webp، screens/02-name-sheet--en.webp، screens/02-name-sheet-2--ar.webp، screens/02-name-sheet-2--dark.webp، screens/02-name-sheet-2--en.webp، screens/02-name-sheet-3--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | → رجوع | ← Back | الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 289، 82، 79×40 | 8px |
| 2 | عنوان صفحة | تِلاد | Tilad |  | Aref Ruqaa 43.2px / 700 | #35302B | #E8E1D5 | 22، 154، 346×58 |  |
| 3 | فقرة | ما صحبك قديمًا، وبقي عزيزًا عليك | What has long been with you, and remained dear |  | IBM Plex Sans Arabic 16.32px / 400 | #544D45 | #E8E1D5 | 22، 212، 346×32 |  |
| 4 | عنوان فرعي | معنى الاسم | Meaning of the name |  | IBM Plex Sans Arabic 18.56px / 700 | #783724 | #D3C5B1 | 40، 274، 310×36 |  |
| 5 | فقرة | التِّلاد في العربية: المالُ القديم النفيس، الذي نشأ عندك أو ورثتَه عن آبائك، فطال مُقامه معك حتى صار جزءًا منك. وضدُّه الطارف، وهو ما استحدثتَه قريبًا. | In Arabic, "tilad" is old, precious wealth: what grew up with you or came to you from your forefathers, and stayed so long that it became part of you. Its opposite is "tarif", what you acquired recently. |  | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #D3C5B1 | 40، 314، 310×92 |  |
| 6 | عنوان فرعي | من أين جاء؟ | Where does it come from? |  | IBM Plex Sans Arabic 18.56px / 700 | #783724 | #DCD0BE | 40، 450، 310×36 |  |
| 7 | فقرة | قال عبد الله بن مسعود رضي الله عنه في سور بني إسرائيل والكهف ومريم: | Abdullah ibn Mas'ud, may Allah be pleased with him, said about the surahs Bani Isra'il, Al-Kahf and Maryam: |  | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #DCD0BE | 40، 490، 310×61 |  |
| 8 | فقرة | «إِنَّهُنَّ مِنَ الْعِتَاقِ الْأُوَلِ، وَهُنَّ مِنْ تِلَادِي» |  |  | Amiri Quran 21.44px / 400 | #26221F | #DCD0BE | 40، 555، 310×46 |  |
| 9 | فقرة | رواه البخاري (٤٧٠٨) | Narrated by al-Bukhari (4708) |  | IBM Plex Sans Arabic 13.76px / 400 | #544D45 | #DCD0BE | 40، 605، 310×27 |  |
| 10 | فقرة | أي: من أوّل ما تعلّمتُ من القرآن. لم يعُدَّ تِلادَه ذهبًا ولا أرضًا، بل سورًا سكنت قلبه منذ البدايات، ولم تفارقه. | That is: among the first of the Quran I learned. He did not count gold or land as his tilad, but surahs that settled in his heart from the beginning and never left it. |  | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #DCD0BE | 40، 640، 310×92 |  |
| 11 | عنوان فرعي | وإن أبعدتك الأيام؟ | And if the days took you away? |  | IBM Plex Sans Arabic 18.56px / 700 | #783724 | #E4D8C7 | 40، 776، 310×36 |  |
| 12 | فقرة | في كلٍّ منّا خيرٌ قديمٌ أصيل، وعهدٌ بالطاعة والمداومة. وقد تأخذنا الأيام فنفتُر أو نبتعد، غير أنّ البُعد طارفٌ عابر، والخيرَ تِلادٌ باقٍ. فإذا رجعتَ بعد انقطاع، فلستَ تبدأ من جديد، بل تعود إلى تِلادك. | In each of us there is an old, genuine good, and a promise of obedience and constancy. The days may slow us down or take us away, yet distance is a passing "tarif", and goodness is a lasting "tilad". When you return after a break, you are not starting over; you are coming back to your tilad. |  | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #E4D8C7 | 40، 816، 310×122 |  |
| 13 | عنوان فرعي | وما تِلادُك أنت؟ | And what is your tilad? |  | IBM Plex Sans Arabic 18.56px / 700 | #783724 | #EBE2D4 | 40، 982، 310×36 |  |
| 14 | فقرة | لهذا وُجد هذا التطبيق: أن يكون القرآن والذكر تِلادَك. صُحبةٌ تبدأ بآية، وتنمو بالمداومة، حتى تصير أقدم ما تملك وأغلاه. | This is why the app exists: for the Quran and dhikr to be your tilad. A companionship that begins with one ayah and grows with constancy, until it is the oldest and dearest thing you own. |  | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #EBE2D4 | 40، 1022، 310×92 |  |
| 15 | بند | المحراب | The mihrab |  | IBM Plex Sans Arabic 15.36px / 700 | #783724 | #EBE2D4 | 279، 1135، 71×28 |  |
| 16 | شرح | موضعُ سكينةٍ تعود إليه كلَّ يوم. | A place of calm to return to every day. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #EBE2D4 | 40، 1135، 231×28 |  |
| 17 | بند | الخط | The script |  | IBM Plex Sans Arabic 15.36px / 700 | #783724 | #EBE2D4 | 279، 1180، 71×28 |  |
| 18 | شرح | حرفٌ عربيٌّ أصيل، يحمل روح الاسم. | An authentic Arabic letter that carries the spirit of the name. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #EBE2D4 | 40، 1180، 231×28 |  |
| 19 | بند | الألوان | The colours |  | IBM Plex Sans Arabic 15.36px / 700 | #783724 | #EBE2D4 | 279، 1224، 71×28 |  |
| 20 | شرح | دفءُ الورق العتيق، ولونُ الحبر. | The warmth of old paper and the colour of ink. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #EBE2D4 | 40، 1224، 231×28 |  |
| 21 | فقرة | ما تُداوم عليه اليوم، هو تِلادُك غدًا. | What you keep up today is your tilad tomorrow. |  | Tilad Ruqaa 20.8px / 700 | #783724 | #E8E1D5 | 22، 1286، 346×35 |  |

### 03. القائمة الجانبية

- الغرض: التنقل بين الأقسام، والإعدادات، والمساعدة، وحجم الخط.
- يُفتح من: زر «القائمة» فوق.
- الرجوع: علامة ✕ أو الضغط خارجها أو رجوع الجهاز.
- السلوك: الضغط على «المصحف» يفتح تحته قائمة فرعية. باقي البنود تنتقل مباشرة.
- الصور: screens/03-drawer--ar.webp، screens/03-drawer--dark.webp، screens/03-drawer--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | الرئيسية ‹ | Home ‹ | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 86، 320×58 |  |
| 4 | نص | الرئيسية | Home |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 103، 228×24 |  |
| 5 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 106، 6×18 |  |
| 6 | زر | المصحف ‹ | Quran ‹ | القائمة الجانبية: المصحف مفتوح | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 144، 320×59 |  |
| 7 | نص | المصحف | Quran |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 162، 228×24 |  |
| 8 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 165، 6×18 |  |
| 9 | زر | الأذكار ‹ | Adhkar ‹ | الأذكار | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 203، 320×58 |  |
| 10 | نص | الأذكار | Adhkar |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 220، 228×24 |  |
| 11 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 223، 6×18 |  |
| 12 | زر | مواقيت الصلاة ‹ | Prayer times ‹ | مواقيت الصلاة | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 261، 320×59 |  |
| 13 | نص | مواقيت الصلاة | Prayer times |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 279، 228×24 |  |
| 14 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 282، 6×18 |  |
| 15 | زر | الإعدادات والتذكيرات ‹ | Settings and reminders ‹ | الإعدادات والتذكيرات | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 320، 320×59 |  |
| 16 | نص | الإعدادات والتذكيرات | Settings and reminders |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 338، 228×25 |  |
| 17 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 341، 6×18 |  |
| 18 | زر | المساعدة والتثبيت ‹ | Help and install ‹ | المساعدة والتثبيت | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 379، 320×59 |  |
| 19 | نص | المساعدة والتثبيت | Help and install |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 397، 228×25 |  |
| 20 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 400، 6×18 |  |
| 21 | نص بارز | حجم الخط | Text size |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 190، 475، 180×25 |  |
| 22 | زر | أ− | A− | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 139، 467، 38×40 | 9px |
| 23 | زر | أ | A | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 97، 467، 38×40 | 9px |
| 24 | زر | أ+ | A+ | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 55، 467، 38×40 | 9px |

### 04. القائمة الجانبية: المصحف مفتوح

- الغرض: روابط مباشرة لأجزاء المصحف.
- يُفتح من: بند «المصحف» في القائمة.
- الرجوع: الضغط على «المصحف» مرة ثانية يطوي القائمة الفرعية.
- السلوك: علامات المصحف الثلاث تظهر هنا وتنقل إلى مكانها بعد حفظها.
- الصور: screens/04-drawer-mushaf--ar.webp، screens/04-drawer-mushaf--dark.webp، screens/04-drawer-mushaf--en.webp، screens/04-drawer-mushaf-2--ar.webp، screens/04-drawer-mushaf-2--dark.webp، screens/04-drawer-mushaf-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | الرئيسية ‹ | Home ‹ | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 86، 320×58 |  |
| 4 | نص | الرئيسية | Home |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 103، 228×24 |  |
| 5 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 106، 6×18 |  |
| 6 | زر | المصحف ‹ | Quran ‹ | القائمة الجانبية | IBM Plex Sans Arabic 16px / 600 | #26221F | #DACFBE | 51، 144، 320×59 |  |
| 7 | نص | المصحف | Quran |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #DACFBE | 83، 162، 228×24 |  |
| 8 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #DACFBE | 59، 171، 18×6 |  |
| 9 | زر | فتح المصحف ‹ | Open the Quran ‹ | المصحف: الرئيسية | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 203، 320×51 |  |
| 10 | نص | فتح المصحف | Open the Quran |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 218، 214×22 |  |
| 11 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 220، 6×18 |  |
| 12 | زر | الورد اليومي ‹ | Daily portion ‹ | المصحف: الرئيسية | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 254، 320×51 |  |
| 13 | نص | الورد اليومي | Daily portion |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 269، 214×22 |  |
| 14 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 271، 6×18 |  |
| 15 | نص | علاماتك المرجعية | Your bookmarks |  | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F5F0E6 | 190، 319، 106×24 |  |
| 16 | زر | العلامة الذهبية لسه فاضية | Gold bookmark Empty | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #F5F0E6 | 51، 348، 320×60 |  |
| 17 | نص بارز | العلامة الذهبية | Gold bookmark |  | IBM Plex Sans Arabic 14.88px / 900 | #26221F | #F5F0E6 | 65، 356، 213×22 |  |
| 18 | نص صغير | لسه فاضية | Empty |  | IBM Plex Sans Arabic 12.48px / 500 | #544D45 | #F5F0E6 | 65، 379، 213×21 |  |
| 19 | زر | العلامة الزمردية لسه فاضية | Emerald bookmark Empty | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #F5F0E6 | 51، 408، 320×60 |  |
| 20 | نص بارز | العلامة الزمردية | Emerald bookmark |  | IBM Plex Sans Arabic 14.88px / 900 | #26221F | #F5F0E6 | 65، 416، 213×22 |  |
| 21 | نص صغير | لسه فاضية | Empty |  | IBM Plex Sans Arabic 12.48px / 500 | #544D45 | #F5F0E6 | 65، 438، 213×21 |  |
| 22 | زر | العلامة العنابية لسه فاضية | Burgundy bookmark Empty | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #F5F0E6 | 51، 467، 320×60 |  |
| 23 | نص بارز | العلامة العنابية | Burgundy bookmark |  | IBM Plex Sans Arabic 14.88px / 900 | #26221F | #F5F0E6 | 65، 475، 213×22 |  |
| 24 | نص صغير | لسه فاضية | Empty |  | IBM Plex Sans Arabic 12.48px / 500 | #544D45 | #F5F0E6 | 65، 498، 213×21 |  |
| 25 | زر | الفهرس ‹ | Index ‹ | الفهرس بالسور | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 533، 320×51 |  |
| 26 | نص | الفهرس | Index |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 548، 214×22 |  |
| 27 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 550، 6×18 |  |
| 28 | زر | مراجعة الحُفّاظ ‹ | Hifz review ‹ | مراجعة الحُفّاظ | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 584، 320×51 |  |
| 29 | نص | مراجعة الحُفّاظ | Hifz review |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 599، 214×22 |  |
| 30 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 601، 6×18 |  |
| 31 | زر | الأوراد السابقة سجل أورادك وختماتك ‹ | Past portions Your record of portions and khatmas ‹ | الأوراد السابقة | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 635، 320×64 |  |
| 32 | نص | الأوراد السابقة | Past portions |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 646، 214×43 |  |
| 33 | نص صغير | سجل أورادك وختماتك | Your record of portions and khatmas |  | IBM Plex Sans Arabic 12.48px / 500 | #544D45 | #F5F0E6 | 82، 668، 214×21 |  |
| 34 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 659، 6×18 |  |
| 35 | زر | فضل قراءة القرآن ‹ | Virtue of reciting the Quran ‹ | فضل قراءة القرآن | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 51، 699، 320×51 |  |
| 36 | نص | فضل قراءة القرآن | Virtue of reciting the Quran |  | IBM Plex Sans Arabic 15.2px / 600 | #26221F | #F5F0E6 | 82، 714، 214×22 |  |
| 37 | نص | ‹ |  |  | IBM Plex Sans Arabic 17.6px / 600 | #544D45 | #F5F0E6 | 65، 716، 6×18 |  |
| 38 | زر | الأذكار ‹ | Adhkar ‹ | الأذكار | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 750، 320×58 |  |
| 39 | نص | الأذكار | Adhkar |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 767، 228×24 |  |
| 40 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 770، 6×18 |  |
| 41 | زر | مواقيت الصلاة ‹ | Prayer times ‹ | مواقيت الصلاة | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 808، 320×59 |  |
| 42 | نص | مواقيت الصلاة | Prayer times |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 826، 228×24 |  |
| 43 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 829، 6×18 |  |
| 44 | زر | الإعدادات والتذكيرات ‹ | Settings and reminders ‹ | الإعدادات والتذكيرات | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 867، 320×59 |  |
| 45 | نص | الإعدادات والتذكيرات | Settings and reminders |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 885، 228×25 |  |
| 46 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 888، 6×18 |  |
| 47 | زر | المساعدة والتثبيت ‹ | Help and install ‹ | المساعدة والتثبيت | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 51، 926، 320×59 |  |
| 48 | نص | المساعدة والتثبيت | Help and install |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 83، 944، 228×25 |  |
| 49 | نص | ‹ |  |  | IBM Plex Sans Arabic 18.4px / 600 | #544D45 | #F3EDE3 | 65، 947، 6×18 |  |
| 50 | نص بارز | حجم الخط | Text size |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 190، 1022، 180×25 |  |
| 51 | زر | أ− | A− | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 139، 1014، 38×40 | 9px |
| 52 | زر | أ | A | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 97، 1014، 38×40 | 9px |
| 53 | زر | أ+ | A+ | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 55، 1014، 38×40 | 9px |

### 05. الأوراد السابقة

- الغرض: سجل ما أتمه المستخدم من أوراد وختمات.
- يُفتح من: القائمة ← المصحف ← الأوراد السابقة.
- الرجوع: «→ رجوع للقائمة» يعود إلى القائمة.
- السلوك: يبقى فارغًا وفيه شرح حتى يُسجَّل أول إنجاز.
- الصور: screens/05-history--ar.webp، screens/05-history--dark.webp، screens/05-history--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | → رجوع للقائمة | ← Back to menu | القائمة الجانبية | IBM Plex Sans Arabic 14.72px / 600 | #783724 | #E8E1D5 | 50، 85، 322×38 | 8px |
| 4 | عنوان فرعي | الأوراد السابقة | Past portions |  | IBM Plex Sans Arabic 17.28px / 700 | #35302B | #E8E1D5 | 52، 135، 318×26 |  |
| 5 | فقرة | سجلّك بيتملى لوحده: كل ورد يومي تتمّه، وكل يوم مراجعة حُفّاظ تسجّله، وكل ختمة تخلّصها، هتلاقيها هنا بتاريخها، وقرأت فيها منين لفين. | Your record fills itself: every portion you complete, every hifz review day and every khatma appears here with its date and where you read from and to. |  | IBM Plex Sans Arabic 14.72px / 600 | #544D45 | #E8E1D5 | 52، 169، 318×86 |  |
| 6 | نص | أول ما تتم وردك اليومي، أو تسجّل يوم مراجعة في «مراجعة الحُفّاظ»، أو تخلّص ختمة، هتلاقيها هنا بتاريخها على طول، من غير ما تعمل حاجة. | When you complete your daily portion, record a hifz review day or finish a khatma, it will appear here with its date. |  | IBM Plex Sans Arabic 15.04px / 600 | #544D45 | #F3EDE3 | 50، 269، 322×173 | 18px |
| 7 | نص بارز | لسه ما فيش حاجة متسجلة | Nothing recorded yet |  | IBM Plex Sans Arabic 16.32px / 900 | #35302B | #F3EDE3 | 69، 292، 284×33 |  |

### 06. الإعدادات والتذكيرات

- الغرض: اللغة، والمظهر، والاهتزاز، والإشعارات، والأذان، ومنبهات الورد، والنسخة الاحتياطية، والإصدار.
- يُفتح من: القائمة ← الإعدادات والتذكيرات.
- الرجوع: «→ رجوع للقائمة».
- السلوك: كل تغيير يُحفظ فورًا بلا زر حفظ. الاهتزاز يختفي على الآيفون.
- الصور: screens/06-settings--ar.webp، screens/06-settings--dark.webp، screens/06-settings--en.webp، screens/06-settings-2--ar.webp، screens/06-settings-2--dark.webp، screens/06-settings-2--en.webp، screens/06-settings-3--ar.webp، screens/06-settings-3--dark.webp، screens/06-settings-3--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | → رجوع للقائمة | ← Back to menu | القائمة الجانبية | IBM Plex Sans Arabic 14.72px / 600 | #783724 | #E8E1D5 | 50، 85، 322×38 | 8px |
| 4 | عنوان فرعي | الإعدادات والتذكيرات | Settings and reminders |  | IBM Plex Sans Arabic 16px / 600 | #35302B | #E8E1D5 | 52، 137، 318×24 |  |
| 5 | نص بارز | اللغة · Language | Language · اللغة |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 147، 184، 223×25 |  |
| 6 | زر | English | العربية | يبدّل اللغة | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 52، 177، 85×39 | 999px |
| 7 | نص بارز | الوضع الداكن | Dark mode |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 105، 246، 265×25 |  |
| 8 | زر | [التبديل بين الوضع الفاتح والداكن] |  | يبدّل الفاتح والليلي | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #F3EDE3 | 52، 239، 43×40 | 9px |
| 9 | نص بارز | الاهتزاز | Vibration |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 105، 309، 265×25 |  |
| 10 | زر | [تشغيل أو إيقاف الاهتزاز عند إتمام العدّاد] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #F3EDE3 | 52، 302، 43×40 | 9px |
| 11 | نص بارز | إشعارات التطبيق | App notifications |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 365، 318×25 |  |
| 12 | نص صغير | مرفوضة من الجهاز | Blocked by the device |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، 390، 318×22 |  |
| 13 | زر | حاول تفعيل الإشعارات | Try to turn on | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 212، 422، 158×39 | 999px |
| 14 | نص بارز | تذكير أذكار الصباح | Morning adhkar reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 483، 318×25 |  |
| 15 | حقل | 06:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 272، 518، 98×39 | 10px |
| 16 | زر | [تشغيل أو إيقاف تذكير أذكار الصباح] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 207، 522، 56×32 | 999px |
| 17 | نص بارز | تذكير أذكار المساء | Evening adhkar reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 580، 318×25 |  |
| 18 | حقل | 18:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 272، 615، 98×39 | 10px |
| 19 | زر | [تشغيل أو إيقاف تذكير أذكار المساء] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 207، 619، 56×32 | 999px |
| 20 | نص بارز | منبهات الورد اليومي | Daily portion alarms |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 189، 686، 181×25 |  |
| 21 | زر | + إضافة منبه | + Add alarm | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 52، 677، 126×42 | 999px |
| 22 | نص | + |  |  | IBM Plex Sans Arabic 18.4px / 700 | #F2D5C7 | #35302B | 138، 686، 24×24 | 50% |
| 23 | نص | منبه ١ | Alarm 1 |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 325، 754، 31×22 |  |
| 24 | حقل | 07:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 180، 746، 136×39 | 10px |
| 25 | زر | [تشغيل أو إيقاف منبه ١ للورد اليومي] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #DED5C6 | 115، 749، 56×32 | 999px |
| 26 | زر | [حذف منبه ١ للورد اليومي] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F5F0E6 | 66، 745، 40×40 | 50% |
| 27 | نص | الصوت | Sound |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 317، 804، 39×22 |  |
| 28 | قائمة اختيار | رنين هادئ جرس لطيف نغمة الفجر نغمة خفيفة | Soft chime Gentle bell Dawn tone Light tone | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 176، 796، 133×39 | 10px |
| 29 | زر | جرّب الصوت | Test sound | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #3F3832 | #F5F0E6 | 66، 795، 100×40 | 999px |
| 30 | نص بارز | إشعارات الصلاة | Prayer notifications |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 118، 877، 252×25 |  |
| 31 | زر | [تشغيل أو إيقاف إشعارات الصلاة] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 52، 873، 56×32 | 999px |
| 32 | نص بارز | صوت الأذان | Adhan sound |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 928، 318×25 |  |
| 33 | زر | جرّب الصوت | Test sound | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 264، 963، 106×39 | 999px |
| 34 | زر | [تشغيل أو إيقاف صوت الأذان مع إشعار الصلاة] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 199، 966، 56×32 | 999px |
| 35 | نص بارز | تذكير ذكر كل ربع ساعة | Periodic dhikr reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 1025، 318×25 |  |
| 36 | قائمة اختيار | كل ٥ دقائق كل ١٥ دقيقة كل ٣٠ دقيقة كل ساعة | Every 5 minutes Every 15 minutes Every 30 minutes Every hour | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 260، 1060، 110×39 | 10px |
| 37 | زر | [تشغيل أو إيقاف إشعار الذكر الدوري] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 195، 1063، 56×32 | 999px |
| 38 | نص بارز | تذكير لطيف عند الغياب | Gentle reminder when away |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 1122، 318×25 |  |
| 39 | قائمة اختيار | بعد ١٢ ساعة بعد يوم بعد يومين | After 12 hours After one day After two days | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 261، 1157، 109×39 | 10px |
| 40 | زر | [تشغيل أو إيقاف التذكير اللطيف عند الغياب] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 196، 1160، 56×32 | 999px |
| 41 | نص بارز | حجم خط تلقائي | Automatic text size |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 118، 1222، 252×25 |  |
| 42 | زر | [تشغيل أو إيقاف حجم الخط التلقائي حسب طول الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 52، 1219، 56×32 | 999px |
| 43 | نص بارز | من غير نت | Offline |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 62، 1274، 308×25 |  |
| 44 | نص صغير | جاهز — الأذكار والمصحف على جهازك ✓ | Ready. Adhkar and Quran are on your device ✓ |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 62، 1299، 308×22 |  |
| 45 | نص بارز | نسخة احتياطية | Backup |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 1344، 318×25 |  |
| 46 | نص صغير | علاماتك وأورادك وإعداداتك في ملف تحتفظ بيه | Your bookmarks, portions and settings in a file you keep |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، 1369، 318×22 |  |
| 47 | زر | احفظ نسخة | Save backup | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 267، 1400، 103×39 | 999px |
| 48 | زر | استرجع | Restore | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 182، 1400، 76×39 | 999px |
| 49 | نص بارز | إصدار التطبيق | App version |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 1462، 318×25 |  |
| 50 | نص صغير | 2026.12.30.2 |  |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، 1487، 318×22 |  |
| 51 | زر | دوّر على تحديث | Check for updates | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 246، 1519، 124×39 | 999px |
| 52 | نص بارز | فيه مشكلة؟ | Something wrong? |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 165، 1580، 205×25 |  |
| 53 | نص صغير | تقرير تقني من غير أي بيانات شخصية | A technical report without personal data |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 165، 1605، 205×22 |  |
| 54 | زر | انسخ التقرير | Copy report | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 52، 1585، 102×39 | 999px |
| 55 | عنوان يُفتح | الخصوصية والمصادر | Privacy and sources | الخصوصية والمصادر | IBM Plex Sans Arabic 16px / 600 | #26221F | #E8E1D5 | 68، 1655، 287×44 |  |
| 56 | فقرة | موقعك وعلاماتك وأورادك وإعداداتك محفوظة على جهازك بس. التطبيق من غير حساب ولا إعلانات ولا تتبّع، ومواقيت الصلاة والقبلة بتتحسب على جهازك. | Your location, bookmarks, portions and settings stay on your device only. No account, no ads, no tracking. Prayer times and qibla are calculated on your device. |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 1715، 287×122 |  |
| 57 | فقرة | استضافة الموقع (GitHub) بتسجّل عنوان الإنترنت بتاع الزوار زي أي موقع. | The site host (GitHub) logs visitors' IP addresses, like any website. |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 1853، 287×61 |  |
| 58 | بند | نص المصحف: و عن طريق | Quran text: and via |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 1930، 268×61 |  |
| 59 | bdi | Quran Academy |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 129، 1933، 114×24 |  |
| 60 | رابط | [أيقونة بلا نص] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 76، 1933، 259×54 |  |
| 61 | رابط | [أيقونة بلا نص] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 118، 1963، 104×24 |  |
| 62 | بند | حساب المواقيت: | Prayer time calculation: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 1990، 268×30 |  |
| 63 | رابط | [أيقونة بلا نص] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 165، 1993، 63×24 |  |
| 64 | bdi | (MIT) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 122، 1993، 39×24 |  |
| 65 | بند | المدن: | Cities: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 2021، 268×30 |  |
| 66 | رابط | [أيقونة بلا نص] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 212، 2024، 79×24 |  |
| 67 | bdi | (CC BY 4.0) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 128، 2024، 81×24 |  |
| 68 | بند | الخطوط: | Fonts: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 2051، 268×61 |  |
| 69 | bdi | Amiri Quran · Aref Ruqaa · IBM Plex Sans Arabic (OFL) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 91، 2054، 245×54 |  |
| 70 | رابط | [أيقونة بلا نص] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 197، 2115، 138×24 |  |
| 71 | نص بارز | سلسلة أيامك | Your days |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 166، 1728، 204×25 |  |
| 72 | نص صغير | لسه ما بدأتش | Not started yet |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 166، 1753، 204×22 |  |
| 73 | زر | شارك الرابط | Share the link | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #3F3832 | #E8E1D5 | 52، 1731، 104×41 | 999px |

### 07. الخصوصية والمصادر

- الغرض: جزء يُفتح داخل الإعدادات.
- يُفتح من: الإعدادات ← الخصوصية والمصادر.
- الرجوع: يُطوى بالضغط على عنوانه.
- السلوك: الروابط فيه تفتح في صفحة جديدة.
- الصور: screens/07-privacy--ar.webp، screens/07-privacy--dark.webp، screens/07-privacy--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | → رجوع للقائمة | ← Back to menu | القائمة الجانبية | IBM Plex Sans Arabic 14.72px / 600 | #783724 | #E8E1D5 | 50، -1342، 322×38 | 8px |
| 4 | عنوان فرعي | الإعدادات والتذكيرات | Settings and reminders |  | IBM Plex Sans Arabic 16px / 600 | #35302B | #E8E1D5 | 52، -1290، 318×24 |  |
| 5 | نص بارز | اللغة · Language | Language · اللغة |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 147، -1243، 223×25 |  |
| 6 | زر | English | العربية | يبدّل اللغة | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 52، -1250، 85×39 | 999px |
| 7 | نص بارز | الوضع الداكن | Dark mode |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 105، -1181، 265×25 |  |
| 8 | زر | [التبديل بين الوضع الفاتح والداكن] |  | يبدّل الفاتح والليلي | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #F3EDE3 | 52، -1188، 43×40 | 9px |
| 9 | نص بارز | الاهتزاز | Vibration |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 105، -1118، 265×25 |  |
| 10 | زر | [تشغيل أو إيقاف الاهتزاز عند إتمام العدّاد] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #F3EDE3 | 52، -1125، 43×40 | 9px |
| 11 | نص بارز | إشعارات التطبيق | App notifications |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -1062، 318×25 |  |
| 12 | نص صغير | مرفوضة من الجهاز | Blocked by the device |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، -1037، 318×22 |  |
| 13 | زر | حاول تفعيل الإشعارات | Try to turn on | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 212، -1005، 158×39 | 999px |
| 14 | نص بارز | تذكير أذكار الصباح | Morning adhkar reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -944، 318×25 |  |
| 15 | حقل | 06:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 272، -909، 98×39 | 10px |
| 16 | زر | [تشغيل أو إيقاف تذكير أذكار الصباح] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 207، -905، 56×32 | 999px |
| 17 | نص بارز | تذكير أذكار المساء | Evening adhkar reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -847، 318×25 |  |
| 18 | حقل | 18:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 272، -812، 98×39 | 10px |
| 19 | زر | [تشغيل أو إيقاف تذكير أذكار المساء] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 207، -808، 56×32 | 999px |
| 20 | نص بارز | منبهات الورد اليومي | Daily portion alarms |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 189، -741، 181×25 |  |
| 21 | زر | + إضافة منبه | + Add alarm | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 52، -750، 126×42 | 999px |
| 22 | نص | + |  |  | IBM Plex Sans Arabic 18.4px / 700 | #F2D5C7 | #35302B | 138، -741، 24×24 | 50% |
| 23 | نص | منبه ١ | Alarm 1 |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 325، -673، 31×22 |  |
| 24 | حقل | 07:00 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 180، -681، 136×39 | 10px |
| 25 | زر | [تشغيل أو إيقاف منبه ١ للورد اليومي] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #DED5C6 | 115، -678، 56×32 | 999px |
| 26 | زر | [حذف منبه ١ للورد اليومي] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F5F0E6 | 66، -682، 40×40 | 50% |
| 27 | نص | الصوت | Sound |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 317، -623، 39×22 |  |
| 28 | قائمة اختيار | رنين هادئ جرس لطيف نغمة الفجر نغمة خفيفة | Soft chime Gentle bell Dawn tone Light tone | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 176، -631، 133×39 | 10px |
| 29 | زر | جرّب الصوت | Test sound | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #3F3832 | #F5F0E6 | 66، -632، 100×40 | 999px |
| 30 | نص بارز | إشعارات الصلاة | Prayer notifications |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 118، -550، 252×25 |  |
| 31 | زر | [تشغيل أو إيقاف إشعارات الصلاة] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 52، -554، 56×32 | 999px |
| 32 | نص بارز | صوت الأذان | Adhan sound |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -499، 318×25 |  |
| 33 | زر | جرّب الصوت | Test sound | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 264، -464، 106×39 | 999px |
| 34 | زر | [تشغيل أو إيقاف صوت الأذان مع إشعار الصلاة] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 199، -461، 56×32 | 999px |
| 35 | نص بارز | تذكير ذكر كل ربع ساعة | Periodic dhikr reminder |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -402، 318×25 |  |
| 36 | قائمة اختيار | كل ٥ دقائق كل ١٥ دقيقة كل ٣٠ دقيقة كل ساعة | Every 5 minutes Every 15 minutes Every 30 minutes Every hour | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 260، -367، 110×39 | 10px |
| 37 | زر | [تشغيل أو إيقاف إشعار الذكر الدوري] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 195، -364، 56×32 | 999px |
| 38 | نص بارز | تذكير لطيف عند الغياب | Gentle reminder when away |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -305، 318×25 |  |
| 39 | قائمة اختيار | بعد ١٢ ساعة بعد يوم بعد يومين | After 12 hours After one day After two days | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 261، -270، 109×39 | 10px |
| 40 | زر | [تشغيل أو إيقاف التذكير اللطيف عند الغياب] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 196، -267، 56×32 | 999px |
| 41 | نص بارز | حجم خط تلقائي | Automatic text size |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 118، -205، 252×25 |  |
| 42 | زر | [تشغيل أو إيقاف حجم الخط التلقائي حسب طول الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #463F39 | 52، -208، 56×32 | 999px |
| 43 | نص بارز | من غير نت | Offline |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 62، -153، 308×25 |  |
| 44 | نص صغير | جاهز — الأذكار والمصحف على جهازك ✓ | Ready. Adhkar and Quran are on your device ✓ |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 62، -128، 308×22 |  |
| 45 | نص بارز | نسخة احتياطية | Backup |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، -83، 318×25 |  |
| 46 | نص صغير | علاماتك وأورادك وإعداداتك في ملف تحتفظ بيه | Your bookmarks, portions and settings in a file you keep |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، -58، 318×22 |  |
| 47 | زر | احفظ نسخة | Save backup | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 267، -27، 103×39 | 999px |
| 48 | زر | استرجع | Restore | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 182، -27، 76×39 | 999px |
| 49 | نص بارز | إصدار التطبيق | App version |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 52، 35، 318×25 |  |
| 50 | نص صغير | 2026.12.30.2 |  |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 52، 60، 318×22 |  |
| 51 | زر | دوّر على تحديث | Check for updates | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 246، 92، 124×39 | 999px |
| 52 | نص بارز | فيه مشكلة؟ | Something wrong? |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 165، 153، 205×25 |  |
| 53 | نص صغير | تقرير تقني من غير أي بيانات شخصية | A technical report without personal data |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 165، 178، 205×22 |  |
| 54 | زر | انسخ التقرير | Copy report | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #FBF8F2 | #463F39 شفافية 53 | 52، 158، 102×39 | 999px |
| 55 | عنوان يُفتح | الخصوصية والمصادر | Privacy and sources | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 600 | #26221F | #E8E1D5 | 68، 228، 287×44 |  |
| 56 | فقرة | موقعك وعلاماتك وأورادك وإعداداتك محفوظة على جهازك بس. التطبيق من غير حساب ولا إعلانات ولا تتبّع، ومواقيت الصلاة والقبلة بتتحسب على جهازك. | Your location, bookmarks, portions and settings stay on your device only. No account, no ads, no tracking. Prayer times and qibla are calculated on your device. |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 288، 287×122 |  |
| 57 | فقرة | استضافة الموقع (GitHub) بتسجّل عنوان الإنترنت بتاع الزوار زي أي موقع. | The site host (GitHub) logs visitors' IP addresses, like any website. |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 426، 287×61 |  |
| 58 | بند | نص المصحف: و عن طريق | Quran text: and via |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 503، 268×61 |  |
| 59 | bdi | Quran Academy |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 129، 506، 114×24 |  |
| 60 | رابط | Tanzil Project |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 76، 506، 259×54 |  |
| 61 | رابط | AlQuran Cloud |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 118، 536، 104×24 |  |
| 62 | بند | حساب المواقيت: | Prayer time calculation: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 563، 268×30 |  |
| 63 | رابط | adhan-js |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 165، 566، 63×24 |  |
| 64 | bdi | (MIT) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 122، 566، 39×24 |  |
| 65 | بند | المدن: | Cities: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 594، 268×30 |  |
| 66 | رابط | GeoNames |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 212، 597، 79×24 |  |
| 67 | bdi | (CC BY 4.0) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 128، 597، 81×24 |  |
| 68 | بند | الخطوط: | Fonts: |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 68، 624، 268×61 |  |
| 69 | bdi | Amiri Quran · Aref Ruqaa · IBM Plex Sans Arabic (OFL) |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 91، 627، 245×54 |  |
| 70 | رابط | نصوص التراخيص كاملة | Full licence texts | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 197، 688، 138×24 |  |
| 71 | نص بارز | سلسلة أيامك | Your days |  | IBM Plex Sans Arabic 14.72px / 600 | #26221F | #E8E1D5 | 166، 760، 204×25 |  |
| 72 | نص صغير | لسه ما بدأتش | Not started yet |  | IBM Plex Sans Arabic 12.48px / 400 | #544D45 | #E8E1D5 | 166، 785، 204×22 |  |
| 73 | زر | شارك الرابط | Share the link | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #3F3832 | #E8E1D5 | 52، 763، 104×41 | 999px |

### 08. المساعدة والتثبيت

- الغرض: خطوات التثبيت على أندرويد وآيفون وإرشادات الاستخدام.
- يُفتح من: القائمة ← المساعدة والتثبيت.
- الرجوع: «→ رجوع للقائمة».
- السلوك: الأقسام الثلاثة تُفتح وتُطوى. الصورة تعرضها مفتوحة.
- الصور: screens/08-help--ar.webp، screens/08-help--dark.webp، screens/08-help--en.webp، screens/08-help-2--ar.webp، screens/08-help-2--dark.webp، screens/08-help-2--en.webp، screens/08-help-3--ar.webp، screens/08-help-3--dark.webp، screens/08-help-3--en.webp، screens/08-help-4--ar.webp، screens/08-help-4--dark.webp، screens/08-help-4--en.webp، screens/08-help-5--ar.webp، screens/08-help-5--dark.webp، screens/08-help-5--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | نص | تِلاد | Tilad |  | Aref Ruqaa 32.8px / 700 | #35302B | #E8E1D5 | 100، 10، 272×44 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 600 | #544D45 | #E8E1D5 | 50، 12، 40×40 | 8px |
| 3 | زر | → رجوع للقائمة | ← Back to menu | القائمة الجانبية | IBM Plex Sans Arabic 14.72px / 600 | #783724 | #E8E1D5 | 50، 85، 322×38 | 8px |
| 4 | عنوان صفحة | حطّ «تِلاد» على شاشتك الرئيسية زي تطبيق | Put Tilad on your home screen like an app |  | IBM Plex Sans Arabic 14.88px / 600 | #35302B | #F3EDE3 | 64، 149، 241×49 |  |
| 5 | فقرة | افتح الرابط في المتصفح، وبعدين ثبّتها على الشاشة الرئيسية عشان تفتحها بضغطة واحدة كل صباح ومساء. | Open the link in your browser, then install it on your home screen to open it with one tap every morning and evening. |  | IBM Plex Sans Arabic 13.28px / 400 | #544D45 | #F3EDE3 | 64، 202، 241×74 |  |
| 6 | زر | ثبّت التطبيق على شاشتك الرئيسية | Install the app on your home screen | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #F2D5C7 | #35302B | 81، 288، 224×39 | 999px |
| 7 | زر | ورّيني الخطوات | Show me the steps | خطوات التثبيت: كمبيوتر | IBM Plex Sans Arabic 14.08px / 700 | #3F3832 | #F3EDE3 | 185، 335، 120×41 | 999px |
| 8 | زر | ✕ |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #544D45 | #F3EDE3 | 59، 144، 34×34 | 50% |
| 9 | عنوان يُفتح | تثبيت التطبيق على Android | Install on Android | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #E8E1D5 | 52، 397، 318×49 |  |
| 10 | بند | افتح الرابط في متصفح كروم نفسه، مش من جوه واتساب. | Open the link in Chrome itself, not inside WhatsApp. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 452، 296×27 |  |
| 11 | بند | اضغط النقط الثلاث ⋮ اللي جنب شريط العنوان أعلى الشاشة. | Tap the three dots ⋮ next to the address bar at the top. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 480، 296×55 |  |
| 12 | بند | دوّر على أو — كروم غيّر اسم الخيار، فمش هتلاقي «إضافة إلى الشاشة الرئيسية» بالاسم القديم إلا في الإصدارات القديمة. | Look for or . Chrome renamed this option, so "Add to Home screen" only appears in older versions. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 535، 296×82 |  |
| 13 | نص بارز | «تثبيت وإنشاء اختصار» | "Install and create shortcut" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 175، 538، 129×21 |  |
| 14 | نص بارز | «تثبيت التطبيق» | "Install app" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 65، 538، 93×21 |  |
| 15 | بند | هتلاقي الاسم المقترح ظاهر لوحده ، فاختار «تثبيت» أو «إنشاء اختصار»، وبعدين «إضافة» على طول من غير ما تعدّل الاسم. ولو ظهرت لك نافذة تانية بعدها، اختار «إضافة تلقائيًا» وما تقفلهاش، عشان الأيقونة تنزل فعلًا. | The suggested name appears by itself: . Choose "Install" or "Create shortcut", then "Add" without editing the name. If another window appears, choose "Add automatically" so the icon is really added. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 617، 296×137 |  |
| 16 | نص بارز | «تِلاد» | "Tilad" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 137، 620، 36×21 |  |
| 17 | عنوان يُفتح | تثبيت التطبيق على iPhone | Install on iPhone | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #E8E1D5 | 52، 773، 318×49 |  |
| 18 | بند | افتح الرابط في سفاري، أو في كروم لو إصدار الآيفون عندك حديث. | Open the link in Safari, or in Chrome on a recent iOS version. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 828، 296×55 |  |
| 19 | بند | الخيار هنا مش في قائمة النقط، هو في (مربع وسهم لفوق): في سفاري أسفل الشاشة، وفي كروم جنب شريط العنوان. | The option is not in the dots menu. It is under the (a square with an up arrow): at the bottom in Safari, next to the address bar in Chrome. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 883، 296×82 |  |
| 20 | نص بارز | زر المشاركة | Share button |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 95، 886، 61×21 |  |
| 21 | بند | انزل في قائمة المشاركة لتحت لحد ما تلاقي ، واضغطها، هتلاقي الاسم المقترح ظاهر لوحده ، فاضغط «إضافة» على طول من غير ما تعدّله. ولو ظهر مفتاح «فتح كتطبيق ويب» خلّيه شغّال. | Scroll down the share menu until you find , tap it, and the suggested name appears by itself: . Tap "Add" without editing it. If you see "Open as Web App", keep it on. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 966، 296×110 |  |
| 22 | نص بارز | «إضافة إلى الشاشة الرئيسية» | "Add to Home Screen" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 75، 969، 273×48 |  |
| 23 | نص بارز | «تِلاد» | "Tilad" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 246، 1023، 36×21 |  |
| 24 | بند | لو الخيار مش ظاهر في كروم على الآيفون، حدّث كروم من متجر التطبيقات، أو افتح الرابط في سفاري واعمل نفس الخطوات. | If the option is missing in Chrome on iPhone, update Chrome, or open the link in Safari and follow the same steps. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1075، 296×82 |  |
| 25 | عنوان يُفتح | المساعدة والإرشادات العامة | Help and general guidance | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.88px / 600 | #26221F | #E8E1D5 | 52، 1177، 318×49 |  |
| 26 | فقرة | لو فتحت الرابط من جوه واتساب ولسه حاسس إنه مفتوح جواه، اضغط الزرار ده الأول عشان يفتح في المتصفح، وبعدين كمّل الخطوات اللي تحت. خيار الإضافة مش بيظهر جوه واتساب ولا جوه أي تطبيق تاني. | If you opened the link inside WhatsApp and it still seems to be open there, tap this button first to open it in the browser, then follow the steps below. The install option does not appear inside WhatsApp or other apps. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1238، 318×110 |  |
| 27 | زر | ثبّت التطبيق على شاشتك الرئيسية | Install the app on your home screen | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #F2D5C7 | #35302B | 146، 1348، 224×39 | 999px |
| 28 | عنوان فرعي | الأيقونة اللي على شاشتك بتفتح صفحة تانية مش التطبيق؟ | The icon on your screen opens a different page? |  | IBM Plex Sans Arabic 16px / 700 | #3F3832 | #E8E1D5 | 52، 1402، 318×62 |  |
| 29 | فقرة | الأيقونة القديمة اتحفظت وقت إضافتها على الصفحة اللي كنت فاتحها وقتها، والموبايل ما بيحدّثهاش لوحده. عشان الضغطة تفتح «تِلاد» على طول: | The old icon was saved on the page you had open at the time, and the phone does not update it by itself. To make it open Tilad directly: |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1475، 318×82 |  |
| 30 | بند | امسح الأيقونة القديمة من شاشتك الرئيسية (ضغطة مطوّلة عليها، وبعدين «إزالة» أو «حذف»). | Delete the old icon from your home screen (long press, then "Remove" or "Delete"). |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1561، 296×55 |  |
| 31 | بند | افتح رابط التطبيق في المتصفح نفسه (سفاري على آيفون، وكروم على أندرويد) واستنى الشاشة الرئيسية تحمّل على الآخر. | Open the app link in the browser itself (Safari on iPhone, Chrome on Android) and wait for the home screen to load fully. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1616، 296×82 |  |
| 32 | بند | ضيفها للشاشة الرئيسية من جديد بنفس خطوات جهازك اللي تحت، هتلاقي الاسم المقترح ظاهر لوحده ، فاضغط «إضافة» على طول من غير ما تعدّله، واتأكد إن مفتاح «فتح كتطبيق ويب» شغّال لو ظهر. | Add it to the home screen again with the steps for your device. The suggested name appears by itself: . Tap "Add" without editing it, and keep "Open as Web App" on if it appears. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1698، 296×110 |  |
| 33 | نص بارز | «تِلاد» | "Tilad" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 80، 1729، 36×21 |  |
| 34 | بند | الأيقونة الجديدة هتفتح على الشاشة الرئيسية للتطبيق بملء الشاشة، ومنها تختار الأذكار أو المصحف. | The new icon opens the app's home screen in full screen, where you choose adhkar or the Quran. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1808، 296×55 |  |
| 35 | عنوان فرعي | ضفتها قبل كده وعايز الأيقونة الجديدة «تِلاد»؟ | Added it before and want the new Tilad icon? |  | IBM Plex Sans Arabic 16px / 700 | #3F3832 | #E8E1D5 | 52، 1879، 318×31 |  |
| 36 | فقرة | أنظمة الموبايل ما بتحدّثش أيقونة الشاشة الرئيسية لوحدها، فالأيقونة القديمة هتفضل زي ما هي لحد ما تشيلها وتضيفها من جديد: | Phones do not refresh home screen icons by themselves, so the old icon stays until you remove it and add it again: |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 1920، 318×82 |  |
| 37 | بند | اضغط مطوّلًا على الأيقونة القديمة على شاشتك الرئيسية، واختار أو (ده بيشيل الأيقونة بس، ومش بيأثر على الصفحة ولا على الرابط). | Long press the old icon on your home screen and choose or (this only removes the icon; the page and link are not affected). |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2006، 296×82 |  |
| 38 | نص بارز | «إزالة» | "Remove" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 276، 2037، 38×21 |  |
| 39 | نص بارز | «حذف» | "Delete" |  | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #E8E1D5 | 213، 2037، 47×21 |  |
| 40 | بند | افتح رابط الأذكار في المتصفح، وضيفه للشاشة الرئيسية من جديد بنفس خطوات جهازك اللي تحت. | Open the link in your browser and add it to the home screen again with the steps for your device. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2089، 296×55 |  |
| 41 | بند | هتظهر عندك الأيقونة الجديدة: قوس محراب فاتح على خلفية داكنة، وجواه مدخل طوبي. | You will see the new icon: a light mihrab arch on a dark background with a brick-red doorway. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2143، 296×55 |  |
| 42 | عنوان فرعي | لو الخيار مش ظاهر خالص | If the option doesn't appear at all |  | IBM Plex Sans Arabic 16px / 700 | #3F3832 | #E8E1D5 | 52، 2214، 318×31 |  |
| 43 | بند | اتأكد إنك فاتح الرابط في المتصفح نفسه، مش في المتصفح الداخلي بتاع واتساب أو أي تطبيق تاني. | Make sure the link is open in the browser itself, not the built-in browser of WhatsApp or another app. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2249، 296×55 |  |
| 44 | بند | اتأكد إنك مش فاتح في وضع التصفح الخاص / الخفي. | Make sure you are not in private or incognito mode. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2304، 296×27 |  |
| 45 | بند | بص على شاشتك الرئيسية وصفحاتها التانية: لو الأيقونة موجودة أصلًا، المتصفح بيخفي خيار التثبيت. | Check your other home screen pages: if the icon is already there, the browser hides the install option. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2332، 296×55 |  |
| 46 | بند | حدّث المتصفح لآخر إصدار، واستنى الصفحة تحمّل على الآخر وبعدين افتح القائمة تاني. | Update your browser, wait for the page to load fully, then open the menu again. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2387، 296×55 |  |
| 47 | فقرة | بعدها هتلاقي أيقونة «تِلاد» على شاشتك، وتفتح على طول زي أي تطبيق. ونفس الرابط تقدر تبعته لأي حد عشان يستفيد منه ويضيفه عنده بنفس الطريقة. | The Tilad icon will then be on your screen and open like any app. You can send the same link to anyone. |  | IBM Plex Sans Arabic 14.08px / 400 | #544D45 | #E8E1D5 | 52، 2452، 318×82 |  |
| 48 | footer | الأذكار ذات الصيغتين تظهر بصياغة الصباح أو المساء تلقائيًا حسب ساعة جهازك. كل ذكر في شاشة لوحده: في أذكار الصباح والمساء اضغط «تمت قراءتها» أو أكمل العدّاد الدائري، وهتنتقل تلقائيًا للذكر اللي بعده، ومن القرآنية للنبوية على طول. وباقي الأقسام تتنقّل فيها بـ«التالي» و«السابق»، وأذكار اليوم والليلة مناسبات تختار منها المناسبة فيظهر دعاؤها. موضع قراءتك بيتحفظ تلقائيًا وترجع له عند إعادة الفتح، وتقدر ترجع بـ«السابق» أو تبدأ من جديد في أي وقت. وتقدر كمان تسحب بإصبعك على بطاقة الذكر: يمينًا للذكر التالي، ويسارًا للذكر السابق. | Adhkar with two wordings show the morning or evening wording automatically, based on your device clock. Each dhikr has its own screen. In the morning and evening adhkar, tap "Mark as read" or complete the round counter to move to the next one automatically, from the Quranic to the Prophetic part. In other sections use "Next" and "Previous". In day and night, choose an occasion to see its dua. Your place is saved automatically and restored when you come back. You can go to "Previous" or start over at any time. You can also swipe on the dhikr card to go to the next or previous dhikr. |  | IBM Plex Sans Arabic 12.8px / 400 | #544D45 | #E8E1D5 | 50، 2549، 322×344 |  |
| 49 | نص | تِلاد | Tilad |  | Aref Ruqaa 31.2px / 700 | #35302B | #E8E1D5 | 54، 2569، 314×45 |  |

## الأذكار

### 09. الأذكار

- الغرض: اختيار القسم: فضل الذكر، والصباح والمساء، وبعد الصلاة، واليوم والليلة.
- يُفتح من: «الأذكار» في الرئيسية أو القائمة.
- الرجوع: زر البيت يعود إلى الرئيسية.
- السلوك: أربعة أقسام بتدرج من الغامق إلى الفاتح.
- الصور: screens/09-adhkar--ar.webp، screens/09-adhkar--dark.webp، screens/09-adhkar--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | عنوان صفحة | الأذكار | Adhkar |  | Aref Ruqaa 28px / 700 | #35302B | #E8E1D5 | 12، 68، 367×42 |  |
| 6 | زر | فضل الذكر آيات وأحاديث في فضل الذكر ‹ | Virtue of dhikr Verses and hadiths on the virtue of dhikr ‹ | فضل الذكر | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #000000 | 12، 128، 367×87 | 24px |
| 7 | نص | فضل الذكر | Virtue of dhikr |  | IBM Plex Sans Arabic 19.84px / 700 | #26221F | #000000 | 52، 144، 243×30 |  |
| 8 | نص | آيات وأحاديث في فضل الذكر | Verses and hadiths on the virtue of dhikr |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #000000 | 52، 176، 243×23 |  |
| 9 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #000000 | 31، 160، 7×24 |  |
| 10 | زر | أذكار الصباح والمساء التحصينات القرآنية والتحصينات النبوية · الآن أذكار الصباح ‹ | Morning and evening Quranic and Prophetic protection · now: morning adhkar ‹ | الصباح والمساء: أول بطاقة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #000000 | 12، 227، 367×111 | 24px |
| 11 | نص | أذكار الصباح والمساء | Morning and evening |  | IBM Plex Sans Arabic 19.84px / 700 | #26221F | #000000 | 52، 243، 243×30 |  |
| 12 | نص | التحصينات القرآنية والتحصينات النبوية · الآن أذكار الصباح | Quranic and Prophetic protection · now: morning adhkar |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #000000 | 64، 276، 231×44 |  |
| 13 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #000000 | 31، 270، 7×24 |  |
| 14 | زر | أذكار بعد الصلاة أذكار بعد الصلوات الخمس ‹ | After prayer Adhkar after the five daily prayers ‹ | أذكار بعد الصلاة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #000000 | 12، 350، 367×87 | 24px |
| 15 | نص | أذكار بعد الصلاة | After prayer |  | IBM Plex Sans Arabic 19.84px / 700 | #26221F | #000000 | 52، 366، 243×30 |  |
| 16 | نص | أذكار بعد الصلوات الخمس | Adhkar after the five daily prayers |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #000000 | 52، 397، 243×23 |  |
| 17 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #000000 | 31، 381، 7×24 |  |
| 18 | زر | أذكار اليوم والليلة من الاستيقاظ إلى النوم ‹ | Day and night From waking up to sleep ‹ | أذكار اليوم والليلة: القائمة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #000000 | 12، 449، 367×87 | 24px |
| 19 | نص | أذكار اليوم والليلة | Day and night |  | IBM Plex Sans Arabic 19.84px / 700 | #26221F | #000000 | 52، 465، 243×30 |  |
| 20 | نص | من الاستيقاظ إلى النوم | From waking up to sleep |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #000000 | 52، 497، 243×23 |  |
| 21 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #000000 | 31، 480، 7×24 |  |

### 10. فضل الذكر

- الغرض: آيات وأحاديث في فضل الذكر.
- يُفتح من: الأذكار ← فضل الذكر.
- الرجوع: «→ رجوع» إلى الأذكار.
- السلوك: «المرجع» و«السند» يُفتحان بالضغط.
- الصور: screens/10-adhkar-fadl--ar.webp، screens/10-adhkar-fadl--dark.webp، screens/10-adhkar-fadl--en.webp، screens/10-adhkar-fadl-2--ar.webp، screens/10-adhkar-fadl-2--dark.webp، screens/10-adhkar-fadl-2--en.webp، screens/10-adhkar-fadl-3--ar.webp، screens/10-adhkar-fadl-3--dark.webp، screens/10-adhkar-fadl-3--en.webp، screens/10-adhkar-fadl-4--ar.webp، screens/10-adhkar-fadl-4--dark.webp، screens/10-adhkar-fadl-4--en.webp، screens/10-adhkar-fadl-5--ar.webp، screens/10-adhkar-fadl-5--dark.webp، screens/10-adhkar-fadl-5--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | → رجوع | ← Back | الأذكار | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 300، 72، 79×39 | 999px |
| 6 | عنوان صفحة | فضل الذكر | Virtue of dhikr |  | Aref Ruqaa 28px / 700 | #35302B | #E8E1D5 | 12، 117، 367×42 |  |
| 7 | عنوان فرعي | من القرآن الكريم | From the Holy Quran |  | IBM Plex Sans Arabic 16.32px / 700 | #783724 | #E8E1D5 | 14، 173، 363×28 |  |
| 8 | نص | ١ | 1 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 227، 34×34 | 50% |
| 9 | نص | الآية الأولى | First verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 260، 231، 58×26 |  |
| 10 | فقرة | ﴿وَاذْكُر رَّبَّكَ فِي نَفْسِكَ تَضَرُّعًا وَخِيفَةً وَدُونَ الْجَهْرِ مِنَ الْقَوْلِ بِالْغُدُوِّ وَالْآصَالِ وَلَا تَكُن مِّنَ الْغَافِلِينَ﴾ |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 265، 335×84 |  |
| 11 | فقرة | [الأعراف: ٢٠٥] |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 359، 335×37 |  |
| 12 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 436، 34×34 | 50% |
| 13 | نص | الآية الثانية | Second verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 256، 440، 63×26 |  |
| 14 | فقرة | ﴿فَاصْبِرْ عَلَىٰ مَا يَقُولُونَ وَسَبِّحْ بِحَمْدِ رَبِّكَ قَبْلَ طُلُوعِ الشَّمْسِ وَقَبْلَ الْغُرُوبِ﴾ |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 474، 335×84 |  |
| 15 | فقرة | [ق: ٣٩] |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 567، 335×37 |  |
| 16 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 644، 34×34 | 50% |
| 17 | نص | الآية الثالثة | Third verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 256، 648، 63×26 |  |
| 18 | فقرة | ﴿وَمِنَ اللَّيْلِ فَسَبِّحْهُ وَأَدْبَارَ السُّجُودِ﴾ |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 682، 335×42 |  |
| 19 | فقرة | [ق: ٤٠] |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 734، 335×37 |  |
| 20 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 810، 34×34 | 50% |
| 21 | نص | الآية الرابعة | Fourth verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 253، 814، 65×26 |  |
| 22 | فقرة | ﴿فَاصْبِرْ عَلَىٰ مَا يَقُولُونَ وَسَبِّحْ بِحَمْدِ رَبِّكَ قَبْلَ طُلُوعِ الشَّمْسِ وَقَبْلَ غُرُوبِهَا ۖ وَمِنْ آنَاءِ اللَّيْلِ فَسَبِّحْ وَأَطْرَافَ النَّهَارِ لَعَلَّكَ تَرْضَىٰ﴾ |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 848، 335×126 |  |
| 23 | فقرة | [طه: ١٣٠] |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 984، 335×37 |  |
| 24 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 1060، 34×34 | 50% |
| 25 | نص | الآية الخامسة | Fifth verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 239، 1064، 79×26 |  |
| 26 | فقرة | ﴿فَسُبْحَانَ اللَّهِ حِينَ تُمْسُونَ وَحِينَ تُصْبِحُونَ﴾ |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 1098، 335×42 |  |
| 27 | فقرة | [الروم: ١٧] |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 1150، 335×37 |  |
| 28 | نص | ٦ | 6 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 1227، 34×34 | 50% |
| 29 | نص | الآية السادسة | Sixth verse |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 238، 1231، 80×26 |  |
| 30 | فقرة | ﴿يَا أَيُّهَا الَّذِينَ آمَنُوا اذْكُرُوا اللَّهَ ذِكْرًا كَثِيرًا﴾ [الأحزاب: ٤١] ﴿وَسَبِّحُوهُ بُكْرَةً وَأَصِيلًا﴾ [الأحزاب: ٤٢] |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 1265، 335×126 |  |
| 31 | عنوان فرعي | من السنة النبوية | From the Prophetic Sunnah |  | IBM Plex Sans Arabic 16.32px / 700 | #783724 | #E8E1D5 | 14، 1420، 363×28 |  |
| 32 | نص | ١ | 1 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 1475، 34×34 | 50% |
| 33 | نص | الحديث الأول | First hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 239، 1479، 79×26 |  |
| 34 | فقرة | عن أنس بن مالك رضي الله عنه قال: قال رسول الله صلى الله عليه وسلم: «لأن أقعد مع قوم يذكرون الله تعالى من صلاة الغداة حتى تطلع الشمس أحب إلي من أن أعتق أربعة من ولد إسماعيل، ولأن أقعد مع قوم يذكرون الله من صلاة العصر إلى أن تغرب الشمس أحب إلي من أن أعتق أربعة». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 1513، 335×252 |  |
| 35 | فقرة | رواه أبو داود (٣٦٦٧) وحسنه الألباني |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 1775، 335×37 |  |
| 36 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 127، 1821، 97×40 | 999px |
| 37 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 1821، 91×40 | 999px |
| 38 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 1902، 34×34 | 50% |
| 39 | نص | الحديث الثاني | Second hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 239، 1906، 79×26 |  |
| 40 | فقرة | عن أبي هريرة رضي الله عنه قال: قال رسول الله صلى الله عليه وسلم: «من قال حين يصبح وحين يمسي: سبحان الله وبحمده، مائة مرة، لم يأت أحد يوم القيامة بأفضل مما جاء به، إلا أحد قال مثل ما قال أو زاد عليه». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 1940، 335×210 |  |
| 41 | فقرة | رواه مسلم (٢٦٩٢) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2160، 335×37 |  |
| 42 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 127، 2206، 97×40 | 999px |
| 43 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2206، 91×40 | 999px |
| 44 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 2287، 34×34 | 50% |
| 45 | نص | الحديث الثالث | Third hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 232، 2291، 87×26 |  |
| 46 | فقرة | عن أبي هريرة رضي الله عنه قال: قال رسول الله صلى الله عليه وسلم: «كلمتان خفيفتان على اللسان، ثقيلتان في الميزان، حبيبتان إلى الرحمن: سبحان الله وبحمده، سبحان الله العظيم». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 2325، 335×168 |  |
| 47 | فقرة | متفق عليه، البخاري (٦٤٠٦) ومسلم (٢٦٩٤) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2503، 335×37 |  |
| 48 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 127، 2550، 97×40 | 999px |
| 49 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2550، 91×40 | 999px |
| 50 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 328، 2631، 34×34 | 50% |
| 51 | نص | الحديث الرابع | Fourth hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 237، 2635، 81×26 |  |
| 52 | فقرة | عن أبي هريرة رضي الله عنه قال: قال النبي صلى الله عليه وسلم: «يقول الله تعالى: أنا عند ظن عبدي بي، وأنا معه إذا ذكرني، فإن ذكرني في نفسه ذكرته في نفسي، وإن ذكرني في ملإ ذكرته في ملإ خير منهم، وإن تقرب إلي بشبر تقربت إليه ذراعًا، وإن تقرب إلي ذراعًا تقربت إليه باعًا، وإن أتاني يمشي أتيته هرولة». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 28، 2669، 335×252 |  |
| 53 | فقرة | متفق عليه، البخاري (٧٤٠٥) ومسلم (٢٦٧٥) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2930، 335×37 |  |
| 54 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 127، 2977، 97×40 | 999px |
| 55 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 28، 2977، 91×40 | 999px |

### 11. أذكار اليوم والليلة: القائمة

- الغرض: المناسبات مرتبة من الاستيقاظ إلى النوم.
- يُفتح من: الأذكار ← أذكار اليوم والليلة.
- الرجوع: «→ رجوع» إلى الأذكار.
- السلوك: كل الصفوف بلون واحد. الترتيب ثابت.
- الصور: screens/11-daynight-list--ar.webp، screens/11-daynight-list--dark.webp، screens/11-daynight-list--en.webp، screens/11-daynight-list-2--ar.webp، screens/11-daynight-list-2--dark.webp، screens/11-daynight-list-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | → رجوع | ← Back | الأذكار | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 300، 72، 79×39 | 999px |
| 6 | عنوان صفحة | أذكار اليوم والليلة | Day and night |  | Aref Ruqaa 28px / 700 | #35302B | #E8E1D5 | 12، 117، 367×42 |  |
| 7 | فقرة | اختر المناسبة لتظهر لك أذكارها | Choose an occasion to see its adhkar |  | IBM Plex Sans Arabic 14.72px / 600 | #544D45 | #E8E1D5 | 12، 167، 367×26 |  |
| 8 | زر | أذكار الاستيقاظ ‹ | On waking up ‹ | أذكار الاستيقاظ | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 207، 367×74 | 24px |
| 9 | نص | أذكار الاستيقاظ | On waking up |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 230، 251×27 |  |
| 10 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 232، 7×24 |  |
| 11 | زر | دخول الخلاء ‹ | Entering the restroom ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 291، 367×74 | 24px |
| 12 | نص | دخول الخلاء | Entering the restroom |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 314، 251×27 |  |
| 13 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 316، 7×24 |  |
| 14 | زر | الخروج من الخلاء ‹ | Leaving the restroom ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 375، 367×74 | 24px |
| 15 | نص | الخروج من الخلاء | Leaving the restroom |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 398، 251×27 |  |
| 16 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 400، 7×24 |  |
| 17 | زر | لبس الثوب ‹ | Getting dressed ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 459، 367×74 | 24px |
| 18 | نص | لبس الثوب | Getting dressed |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 482، 251×27 |  |
| 19 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 484، 7×24 |  |
| 20 | زر | الخروج من المنزل ‹ | Leaving home ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 543، 367×74 | 24px |
| 21 | نص | الخروج من المنزل | Leaving home |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 566، 251×27 |  |
| 22 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 568، 7×24 |  |
| 23 | زر | دخول المسجد ‹ | Entering the mosque ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 627، 367×74 | 24px |
| 24 | نص | دخول المسجد | Entering the mosque |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 650، 251×27 |  |
| 25 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 652، 7×24 |  |
| 26 | زر | الخروج من المسجد ‹ | Leaving the mosque ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 711، 367×74 | 24px |
| 27 | نص | الخروج من المسجد | Leaving the mosque |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 734، 251×27 |  |
| 28 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 736، 7×24 |  |
| 29 | زر | دخول المنزل ‹ | Entering home ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 795، 367×74 | 24px |
| 30 | نص | دخول المنزل | Entering home |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 818، 251×27 |  |
| 31 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 820، 7×24 |  |
| 32 | زر | قبل الطعام ‹ | Before eating ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 879، 367×74 | 24px |
| 33 | نص | قبل الطعام | Before eating |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 902، 251×27 |  |
| 34 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 904، 7×24 |  |
| 35 | زر | بعد الطعام ‹ | After eating ‹ | دعاء مناسبة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 963، 367×74 | 24px |
| 36 | نص | بعد الطعام | After eating |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 986، 251×27 |  |
| 37 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 988، 7×24 |  |
| 38 | زر | أذكار النوم ‹ | Before sleep ‹ | أذكار النوم | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 12، 1047، 367×74 | 24px |
| 39 | نص | أذكار النوم | Before sleep |  | IBM Plex Sans Arabic 18.24px / 700 | #26221F | #F3EDE3 | 50، 1070، 251×27 |  |
| 40 | نص | ‹ |  |  | IBM Plex Sans Arabic 24px / 400 | #783724 | #F3EDE3 | 29، 1072، 7×24 |  |

### 12. دعاء مناسبة

- الغرض: الدعاء وحده في وسط الشاشة، وتحته الفضل والمصدر والمشاركة.
- يُفتح من: أي مناسبة من القائمة. الصورة لدخول المسجد.
- الرجوع: «→ رجوع» إلى قائمة اليوم والليلة.
- السلوك: لا يوجد سابق ولا تالٍ ولا زر إتمام.
- الصور: screens/12-occasion-dua--ar.webp، screens/12-occasion-dua--dark.webp، screens/12-occasion-dua--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | → رجوع | ← Back | أذكار اليوم والليلة: القائمة | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 302، 60، 79×40 | 999px |
| 6 | عنوان فرعي | دخول المسجد | Entering the mosque |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 259، 130، 105×29 |  |
| 7 | فقرة | أَعُوذُ الْعَظِيمِ، وَبِوَجْهِهِ الْكَرِيمِ، وَسُلْطَانِهِ الْقَدِيمِ، مِنَ الشَّيْطَانِ الرَّجِيمِ، بِسْمِ ، وَالصَّلَاةُ وَالسَّلَامُ عَلَى رَسُولِ ، افْتَحْ لِي أَبْوَابَ رَحْمَتِكَ. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 261، 337×213 |  |
| 8 | نص | بِاللَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 280، 261، 27×53 |  |
| 9 | نص | اللَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 106، 314، 21×53 |  |
| 10 | نص | اللَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 194، 367، 21×53 |  |
| 11 | نص | اللَّهُمَّ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 147، 367، 33×53 |  |
| 12 | فقرة | من استعاذ بأوله عند دخول المسجد قال الشيطان: حُفظ مني سائر اليوم (رواه أبو داود). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 570، 337×51 |  |
| 13 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 325، 572، 36×21 |  |
| 14 | فقرة | مجموع من روايات: أبو داود (٤٦٦)، وابن ماجه (٧٧١)، ومسلم (٧١٣)، وصحح الألباني الأولى والثانية |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 627، 337×47 |  |
| 15 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 299، 628، 50×23 | 99px |
| 16 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 780، 110×40 | 999px |
| 17 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 789، 42×22 |  |
| 18 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 780، 40×40 | 50% |

### 13. أذكار الاستيقاظ

- الغرض: أربع بطاقات متتابعة.
- يُفتح من: اليوم والليلة ← أذكار الاستيقاظ.
- الرجوع: «→ رجوع» إلى قائمة اليوم والليلة.
- السلوك: تُقرأ بالتمرير.
- الصور: screens/13-wake--ar.webp، screens/13-wake--dark.webp، screens/13-wake--en.webp، screens/13-wake-2--ar.webp، screens/13-wake-2--dark.webp، screens/13-wake-2--en.webp، screens/13-wake-3--ar.webp، screens/13-wake-3--dark.webp، screens/13-wake-3--en.webp، screens/13-wake-4--ar.webp، screens/13-wake-4--dark.webp، screens/13-wake-4--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | أذكار الاستيقاظ | On waking up |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #DACFBE | 132، 63، 126×35 | 999px |
| 6 | زر | → رجوع | ← Back | أذكار اليوم والليلة: القائمة | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 302، 60، 79×40 | 999px |
| 7 | عنوان فرعي | الحمد لله الذي أحيانا |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 215، 127، 149×29 |  |
| 8 | فقرة | الْحَمْدُ الَّذِي أَحْيَانَا بَعْدَ مَا أَمَاتَنَا، وَإِلَيْهِ النُّشُورُ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 170، 337×122 |  |
| 9 | نص | لِلَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 292، 169، 18×61 |  |
| 10 | فقرة | كان النبي ﷺ يقوله إذا قام من نومه (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 296، 337×25 |  |
| 11 | فقرة | البخاري (٦٣١٢) ومسلم (٢٧١١) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 327، 337×24 |  |
| 12 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 245، 328، 50×23 | 99px |
| 13 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 374، 110×40 | 999px |
| 14 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 383، 42×22 |  |
| 15 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 374، 40×40 | 50% |
| 16 | عنوان فرعي | لا إله إلا الله وحده لا شريك له |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 161، 464، 203×29 |  |
| 17 | فقرة | لَا إِلَهَ إِلَّا وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ، وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ، سُبْحَانَ ، وَالْحَمْدُ ، وَلَا إِلَهَ إِلَّا ، وَ أَكْبَرُ، وَلَا حَوْلَ وَلَا قُوَّةَ إِلَّا الْعَلِيِّ الْعَظِيمِ، اغْفِرْ لِي. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 507، 337×266 |  |
| 18 | نص | اللَّهُ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 272، 507، 21×53 |  |
| 19 | نص | اللَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 38، 560، 21×53 |  |
| 20 | نص | لِلَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 290، 613، 16×53 |  |
| 21 | نص | اللَّهُ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 161، 613، 21×53 |  |
| 22 | نص | اللَّهُ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 113، 613، 21×53 |  |
| 23 | نص | بِاللَّهِ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 204، 666، 27×53 |  |
| 24 | نص | رَبِّ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 70، 666، 29×53 |  |
| 25 | فقرة | من استيقظ من الليل فقاله ثم دعا استُجيب له، فإن توضأ وصلى قُبلت صلاته (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 777، 337×51 |  |
| 26 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 325، 779، 36×21 |  |
| 27 | فقرة | البخاري (١١٥٤)، وبهذا اللفظ ابن ماجه (٣٨٧٨)، وصححه الألباني |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 834، 337×47 |  |
| 28 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 305، 835، 50×23 | 99px |
| 29 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 904، 110×40 | 999px |
| 30 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 913، 42×22 |  |
| 31 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 904، 40×40 | 50% |
| 32 | عنوان فرعي | الحمد لله الذي عافاني |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 209، 994، 154×29 |  |
| 33 | فقرة | الْحَمْدُ الَّذِي عَافَانِي فِي جَسَدِي، وَرَدَّ عَلَيَّ رُوحِي، وَأَذِنَ لِي بِذِكْرِهِ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 1037، 337×122 |  |
| 34 | نص | لِلَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 290، 1036، 18×61 |  |
| 35 | فقرة | أمر النبي ﷺ من استيقظ من نومه أن يقوله (رواه الترمذي). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1162، 337×25 |  |
| 36 | فقرة | الترمذي (٣٤٠١). حسّنه الألباني، وضعّفه زبير علي زئي |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1194، 337×24 |  |
| 37 | نص بارز | مختلف فيه |  |  | IBM Plex Sans Arabic 11.84px / 700 | #26221F | #F5F0E6 | 282، 1195، 73×23 | 99px |
| 38 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 1241، 110×40 | 999px |
| 39 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 1250، 42×22 |  |
| 40 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 1241، 40×40 | 50% |
| 41 | عنوان فرعي | خواتيم سورة آل عمران | Closing verses of Surah Aal-i-Imraan |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 205، 1331، 159×29 |  |
| 42 | نص | سورة آل عمران · الآيات ١٩٠ – ٢٠٠ | Surah Aal-i-Imraan · Ayahs 190–200 |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 183، 1369، 181×31 | 999px |
| 43 | فقرة | إِنَّ فِى خَلْقِ ٱلسَّمَٰوَٰتِ وَٱلْأَرْضِ وَٱخْتِلَٰفِ ٱلَّيْلِ وَٱلنَّهَارِ لَءَايَٰتٍۢ لِّأُو۟لِى ٱلْأَلْبَٰبِ ﴿١٩٠﴾ ٱلَّذِينَ يَذْكُرُونَ ٱللَّهَ قِيَٰمًۭا وَقُعُودًۭا وَعَلَىٰ جُنُوبِهِمْ وَيَتَفَكَّرُونَ فِى خَلْقِ ٱلسَّمَٰوَٰتِ وَٱلْأَرْضِ رَبَّنَا مَا خَلَقْتَ هَٰذَا بَٰطِلًۭا سُبْحَٰنَكَ فَقِنَا عَذَابَ ٱلنَّارِ ﴿١٩١﴾ رَبَّنَآ إِنَّكَ مَن تُدْخِلِ ٱلنَّارَ فَقَدْ أَخْزَيْتَهُۥ ۖ وَمَا لِلظَّٰلِمِينَ مِنْ أَنصَارٍۢ ﴿١٩٢﴾ رَّبَّنَآ إِنَّنَا سَمِعْنَا مُنَادِيًۭا يُنَادِى لِلْإِيمَٰنِ أَنْ ءَامِنُوا۟ بِرَبِّكُمْ فَـَٔامَنَّا ۚ رَبَّنَا فَٱغْفِرْ لَنَا ذُنُوبَنَا وَكَفِّرْ عَنَّا سَيِّـَٔاتِنَا وَتَوَفَّنَا مَعَ ٱلْأَبْرَارِ ﴿١٩٣﴾ رَبَّنَا وَءَاتِنَا مَا وَعَدتَّنَا عَلَىٰ رُسُلِكَ وَلَا تُخْزِنَا يَوْمَ ٱلْقِيَٰمَةِ ۗ إِنَّكَ لَا تُخْلِفُ ٱلْمِيعَادَ ﴿١٩٤﴾ فَٱسْتَجَابَ لَهُمْ رَبُّهُمْ أَنِّى لَآ أُضِيعُ عَمَلَ عَٰمِلٍۢ مِّنكُم مِّن ذَكَرٍ أَوْ أُنثَىٰ ۖ بَعْضُكُم مِّنۢ بَعْضٍۢ ۖ فَٱلَّذِينَ هَاجَرُوا۟ وَأُخْرِجُوا۟ مِن دِيَٰرِهِمْ وَأُوذُوا۟ فِى سَبِيلِى وَقَٰتَلُوا۟ وَقُتِلُوا۟ لَأُكَفِّرَنَّ عَنْهُمْ سَيِّـَٔاتِهِمْ وَلَأُدْخِلَنَّهُمْ جَنَّٰتٍۢ تَجْرِى مِن تَحْتِهَا ٱلْأَنْهَٰرُ ثَوَابًۭا مِّنْ عِندِ ٱللَّهِ ۗ وَٱللَّهُ عِندَهُۥ حُسْنُ ٱلثَّوَابِ ﴿١٩٥﴾ لَا يَغُرَّنَّكَ تَقَلُّبُ ٱلَّذِينَ كَفَرُوا۟ فِى ٱلْبِلَٰدِ ﴿١٩٦﴾ مَتَٰعٌۭ قَلِيلٌۭ ثُمَّ مَأْوَىٰهُمْ جَهَنَّمُ ۚ وَبِئْسَ ٱلْمِهَادُ ﴿١٩٧﴾ لَٰكِنِ ٱلَّذِينَ ٱتَّقَوْا۟ رَبَّهُمْ لَهُمْ جَنَّٰتٌۭ تَجْرِى مِن تَحْتِهَا ٱلْأَنْهَٰرُ خَٰلِدِينَ فِيهَا نُزُلًۭا مِّنْ عِندِ ٱللَّهِ ۗ وَمَا عِندَ ٱللَّهِ خَيْرٌۭ لِّلْأَبْرَارِ ﴿١٩٨﴾ وَإِنَّ مِنْ أَهْلِ ٱلْكِتَٰبِ لَمَن يُؤْمِنُ بِٱللَّهِ وَمَآ أُنزِلَ إِلَيْكُمْ وَمَآ أُنزِلَ إِلَيْهِمْ خَٰشِعِينَ لِلَّهِ لَا يَشْتَرُونَ بِـَٔايَٰتِ ٱللَّهِ ثَمَنًۭا قَلِيلًا ۗ أُو۟لَٰٓئِكَ لَهُمْ أَجْرُهُمْ عِندَ رَبِّهِمْ ۗ إِنَّ ٱللَّهَ سَرِيعُ ٱلْحِسَابِ ﴿١٩٩﴾ يَٰٓأَيُّهَا ٱلَّذِينَ ءَامَنُوا۟ ٱصْبِرُوا۟ وَصَابِرُوا۟ وَرَابِطُوا۟ وَٱتَّقُوا۟ ٱللَّهَ لَعَلَّكُمْ تُفْلِحُونَ ﴿٢٠٠﴾ |  |  | Amiri Quran 16.5002px / 400 | #26221F | #F5F0E6 | 26، 1414، 337×849 |  |
| 44 | فقرة | قرأ النبي ﷺ هذه الآيات حين استيقظ من الليل، ثم قام فصلى (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 2267، 337×51 |  |
| 45 | فقرة | مسلم (٧٦٣) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 2324، 337×24 |  |
| 46 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 205، 2325، 50×23 | 99px |
| 47 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 2371، 110×40 | 999px |
| 48 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 2380، 42×22 |  |
| 49 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 2371، 40×40 | 50% |

### 14. أذكار النوم

- الغرض: عشر بطاقات متتابعة، ومع المتكرر منها عدّاد.
- يُفتح من: اليوم والليلة ← أذكار النوم.
- الرجوع: «→ رجوع» إلى قائمة اليوم والليلة.
- السلوك: بعد اكتمال العدّاد تنزل الصفحة إلى البطاقة التالية.
- الصور: screens/14-sleep--ar.webp، screens/14-sleep--dark.webp، screens/14-sleep--en.webp، screens/14-sleep-2--ar.webp، screens/14-sleep-2--dark.webp، screens/14-sleep-2--en.webp، screens/14-sleep-3--ar.webp، screens/14-sleep-3--dark.webp، screens/14-sleep-3--en.webp، screens/14-sleep-4--ar.webp، screens/14-sleep-4--dark.webp، screens/14-sleep-4--en.webp، screens/14-sleep-5--ar.webp، screens/14-sleep-5--dark.webp، screens/14-sleep-5--en.webp، screens/14-sleep-6--ar.webp، screens/14-sleep-6--dark.webp، screens/14-sleep-6--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | أذكار النوم | Before sleep |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #DACFBE | 145، 63، 100×35 | 999px |
| 6 | زر | → رجوع | ← Back | أذكار اليوم والليلة: القائمة | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 302، 60، 79×40 | 999px |
| 7 | عنوان فرعي | آية الكرسي | Ayat al-Kursi |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 291، 128، 73×29 |  |
| 8 | نص | سورة البقرة · الآية ٢٥٥ | Surah Al-Baqara · Ayah 255 |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 147، 127، 134×31 | 999px |
| 9 | فقرة | ٱللَّهُ لَآ إِلَٰهَ إِلَّا هُوَ ٱلْحَىُّ ٱلْقَيُّومُ ۚ لَا تَأْخُذُهُۥ سِنَةٌۭ وَلَا نَوْمٌۭ ۚ لَّهُۥ مَا فِى ٱلسَّمَٰوَٰتِ وَمَا فِى ٱلْأَرْضِ ۗ مَن ذَا ٱلَّذِى يَشْفَعُ عِندَهُۥٓ إِلَّا بِإِذْنِهِۦ ۚ يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ ۖ وَلَا يُحِيطُونَ بِشَىْءٍۢ مِّنْ عِلْمِهِۦٓ إِلَّا بِمَا شَآءَ ۚ وَسِعَ كُرْسِيُّهُ ٱلسَّمَٰوَٰتِ وَٱلْأَرْضَ ۖ وَلَا يَـُٔودُهُۥ حِفْظُهُمَا ۚ وَهُوَ ٱلْعَلِىُّ ٱلْعَظِيمُ ﴿٢٥٥﴾ |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 172، 337×285 |  |
| 10 | فقرة | من قرأها إذا أوى إلى فراشه لم يزل معه من الله حافظ، ولا يقربه شيطان حتى يصبح (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 461، 337×51 |  |
| 11 | نص بارز | فضلها: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 463، 39×21 |  |
| 12 | فقرة | البخاري (٥٠١٠) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 518، 337×24 |  |
| 13 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 206، 519، 50×23 | 99px |
| 14 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 565، 110×40 | 999px |
| 15 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 574، 42×22 |  |
| 16 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 565، 40×40 | 50% |
| 17 | عنوان فرعي | خواتيم سورة البقرة | Closing verses of Surah Al-Baqara |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 232، 656، 132×29 |  |
| 18 | نص | سورة البقرة · الآيتان ٢٨٥ – ٢٨٦ | Surah Al-Baqara · Ayahs 285–286 |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 45، 655، 177×31 | 999px |
| 19 | فقرة | ءَامَنَ ٱلرَّسُولُ بِمَآ أُنزِلَ إِلَيْهِ مِن رَّبِّهِۦ وَٱلْمُؤْمِنُونَ ۚ كُلٌّ ءَامَنَ بِٱللَّهِ وَمَلَٰٓئِكَتِهِۦ وَكُتُبِهِۦ وَرُسُلِهِۦ لَا نُفَرِّقُ بَيْنَ أَحَدٍۢ مِّن رُّسُلِهِۦ ۚ وَقَالُوا۟ سَمِعْنَا وَأَطَعْنَا ۖ غُفْرَانَكَ رَبَّنَا وَإِلَيْكَ ٱلْمَصِيرُ ﴿٢٨٥﴾ لَا يُكَلِّفُ ٱللَّهُ نَفْسًا إِلَّا وُسْعَهَا ۚ لَهَا مَا كَسَبَتْ وَعَلَيْهَا مَا ٱكْتَسَبَتْ ۗ رَبَّنَا لَا تُؤَاخِذْنَآ إِن نَّسِينَآ أَوْ أَخْطَأْنَا ۚ رَبَّنَا وَلَا تَحْمِلْ عَلَيْنَآ إِصْرًۭا كَمَا حَمَلْتَهُۥ عَلَى ٱلَّذِينَ مِن قَبْلِنَا ۚ رَبَّنَا وَلَا تُحَمِّلْنَا مَا لَا طَاقَةَ لَنَا بِهِۦ ۖ وَٱعْفُ عَنَّا وَٱغْفِرْ لَنَا وَٱرْحَمْنَآ ۚ أَنتَ مَوْلَىٰنَا فَٱنصُرْنَا عَلَى ٱلْقَوْمِ ٱلْكَٰفِرِينَ ﴿٢٨٦﴾ |  |  | Amiri Quran 17.859px / 400 | #26221F | #F5F0E6 | 26، 700، 337×350 |  |
| 20 | فقرة | من قرأ الآيتين من آخر سورة البقرة في ليلة كفتاه (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1054، 337×51 |  |
| 21 | نص بارز | فضلها: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 313، 1056، 39×21 |  |
| 22 | فقرة | البخاري (٥٠٠٩) ومسلم (٨٠٨) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1111، 337×24 |  |
| 23 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 242، 1112، 50×23 | 99px |
| 24 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 1158، 110×40 | 999px |
| 25 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 1167، 42×22 |  |
| 26 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 1158، 40×40 | 50% |
| 27 | عنوان فرعي | المعوذات | Al-Mu'awwidhat |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 296، 1249، 68×29 |  |
| 28 | نص | الإخلاص والفلق والناس | Al-Ikhlas, Al-Falaq and An-Nas |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 145، 1248، 141×31 | 999px |
| 29 | فقرة | قُلْ هُوَ ٱللَّهُ أَحَدٌ ﴿١﴾ ٱللَّهُ ٱلصَّمَدُ ﴿٢﴾ لَمْ يَلِدْ وَلَمْ يُولَدْ ﴿٣﴾ وَلَمْ يَكُن لَّهُۥ كُفُوًا أَحَدٌۢ ﴿٤﴾ قُلْ أَعُوذُ بِرَبِّ ٱلْفَلَقِ ﴿١﴾ مِن شَرِّ مَا خَلَقَ ﴿٢﴾ وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ ﴿٣﴾ وَمِن شَرِّ ٱلنَّفَّٰثَٰتِ فِى ٱلْعُقَدِ ﴿٤﴾ وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ ﴿٥﴾ قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ ﴿١﴾ مَلِكِ ٱلنَّاسِ ﴿٢﴾ إِلَٰهِ ٱلنَّاسِ ﴿٣﴾ مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ ﴿٤﴾ ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ ﴿٥﴾ مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ ﴿٦﴾ |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 1293، 337×528 |  |
| 30 | نص | سورة الإخلاص |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 1293، 333×29 |  |
| 31 | نص | سورة الفلق |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 1423، 333×29 |  |
| 32 | نص | سورة الناس |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 1601، 333×29 |  |
| 33 | فقرة | (ثلاث مرات، مع النفث في الكفين والمسح بهما) | (3 times, blowing into the palms and wiping over the body) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 1827، 337×22 |  |
| 34 | فقرة | كان النبي ﷺ يفعل ذلك كل ليلة إذا أوى إلى فراشه، يبدأ برأسه ووجهه وما أقبل من جسده (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1859، 337×51 |  |
| 35 | فقرة | البخاري (٥٠١٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1916، 337×24 |  |
| 36 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 208، 1917، 50×23 | 99px |
| 37 | زر | ٣ من ٣ | 3 of 3 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 1963، 90×90 | 50% |
| 38 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 310، 1983، 18×33 |  |
| 39 | نص | من ٣ | of 3 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 307، 2016، 24×16 |  |
| 40 | نص | باقي ٣ — اضغط بعد كل مرة | 3 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 1968، 137×55 |  |
| 41 | نص | قرأت ٠ من ٣ | 0 of 3 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 2023، 137×24 |  |
| 42 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 1988، 40×40 | 50% |
| 43 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 1988، 40×40 | 50% |
| 44 | عنوان فرعي | باسمك ربي وضعت جنبي |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 192، 2103، 172×29 |  |
| 45 | فقرة | بِاسْمِكَ وَضَعْتُ جَنْبِي، وَبِكَ أَرْفَعُهُ، فَإِنْ أَمْسَكْتَ نَفْسِي فَارْحَمْهَا، وَإِنْ أَرْسَلْتَهَا فَاحْفَظْهَا بِمَا تَحْفَظُ بِهِ عِبَادَكَ الصَّالِحِينَ. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 2145، 337×160 |  |
| 46 | نص | رَبِّي |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 282، 2145، 26×53 |  |
| 47 | فقرة | أوصى به النبي ﷺ من أوى إلى فراشه، وفيه سؤال الله أن يحفظ النفس بما يحفظ به عباده الصالحين (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 2309، 337×51 |  |
| 48 | فقرة | البخاري (٦٣٢٠) ومسلم (٢٧١٤) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 2366، 337×24 |  |
| 49 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 246، 2367، 50×23 | 99px |
| 50 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 2413، 110×40 | 999px |
| 51 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 2422، 42×22 |  |
| 52 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 2413، 40×40 | 50% |
| 53 | عنوان فرعي | اللهم قني عذابك |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 243، 2503، 120×29 |  |
| 54 | فقرة | قِنِي عَذَابَكَ يَوْمَ تَبْعَثُ عِبَادَكَ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 2546، 337×61 |  |
| 55 | نص | اللَّهُمَّ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 326، 2545، 37×61 |  |
| 56 | فقرة | (ثلاث مرات) | (3 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 2612، 337×22 |  |
| 57 | فقرة | كان النبي ﷺ إذا أراد أن يرقد وضع يده اليمنى تحت خده ثم قاله ثلاث مرات (رواه أبو داود). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 2644، 337×51 |  |
| 58 | فقرة | أبو داود (٥٠٤٥)، وصححه الألباني، وورد بلا تكرار عند الترمذي (٣٣٩٨) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 2701، 337×47 |  |
| 59 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 293، 2702، 50×23 | 99px |
| 60 | زر | ٣ من ٣ | 3 of 3 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 2772، 90×90 | 50% |
| 61 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 310، 2792، 18×33 |  |
| 62 | نص | من ٣ | of 3 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 307، 2825، 24×16 |  |
| 63 | نص | باقي ٣ — اضغط بعد كل مرة | 3 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 2777، 137×55 |  |
| 64 | نص | قرأت ٠ من ٣ | 0 of 3 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 2832، 137×24 |  |
| 65 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 2797، 40×40 | 50% |
| 66 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 2797، 40×40 | 50% |
| 67 | عنوان فرعي | سبحان الله |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 286، 2911، 78×29 |  |
| 68 | فقرة | سُبْحَانَ . |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 2954، 337×61 |  |
| 69 | نص | اللَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 279، 2953، 24×61 |  |
| 70 | فقرة | (ثلاث وثلاثون مرة) | (33 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 3021، 337×22 |  |
| 71 | فقرة | علّم النبي ﷺ عليًّا وفاطمة رضي الله عنهما التسبيح والتحميد والتكبير عند النوم لمّا سألاه خادمًا، وقال: «فإن ذلك خيرٌ لكما مما سألتماه» (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 3053، 337×76 |  |
| 72 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 310، 3055، 36×21 |  |
| 73 | فقرة | البخاري (٣١١٣) ومسلم (٢٧٢٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 3135، 337×24 |  |
| 74 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 247، 3136، 50×23 | 99px |
| 75 | زر | ٣٣ من ٣٣ | 33 of 33 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 3183، 90×90 | 50% |
| 76 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 300، 3203، 36×33 |  |
| 77 | نص | من ٣٣ | of 33 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 303، 3236، 32×16 |  |
| 78 | نص | باقي ٣٣ — اضغط بعد كل مرة | 33 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 3188، 137×55 |  |
| 79 | نص | قرأت ٠ من ٣٣ | 0 of 33 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 3243، 137×24 |  |
| 80 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 3208، 40×40 | 50% |
| 81 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 3208، 40×40 | 50% |
| 82 | عنوان فرعي | الحمد لله |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 296، 3322، 68×29 |  |
| 83 | فقرة | الْحَمْدُ . |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 3365، 337×61 |  |
| 84 | نص | لِلَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 294، 3364، 18×61 |  |
| 85 | فقرة | (ثلاث وثلاثون مرة) | (33 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 3432، 337×22 |  |
| 86 | فقرة | علّم النبي ﷺ عليًّا وفاطمة رضي الله عنهما التسبيح والتحميد والتكبير عند النوم لمّا سألاه خادمًا، وقال: «فإن ذلك خيرٌ لكما مما سألتماه» (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 3464، 337×76 |  |
| 87 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 310، 3466، 36×21 |  |
| 88 | فقرة | البخاري (٣١١٣) ومسلم (٢٧٢٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 3546، 337×24 |  |
| 89 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 247، 3547، 50×23 | 99px |
| 90 | زر | ٣٣ من ٣٣ | 33 of 33 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 3594، 90×90 | 50% |
| 91 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 300، 3614، 36×33 |  |
| 92 | نص | من ٣٣ | of 33 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 303، 3647، 32×16 |  |
| 93 | نص | باقي ٣٣ — اضغط بعد كل مرة | 33 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 3599، 137×55 |  |
| 94 | نص | قرأت ٠ من ٣٣ | 0 of 33 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 3654، 137×24 |  |
| 95 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 3619، 40×40 | 50% |
| 96 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 3619، 40×40 | 50% |
| 97 | عنوان فرعي | الله أكبر |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 310، 3733، 54×29 |  |
| 98 | فقرة | أَكْبَرُ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 3776، 337×61 |  |
| 99 | نص | اللَّهُ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 340، 3775، 24×61 |  |
| 100 | فقرة | (أربع وثلاثون مرة) | (34 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 3843، 337×22 |  |
| 101 | فقرة | علّم النبي ﷺ عليًّا وفاطمة رضي الله عنهما التسبيح والتحميد والتكبير عند النوم لمّا سألاه خادمًا، وقال: «فإن ذلك خيرٌ لكما مما سألتماه» (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 3875، 337×76 |  |
| 102 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 310، 3877، 36×21 |  |
| 103 | فقرة | البخاري (٣١١٣) ومسلم (٢٧٢٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 3957، 337×24 |  |
| 104 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 247، 3958، 50×23 | 99px |
| 105 | زر | ٣٤ من ٣٤ | 34 of 34 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 4005، 90×90 | 50% |
| 106 | نص | ٣٤ | 34 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 302، 4025، 33×33 |  |
| 107 | نص | من ٣٤ | of 34 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 304، 4058، 30×16 |  |
| 108 | نص | باقي ٣٤ — اضغط بعد كل مرة | 34 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 4010، 137×55 |  |
| 109 | نص | قرأت ٠ من ٣٤ | 0 of 34 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 4065، 137×24 |  |
| 110 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 4030، 40×40 | 50% |
| 111 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 4030، 40×40 | 50% |
| 112 | عنوان فرعي | اللهم أسلمت نفسي إليك |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 188، 4144، 175×29 |  |
| 113 | فقرة | أَسْلَمْتُ نَفْسِي إِلَيْكَ، وَفَوَّضْتُ أَمْرِي إِلَيْكَ، وَوَجَّهْتُ وَجْهِي إِلَيْكَ، وَأَلْجَأْتُ ظَهْرِي إِلَيْكَ، رَغْبَةً وَرَهْبَةً إِلَيْكَ، لَا مَلْجَأَ وَلَا مَنْجَا مِنْكَ إِلَّا إِلَيْكَ، آمَنْتُ بِكِتَابِكَ الَّذِي أَنْزَلْتَ، وَبِنَبِيِّكَ الَّذِي أَرْسَلْتَ. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 4187، 337×266 |  |
| 114 | نص | اللَّهُمَّ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 331، 4187، 33×53 |  |
| 115 | فقرة | من قاله إذا أراد مضجعه فمات، مات على الفطرة (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 4457، 337×51 |  |
| 116 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 320، 4459، 36×21 |  |
| 117 | فقرة | البخاري (٦٣١٣) ومسلم (٢٧١٠) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 4514، 337×24 |  |
| 118 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 246، 4515، 50×23 | 99px |
| 119 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 4561، 110×40 | 999px |
| 120 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 4570، 42×22 |  |
| 121 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 4561، 40×40 | 50% |
| 122 | عنوان فرعي | باسمك اللهم أموت وأحيا |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 187، 4651، 177×29 |  |
| 123 | فقرة | بِاسْمِكَ أَمُوتُ وَأَحْيَا. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 4694، 337×61 |  |
| 124 | نص | اللَّهُمَّ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 268، 4693، 37×61 |  |
| 125 | فقرة | كان النبي ﷺ يقوله إذا أوى إلى فراشه (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 4759، 337×25 |  |
| 126 | فقرة | البخاري (٦٣١٢) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 4790، 337×24 |  |
| 127 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 209، 4791، 50×23 | 99px |
| 128 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 4837، 110×40 | 999px |
| 129 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 4846، 42×22 |  |
| 130 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 4837، 40×40 | 50% |

### 15. مشاركة الدعاء

- الغرض: معاينة صورة الدعاء ثم مشاركتها أو حفظها أو نسخها.
- يُفتح من: زر المشاركة تحت أي ذكر.
- الرجوع: «→ رجوع» إلى البطاقة نفسها.
- السلوك: زر «مشاركة» يختفي إذا كان المتصفح لا يدعم إرسال الصور.
- الصور: screens/15-share-sheet--ar.webp، screens/15-share-sheet--dark.webp، screens/15-share-sheet--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | → رجوع | ← Back | أذكار النوم | IBM Plex Sans Arabic 15.36px / 700 | #26221F | #F3EDE3 | 299، 99، 71×48 | 16px |
| 2 | عنوان صفحة | مشاركة الدعاء | Share dua |  | Tilad Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 20، 99، 350×41 |  |
| 3 | زر | مشاركة | Share | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #FBF8F2 | #463E37 شفافية 55 | 20، 718، 350×52 | 16px |
| 4 | زر | حفظ الصورة | Save image | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.36px / 700 | #26221F | #F3EDE3 | 199، 778، 171×48 | 16px |
| 5 | زر | نسخ الصورة | Copy image | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.36px / 700 | #26221F | #F3EDE3 | 20، 778، 171×48 | 16px |

### 16. أذكار بعد الصلاة

- الغرض: اثنتا عشرة بطاقة متتابعة.
- يُفتح من: الأذكار ← أذكار بعد الصلاة.
- الرجوع: «→ رجوع» إلى الأذكار.
- السلوك: نفس سلوك أذكار النوم.
- الصور: screens/16-after-prayer--ar.webp، screens/16-after-prayer--dark.webp، screens/16-after-prayer--en.webp، screens/16-after-prayer-2--ar.webp، screens/16-after-prayer-2--dark.webp، screens/16-after-prayer-2--en.webp، screens/16-after-prayer-3--ar.webp، screens/16-after-prayer-3--dark.webp، screens/16-after-prayer-3--en.webp، screens/16-after-prayer-4--ar.webp، screens/16-after-prayer-4--dark.webp، screens/16-after-prayer-4--en.webp، screens/16-after-prayer-5--ar.webp، screens/16-after-prayer-5--dark.webp، screens/16-after-prayer-5--en.webp، screens/16-after-prayer-6--ar.webp، screens/16-after-prayer-6--dark.webp، screens/16-after-prayer-6--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | أذكار بعد الصلاة | After prayer |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #DACFBE | 128، 63، 134×35 | 999px |
| 6 | زر | → رجوع | ← Back | الأذكار | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 302، 60، 79×40 | 999px |
| 7 | عنوان فرعي | أستغفر الله |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 287، 127، 77×29 |  |
| 8 | فقرة | أَسْتَغْفِرُ . |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 170، 337×61 |  |
| 9 | نص | اللَّهَ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 280، 169، 24×61 |  |
| 10 | فقرة | (ثلاث مرات) | (3 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 237، 337×22 |  |
| 11 | فقرة | كان النبي ﷺ إذا انصرف من صلاته استغفر ثلاثًا (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 269، 337×25 |  |
| 12 | فقرة | مسلم (٥٩١) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 300، 337×24 |  |
| 13 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 203، 301، 50×23 | 99px |
| 14 | زر | ٣ من ٣ | 3 of 3 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 347، 90×90 | 50% |
| 15 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 310، 368، 18×33 |  |
| 16 | نص | من ٣ | of 3 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 307، 401، 24×16 |  |
| 17 | نص | باقي ٣ — اضغط بعد كل مرة | 3 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 353، 137×55 |  |
| 18 | نص | قرأت ٠ من ٣ | 0 of 3 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 408، 137×24 |  |
| 19 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 372، 40×40 | 50% |
| 20 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 372، 40×40 | 50% |
| 21 | عنوان فرعي | اللهم أنت السلام |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 244، 487، 120×29 |  |
| 22 | فقرة | أَنْتَ السَّلَامُ، وَمِنْكَ السَّلَامُ، تَبَارَكْتَ يَا ذَا الْجَلَالِ وَالْإِكْرَامِ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 530، 337×122 |  |
| 23 | نص | اللَّهُمَّ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 326، 529، 37×61 |  |
| 24 | فقرة | كان النبي ﷺ يقوله بعد الاستغفار إذا انصرف من صلاته (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 656، 337×51 |  |
| 25 | فقرة | مسلم (٥٩١) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 713، 337×24 |  |
| 26 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 203، 714، 50×23 | 99px |
| 27 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 760، 110×40 | 999px |
| 28 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 769، 42×22 |  |
| 29 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 760، 40×40 | 50% |
| 30 | عنوان فرعي | لا إله إلا الله وحده لا شريك له |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 161، 850، 203×29 |  |
| 31 | فقرة | لَا إِلَهَ إِلَّا وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ، لَا مَانِعَ لِمَا أَعْطَيْتَ، وَلَا مُعْطِيَ لِمَا مَنَعْتَ، وَلَا يَنْفَعُ ذَا الْجَدِّ مِنْكَ الْجَدُّ. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 892، 337×213 |  |
| 32 | نص | اللَّهُ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 272، 892، 21×53 |  |
| 33 | نص | اللَّهُمَّ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 98، 945، 33×53 |  |
| 34 | فقرة | كان النبي ﷺ يقوله دبر كل صلاة مكتوبة (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1109، 337×25 |  |
| 35 | فقرة | البخاري (٨٤٤) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1141، 337×24 |  |
| 36 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 207، 1142، 50×23 | 99px |
| 37 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 1188، 110×40 | 999px |
| 38 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 1197، 42×22 |  |
| 39 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 1188، 40×40 | 50% |
| 40 | عنوان فرعي | لا إله إلا الله مخلصين له الدين |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 156، 1278، 208×29 |  |
| 41 | فقرة | لَا إِلَهَ إِلَّا وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ، لَا حَوْلَ وَلَا قُوَّةَ إِلَّا ، لَا إِلَهَ إِلَّا ، وَلَا نَعْبُدُ إِلَّا إِيَّاهُ، لَهُ النِّعْمَةُ وَلَهُ الْفَضْلُ، وَلَهُ الثَّنَاءُ الْحَسَنُ، لَا إِلَهَ إِلَّا مُخْلِصِينَ لَهُ الدِّينَ وَلَوْ كَرِهَ الْكَافِرُونَ. |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 1320، 337×238 |  |
| 42 | نص | اللَّهُ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 283، 1320، 19×47 |  |
| 43 | نص | بِاللَّهِ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 56، 1368، 24×47 |  |
| 44 | نص | اللَّهُ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 300، 1415، 19×47 |  |
| 45 | نص | اللَّهُ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 163، 1463، 19×47 |  |
| 46 | فقرة | كان النبي ﷺ يهلّل بهن دبر كل صلاة (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1562، 337×25 |  |
| 47 | فقرة | مسلم (٥٩٤) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1593، 337×24 |  |
| 48 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 204، 1594، 50×23 | 99px |
| 49 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 1641، 110×40 | 999px |
| 50 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 1650، 42×22 |  |
| 51 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 1641، 40×40 | 50% |
| 52 | عنوان فرعي | سبحان الله |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 286، 1731، 78×29 |  |
| 53 | فقرة | سُبْحَانَ . |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 1773، 337×61 |  |
| 54 | نص | اللَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 279، 1772، 24×61 |  |
| 55 | فقرة | (ثلاث وثلاثون مرة) | (33 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 1840، 337×22 |  |
| 56 | فقرة | من سبّح وحمد وكبّر دبر كل صلاة ثلاثًا وثلاثين، وأتمّ المائة بالتهليل، غُفرت خطاياه وإن كانت مثل زبد البحر (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 1872، 337×51 |  |
| 57 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 1874، 36×21 |  |
| 58 | فقرة | مسلم (٥٩٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 1929، 337×24 |  |
| 59 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 204، 1930، 50×23 | 99px |
| 60 | زر | ٣٣ من ٣٣ | 33 of 33 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 1976، 90×90 | 50% |
| 61 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 300، 1997، 36×33 |  |
| 62 | نص | من ٣٣ | of 33 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 303، 2030، 32×16 |  |
| 63 | نص | باقي ٣٣ — اضغط بعد كل مرة | 33 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 1981، 137×55 |  |
| 64 | نص | قرأت ٠ من ٣٣ | 0 of 33 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 2037، 137×24 |  |
| 65 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 2001، 40×40 | 50% |
| 66 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 2001، 40×40 | 50% |
| 67 | عنوان فرعي | الحمد لله |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 296، 2116، 68×29 |  |
| 68 | فقرة | الْحَمْدُ . |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 2159، 337×61 |  |
| 69 | نص | لِلَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 294، 2158، 18×61 |  |
| 70 | فقرة | (ثلاث وثلاثون مرة) | (33 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 2226، 337×22 |  |
| 71 | فقرة | من سبّح وحمد وكبّر دبر كل صلاة ثلاثًا وثلاثين، وأتمّ المائة بالتهليل، غُفرت خطاياه وإن كانت مثل زبد البحر (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 2258، 337×51 |  |
| 72 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 2260، 36×21 |  |
| 73 | فقرة | مسلم (٥٩٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 2314، 337×24 |  |
| 74 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 204، 2315، 50×23 | 99px |
| 75 | زر | ٣٣ من ٣٣ | 33 of 33 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 2362، 90×90 | 50% |
| 76 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 300، 2382، 36×33 |  |
| 77 | نص | من ٣٣ | of 33 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 303، 2415، 32×16 |  |
| 78 | نص | باقي ٣٣ — اضغط بعد كل مرة | 33 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 2367، 137×55 |  |
| 79 | نص | قرأت ٠ من ٣٣ | 0 of 33 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 2422، 137×24 |  |
| 80 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 2387، 40×40 | 50% |
| 81 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 2387، 40×40 | 50% |
| 82 | عنوان فرعي | الله أكبر |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 310، 2502، 54×29 |  |
| 83 | فقرة | أَكْبَرُ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 2544، 337×61 |  |
| 84 | نص | اللَّهُ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 340، 2543، 24×61 |  |
| 85 | فقرة | (ثلاث وثلاثون مرة) | (33 times) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 2611، 337×22 |  |
| 86 | فقرة | من سبّح وحمد وكبّر دبر كل صلاة ثلاثًا وثلاثين، وأتمّ المائة بالتهليل، غُفرت خطاياه وإن كانت مثل زبد البحر (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 2643، 337×51 |  |
| 87 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 2645، 36×21 |  |
| 88 | فقرة | مسلم (٥٩٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 2700، 337×24 |  |
| 89 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 204، 2701، 50×23 | 99px |
| 90 | زر | ٣٣ من ٣٣ | 33 of 33 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 2747، 90×90 | 50% |
| 91 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 300، 2768، 36×33 |  |
| 92 | نص | من ٣٣ | of 33 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 303، 2801، 32×16 |  |
| 93 | نص | باقي ٣٣ — اضغط بعد كل مرة | 33 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 2752، 137×55 |  |
| 94 | نص | قرأت ٠ من ٣٣ | 0 of 33 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 2808، 137×24 |  |
| 95 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 2772، 40×40 | 50% |
| 96 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 2772، 40×40 | 50% |
| 97 | عنوان فرعي | لا إله إلا الله وحده لا شريك له |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 161، 2887، 203×29 |  |
| 98 | فقرة | لَا إِلَهَ إِلَّا وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 2930، 337×122 |  |
| 99 | نص | اللَّهُ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 244، 2929، 24×61 |  |
| 100 | فقرة | (تمام المائة) | (completes one hundred) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 3057، 337×22 |  |
| 101 | فقرة | من سبّح وحمد وكبّر دبر كل صلاة ثلاثًا وثلاثين، وأتمّ المائة بالتهليل، غُفرت خطاياه وإن كانت مثل زبد البحر (رواه مسلم). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 3089، 337×51 |  |
| 102 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 3091، 36×21 |  |
| 103 | فقرة | مسلم (٥٩٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 3146، 337×24 |  |
| 104 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 204، 3147، 50×23 | 99px |
| 105 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 3194، 110×40 | 999px |
| 106 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 3203، 42×22 |  |
| 107 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 3194، 40×40 | 50% |
| 108 | عنوان فرعي | المعوذات | Al-Mu'awwidhat |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 296، 3284، 68×29 |  |
| 109 | نص | الإخلاص والفلق والناس | Al-Ikhlas, Al-Falaq and An-Nas |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 145، 3283، 141×31 | 999px |
| 110 | فقرة | قُلْ هُوَ ٱللَّهُ أَحَدٌ ﴿١﴾ ٱللَّهُ ٱلصَّمَدُ ﴿٢﴾ لَمْ يَلِدْ وَلَمْ يُولَدْ ﴿٣﴾ وَلَمْ يَكُن لَّهُۥ كُفُوًا أَحَدٌۢ ﴿٤﴾ قُلْ أَعُوذُ بِرَبِّ ٱلْفَلَقِ ﴿١﴾ مِن شَرِّ مَا خَلَقَ ﴿٢﴾ وَمِن شَرِّ غَاسِقٍ إِذَا وَقَبَ ﴿٣﴾ وَمِن شَرِّ ٱلنَّفَّٰثَٰتِ فِى ٱلْعُقَدِ ﴿٤﴾ وَمِن شَرِّ حَاسِدٍ إِذَا حَسَدَ ﴿٥﴾ قُلْ أَعُوذُ بِرَبِّ ٱلنَّاسِ ﴿١﴾ مَلِكِ ٱلنَّاسِ ﴿٢﴾ إِلَٰهِ ٱلنَّاسِ ﴿٣﴾ مِن شَرِّ ٱلْوَسْوَاسِ ٱلْخَنَّاسِ ﴿٤﴾ ٱلَّذِى يُوَسْوِسُ فِى صُدُورِ ٱلنَّاسِ ﴿٥﴾ مِنَ ٱلْجِنَّةِ وَٱلنَّاسِ ﴿٦﴾ |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 3328، 337×528 |  |
| 111 | نص | سورة الإخلاص |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 3328، 333×29 |  |
| 112 | نص | سورة الفلق |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 3459، 333×29 |  |
| 113 | نص | سورة الناس |  |  | Amiri Quran 14.72px / 700 | #783724 | #F5F0E6 | 30، 3637، 333×29 |  |
| 114 | فقرة | (ثلاث مرات بعد الفجر والمغرب، ومرة واحدة بعد باقي الصلوات) | (3 times after Fajr and Maghrib, once after the other prayers) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 3862، 337×44 |  |
| 115 | فقرة | أمر النبي ﷺ عقبة بن عامر رضي الله عنه أن يقرأ بالمعوذات دبر كل صلاة (رواه أبو داود). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 3916، 337×51 |  |
| 116 | فقرة | أبو داود (١٥٢٣) والترمذي (٢٩٠٣)، وصححه الألباني. ولم يرد في هاتين الروايتين تكرارها ثلاثًا |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 3973، 337×47 |  |
| 117 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 313، 3974، 50×23 | 99px |
| 118 | زر | ٣ من ٣ | 3 of 3 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 4043، 90×90 | 50% |
| 119 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 310، 4064، 18×33 |  |
| 120 | نص | من ٣ | of 3 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 307، 4097، 24×16 |  |
| 121 | نص | باقي ٣ — اضغط بعد كل مرة | 3 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 4049، 137×55 |  |
| 122 | نص | قرأت ٠ من ٣ | 0 of 3 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 4104، 137×24 |  |
| 123 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 4068، 40×40 | 50% |
| 124 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 4068، 40×40 | 50% |
| 125 | عنوان فرعي | آية الكرسي | Ayat al-Kursi |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 291، 4184، 73×29 |  |
| 126 | نص | سورة البقرة · الآية ٢٥٥ | Surah Al-Baqara · Ayah 255 |  | IBM Plex Sans Arabic 12.64px / 600 | #783724 | #EADACB | 147، 4183، 134×31 | 999px |
| 127 | فقرة | ٱللَّهُ لَآ إِلَٰهَ إِلَّا هُوَ ٱلْحَىُّ ٱلْقَيُّومُ ۚ لَا تَأْخُذُهُۥ سِنَةٌۭ وَلَا نَوْمٌۭ ۚ لَّهُۥ مَا فِى ٱلسَّمَٰوَٰتِ وَمَا فِى ٱلْأَرْضِ ۗ مَن ذَا ٱلَّذِى يَشْفَعُ عِندَهُۥٓ إِلَّا بِإِذْنِهِۦ ۚ يَعْلَمُ مَا بَيْنَ أَيْدِيهِمْ وَمَا خَلْفَهُمْ ۖ وَلَا يُحِيطُونَ بِشَىْءٍۢ مِّنْ عِلْمِهِۦٓ إِلَّا بِمَا شَآءَ ۚ وَسِعَ كُرْسِيُّهُ ٱلسَّمَٰوَٰتِ وَٱلْأَرْضَ ۖ وَلَا يَـُٔودُهُۥ حِفْظُهُمَا ۚ وَهُوَ ٱلْعَلِىُّ ٱلْعَظِيمُ ﴿٢٥٥﴾ |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 4228، 337×285 |  |
| 128 | فقرة | من قرأها دبر كل صلاة مكتوبة لم يمنعه من دخول الجنة إلا أن يموت (رواه النسائي في الكبرى). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 4517، 337×51 |  |
| 129 | نص بارز | فضلها: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 319، 4519، 39×21 |  |
| 130 | فقرة | النسائي في الكبرى. صححه الألباني بمجموع طرقه في السلسلة الصحيحة (٩٧٢)، وضُعّفت بعض طرقه |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 4574، 337×47 |  |
| 131 | نص بارز | مختلف فيه |  |  | IBM Plex Sans Arabic 11.84px / 700 | #26221F | #F5F0E6 | 282، 4575، 73×23 | 99px |
| 132 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 4644، 110×40 | 999px |
| 133 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 4653، 42×22 |  |
| 134 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 4644، 40×40 | 50% |
| 135 | عنوان فرعي | لا إله إلا الله يحيي ويميت |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 192، 4734، 172×29 |  |
| 136 | فقرة | لَا إِلَهَ إِلَّا وَحْدَهُ لَا شَرِيكَ لَهُ، لَهُ الْمُلْكُ وَلَهُ الْحَمْدُ، يُحْيِي وَيُمِيتُ وَهُوَ عَلَى كُلِّ شَيْءٍ قَدِيرٌ. |  |  | Amiri Quran 21.7414px / 400 | #26221F | #F5F0E6 | 26، 4777، 337×106 |  |
| 137 | نص | اللَّهُ |  |  | Amiri Quran 21.7414px / 400 | #783724 | #F5F0E6 | 272، 4777، 21×53 |  |
| 138 | فقرة | (عشر مرات بعد المغرب والصبح) | (10 times after Maghrib and Fajr) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 4889، 337×22 |  |
| 139 | فقرة | من قاله عشرًا على إثر المغرب بعث الله له من يحفظه من الشيطان حتى يصبح، وكُتبت له عشر حسنات، ومُحيت عنه عشر سيئات، وكان له كعتق عشر رقاب (رواه الترمذي). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 4921، 337×76 |  |
| 140 | نص بارز | فضله: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 324، 4923، 36×21 |  |
| 141 | فقرة | بعد المغرب: الترمذي (٣٥٣٤)، وحسّنه الألباني. وبعد الفجر: الترمذي (٣٤٧٤)، وقال: حسن غريب صحيح، وضعّفه الألباني |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 5004، 337×47 |  |
| 142 | نص بارز | مختلف فيه |  |  | IBM Plex Sans Arabic 11.84px / 700 | #26221F | #F5F0E6 | 285، 5005، 73×23 | 99px |
| 143 | زر | ١٠ من ١٠ | 10 of 10 | العدّاد أثناء الاستخدام | IBM Plex Sans Arabic 13.3333px / 400 | #35302B | #DACFBE | 274، 5074، 90×90 | 50% |
| 144 | نص | ١٠ | 10 |  | IBM Plex Sans Arabic 28.696px / 700 | #35302B | #DACFBE | 310، 5094، 17×33 |  |
| 145 | نص | من ١٠ | of 10 |  | IBM Plex Sans Arabic 11.52px / 600 | #544D45 | #DACFBE | 307، 5127، 24×16 |  |
| 146 | نص | باقي ١٠ — اضغط بعد كل مرة | 10 left. Tap after each time |  | IBM Plex Sans Arabic 16.32px / 700 | #26221F | #F5F0E6 | 124، 5079، 137×55 |  |
| 147 | نص | قرأت ٠ من ١٠ | 0 of 10 read |  | IBM Plex Sans Arabic 13.6px / 500 | #544D45 | #F5F0E6 | 124، 5135، 137×24 |  |
| 148 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 5099، 40×40 | 50% |
| 149 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 5099، 40×40 | 50% |
| 150 | عنوان فرعي | اللهم إني أسألك علمًا نافعًا |  |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #F5F0E6 | 180، 5214، 184×29 |  |
| 151 | فقرة | إِنِّي أَسْأَلُكَ عِلْمًا نَافِعًا، وَرِزْقًا طَيِّبًا، وَعَمَلًا مُتَقَبَّلًا. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F5F0E6 | 26، 5256، 337×122 |  |
| 152 | نص | اللَّهُمَّ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F5F0E6 | 326، 5255، 37×61 |  |
| 153 | فقرة | (بعد صلاة الفجر) | (after Fajr prayer) |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F5F0E6 | 26، 5384، 337×22 |  |
| 154 | فقرة | كان النبي ﷺ يقوله إذا صلى الصبح حين يسلّم (رواه ابن ماجه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 5416، 337×25 |  |
| 155 | فقرة | ابن ماجه (٩٢٥). صححه الألباني، وضعّف زبير علي زئي إسناده |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 5448، 337×47 |  |
| 156 | نص بارز | مختلف فيه |  |  | IBM Plex Sans Arabic 11.84px / 700 | #26221F | #F5F0E6 | 287، 5449، 73×23 | 99px |
| 157 | زر | مشاركة | Share | مشاركة الدعاء | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 163، 5518، 110×40 | 999px |
| 158 | نص | مشاركة | Share |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #EADACB | 184، 5527، 42×22 |  |
| 159 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 117، 5518، 40×40 | 50% |

### 17. الصباح والمساء: أول بطاقة

- الغرض: ذكر واحد في كل شاشة، يبدأ بالتحصينات القرآنية (16) ثم النبوية (33).
- يُفتح من: الأذكار ← أذكار الصباح والمساء.
- الرجوع: زر البيت، و«السابق» للذكر الذي قبله.
- السلوك: «تمت قراءتها» ينقل إلى التالي وحده بعد 0.6 ثانية. التقدم محفوظ.
- الصور: screens/17-morning-quran--ar.webp، screens/17-morning-quran--dark.webp، screens/17-morning-quran--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | التحصينات القرآنية | Quranic protection |  | IBM Plex Sans Arabic 12.8px / 700 | #35302B | #DACFBE | 263، 58، 117×24 | 999px |
| 6 | نص | الذكر ١ من ١٦ | Dhikr 1 of 16 |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #E8E1D5 | 193، 61، 63×19 |  |
| 7 | فقرة | أَعُوذُ بِاللَّهِ مِنَ الشَّيْطَانِ الرَّجِيمِ |  |  | Amiri Quran 17.94px / 400 | #35302B | #DACFBE شفافية 245 | 10، 98، 371×72 | 14px |
| 8 | عنوان فرعي | سورة الفاتحة | Surah Al-Faatiha |  | IBM Plex Sans Arabic 13.44px / 600 | #783724 | #F5F0E6 | 92، 575، 67×24 |  |
| 9 | نص | الآيات ١ – ٧ | Ayahs 1–7 |  | IBM Plex Sans Arabic 13.44px / 600 | #783724 | #F5F0E6 | 26، 575، 66×24 | 999px |
| 10 | فقرة | بِسْمِ الرَّحْمَٰنِ الرَّحِيمِ ﴿١﴾ الْحَمْدُ الْعَالَمِينَ ﴿٢﴾ الرَّحْمَٰنِ الرَّحِيمِ ﴿٣﴾ مَالِكِ يَوْمِ الدِّينِ ﴿٤﴾ إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ ﴿٥﴾ اهْدِنَا الصِّرَاطَ الْمُسْتَقِيمَ ﴿٦﴾ صِرَاطَ الَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ الْمَغْضُوبِ عَلَيْهِمْ وَلَا الضَّالِّينَ ﴿٧﴾ |  |  | Amiri Quran 19.412px / 400 | #26221F | #F5F0E6 | 26، 204، 337×364 |  |
| 11 | نص | اللَّهِ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 317، 201، 19×47 |  |
| 12 | نص | لِلَّهِ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 116، 201، 14×47 |  |
| 13 | نص | رَبِّ |  |  | Amiri Quran 19.412px / 400 | #783724 | #F5F0E6 | 84، 201، 26×47 |  |
| 14 | فقرة | هي أعظم سورة في القرآن، وهي السبع المثاني والقرآن العظيم (رواه البخاري). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 610، 337×51 |  |
| 15 | نص بارز | فضلها: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 313، 612، 39×21 |  |
| 16 | فقرة | صحيح البخاري (٤٤٧٤) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 667، 337×24 |  |
| 17 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 228، 668، 50×23 | 99px |
| 18 | زر | تمت قراءتها | Mark as read | الصباح والمساء: بطاقة طويلة | IBM Plex Sans Arabic 17.28px / 700 | #FBF8F2 | #463F39 شفافية 53 | 124، 702، 239×60 | 16px |
| 19 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 712، 40×40 | 50% |
| 20 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 712، 40×40 | 50% |
| 21 | زر | → السابق | ← Previous | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 199، 786، 181×48 | 14px |
| 22 | زر | التالي ← | Next → | الصباح والمساء: بطاقة طويلة | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 10، 786، 181×48 | 14px |

### 18. الصباح والمساء: بطاقة طويلة

- الغرض: مثال لنص طويل: الخط أصغر والنص يتمرر داخل البطاقة.
- يُفتح من: «التالي» من البطاقة التي قبلها.
- الرجوع: «السابق».
- السلوك: حجم الخط يتكيف مع طول النص.
- الصور: screens/18-morning-long--ar.webp، screens/18-morning-long--dark.webp، screens/18-morning-long--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | التحصينات القرآنية | Quranic protection |  | IBM Plex Sans Arabic 12.8px / 700 | #35302B | #DACFBE | 263، 58، 117×24 | 999px |
| 6 | نص | الذكر ٥ من ١٦ | Dhikr 5 of 16 |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #E8E1D5 | 189، 61، 67×19 |  |
| 7 | عنوان فرعي | سورة البقرة — خواتيمها | Surah Al-Baqara: closing verses |  | IBM Plex Sans Arabic 13.44px / 600 | #783724 | #F5F0E6 | 123، 601، 120×24 |  |
| 8 | نص | الآيات ٢٨٤ – ٢٨٦ | Ayahs 284–286 |  | IBM Plex Sans Arabic 13.44px / 600 | #783724 | #F5F0E6 | 26، 601، 97×24 | 999px |
| 9 | فقرة | مَا فِي السَّمَاوَاتِ وَمَا فِي الْأَرْضِ ۗ وَإِن تُبْدُوا مَا فِي أَنفُسِكُمْ أَوْ تُخْفُوهُ يُحَاسِبْكُم بِهِ ۖ فَيَغْفِرُ لِمَن يَشَاءُ وَيُعَذِّبُ مَن يَشَاءُ ۗ وَ عَلَىٰ كُلِّ شَيْءٍ قَدِيرٌ ﴿٢٨٤﴾ آمَنَ الرَّسُولُ بِمَا أُنزِلَ إِلَيْهِ مِن رَّبِّهِ وَالْمُؤْمِنُونَ ۚ كُلٌّ آمَنَ وَمَلَائِكَتِهِ وَكُتُبِهِ وَرُسُلِهِ لَا نُفَرِّقُ بَيْنَ أَحَدٍ مِّن رُّسُلِهِ ۚ وَقَالُوا سَمِعْنَا وَأَطَعْنَا ۖ غُفْرَانَكَ وَإِلَيْكَ الْمَصِيرُ ﴿٢٨٥﴾ لَا يُكَلِّفُ نَفْسًا إِلَّا وُسْعَهَا ۚ لَهَا مَا كَسَبَتْ وَعَلَيْهَا مَا اكْتَسَبَتْ ۗ لَا تُؤَاخِذْنَا إِن نَّسِينَا أَوْ أَخْطَأْنَا ۚ وَلَا تَحْمِلْ عَلَيْنَا إِصْرًا كَمَا حَمَلْتَهُ عَلَى الَّذِينَ مِن قَبْلِنَا ۚ وَلَا تُحَمِّلْنَا مَا لَا طَاقَةَ لَنَا بِهِ ۖ وَاعْفُ عَنَّا وَاغْفِرْ لَنَا وَارْحَمْنَا ۚ أَنتَ مَوْلَانَا فَانصُرْنَا عَلَى الْقَوْمِ الْكَافِرِينَ ﴿٢٨٦﴾ |  |  | Amiri Quran 16.5002px / 400 | #26221F | #F5F0E6 | 26، 124، 337×469 |  |
| 10 | نص | لِلَّهِ |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 351، 122، 12×40 |  |
| 11 | نص | اللَّهُ |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 233، 158، 16×40 |  |
| 12 | نص | اللَّهُ |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 341، 195، 16×40 |  |
| 13 | نص | بِاللَّهِ |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 177، 231، 21×40 |  |
| 14 | نص | رَبَّنَا |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 30، 267، 19×40 |  |
| 15 | نص | اللَّهُ |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 157، 303، 16×40 |  |
| 16 | نص | رَبَّنَا |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 198، 340، 19×40 |  |
| 17 | نص | رَبَّنَا |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 345، 376، 19×40 |  |
| 18 | نص | رَبَّنَا |  |  | Amiri Quran 16.5002px / 400 | #783724 | #F5F0E6 | 53، 376، 19×40 |  |
| 19 | فقرة | من قرأ الآيتين الأخيرتين في ليلة كفتاه (متفق عليه). |  |  | IBM Plex Sans Arabic 13.76px / 500 | #544D45 | #F5F0E6 | 26، 635، 337×25 |  |
| 20 | نص بارز | فضلهما: |  |  | IBM Plex Sans Arabic 13.76px / 700 | #783724 | #F5F0E6 | 299، 637، 48×21 |  |
| 21 | فقرة | البخاري (٥٠٠٩) ومسلم (٨٠٧) |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F5F0E6 | 26، 667، 337×24 |  |
| 22 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F5F0E6 | 242، 668، 50×23 | 99px |
| 23 | زر | تمت قراءتها | Mark as read | الصباح والمساء: التحصينات النبوية | IBM Plex Sans Arabic 17.28px / 700 | #FBF8F2 | #463F39 شفافية 53 | 124، 702، 239×60 | 16px |
| 24 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 712، 40×40 | 50% |
| 25 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 712، 40×40 | 50% |
| 26 | زر | → السابق | ← Previous | الصباح والمساء: أول بطاقة | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 199، 786، 181×48 | 14px |
| 27 | زر | التالي ← | Next → | الصباح والمساء: التحصينات النبوية | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 10، 786، 181×48 | 14px |

### 19. الصباح والمساء: التحصينات النبوية

- الغرض: مثال لبطاقة من القسم الثاني.
- يُفتح من: بعد آخر ذكر قرآني.
- الرجوع: «السابق».
- السلوك: شارة القسم فوق تتغير إلى «التحصينات النبوية».
- الصور: screens/19-morning-sunnah--ar.webp، screens/19-morning-sunnah--dark.webp، screens/19-morning-sunnah--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | التحصينات النبوية | Prophetic protection |  | IBM Plex Sans Arabic 12.8px / 700 | #35302B | #DACFBE | 266، 58، 114×24 | 999px |
| 6 | نص | الذكر ٢ من ٣٣ | Dhikr 2 of 33 |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #E8E1D5 | 186، 61، 73×19 |  |
| 7 | فقرة | أَعُوذُ السَّمِيعِ الْعَلِيمِ مِنَ الشَّيْطَانِ الرَّجِيمِ مِنْ هَمْزِهِ وَنَفْخِهِ وَنَفْثِهِ. |  |  | Amiri Quran 24.8474px / 400 | #26221F | #F3EDE3 | 26، 124، 337×512 |  |
| 8 | نص | بِاللَّهِ |  |  | Amiri Quran 24.8474px / 400 | #783724 | #F3EDE3 | 278، 120، 31×61 |  |
| 9 | فقرة | أبو داود (٧٧٥) والترمذي (٢٤٢)، وصححه الألباني، وورد في استفتاح قيام الليل |  |  | IBM Plex Sans Arabic 12.8px / 500 | #544D45 | #F3EDE3 | 26، 643، 337×47 |  |
| 10 | نص بارز | صحيح |  |  | IBM Plex Sans Arabic 11.84px / 700 | #3F3832 | #F3EDE3 | 307، 644، 50×23 | 99px |
| 11 | زر | تمت قراءتها | Mark as read | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 17.28px / 700 | #FBF8F2 | #463F39 شفافية 53 | 124، 702، 239×60 | 16px |
| 12 | زر | [مشاركة الدعاء كصورة] |  | مشاركة الدعاء | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #EADACB | 72، 712، 40×40 | 50% |
| 13 | زر | [نسخ نص الذكر] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #F3EDE3 | 26، 712، 40×40 | 50% |
| 14 | زر | → السابق | ← Previous | الصباح والمساء: بطاقة طويلة | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 199، 786، 181×48 | 14px |
| 15 | زر | التالي ← | Next → | إتمام أذكار الصباح والمساء | IBM Plex Sans Arabic 15.52px / 700 | #35302B | #F3EDE3 | 10، 786، 181×48 | 14px |

### 40. العدّاد أثناء الاستخدام

- الغرض: ذكر يُقرأ ثلاث مرات بعد ضغطة واحدة.
- يُفتح من: أي ذكر متكرر.
- الرجوع: «السابق».
- السلوك: الرقم الكبير هو الباقي، والحلقة تمتلئ مع كل ضغطة. زر الإعادة يبدأ من الأول.
- الصور: screens/40-counter-in-use--ar.webp

### 41. العدّاد بعد الاكتمال

- الغرض: حلقة مكتملة وكلمة «تمّت».
- يُفتح من: اكتمال العدد.
- الرجوع: «السابق».
- السلوك: ينتقل وحده إلى التالي بعد 0.75 ثانية.
- الصور: screens/41-counter-done--ar.webp

### 47. إتمام أذكار الصباح والمساء

- الغرض: رسالة واحدة بلا أرقام ولا مقارنة.
- يُفتح من: بعد آخر ذكر نبوي.
- الرجوع: زر البيت أو القائمة.
- السلوك: خلفية بنية غامقة ورسالة بالرقعة.
- الصور: screens/47-completion--ar.webp

### 36. الأذكار مساءً

- الغرض: نفس صفحة الأذكار وقت المساء.
- يُفتح من: الأذكار في وقت المساء.
- الرجوع: زر البيت.
- السلوك: السطر تحت «أذكار الصباح والمساء» يتغير إلى «الآن أذكار المساء».
- الصور: screens/36-evening-adhkar--ar.webp، screens/36-evening-adhkar--dark.webp

### 37. الصباح والمساء: صيغة المساء

- الغرض: ستة أذكار نبوية تتبدل صيغتها وحدها من الصباح إلى المساء.
- يُفتح من: نفس الذكر في وقت المساء.
- الرجوع: «السابق».
- السلوك: «أصبحنا» تصير «أمسينا»، و«هذا اليوم» تصير «هذه الليلة». أرقامها: 11 و15 و23 و24 و26 و27.
- الصور: screens/37-evening-card--ar.webp، screens/37-evening-card--dark.webp

## المواقيت والقبلة

### 20. مواقيت الصلاة

- الغرض: مواقيت اليوم، والصلاة القادمة، والعد التنازلي.
- يُفتح من: «مواقيت الصلاة» في الرئيسية أو القائمة.
- الرجوع: زر البيت.
- السلوك: الصلاة القادمة بصف بني غامق. اسم طريقة الحساب مكتوب تحت الجدول.
- الصور: screens/20-prayer--ar.webp، screens/20-prayer--dark.webp، screens/20-prayer--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | [اتجاه القبلة: بوصلة الكعبة] |  | القبلة | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 58، 44×44 | 14px |
| 6 | عنوان صفحة | مواقيت الصلاة | Prayer times |  | Aref Ruqaa 37.6px / 700 | #35302B | #E8E1D5 | 10، 60، 371×55 |  |
| 7 | فقرة | الرياض | Riyadh |  | IBM Plex Sans Arabic 13.12px / 500 | #544D45 | #E8E1D5 | 10، 117، 371×22 |  |
| 8 | فقرة | الصلاة الجاية (العصر) بعد ٢:٠٢:٣٢ | Next prayer (Asr) in 2:02:32 |  | IBM Plex Sans Arabic 16.32px / 600 | #783724 | #E8E1D5 | 10، 141، 371×31 |  |
| 9 | نص | الفجر | Fajr |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 327، 206، 35×28 |  |
| 10 | نص | ٥:١٣ ص | 5:13 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 207، 58×26 |  |
| 11 | نص | الشروق | Sunrise |  | IBM Plex Sans Arabic 17.28px / 600 | #544D45 | #F3EDE3 | 312، 264، 49×28 |  |
| 12 | نص | ٦:٣٧ ص | 6:37 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 265، 62×26 |  |
| 13 | نص | الظهر | Dhuhr |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 325، 323، 36×28 |  |
| 14 | نص | ١١:٥٦ ص | 11:56 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 324، 61×26 |  |
| 15 | نص | العصر | Asr |  | IBM Plex Sans Arabic 17.28px / 600 | #FBF8F2 | #463E37 شفافية 55 | 235، 382، 127×28 |  |
| 16 | نص | الصلاة الجاية | Next prayer |  | IBM Plex Sans Arabic 11.52px / 700 | #2A2622 | #EDB7A2 شفافية 201 | 235، 384، 79×22 | 999px |
| 17 | نص | ٢:٥٥ م | 2:55 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #EDB7A2 | #463E37 شفافية 55 | 29، 383، 49×26 |  |
| 18 | نص | المغرب | Maghrib |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 313، 440، 49×28 |  |
| 19 | نص | ٥:١٥ م | 5:15 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 441، 45×26 |  |
| 20 | نص | العشاء | Isha |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 317، 499، 45×28 |  |
| 21 | نص | ٦:٤٥ م | 6:45 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 500، 48×26 |  |
| 22 | فقرة | حسب موقعك الحالي · طريقة الحساب: أم القرى | Based on your location · Method: Umm al-Qura |  | IBM Plex Sans Arabic 14.08px / 500 | #544D45 | #E8E1D5 | 10، 557، 371×27 |  |
| 23 | عنوان يُفتح | طريقة الحساب ووقت العصر | Calculation method and Asr time | المواقيت: طريقة الحساب | IBM Plex Sans Arabic 16px / 600 | #26221F | #E8E1D5 | 25، 600، 340×44 |  |
| 24 | اسم حقل | طريقة الحساب | Calculation method |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 25، 652، 340×42 |  |
| 25 | قائمة اختيار | 0 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 25، 652، 230×42 | 10px |
| 26 | اسم حقل | وقت العصر | Asr time |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 25، 702، 340×42 |  |
| 27 | قائمة اختيار | shafi |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 25، 702، 220×42 | 10px |
| 28 | نص صغير | المواقيت محسوبة فلكيًا، ولو مسجدك أو الجهة الرسمية في بلدك أعلنوا وقت مختلف فالمرجع إعلانهم. | Times are calculated astronomically. If your mosque or local authority announces a different time, follow theirs. |  | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #E8E1D5 | 25، 752، 340×51 |  |
| 29 | زر | اختر مدينتك يدويًا | Choose your city | اختيار المدينة | IBM Plex Sans Arabic 15.68px / 700 | #783724 | #F3EDE3 | 113، 677، 164×46 | 999px |

### 42. المواقيت: طريقة الحساب

- الغرض: اختيار طريقة الحساب ووقت العصر.
- يُفتح من: «طريقة الحساب ووقت العصر» تحت المواقيت.
- الرجوع: يُطوى بالضغط على عنوانه.
- السلوك: المواقيت تتغير فورًا.
- الصور: screens/42-prayer-options--ar.webp

### 21. اختيار المدينة

- الغرض: بحث بالعربي أو الإنجليزي عن مدينة.
- يُفتح من: المواقيت ← اختر مدينتك يدويًا.
- الرجوع: الضغط على الزر نفسه يطوي البحث.
- السلوك: الاختيار يُحفظ ويُستخدم للقبلة أيضًا.
- الصور: screens/21-prayer-city-search--ar.webp، screens/21-prayer-city-search--dark.webp، screens/21-prayer-city-search--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | [اتجاه القبلة: بوصلة الكعبة] |  | القبلة | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، -57، 44×44 | 14px |
| 6 | عنوان صفحة | مواقيت الصلاة | Prayer times |  | Aref Ruqaa 37.6px / 700 | #35302B | #E8E1D5 | 10، -55، 371×55 |  |
| 7 | فقرة | الرياض | Riyadh |  | IBM Plex Sans Arabic 13.12px / 500 | #544D45 | #E8E1D5 | 10، 2، 371×22 |  |
| 8 | فقرة | الصلاة الجاية (العصر) بعد ٢:٠٢:٣١ | Next prayer (Asr) in 2:02:30 |  | IBM Plex Sans Arabic 16.32px / 600 | #783724 | #E8E1D5 | 10، 26، 371×31 |  |
| 9 | نص | الفجر | Fajr |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 327، 91، 35×28 |  |
| 10 | نص | ٥:١٣ ص | 5:13 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 92، 58×26 |  |
| 11 | نص | الشروق | Sunrise |  | IBM Plex Sans Arabic 17.28px / 600 | #544D45 | #F3EDE3 | 312، 149، 49×28 |  |
| 12 | نص | ٦:٣٧ ص | 6:37 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 150، 62×26 |  |
| 13 | نص | الظهر | Dhuhr |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 325، 208، 36×28 |  |
| 14 | نص | ١١:٥٦ ص | 11:56 AM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 209، 61×26 |  |
| 15 | نص | العصر | Asr |  | IBM Plex Sans Arabic 17.28px / 600 | #FBF8F2 | #463E37 شفافية 55 | 235، 267، 127×28 |  |
| 16 | نص | الصلاة الجاية | Next prayer |  | IBM Plex Sans Arabic 11.52px / 700 | #2A2622 | #EDB7A2 شفافية 201 | 235، 269، 79×22 | 999px |
| 17 | نص | ٢:٥٥ م | 2:55 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #EDB7A2 | #463E37 شفافية 55 | 29، 268، 49×26 |  |
| 18 | نص | المغرب | Maghrib |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 313، 325، 49×28 |  |
| 19 | نص | ٥:١٥ م | 5:15 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 326، 45×26 |  |
| 20 | نص | العشاء | Isha |  | IBM Plex Sans Arabic 17.28px / 600 | #26221F | #F3EDE3 | 317، 384، 45×28 |  |
| 21 | نص | ٦:٤٥ م | 6:45 PM |  | IBM Plex Sans Arabic 17.28px / 700 | #3F3832 | #F3EDE3 | 29، 385، 48×26 |  |
| 22 | فقرة | حسب موقعك الحالي · طريقة الحساب: أم القرى | Based on your location · Method: Umm al-Qura |  | IBM Plex Sans Arabic 14.08px / 500 | #544D45 | #E8E1D5 | 10، 442، 371×27 |  |
| 23 | عنوان يُفتح | طريقة الحساب ووقت العصر | Calculation method and Asr time | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 600 | #26221F | #E8E1D5 | 25، 485، 340×44 |  |
| 24 | اسم حقل | طريقة الحساب | Calculation method |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 25، 537، 340×42 |  |
| 25 | قائمة اختيار | 0 |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 25، 537، 230×42 | 10px |
| 26 | اسم حقل | وقت العصر | Asr time |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #E8E1D5 | 25، 587، 340×42 |  |
| 27 | قائمة اختيار | shafi |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 600 | #26221F | #F5F0E6 | 25، 587، 220×42 | 10px |
| 28 | نص صغير | المواقيت محسوبة فلكيًا، ولو مسجدك أو الجهة الرسمية في بلدك أعلنوا وقت مختلف فالمرجع إعلانهم. | Times are calculated astronomically. If your mosque or local authority announces a different time, follow theirs. |  | IBM Plex Sans Arabic 13.3333px / 400 | #544D45 | #E8E1D5 | 25، 637، 340×51 |  |
| 29 | زر | اختر مدينتك يدويًا | Choose your city | مواقيت الصلاة | IBM Plex Sans Arabic 15.68px / 700 | #783724 | #F3EDE3 | 113، 562، 164×46 | 999px |
| 30 | حقل | القاهرة |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 600 | #26221F | #F5F0E6 | 25، 637، 341×48 | 14px |
| 31 | زر | ✕ |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.32px / 700 | #783724 | #EADACB | 30، 642، 38×38 | 999px |
| 32 | زر | القاهرة مصر | Cairo Egypt | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 25، 693، 341×52 |  |
| 33 | نص | القاهرة | Cairo |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 314، 705، 44×27 |  |
| 34 | نص صغير | مصر | Egypt |  | IBM Plex Sans Arabic 13.12px / 500 | #544D45 | #F3EDE3 | 33، 708، 21×22 |  |
| 35 | زر | New Cairo مصر | New Cairo Egypt | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 25، 746، 341×51 |  |
| 36 | نص | New Cairo |  |  | IBM Plex Sans Arabic 16px / 600 | #26221F | #F3EDE3 | 281، 758، 76×27 |  |
| 37 | نص صغير | مصر | Egypt |  | IBM Plex Sans Arabic 13.12px / 500 | #544D45 | #F3EDE3 | 33، 760، 21×22 |  |

### 22. القبلة

- الغرض: بوصلة تشير إلى الكعبة والدرجة مكتوبة.
- يُفتح من: أيقونة القبلة في المواقيت.
- الرجوع: «→ رجوع» إلى المواقيت.
- السلوك: إذا لم توجد بوصلة تبقى ثابتة وتُكتب طريقة الاستخدام.
- الصور: screens/22-qibla--ar.webp، screens/22-qibla--dark.webp، screens/22-qibla--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | زر | → رجوع | ← Back | مواقيت الصلاة | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 302، 52، 79×39 | 999px |
| 6 | زر | [اتجاه القبلة: بوصلة الكعبة] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 58، 44×44 | 14px |
| 7 | عنوان فرعي | اتجاه القبلة | Qibla direction |  | Aref Ruqaa 33.6px / 700 | #35302B | #E8E1D5 | 10، 100، 371×50 |  |
| 8 | نص | شمال | N |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #322AF3 شفافية 237 | 175، 194، 39×17 |  |
| 9 | نص | شرق | E |  | IBM Plex Sans Arabic 15.2px / 700 | #544D45 | #322AF3 شفافية 237 | 299، 313، 27×15 |  |
| 10 | نص | جنوب | S |  | IBM Plex Sans Arabic 15.2px / 700 | #544D45 | #322AF3 شفافية 237 | 177، 431، 36×15 |  |
| 11 | نص | غرب | W |  | IBM Plex Sans Arabic 15.2px / 700 | #544D45 | #322AF3 شفافية 237 | 63، 313، 27×15 |  |
| 12 | فقرة | سهم الكعبة بيشاور على القبلة | The Kaaba arrow points to the qibla |  | IBM Plex Sans Arabic 17.92px / 700 | #35302B | #E8E1D5 | 10، 484، 371×34 |  |
| 13 | فقرة | القبلة على بُعد ٢٤٤° من الشمال، باتجاه الجنوب الغربي تقريبًا · من موقعك الحالي. | Qibla is 244° from north, roughly southwest · from your location. |  | IBM Plex Sans Arabic 15.04px / 500 | #544D45 | #E8E1D5 | 10، 522، 371×59 |  |
| 14 | فقرة | بوصلة الجهاز مش متاحة أو إذنها اترفض، فالبوصلة ثابتة والشمال لفوق: وجّه أعلى جوالك ناحية الشمال الحقيقي، وسهم الكعبة هيشاور على القبلة بالدرجة المكتوبة فوق. | The compass is unavailable or permission was denied, so the dial is fixed with north up. Point the top of your phone to true north and the Kaaba arrow shows the qibla. |  | IBM Plex Sans Arabic 15.04px / 500 | #544D45 | #E8E1D5 | 10، 585، 371×88 |  |

## المصحف

### 23. المصحف: الرئيسية

- الغرض: البحث، والورد اليومي، والفهرس، ومراجعة الحُفّاظ، وفضل القراءة.
- يُفتح من: «المصحف» في الرئيسية أو القائمة.
- الرجوع: زر البيت.
- السلوك: إذا كان للمستخدم موضع محفوظ يظهر زر المتابعة منه.
- الصور: screens/23-mushaf-home--ar.webp، screens/23-mushaf-home--dark.webp، screens/23-mushaf-home--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | المصحف | Quran |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | حقل | ابحث عن أي سورة بالاسم أو الرقم أو الآية | Search for a surah by name, number or ayah | الفهرس بالسور | IBM Plex Sans Arabic 15.68px / 400 | #26221F | #F3EDE3 | 25، 111، 341×49 | 14px |
| 7 | عنوان فرعي | الورد اليومي | Daily portion |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #DACFBE | 140، 187، 209×25 |  |
| 8 | نص | قرأت ٠ من ٢٠ آية | 0 of 20 ayahs read |  | IBM Plex Sans Arabic 14.08px / 700 | #783724 | #DACFBE | 41، 190، 90×21 |  |
| 9 | فقرة | وردك: من موضعك الحالي (سورة ٱلْفَاتِحَةِ، الآية ١) ﴿بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ﴾ إلى سورة البَقَرَةِ، الآية ١٣ | Your portion: from where you are (Surah Al-Faatiha, ayah 1) to Surah Al-Baqara, ayah 13 |  | IBM Plex Sans Arabic 14.08px / 600 | #544D45 | #DACFBE | 43، 233، 305×52 |  |
| 10 | نص | وردك كل يوم: | Your daily portion: |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #DACFBE | 277، 306، 72×21 |  |
| 11 | زر | ٥ آيات | 5 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #26221F | #F3EDE3 | 213، 297، 59×40 | 999px |
| 12 | زر | ١٠ | 10 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #26221F | #F3EDE3 | 165، 297، 42×40 | 999px |
| 13 | زر | ٢٠ | 20 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #F2D5C7 | #35302B | 117، 297، 42×40 | 999px |
| 14 | زر | ٥٠ آية | 50 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.76px / 700 | #26221F | #F3EDE3 | 57، 297، 54×40 | 999px |
| 15 | زر | حدّد وردك بنفسك بالآيات أو الأوجه أو الأرباع أو الأحزاب أو الأجزاء، حسب مقدرتك ‹ | Set your own portion By ayahs, pages, quarters, hizbs or juz, whatever suits you ‹ | تحديد الورد | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 41، 348، 309×83 | 14px |
| 16 | نص بارز | حدّد وردك بنفسك | Set your own portion |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 73، 359، 262×23 |  |
| 17 | نص صغير | بالآيات أو الأوجه أو الأرباع أو الأحزاب أو الأجزاء، حسب مقدرتك | By ayahs, pages, quarters, hizbs or juz, whatever suits you |  | IBM Plex Sans Arabic 12.8px / 600 | #544D45 | #F3EDE3 | 73، 381، 262×38 |  |
| 18 | نص | ‹ |  |  | IBM Plex Sans Arabic 22.4px / 400 | #783724 | #F3EDE3 | 56، 378، 7×22 |  |
| 19 | زر | الفهرس بالسور وبالأجزاء — اضغط لعرضه ‹ | Index By surah and by juz. Tap to open ‹ | الفهرس بالسور | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 458، 341×68 | 16px |
| 20 | نص بارز | الفهرس | Index |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F3EDE3 | 56، 470، 244×24 |  |
| 21 | نص صغير | بالسور وبالأجزاء — اضغط لعرضه | By surah and by juz. Tap to open |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #F3EDE3 | 56، 494، 244×20 |  |
| 22 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 481، 7×22 |  |
| 23 | زر | مراجعة الحُفّاظ برامج ختمة مراجعة لحُفّاظ كتاب الله ‹ | Hifz review Revision plans for those who memorized the Quran ‹ | مراجعة الحُفّاظ | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 538، 341×68 | 16px |
| 24 | نص بارز | مراجعة الحُفّاظ | Hifz review |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F3EDE3 | 56، 550، 244×24 |  |
| 25 | نص صغير | برامج ختمة مراجعة لحُفّاظ كتاب الله | Revision plans for those who memorized the Quran |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #F3EDE3 | 56، 574، 244×20 |  |
| 26 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 561، 7×22 |  |
| 27 | زر | فضل قراءة القرآن ‹ | Virtue of reciting the Quran ‹ | فضل قراءة القرآن | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 618، 341×64 | 16px |
| 28 | نص بارز | فضل قراءة القرآن | Virtue of reciting the Quran |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F3EDE3 | 56، 638، 244×24 |  |
| 29 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 639، 7×22 |  |

### 48. تجهيز المصحف

- الغرض: تظهر أول مرة أثناء تحميل نَص المصحف.
- يُفتح من: أول فتح للمصحف.
- الرجوع: زر البيت.
- السلوك: إذا انقطع الإنترنت تظهر رسالة وزر «حاول تاني».
- الصور: screens/48-mushaf-loading--ar.webp

### 24. الفهرس بالسور

- الغرض: 114 سورة على عمودين.
- يُفتح من: المصحف ← الفهرس.
- الرجوع: «→ رجوع» إلى المصحف.
- السلوك: اختيار السورة يفتحها للقراءة.
- الصور: screens/24-index-surah--ar.webp، screens/24-index-surah--dark.webp، screens/24-index-surah--en.webp، screens/24-index-surah-2--ar.webp، screens/24-index-surah-2--dark.webp، screens/24-index-surah-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | الفهرس | Index |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | زر | بالسور | By surah | الفهرس بالسور | IBM Plex Sans Arabic 16px / 700 | #FBF8F2 | #463E37 شفافية 55 | 197، 168، 112×44 | 999px |
| 8 | زر | بالأجزاء | By juz | الفهرس بالأجزاء | IBM Plex Sans Arabic 16px / 700 | #26221F | #DACFBE | 81، 168، 112×44 | 999px |
| 9 | زر | ١ ٱلْفَاتِحَةِ مكية · آياتها ٧ آيات · صفحة ١ | 1 Al-Faatiha Meccan · 7 ayahs · page 1 | القراءة: الفاتحة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 230، 166×88 | 14px |
| 10 | نص | ١ | 1 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 257، 34×34 | 50% |
| 11 | نص | ٱلْفَاتِحَةِ | Al-Faatiha |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 241، 101×25 |  |
| 12 | نص | مكية · آياتها ٧ آيات · صفحة ١ | Meccan · 7 ayahs · page 1 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 267، 101×40 |  |
| 13 | زر | ٢ البَقَرَةِ مدنية · آياتها ٢٨٦ آية · صفحة ٢ | 2 Al-Baqara Medinan · 286 ayahs · page 2 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 230، 166×88 | 14px |
| 14 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 257، 34×34 | 50% |
| 15 | نص | البَقَرَةِ | Al-Baqara |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 241، 101×25 |  |
| 16 | نص | مدنية · آياتها ٢٨٦ آية · صفحة ٢ | Medinan · 286 ayahs · page 2 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 267، 101×40 |  |
| 17 | زر | ٣ آلِ عِمۡرَانَ مدنية · آياتها ٢٠٠ آية · صفحة ٥٠ | 3 Aal-i-Imraan Medinan · 200 ayahs · page 50 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 326، 166×88 | 14px |
| 18 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 353، 34×34 | 50% |
| 19 | نص | آلِ عِمۡرَانَ | Aal-i-Imraan |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 337، 101×25 |  |
| 20 | نص | مدنية · آياتها ٢٠٠ آية · صفحة ٥٠ | Medinan · 200 ayahs · page 50 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 363، 101×40 |  |
| 21 | زر | ٤ النِّسَاءِ مدنية · آياتها ١٧٦ آية · صفحة ٧٧ | 4 An-Nisaa Medinan · 176 ayahs · page 77 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 326، 166×88 | 14px |
| 22 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 353، 34×34 | 50% |
| 23 | نص | النِّسَاءِ | An-Nisaa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 337، 101×25 |  |
| 24 | نص | مدنية · آياتها ١٧٦ آية · صفحة ٧٧ | Medinan · 176 ayahs · page 77 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 363، 101×40 |  |
| 25 | زر | ٥ المَائـِدَةِ مدنية · آياتها ١٢٠ آية · صفحة ١٠٦ | 5 Al-Maaida Medinan · 120 ayahs · page 106 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 422، 166×88 | 14px |
| 26 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 449، 34×34 | 50% |
| 27 | نص | المَائـِدَةِ | Al-Maaida |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 433، 101×25 |  |
| 28 | نص | مدنية · آياتها ١٢٠ آية · صفحة ١٠٦ | Medinan · 120 ayahs · page 106 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 459، 101×40 |  |
| 29 | زر | ٦ الأَنۡعَامِ مكية · آياتها ١٦٥ آية · صفحة ١٢٨ | 6 Al-An'aam Meccan · 165 ayahs · page 128 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 422، 166×88 | 14px |
| 30 | نص | ٦ | 6 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 449، 34×34 | 50% |
| 31 | نص | الأَنۡعَامِ | Al-An'aam |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 433، 101×25 |  |
| 32 | نص | مكية · آياتها ١٦٥ آية · صفحة ١٢٨ | Meccan · 165 ayahs · page 128 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 459، 101×40 |  |
| 33 | زر | ٧ الأَعۡرَافِ مكية · آياتها ٢٠٦ آية · صفحة ١٥١ | 7 Al-A'raaf Meccan · 206 ayahs · page 151 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 518، 166×88 | 14px |
| 34 | نص | ٧ | 7 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 545، 34×34 | 50% |
| 35 | نص | الأَعۡرَافِ | Al-A'raaf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 529، 101×25 |  |
| 36 | نص | مكية · آياتها ٢٠٦ آية · صفحة ١٥١ | Meccan · 206 ayahs · page 151 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 555، 101×40 |  |
| 37 | زر | ٨ الأَنفَالِ مدنية · آياتها ٧٥ آية · صفحة ١٧٧ | 8 Al-Anfaal Medinan · 75 ayahs · page 177 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 518، 166×88 | 14px |
| 38 | نص | ٨ | 8 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 545، 34×34 | 50% |
| 39 | نص | الأَنفَالِ | Al-Anfaal |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 529، 101×25 |  |
| 40 | نص | مدنية · آياتها ٧٥ آية · صفحة ١٧٧ | Medinan · 75 ayahs · page 177 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 555، 101×40 |  |
| 41 | زر | ٩ التَّوۡبَةِ مدنية · آياتها ١٢٩ آية · صفحة ١٨٧ | 9 At-Tawba Medinan · 129 ayahs · page 187 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 614، 166×88 | 14px |
| 42 | نص | ٩ | 9 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 641، 34×34 | 50% |
| 43 | نص | التَّوۡبَةِ | At-Tawba |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 625، 101×25 |  |
| 44 | نص | مدنية · آياتها ١٢٩ آية · صفحة ١٨٧ | Medinan · 129 ayahs · page 187 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 651، 101×40 |  |
| 45 | زر | ١٠ يُونُسَ مكية · آياتها ١٠٩ آية · صفحة ٢٠٨ | 10 Yunus Meccan · 109 ayahs · page 208 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 614، 166×88 | 14px |
| 46 | نص | ١٠ | 10 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 641، 34×34 | 50% |
| 47 | نص | يُونُسَ | Yunus |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 625، 101×25 |  |
| 48 | نص | مكية · آياتها ١٠٩ آية · صفحة ٢٠٨ | Meccan · 109 ayahs · page 208 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 651، 101×40 |  |
| 49 | زر | ١١ هُودٍ مكية · آياتها ١٢٣ آية · صفحة ٢٢١ | 11 Hud Meccan · 123 ayahs · page 221 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 710، 166×88 | 14px |
| 50 | نص | ١١ | 11 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 737، 34×34 | 50% |
| 51 | نص | هُودٍ | Hud |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 721، 101×25 |  |
| 52 | نص | مكية · آياتها ١٢٣ آية · صفحة ٢٢١ | Meccan · 123 ayahs · page 221 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 747، 101×40 |  |
| 53 | زر | ١٢ يُوسُفَ مكية · آياتها ١١١ آية · صفحة ٢٣٥ | 12 Yusuf Meccan · 111 ayahs · page 235 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 710، 166×88 | 14px |
| 54 | نص | ١٢ | 12 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 737، 34×34 | 50% |
| 55 | نص | يُوسُفَ | Yusuf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 721، 101×25 |  |
| 56 | نص | مكية · آياتها ١١١ آية · صفحة ٢٣٥ | Meccan · 111 ayahs · page 235 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 747، 101×40 |  |
| 57 | زر | ١٣ الرَّعۡدِ مدنية · آياتها ٤٣ آية · صفحة ٢٤٩ | 13 Ar-Ra'd Medinan · 43 ayahs · page 249 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 806، 166×88 | 14px |
| 58 | نص | ١٣ | 13 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 833، 34×34 | 50% |
| 59 | نص | الرَّعۡدِ | Ar-Ra'd |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 817، 101×25 |  |
| 60 | نص | مدنية · آياتها ٤٣ آية · صفحة ٢٤٩ | Medinan · 43 ayahs · page 249 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 843، 101×40 |  |
| 61 | زر | ١٤ إِبۡرَاهِيمَ مكية · آياتها ٥٢ آية · صفحة ٢٥٥ | 14 Ibrahim Meccan · 52 ayahs · page 255 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 806، 166×88 | 14px |
| 62 | نص | ١٤ | 14 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 833، 34×34 | 50% |
| 63 | نص | إِبۡرَاهِيمَ | Ibrahim |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 817، 101×25 |  |
| 64 | نص | مكية · آياتها ٥٢ آية · صفحة ٢٥٥ | Meccan · 52 ayahs · page 255 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 843، 101×40 |  |
| 65 | زر | ١٥ الحِجۡرِ مكية · آياتها ٩٩ آية · صفحة ٢٦٢ | 15 Al-Hijr Meccan · 99 ayahs · page 262 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 902، 166×88 | 14px |
| 66 | نص | ١٥ | 15 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 929، 34×34 | 50% |
| 67 | نص | الحِجۡرِ | Al-Hijr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 913، 101×25 |  |
| 68 | نص | مكية · آياتها ٩٩ آية · صفحة ٢٦٢ | Meccan · 99 ayahs · page 262 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 939، 101×40 |  |
| 69 | زر | ١٦ النَّحۡلِ مكية · آياتها ١٢٨ آية · صفحة ٢٦٧ | 16 An-Nahl Meccan · 128 ayahs · page 267 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 902، 166×88 | 14px |
| 70 | نص | ١٦ | 16 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 929، 34×34 | 50% |
| 71 | نص | النَّحۡلِ | An-Nahl |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 913، 101×25 |  |
| 72 | نص | مكية · آياتها ١٢٨ آية · صفحة ٢٦٧ | Meccan · 128 ayahs · page 267 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 939، 101×40 |  |
| 73 | زر | ١٧ الإِسۡرَاءِ مكية · آياتها ١١١ آية · صفحة ٢٨٢ | 17 Al-Israa Meccan · 111 ayahs · page 282 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 998، 166×88 | 14px |
| 74 | نص | ١٧ | 17 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1025، 34×34 | 50% |
| 75 | نص | الإِسۡرَاءِ | Al-Israa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1009، 101×25 |  |
| 76 | نص | مكية · آياتها ١١١ آية · صفحة ٢٨٢ | Meccan · 111 ayahs · page 282 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1035، 101×40 |  |
| 77 | زر | ١٨ الكَهۡفِ مكية · آياتها ١١٠ آية · صفحة ٢٩٣ | 18 Al-Kahf Meccan · 110 ayahs · page 293 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 998، 166×88 | 14px |
| 78 | نص | ١٨ | 18 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1025، 34×34 | 50% |
| 79 | نص | الكَهۡفِ | Al-Kahf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1009، 101×25 |  |
| 80 | نص | مكية · آياتها ١١٠ آية · صفحة ٢٩٣ | Meccan · 110 ayahs · page 293 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1035، 101×40 |  |
| 81 | زر | ١٩ مَرۡيَمَ مكية · آياتها ٩٨ آية · صفحة ٣٠٥ | 19 Maryam Meccan · 98 ayahs · page 305 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1094، 166×88 | 14px |
| 82 | نص | ١٩ | 19 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1121، 34×34 | 50% |
| 83 | نص | مَرۡيَمَ | Maryam |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1105، 101×25 |  |
| 84 | نص | مكية · آياتها ٩٨ آية · صفحة ٣٠٥ | Meccan · 98 ayahs · page 305 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1131، 101×40 |  |
| 85 | زر | ٢٠ طه مكية · آياتها ١٣٥ آية · صفحة ٣١٢ | 20 Taa-Haa Meccan · 135 ayahs · page 312 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1094، 166×88 | 14px |
| 86 | نص | ٢٠ | 20 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1121، 34×34 | 50% |
| 87 | نص | طه | Taa-Haa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1105، 101×25 |  |
| 88 | نص | مكية · آياتها ١٣٥ آية · صفحة ٣١٢ | Meccan · 135 ayahs · page 312 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1131، 101×40 |  |
| 89 | زر | ٢١ الأَنبِيَاءِ مكية · آياتها ١١٢ آية · صفحة ٣٢٢ | 21 Al-Anbiyaa Meccan · 112 ayahs · page 322 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1190، 166×88 | 14px |
| 90 | نص | ٢١ | 21 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1217، 34×34 | 50% |
| 91 | نص | الأَنبِيَاءِ | Al-Anbiyaa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1201، 101×25 |  |
| 92 | نص | مكية · آياتها ١١٢ آية · صفحة ٣٢٢ | Meccan · 112 ayahs · page 322 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1227، 101×40 |  |
| 93 | زر | ٢٢ الحَجِّ مدنية · آياتها ٧٨ آية · صفحة ٣٣٢ | 22 Al-Hajj Medinan · 78 ayahs · page 332 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1190، 166×88 | 14px |
| 94 | نص | ٢٢ | 22 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1217، 34×34 | 50% |
| 95 | نص | الحَجِّ | Al-Hajj |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1201، 101×25 |  |
| 96 | نص | مدنية · آياتها ٧٨ آية · صفحة ٣٣٢ | Medinan · 78 ayahs · page 332 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1227، 101×40 |  |
| 97 | زر | ٢٣ المُؤۡمِنُونَ مكية · آياتها ١١٨ آية · صفحة ٣٤٢ | 23 Al-Muminoon Meccan · 118 ayahs · page 342 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1286، 166×88 | 14px |
| 98 | نص | ٢٣ | 23 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1313، 34×34 | 50% |
| 99 | نص | المُؤۡمِنُونَ | Al-Muminoon |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1297، 101×25 |  |
| 100 | نص | مكية · آياتها ١١٨ آية · صفحة ٣٤٢ | Meccan · 118 ayahs · page 342 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1323، 101×40 |  |
| 101 | زر | ٢٤ النُّورِ مدنية · آياتها ٦٤ آية · صفحة ٣٥٠ | 24 An-Noor Medinan · 64 ayahs · page 350 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1286، 166×88 | 14px |
| 102 | نص | ٢٤ | 24 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1313، 34×34 | 50% |
| 103 | نص | النُّورِ | An-Noor |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1297، 101×25 |  |
| 104 | نص | مدنية · آياتها ٦٤ آية · صفحة ٣٥٠ | Medinan · 64 ayahs · page 350 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1323، 101×40 |  |
| 105 | زر | ٢٥ الفُرۡقَانِ مكية · آياتها ٧٧ آية · صفحة ٣٥٩ | 25 Al-Furqaan Meccan · 77 ayahs · page 359 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1382، 166×88 | 14px |
| 106 | نص | ٢٥ | 25 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1409، 34×34 | 50% |
| 107 | نص | الفُرۡقَانِ | Al-Furqaan |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1393، 101×25 |  |
| 108 | نص | مكية · آياتها ٧٧ آية · صفحة ٣٥٩ | Meccan · 77 ayahs · page 359 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1419، 101×40 |  |
| 109 | زر | ٢٦ الشُّعَرَاءِ مكية · آياتها ٢٢٧ آية · صفحة ٣٦٧ | 26 Ash-Shu'araa Meccan · 227 ayahs · page 367 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1382، 166×88 | 14px |
| 110 | نص | ٢٦ | 26 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1409، 34×34 | 50% |
| 111 | نص | الشُّعَرَاءِ | Ash-Shu'araa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1393، 101×25 |  |
| 112 | نص | مكية · آياتها ٢٢٧ آية · صفحة ٣٦٧ | Meccan · 227 ayahs · page 367 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1419، 101×40 |  |
| 113 | زر | ٢٧ النَّمۡلِ مكية · آياتها ٩٣ آية · صفحة ٣٧٧ | 27 An-Naml Meccan · 93 ayahs · page 377 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1479، 166×88 | 14px |
| 114 | نص | ٢٧ | 27 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1506، 34×34 | 50% |
| 115 | نص | النَّمۡلِ | An-Naml |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1490، 101×25 |  |
| 116 | نص | مكية · آياتها ٩٣ آية · صفحة ٣٧٧ | Meccan · 93 ayahs · page 377 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1515، 101×40 |  |
| 117 | زر | ٢٨ القَصَصِ مكية · آياتها ٨٨ آية · صفحة ٣٨٥ | 28 Al-Qasas Meccan · 88 ayahs · page 385 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1479، 166×88 | 14px |
| 118 | نص | ٢٨ | 28 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1506، 34×34 | 50% |
| 119 | نص | القَصَصِ | Al-Qasas |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1490، 101×25 |  |
| 120 | نص | مكية · آياتها ٨٨ آية · صفحة ٣٨٥ | Meccan · 88 ayahs · page 385 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1515، 101×40 |  |
| 121 | زر | ٢٩ العَنكَبُوتِ مكية · آياتها ٦٩ آية · صفحة ٣٩٦ | 29 Al-Ankaboot Meccan · 69 ayahs · page 396 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1575، 166×88 | 14px |
| 122 | نص | ٢٩ | 29 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1602، 34×34 | 50% |
| 123 | نص | العَنكَبُوتِ | Al-Ankaboot |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1586، 101×25 |  |
| 124 | نص | مكية · آياتها ٦٩ آية · صفحة ٣٩٦ | Meccan · 69 ayahs · page 396 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1611، 101×40 |  |
| 125 | زر | ٣٠ الرُّومِ مكية · آياتها ٦٠ آية · صفحة ٤٠٤ | 30 Ar-Room Meccan · 60 ayahs · page 404 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1575، 166×88 | 14px |
| 126 | نص | ٣٠ | 30 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1602، 34×34 | 50% |
| 127 | نص | الرُّومِ | Ar-Room |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1586، 101×25 |  |
| 128 | نص | مكية · آياتها ٦٠ آية · صفحة ٤٠٤ | Meccan · 60 ayahs · page 404 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1611، 101×40 |  |
| 129 | زر | ٣١ لُقۡمَانَ مكية · آياتها ٣٤ آية · صفحة ٤١١ | 31 Luqman Meccan · 34 ayahs · page 411 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1671، 166×88 | 14px |
| 130 | نص | ٣١ | 31 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1698، 34×34 | 50% |
| 131 | نص | لُقۡمَانَ | Luqman |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1682، 101×25 |  |
| 132 | نص | مكية · آياتها ٣٤ آية · صفحة ٤١١ | Meccan · 34 ayahs · page 411 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1707، 101×40 |  |
| 133 | زر | ٣٢ السَّجۡدَةِ مكية · آياتها ٣٠ آية · صفحة ٤١٥ | 32 As-Sajda Meccan · 30 ayahs · page 415 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1671، 166×88 | 14px |
| 134 | نص | ٣٢ | 32 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1698، 34×34 | 50% |
| 135 | نص | السَّجۡدَةِ | As-Sajda |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1682، 101×25 |  |
| 136 | نص | مكية · آياتها ٣٠ آية · صفحة ٤١٥ | Meccan · 30 ayahs · page 415 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1707، 101×40 |  |
| 137 | زر | ٣٣ الأَحۡزَابِ مدنية · آياتها ٧٣ آية · صفحة ٤١٨ | 33 Al-Ahzaab Medinan · 73 ayahs · page 418 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1767، 166×88 | 14px |
| 138 | نص | ٣٣ | 33 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1794، 34×34 | 50% |
| 139 | نص | الأَحۡزَابِ | Al-Ahzaab |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1778، 101×25 |  |
| 140 | نص | مدنية · آياتها ٧٣ آية · صفحة ٤١٨ | Medinan · 73 ayahs · page 418 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1803، 101×40 |  |
| 141 | زر | ٣٤ سَبَإٍ مكية · آياتها ٥٤ آية · صفحة ٤٢٨ | 34 Saba Meccan · 54 ayahs · page 428 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1767، 166×88 | 14px |
| 142 | نص | ٣٤ | 34 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1794، 34×34 | 50% |
| 143 | نص | سَبَإٍ | Saba |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1778، 101×25 |  |
| 144 | نص | مكية · آياتها ٥٤ آية · صفحة ٤٢٨ | Meccan · 54 ayahs · page 428 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1803، 101×40 |  |
| 145 | زر | ٣٥ فَاطِرٍ مكية · آياتها ٤٥ آية · صفحة ٤٣٤ | 35 Faatir Meccan · 45 ayahs · page 434 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1863، 166×88 | 14px |
| 146 | نص | ٣٥ | 35 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1890، 34×34 | 50% |
| 147 | نص | فَاطِرٍ | Faatir |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1874، 101×25 |  |
| 148 | نص | مكية · آياتها ٤٥ آية · صفحة ٤٣٤ | Meccan · 45 ayahs · page 434 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1900، 101×40 |  |
| 149 | زر | ٣٦ يسٓ مكية · آياتها ٨٣ آية · صفحة ٤٤٠ | 36 Yaseen Meccan · 83 ayahs · page 440 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1863، 166×88 | 14px |
| 150 | نص | ٣٦ | 36 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1890، 34×34 | 50% |
| 151 | نص | يسٓ | Yaseen |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1874، 101×25 |  |
| 152 | نص | مكية · آياتها ٨٣ آية · صفحة ٤٤٠ | Meccan · 83 ayahs · page 440 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1900، 101×40 |  |
| 153 | زر | ٣٧ الصَّافَّاتِ مكية · آياتها ١٨٢ آية · صفحة ٤٤٦ | 37 As-Saaffaat Meccan · 182 ayahs · page 446 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1959، 166×88 | 14px |
| 154 | نص | ٣٧ | 37 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1986، 34×34 | 50% |
| 155 | نص | الصَّافَّاتِ | As-Saaffaat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1970، 101×25 |  |
| 156 | نص | مكية · آياتها ١٨٢ آية · صفحة ٤٤٦ | Meccan · 182 ayahs · page 446 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1996، 101×40 |  |
| 157 | زر | ٣٨ صٓ مكية · آياتها ٨٨ آية · صفحة ٤٥٣ | 38 Saad Meccan · 88 ayahs · page 453 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1959، 166×88 | 14px |
| 158 | نص | ٣٨ | 38 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1986، 34×34 | 50% |
| 159 | نص | صٓ | Saad |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1970، 101×25 |  |
| 160 | نص | مكية · آياتها ٨٨ آية · صفحة ٤٥٣ | Meccan · 88 ayahs · page 453 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1996، 101×40 |  |
| 161 | زر | ٣٩ الزُّمَرِ مكية · آياتها ٧٥ آية · صفحة ٤٥٨ | 39 Az-Zumar Meccan · 75 ayahs · page 458 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2055، 166×88 | 14px |
| 162 | نص | ٣٩ | 39 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2082، 34×34 | 50% |
| 163 | نص | الزُّمَرِ | Az-Zumar |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2066، 101×25 |  |
| 164 | نص | مكية · آياتها ٧٥ آية · صفحة ٤٥٨ | Meccan · 75 ayahs · page 458 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2092، 101×40 |  |
| 165 | زر | ٤٠ غَافِرٍ مكية · آياتها ٨٥ آية · صفحة ٤٦٧ | 40 Ghafir Meccan · 85 ayahs · page 467 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2055، 166×88 | 14px |
| 166 | نص | ٤٠ | 40 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2082، 34×34 | 50% |
| 167 | نص | غَافِرٍ | Ghafir |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2066، 101×25 |  |
| 168 | نص | مكية · آياتها ٨٥ آية · صفحة ٤٦٧ | Meccan · 85 ayahs · page 467 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2092، 101×40 |  |
| 169 | زر | ٤١ فُصِّلَتۡ مكية · آياتها ٥٤ آية · صفحة ٤٧٧ | 41 Fussilat Meccan · 54 ayahs · page 477 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2151، 166×88 | 14px |
| 170 | نص | ٤١ | 41 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2178، 34×34 | 50% |
| 171 | نص | فُصِّلَتۡ | Fussilat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2162، 101×25 |  |
| 172 | نص | مكية · آياتها ٥٤ آية · صفحة ٤٧٧ | Meccan · 54 ayahs · page 477 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2188، 101×40 |  |
| 173 | زر | ٤٢ الشُّورَىٰ مكية · آياتها ٥٣ آية · صفحة ٤٨٣ | 42 Ash-Shura Meccan · 53 ayahs · page 483 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2151، 166×88 | 14px |
| 174 | نص | ٤٢ | 42 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2178، 34×34 | 50% |
| 175 | نص | الشُّورَىٰ | Ash-Shura |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2162، 101×25 |  |
| 176 | نص | مكية · آياتها ٥٣ آية · صفحة ٤٨٣ | Meccan · 53 ayahs · page 483 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2188، 101×40 |  |
| 177 | زر | ٤٣ الزُّخۡرُفِ مكية · آياتها ٨٩ آية · صفحة ٤٨٩ | 43 Az-Zukhruf Meccan · 89 ayahs · page 489 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2247، 166×88 | 14px |
| 178 | نص | ٤٣ | 43 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2274، 34×34 | 50% |
| 179 | نص | الزُّخۡرُفِ | Az-Zukhruf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2258، 101×25 |  |
| 180 | نص | مكية · آياتها ٨٩ آية · صفحة ٤٨٩ | Meccan · 89 ayahs · page 489 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2284، 101×40 |  |
| 181 | زر | ٤٤ الدُّخَانِ مكية · آياتها ٥٩ آية · صفحة ٤٩٦ | 44 Ad-Dukhaan Meccan · 59 ayahs · page 496 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2247، 166×88 | 14px |
| 182 | نص | ٤٤ | 44 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2274، 34×34 | 50% |
| 183 | نص | الدُّخَانِ | Ad-Dukhaan |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2258، 101×25 |  |
| 184 | نص | مكية · آياتها ٥٩ آية · صفحة ٤٩٦ | Meccan · 59 ayahs · page 496 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2284، 101×40 |  |
| 185 | زر | ٤٥ الجَاثِيَةِ مكية · آياتها ٣٧ آية · صفحة ٤٩٩ | 45 Al-Jaathiya Meccan · 37 ayahs · page 499 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2343، 166×88 | 14px |
| 186 | نص | ٤٥ | 45 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2370، 34×34 | 50% |
| 187 | نص | الجَاثِيَةِ | Al-Jaathiya |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2354، 101×25 |  |
| 188 | نص | مكية · آياتها ٣٧ آية · صفحة ٤٩٩ | Meccan · 37 ayahs · page 499 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2380، 101×40 |  |
| 189 | زر | ٤٦ الأَحۡقَافِ مكية · آياتها ٣٥ آية · صفحة ٥٠٢ | 46 Al-Ahqaf Meccan · 35 ayahs · page 502 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2343، 166×88 | 14px |
| 190 | نص | ٤٦ | 46 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2370، 34×34 | 50% |
| 191 | نص | الأَحۡقَافِ | Al-Ahqaf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2354، 101×25 |  |
| 192 | نص | مكية · آياتها ٣٥ آية · صفحة ٥٠٢ | Meccan · 35 ayahs · page 502 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2380، 101×40 |  |
| 193 | زر | ٤٧ مُحَمَّدٍ مدنية · آياتها ٣٨ آية · صفحة ٥٠٧ | 47 Muhammad Medinan · 38 ayahs · page 507 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2439، 166×88 | 14px |
| 194 | نص | ٤٧ | 47 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2466، 34×34 | 50% |
| 195 | نص | مُحَمَّدٍ | Muhammad |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2450، 101×25 |  |
| 196 | نص | مدنية · آياتها ٣٨ آية · صفحة ٥٠٧ | Medinan · 38 ayahs · page 507 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2476، 101×40 |  |
| 197 | زر | ٤٨ الفَتۡحِ مدنية · آياتها ٢٩ آية · صفحة ٥١١ | 48 Al-Fath Medinan · 29 ayahs · page 511 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2439، 166×88 | 14px |
| 198 | نص | ٤٨ | 48 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2466، 34×34 | 50% |
| 199 | نص | الفَتۡحِ | Al-Fath |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2450، 101×25 |  |
| 200 | نص | مدنية · آياتها ٢٩ آية · صفحة ٥١١ | Medinan · 29 ayahs · page 511 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2476، 101×40 |  |
| 201 | زر | ٤٩ الحُجُرَاتِ مدنية · آياتها ١٨ آية · صفحة ٥١٥ | 49 Al-Hujuraat Medinan · 18 ayahs · page 515 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2535، 166×88 | 14px |
| 202 | نص | ٤٩ | 49 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2562، 34×34 | 50% |
| 203 | نص | الحُجُرَاتِ | Al-Hujuraat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2546، 101×25 |  |
| 204 | نص | مدنية · آياتها ١٨ آية · صفحة ٥١٥ | Medinan · 18 ayahs · page 515 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2572، 101×40 |  |
| 205 | زر | ٥٠ قٓ مكية · آياتها ٤٥ آية · صفحة ٥١٨ | 50 Qaaf Meccan · 45 ayahs · page 518 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2535، 166×88 | 14px |
| 206 | نص | ٥٠ | 50 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2562، 34×34 | 50% |
| 207 | نص | قٓ | Qaaf |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2546، 101×25 |  |
| 208 | نص | مكية · آياتها ٤٥ آية · صفحة ٥١٨ | Meccan · 45 ayahs · page 518 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2572، 101×40 |  |
| 209 | زر | ٥١ الذَّارِيَاتِ مكية · آياتها ٦٠ آية · صفحة ٥٢٠ | 51 Adh-Dhaariyat Meccan · 60 ayahs · page 520 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2631، 166×88 | 14px |
| 210 | نص | ٥١ | 51 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2658، 34×34 | 50% |
| 211 | نص | الذَّارِيَاتِ | Adh-Dhaariyat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2642، 101×25 |  |
| 212 | نص | مكية · آياتها ٦٠ آية · صفحة ٥٢٠ | Meccan · 60 ayahs · page 520 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2668، 101×40 |  |
| 213 | زر | ٥٢ الطُّورِ مكية · آياتها ٤٩ آية · صفحة ٥٢٣ | 52 At-Tur Meccan · 49 ayahs · page 523 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2631، 166×88 | 14px |
| 214 | نص | ٥٢ | 52 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2658، 34×34 | 50% |
| 215 | نص | الطُّورِ | At-Tur |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2642، 101×25 |  |
| 216 | نص | مكية · آياتها ٤٩ آية · صفحة ٥٢٣ | Meccan · 49 ayahs · page 523 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2668، 101×40 |  |
| 217 | زر | ٥٣ النَّجۡمِ مكية · آياتها ٦٢ آية · صفحة ٥٢٦ | 53 An-Najm Meccan · 62 ayahs · page 526 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2727، 166×88 | 14px |
| 218 | نص | ٥٣ | 53 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2754، 34×34 | 50% |
| 219 | نص | النَّجۡمِ | An-Najm |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2738، 101×25 |  |
| 220 | نص | مكية · آياتها ٦٢ آية · صفحة ٥٢٦ | Meccan · 62 ayahs · page 526 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2764، 101×40 |  |
| 221 | زر | ٥٤ القَمَرِ مكية · آياتها ٥٥ آية · صفحة ٥٢٨ | 54 Al-Qamar Meccan · 55 ayahs · page 528 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2727، 166×88 | 14px |
| 222 | نص | ٥٤ | 54 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2754، 34×34 | 50% |
| 223 | نص | القَمَرِ | Al-Qamar |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2738، 101×25 |  |
| 224 | نص | مكية · آياتها ٥٥ آية · صفحة ٥٢٨ | Meccan · 55 ayahs · page 528 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2764، 101×40 |  |
| 225 | زر | ٥٥ الرَّحۡمَٰن مدنية · آياتها ٧٨ آية · صفحة ٥٣١ | 55 Ar-Rahmaan Medinan · 78 ayahs · page 531 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2823، 166×88 | 14px |
| 226 | نص | ٥٥ | 55 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2850، 34×34 | 50% |
| 227 | نص | الرَّحۡمَٰن | Ar-Rahmaan |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2834، 101×25 |  |
| 228 | نص | مدنية · آياتها ٧٨ آية · صفحة ٥٣١ | Medinan · 78 ayahs · page 531 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2860، 101×40 |  |
| 229 | زر | ٥٦ الوَاقِعَةِ مكية · آياتها ٩٦ آية · صفحة ٥٣٤ | 56 Al-Waaqia Meccan · 96 ayahs · page 534 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2823، 166×88 | 14px |
| 230 | نص | ٥٦ | 56 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2850، 34×34 | 50% |
| 231 | نص | الوَاقِعَةِ | Al-Waaqia |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2834، 101×25 |  |
| 232 | نص | مكية · آياتها ٩٦ آية · صفحة ٥٣٤ | Meccan · 96 ayahs · page 534 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2860، 101×40 |  |
| 233 | زر | ٥٧ الحَدِيدِ مدنية · آياتها ٢٩ آية · صفحة ٥٣٧ | 57 Al-Hadid Medinan · 29 ayahs · page 537 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 2919، 166×88 | 14px |
| 234 | نص | ٥٧ | 57 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 2946، 34×34 | 50% |
| 235 | نص | الحَدِيدِ | Al-Hadid |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 2930، 101×25 |  |
| 236 | نص | مدنية · آياتها ٢٩ آية · صفحة ٥٣٧ | Medinan · 29 ayahs · page 537 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 2956، 101×40 |  |
| 237 | زر | ٥٨ المُجَادلَةِ مدنية · آياتها ٢٢ آية · صفحة ٥٤٢ | 58 Al-Mujaadila Medinan · 22 ayahs · page 542 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 2919، 166×88 | 14px |
| 238 | نص | ٥٨ | 58 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 2946، 34×34 | 50% |
| 239 | نص | المُجَادلَةِ | Al-Mujaadila |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 2930، 101×25 |  |
| 240 | نص | مدنية · آياتها ٢٢ آية · صفحة ٥٤٢ | Medinan · 22 ayahs · page 542 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 2956، 101×40 |  |
| 241 | زر | ٥٩ الحَشۡرِ مدنية · آياتها ٢٤ آية · صفحة ٥٤٥ | 59 Al-Hashr Medinan · 24 ayahs · page 545 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3015، 166×88 | 14px |
| 242 | نص | ٥٩ | 59 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3042، 34×34 | 50% |
| 243 | نص | الحَشۡرِ | Al-Hashr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3026، 101×25 |  |
| 244 | نص | مدنية · آياتها ٢٤ آية · صفحة ٥٤٥ | Medinan · 24 ayahs · page 545 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3052، 101×40 |  |
| 245 | زر | ٦٠ المُمۡتَحنَةِ مدنية · آياتها ١٣ آية · صفحة ٥٤٩ | 60 Al-Mumtahana Medinan · 13 ayahs · page 549 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3015، 166×88 | 14px |
| 246 | نص | ٦٠ | 60 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3042، 34×34 | 50% |
| 247 | نص | المُمۡتَحنَةِ | Al-Mumtahana |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3026، 101×25 |  |
| 248 | نص | مدنية · آياتها ١٣ آية · صفحة ٥٤٩ | Medinan · 13 ayahs · page 549 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3052، 101×40 |  |
| 249 | زر | ٦١ الصَّفِّ مدنية · آياتها ١٤ آية · صفحة ٥٥١ | 61 As-Saff Medinan · 14 ayahs · page 551 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3111، 166×88 | 14px |
| 250 | نص | ٦١ | 61 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3138، 34×34 | 50% |
| 251 | نص | الصَّفِّ | As-Saff |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3122، 101×25 |  |
| 252 | نص | مدنية · آياتها ١٤ آية · صفحة ٥٥١ | Medinan · 14 ayahs · page 551 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3148، 101×40 |  |
| 253 | زر | ٦٢ الجُمُعَةِ مدنية · آياتها ١١ آية · صفحة ٥٥٣ | 62 Al-Jumu'a Medinan · 11 ayahs · page 553 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3111، 166×88 | 14px |
| 254 | نص | ٦٢ | 62 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3138، 34×34 | 50% |
| 255 | نص | الجُمُعَةِ | Al-Jumu'a |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3122، 101×25 |  |
| 256 | نص | مدنية · آياتها ١١ آية · صفحة ٥٥٣ | Medinan · 11 ayahs · page 553 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3148، 101×40 |  |
| 257 | زر | ٦٣ المُنَافِقُونَ مدنية · آياتها ١١ آية · صفحة ٥٥٤ | 63 Al-Munaafiqoon Medinan · 11 ayahs · page 554 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3207، 166×88 | 14px |
| 258 | نص | ٦٣ | 63 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3234، 34×34 | 50% |
| 259 | نص | المُنَافِقُونَ | Al-Munaafiqoon |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3218، 101×25 |  |
| 260 | نص | مدنية · آياتها ١١ آية · صفحة ٥٥٤ | Medinan · 11 ayahs · page 554 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3244، 101×40 |  |
| 261 | زر | ٦٤ التَّغَابُنِ مدنية · آياتها ١٨ آية · صفحة ٥٥٦ | 64 At-Taghaabun Medinan · 18 ayahs · page 556 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3207، 166×88 | 14px |
| 262 | نص | ٦٤ | 64 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3234، 34×34 | 50% |
| 263 | نص | التَّغَابُنِ | At-Taghaabun |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3218، 101×25 |  |
| 264 | نص | مدنية · آياتها ١٨ آية · صفحة ٥٥٦ | Medinan · 18 ayahs · page 556 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3244، 101×40 |  |
| 265 | زر | ٦٥ الطَّلَاقِ مدنية · آياتها ١٢ آية · صفحة ٥٥٨ | 65 At-Talaaq Medinan · 12 ayahs · page 558 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3303، 166×88 | 14px |
| 266 | نص | ٦٥ | 65 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3330، 34×34 | 50% |
| 267 | نص | الطَّلَاقِ | At-Talaaq |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3314، 101×25 |  |
| 268 | نص | مدنية · آياتها ١٢ آية · صفحة ٥٥٨ | Medinan · 12 ayahs · page 558 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3340، 101×40 |  |
| 269 | زر | ٦٦ التَّحۡرِيمِ مدنية · آياتها ١٢ آية · صفحة ٥٦٠ | 66 At-Tahrim Medinan · 12 ayahs · page 560 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3303، 166×88 | 14px |
| 270 | نص | ٦٦ | 66 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3330، 34×34 | 50% |
| 271 | نص | التَّحۡرِيمِ | At-Tahrim |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3314، 101×25 |  |
| 272 | نص | مدنية · آياتها ١٢ آية · صفحة ٥٦٠ | Medinan · 12 ayahs · page 560 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3340، 101×40 |  |
| 273 | زر | ٦٧ المُلۡكِ مكية · آياتها ٣٠ آية · صفحة ٥٦٢ | 67 Al-Mulk Meccan · 30 ayahs · page 562 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3399، 166×88 | 14px |
| 274 | نص | ٦٧ | 67 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3426، 34×34 | 50% |
| 275 | نص | المُلۡكِ | Al-Mulk |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3410، 101×25 |  |
| 276 | نص | مكية · آياتها ٣٠ آية · صفحة ٥٦٢ | Meccan · 30 ayahs · page 562 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3436، 101×40 |  |
| 277 | زر | ٦٨ القَلَمِ مكية · آياتها ٥٢ آية · صفحة ٥٦٤ | 68 Al-Qalam Meccan · 52 ayahs · page 564 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3399، 166×88 | 14px |
| 278 | نص | ٦٨ | 68 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3426، 34×34 | 50% |
| 279 | نص | القَلَمِ | Al-Qalam |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3410، 101×25 |  |
| 280 | نص | مكية · آياتها ٥٢ آية · صفحة ٥٦٤ | Meccan · 52 ayahs · page 564 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3436، 101×40 |  |
| 281 | زر | ٦٩ الحَاقَّةِ مكية · آياتها ٥٢ آية · صفحة ٥٦٦ | 69 Al-Haaqqa Meccan · 52 ayahs · page 566 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3496، 166×88 | 14px |
| 282 | نص | ٦٩ | 69 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3523، 34×34 | 50% |
| 283 | نص | الحَاقَّةِ | Al-Haaqqa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3507، 101×25 |  |
| 284 | نص | مكية · آياتها ٥٢ آية · صفحة ٥٦٦ | Meccan · 52 ayahs · page 566 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3532، 101×40 |  |
| 285 | زر | ٧٠ المَعَارِجِ مكية · آياتها ٤٤ آية · صفحة ٥٦٨ | 70 Al-Ma'aarij Meccan · 44 ayahs · page 568 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3496، 166×88 | 14px |
| 286 | نص | ٧٠ | 70 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3523، 34×34 | 50% |
| 287 | نص | المَعَارِجِ | Al-Ma'aarij |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3507، 101×25 |  |
| 288 | نص | مكية · آياتها ٤٤ آية · صفحة ٥٦٨ | Meccan · 44 ayahs · page 568 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3532، 101×40 |  |
| 289 | زر | ٧١ نُوحٍ مكية · آياتها ٢٨ آية · صفحة ٥٧٠ | 71 Nooh Meccan · 28 ayahs · page 570 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3592، 166×88 | 14px |
| 290 | نص | ٧١ | 71 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3619، 34×34 | 50% |
| 291 | نص | نُوحٍ | Nooh |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3603، 101×25 |  |
| 292 | نص | مكية · آياتها ٢٨ آية · صفحة ٥٧٠ | Meccan · 28 ayahs · page 570 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3628، 101×40 |  |
| 293 | زر | ٧٢ الجِنِّ مكية · آياتها ٢٨ آية · صفحة ٥٧٢ | 72 Al-Jinn Meccan · 28 ayahs · page 572 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3592، 166×88 | 14px |
| 294 | نص | ٧٢ | 72 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3619، 34×34 | 50% |
| 295 | نص | الجِنِّ | Al-Jinn |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3603، 101×25 |  |
| 296 | نص | مكية · آياتها ٢٨ آية · صفحة ٥٧٢ | Meccan · 28 ayahs · page 572 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3628، 101×40 |  |
| 297 | زر | ٧٣ المُزَّمِّلِ مكية · آياتها ٢٠ آية · صفحة ٥٧٤ | 73 Al-Muzzammil Meccan · 20 ayahs · page 574 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3688، 166×88 | 14px |
| 298 | نص | ٧٣ | 73 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3715، 34×34 | 50% |
| 299 | نص | المُزَّمِّلِ | Al-Muzzammil |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3699، 101×25 |  |
| 300 | نص | مكية · آياتها ٢٠ آية · صفحة ٥٧٤ | Meccan · 20 ayahs · page 574 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3724، 101×40 |  |
| 301 | زر | ٧٤ المُدَّثِّرِ مكية · آياتها ٥٦ آية · صفحة ٥٧٥ | 74 Al-Muddaththir Meccan · 56 ayahs · page 575 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3688، 166×88 | 14px |
| 302 | نص | ٧٤ | 74 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3715، 34×34 | 50% |
| 303 | نص | المُدَّثِّرِ | Al-Muddaththir |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3699، 101×25 |  |
| 304 | نص | مكية · آياتها ٥٦ آية · صفحة ٥٧٥ | Meccan · 56 ayahs · page 575 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3724، 101×40 |  |
| 305 | زر | ٧٥ القِيَامَةِ مكية · آياتها ٤٠ آية · صفحة ٥٧٧ | 75 Al-Qiyaama Meccan · 40 ayahs · page 577 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3784، 166×88 | 14px |
| 306 | نص | ٧٥ | 75 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3811، 34×34 | 50% |
| 307 | نص | القِيَامَةِ | Al-Qiyaama |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3795، 101×25 |  |
| 308 | نص | مكية · آياتها ٤٠ آية · صفحة ٥٧٧ | Meccan · 40 ayahs · page 577 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3820، 101×40 |  |
| 309 | زر | ٧٦ الإِنسَانِ مدنية · آياتها ٣١ آية · صفحة ٥٧٨ | 76 Al-Insaan Medinan · 31 ayahs · page 578 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3784، 166×88 | 14px |
| 310 | نص | ٧٦ | 76 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3811، 34×34 | 50% |
| 311 | نص | الإِنسَانِ | Al-Insaan |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3795، 101×25 |  |
| 312 | نص | مدنية · آياتها ٣١ آية · صفحة ٥٧٨ | Medinan · 31 ayahs · page 578 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3820، 101×40 |  |
| 313 | زر | ٧٧ المُرۡسَلَاتِ مكية · آياتها ٥٠ آية · صفحة ٥٨٠ | 77 Al-Mursalaat Meccan · 50 ayahs · page 580 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3880، 166×88 | 14px |
| 314 | نص | ٧٧ | 77 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 3907، 34×34 | 50% |
| 315 | نص | المُرۡسَلَاتِ | Al-Mursalaat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3891، 101×25 |  |
| 316 | نص | مكية · آياتها ٥٠ آية · صفحة ٥٨٠ | Meccan · 50 ayahs · page 580 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 3916، 101×40 |  |
| 317 | زر | ٧٨ النَّبَإِ مكية · آياتها ٤٠ آية · صفحة ٥٨٢ | 78 An-Naba Meccan · 40 ayahs · page 582 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3880، 166×88 | 14px |
| 318 | نص | ٧٨ | 78 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 3907، 34×34 | 50% |
| 319 | نص | النَّبَإِ | An-Naba |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3891، 101×25 |  |
| 320 | نص | مكية · آياتها ٤٠ آية · صفحة ٥٨٢ | Meccan · 40 ayahs · page 582 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 3916، 101×40 |  |
| 321 | زر | ٧٩ النَّازِعَاتِ مكية · آياتها ٤٦ آية · صفحة ٥٨٣ | 79 An-Naazi'aat Meccan · 46 ayahs · page 583 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 3976، 166×88 | 14px |
| 322 | نص | ٧٩ | 79 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4003، 34×34 | 50% |
| 323 | نص | النَّازِعَاتِ | An-Naazi'aat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 3987، 101×25 |  |
| 324 | نص | مكية · آياتها ٤٦ آية · صفحة ٥٨٣ | Meccan · 46 ayahs · page 583 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4013، 101×40 |  |
| 325 | زر | ٨٠ عَبَسَ مكية · آياتها ٤٢ آية · صفحة ٥٨٥ | 80 Abasa Meccan · 42 ayahs · page 585 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 3976، 166×88 | 14px |
| 326 | نص | ٨٠ | 80 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4003، 34×34 | 50% |
| 327 | نص | عَبَسَ | Abasa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 3987، 101×25 |  |
| 328 | نص | مكية · آياتها ٤٢ آية · صفحة ٥٨٥ | Meccan · 42 ayahs · page 585 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4013، 101×40 |  |
| 329 | زر | ٨١ التَّكۡوِيرِ مكية · آياتها ٢٩ آية · صفحة ٥٨٦ | 81 At-Takwir Meccan · 29 ayahs · page 586 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4072، 166×88 | 14px |
| 330 | نص | ٨١ | 81 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4099، 34×34 | 50% |
| 331 | نص | التَّكۡوِيرِ | At-Takwir |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4083، 101×25 |  |
| 332 | نص | مكية · آياتها ٢٩ آية · صفحة ٥٨٦ | Meccan · 29 ayahs · page 586 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4109، 101×40 |  |
| 333 | زر | ٨٢ الانفِطَارِ مكية · آياتها ١٩ آية · صفحة ٥٨٧ | 82 Al-Infitaar Meccan · 19 ayahs · page 587 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4072، 166×88 | 14px |
| 334 | نص | ٨٢ | 82 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4099، 34×34 | 50% |
| 335 | نص | الانفِطَارِ | Al-Infitaar |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4083، 101×25 |  |
| 336 | نص | مكية · آياتها ١٩ آية · صفحة ٥٨٧ | Meccan · 19 ayahs · page 587 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4109، 101×40 |  |
| 337 | زر | ٨٣ المُطَفِّفِينَ مكية · آياتها ٣٦ آية · صفحة ٥٨٧ | 83 Al-Mutaffifin Meccan · 36 ayahs · page 587 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4168، 166×88 | 14px |
| 338 | نص | ٨٣ | 83 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4195، 34×34 | 50% |
| 339 | نص | المُطَفِّفِينَ | Al-Mutaffifin |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4179، 101×25 |  |
| 340 | نص | مكية · آياتها ٣٦ آية · صفحة ٥٨٧ | Meccan · 36 ayahs · page 587 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4205، 101×40 |  |
| 341 | زر | ٨٤ الانشِقَاقِ مكية · آياتها ٢٥ آية · صفحة ٥٨٩ | 84 Al-Inshiqaaq Meccan · 25 ayahs · page 589 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4168، 166×88 | 14px |
| 342 | نص | ٨٤ | 84 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4195، 34×34 | 50% |
| 343 | نص | الانشِقَاقِ | Al-Inshiqaaq |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4179، 101×25 |  |
| 344 | نص | مكية · آياتها ٢٥ آية · صفحة ٥٨٩ | Meccan · 25 ayahs · page 589 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4205، 101×40 |  |
| 345 | زر | ٨٥ البُرُوجِ مكية · آياتها ٢٢ آية · صفحة ٥٩٠ | 85 Al-Burooj Meccan · 22 ayahs · page 590 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4264، 166×88 | 14px |
| 346 | نص | ٨٥ | 85 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4291، 34×34 | 50% |
| 347 | نص | البُرُوجِ | Al-Burooj |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4275، 101×25 |  |
| 348 | نص | مكية · آياتها ٢٢ آية · صفحة ٥٩٠ | Meccan · 22 ayahs · page 590 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4301، 101×40 |  |
| 349 | زر | ٨٦ الطَّارِقِ مكية · آياتها ١٧ آية · صفحة ٥٩١ | 86 At-Taariq Meccan · 17 ayahs · page 591 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4264، 166×88 | 14px |
| 350 | نص | ٨٦ | 86 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4291، 34×34 | 50% |
| 351 | نص | الطَّارِقِ | At-Taariq |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4275، 101×25 |  |
| 352 | نص | مكية · آياتها ١٧ آية · صفحة ٥٩١ | Meccan · 17 ayahs · page 591 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4301، 101×40 |  |
| 353 | زر | ٨٧ الأَعۡلَىٰ مكية · آياتها ١٩ آية · صفحة ٥٩١ | 87 Al-A'laa Meccan · 19 ayahs · page 591 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4360، 166×88 | 14px |
| 354 | نص | ٨٧ | 87 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4387، 34×34 | 50% |
| 355 | نص | الأَعۡلَىٰ | Al-A'laa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4371، 101×25 |  |
| 356 | نص | مكية · آياتها ١٩ آية · صفحة ٥٩١ | Meccan · 19 ayahs · page 591 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4397، 101×40 |  |
| 357 | زر | ٨٨ الغَاشِيَةِ مكية · آياتها ٢٦ آية · صفحة ٥٩٢ | 88 Al-Ghaashiya Meccan · 26 ayahs · page 592 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4360، 166×88 | 14px |
| 358 | نص | ٨٨ | 88 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4387، 34×34 | 50% |
| 359 | نص | الغَاشِيَةِ | Al-Ghaashiya |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4371، 101×25 |  |
| 360 | نص | مكية · آياتها ٢٦ آية · صفحة ٥٩٢ | Meccan · 26 ayahs · page 592 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4397، 101×40 |  |
| 361 | زر | ٨٩ الفَجۡرِ مكية · آياتها ٣٠ آية · صفحة ٥٩٣ | 89 Al-Fajr Meccan · 30 ayahs · page 593 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4456، 166×88 | 14px |
| 362 | نص | ٨٩ | 89 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4483، 34×34 | 50% |
| 363 | نص | الفَجۡرِ | Al-Fajr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4467، 101×25 |  |
| 364 | نص | مكية · آياتها ٣٠ آية · صفحة ٥٩٣ | Meccan · 30 ayahs · page 593 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4493، 101×40 |  |
| 365 | زر | ٩٠ البَلَدِ مكية · آياتها ٢٠ آية · صفحة ٥٩٤ | 90 Al-Balad Meccan · 20 ayahs · page 594 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4456، 166×88 | 14px |
| 366 | نص | ٩٠ | 90 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4483، 34×34 | 50% |
| 367 | نص | البَلَدِ | Al-Balad |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4467، 101×25 |  |
| 368 | نص | مكية · آياتها ٢٠ آية · صفحة ٥٩٤ | Meccan · 20 ayahs · page 594 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4493، 101×40 |  |
| 369 | زر | ٩١ الشَّمۡسِ مكية · آياتها ١٥ آية · صفحة ٥٩٥ | 91 Ash-Shams Meccan · 15 ayahs · page 595 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4552، 166×88 | 14px |
| 370 | نص | ٩١ | 91 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4579، 34×34 | 50% |
| 371 | نص | الشَّمۡسِ | Ash-Shams |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4563، 101×25 |  |
| 372 | نص | مكية · آياتها ١٥ آية · صفحة ٥٩٥ | Meccan · 15 ayahs · page 595 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4589، 101×40 |  |
| 373 | زر | ٩٢ اللَّيۡلِ مكية · آياتها ٢١ آية · صفحة ٥٩٥ | 92 Al-Lail Meccan · 21 ayahs · page 595 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4552، 166×88 | 14px |
| 374 | نص | ٩٢ | 92 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4579، 34×34 | 50% |
| 375 | نص | اللَّيۡلِ | Al-Lail |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4563، 101×25 |  |
| 376 | نص | مكية · آياتها ٢١ آية · صفحة ٥٩٥ | Meccan · 21 ayahs · page 595 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4589، 101×40 |  |
| 377 | زر | ٩٣ الضُّحَىٰ مكية · آياتها ١١ آية · صفحة ٥٩٦ | 93 Ad-Dhuhaa Meccan · 11 ayahs · page 596 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4648، 166×88 | 14px |
| 378 | نص | ٩٣ | 93 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4675، 34×34 | 50% |
| 379 | نص | الضُّحَىٰ | Ad-Dhuhaa |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4659، 101×25 |  |
| 380 | نص | مكية · آياتها ١١ آية · صفحة ٥٩٦ | Meccan · 11 ayahs · page 596 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4685، 101×40 |  |
| 381 | زر | ٩٤ الشَّرۡحِ مكية · آياتها ٨ آيات · صفحة ٥٩٦ | 94 Ash-Sharh Meccan · 8 ayahs · page 596 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4648، 166×88 | 14px |
| 382 | نص | ٩٤ | 94 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4675، 34×34 | 50% |
| 383 | نص | الشَّرۡحِ | Ash-Sharh |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4659، 101×25 |  |
| 384 | نص | مكية · آياتها ٨ آيات · صفحة ٥٩٦ | Meccan · 8 ayahs · page 596 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4685، 101×40 |  |
| 385 | زر | ٩٥ التِّينِ مكية · آياتها ٨ آيات · صفحة ٥٩٧ | 95 At-Tin Meccan · 8 ayahs · page 597 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4744، 166×88 | 14px |
| 386 | نص | ٩٥ | 95 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4771، 34×34 | 50% |
| 387 | نص | التِّينِ | At-Tin |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4755، 101×25 |  |
| 388 | نص | مكية · آياتها ٨ آيات · صفحة ٥٩٧ | Meccan · 8 ayahs · page 597 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4781، 101×40 |  |
| 389 | زر | ٩٦ العَلَقِ مكية · آياتها ١٩ آية · صفحة ٥٩٧ | 96 Al-Alaq Meccan · 19 ayahs · page 597 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4744، 166×88 | 14px |
| 390 | نص | ٩٦ | 96 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4771، 34×34 | 50% |
| 391 | نص | العَلَقِ | Al-Alaq |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4755، 101×25 |  |
| 392 | نص | مكية · آياتها ١٩ آية · صفحة ٥٩٧ | Meccan · 19 ayahs · page 597 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4781، 101×40 |  |
| 393 | زر | ٩٧ القَدۡرِ مكية · آياتها ٥ آيات · صفحة ٥٩٨ | 97 Al-Qadr Meccan · 5 ayahs · page 598 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4840، 166×88 | 14px |
| 394 | نص | ٩٧ | 97 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4867، 34×34 | 50% |
| 395 | نص | القَدۡرِ | Al-Qadr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4851، 101×25 |  |
| 396 | نص | مكية · آياتها ٥ آيات · صفحة ٥٩٨ | Meccan · 5 ayahs · page 598 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4877، 101×40 |  |
| 397 | زر | ٩٨ البَيِّنَةِ مدنية · آياتها ٨ آيات · صفحة ٥٩٨ | 98 Al-Bayyina Medinan · 8 ayahs · page 598 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4840، 166×88 | 14px |
| 398 | نص | ٩٨ | 98 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4867، 34×34 | 50% |
| 399 | نص | البَيِّنَةِ | Al-Bayyina |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4851، 101×25 |  |
| 400 | نص | مدنية · آياتها ٨ آيات · صفحة ٥٩٨ | Medinan · 8 ayahs · page 598 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4877، 101×40 |  |
| 401 | زر | ٩٩ الزَّلۡزَلَةِ مدنية · آياتها ٨ آيات · صفحة ٥٩٩ | 99 Az-Zalzala Medinan · 8 ayahs · page 599 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 4936، 166×88 | 14px |
| 402 | نص | ٩٩ | 99 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 4963، 34×34 | 50% |
| 403 | نص | الزَّلۡزَلَةِ | Az-Zalzala |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 4947، 101×25 |  |
| 404 | نص | مدنية · آياتها ٨ آيات · صفحة ٥٩٩ | Medinan · 8 ayahs · page 599 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 4973، 101×40 |  |
| 405 | زر | ١٠٠ العَادِيَاتِ مكية · آياتها ١١ آية · صفحة ٥٩٩ | 100 Al-Aadiyaat Meccan · 11 ayahs · page 599 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 4936، 166×88 | 14px |
| 406 | نص | ١٠٠ | 100 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 4963، 34×34 | 50% |
| 407 | نص | العَادِيَاتِ | Al-Aadiyaat |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 4947، 101×25 |  |
| 408 | نص | مكية · آياتها ١١ آية · صفحة ٥٩٩ | Meccan · 11 ayahs · page 599 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 4973، 101×40 |  |
| 409 | زر | ١٠١ القَارِعَةِ مكية · آياتها ١١ آية · صفحة ٦٠٠ | 101 Al-Qaari'a Meccan · 11 ayahs · page 600 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5032، 166×88 | 14px |
| 410 | نص | ١٠١ | 101 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5059، 34×34 | 50% |
| 411 | نص | القَارِعَةِ | Al-Qaari'a |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5043، 101×25 |  |
| 412 | نص | مكية · آياتها ١١ آية · صفحة ٦٠٠ | Meccan · 11 ayahs · page 600 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5069، 101×40 |  |
| 413 | زر | ١٠٢ التَّكَاثُرِ مكية · آياتها ٨ آيات · صفحة ٦٠٠ | 102 At-Takaathur Meccan · 8 ayahs · page 600 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5032، 166×88 | 14px |
| 414 | نص | ١٠٢ | 102 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5059، 34×34 | 50% |
| 415 | نص | التَّكَاثُرِ | At-Takaathur |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5043، 101×25 |  |
| 416 | نص | مكية · آياتها ٨ آيات · صفحة ٦٠٠ | Meccan · 8 ayahs · page 600 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5069، 101×40 |  |
| 417 | زر | ١٠٣ العَصۡرِ مكية · آياتها ٣ آيات · صفحة ٦٠١ | 103 Al-Asr Meccan · 3 ayahs · page 601 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5128، 166×88 | 14px |
| 418 | نص | ١٠٣ | 103 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5155، 34×34 | 50% |
| 419 | نص | العَصۡرِ | Al-Asr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5139، 101×25 |  |
| 420 | نص | مكية · آياتها ٣ آيات · صفحة ٦٠١ | Meccan · 3 ayahs · page 601 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5165، 101×40 |  |
| 421 | زر | ١٠٤ الهُمَزَةِ مكية · آياتها ٩ آيات · صفحة ٦٠١ | 104 Al-Humaza Meccan · 9 ayahs · page 601 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5128، 166×88 | 14px |
| 422 | نص | ١٠٤ | 104 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5155، 34×34 | 50% |
| 423 | نص | الهُمَزَةِ | Al-Humaza |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5139، 101×25 |  |
| 424 | نص | مكية · آياتها ٩ آيات · صفحة ٦٠١ | Meccan · 9 ayahs · page 601 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5165، 101×40 |  |
| 425 | زر | ١٠٥ الفِيلِ مكية · آياتها ٥ آيات · صفحة ٦٠١ | 105 Al-Fil Meccan · 5 ayahs · page 601 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5224، 166×88 | 14px |
| 426 | نص | ١٠٥ | 105 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5251، 34×34 | 50% |
| 427 | نص | الفِيلِ | Al-Fil |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5235، 101×25 |  |
| 428 | نص | مكية · آياتها ٥ آيات · صفحة ٦٠١ | Meccan · 5 ayahs · page 601 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5261، 101×40 |  |
| 429 | زر | ١٠٦ قُرَيۡشٍ مكية · آياتها ٤ آيات · صفحة ٦٠٢ | 106 Quraish Meccan · 4 ayahs · page 602 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5224، 166×88 | 14px |
| 430 | نص | ١٠٦ | 106 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5251، 34×34 | 50% |
| 431 | نص | قُرَيۡشٍ | Quraish |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5235، 101×25 |  |
| 432 | نص | مكية · آياتها ٤ آيات · صفحة ٦٠٢ | Meccan · 4 ayahs · page 602 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5261، 101×40 |  |
| 433 | زر | ١٠٧ المَاعُونِ مكية · آياتها ٧ آيات · صفحة ٦٠٢ | 107 Al-Maa'un Meccan · 7 ayahs · page 602 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5320، 166×88 | 14px |
| 434 | نص | ١٠٧ | 107 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5347، 34×34 | 50% |
| 435 | نص | المَاعُونِ | Al-Maa'un |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5331، 101×25 |  |
| 436 | نص | مكية · آياتها ٧ آيات · صفحة ٦٠٢ | Meccan · 7 ayahs · page 602 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5357، 101×40 |  |
| 437 | زر | ١٠٨ الكَوۡثَرِ مكية · آياتها ٣ آيات · صفحة ٦٠٢ | 108 Al-Kawthar Meccan · 3 ayahs · page 602 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5320، 166×88 | 14px |
| 438 | نص | ١٠٨ | 108 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5347، 34×34 | 50% |
| 439 | نص | الكَوۡثَرِ | Al-Kawthar |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5331، 101×25 |  |
| 440 | نص | مكية · آياتها ٣ آيات · صفحة ٦٠٢ | Meccan · 3 ayahs · page 602 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5357، 101×40 |  |
| 441 | زر | ١٠٩ الكَافِرُونَ مكية · آياتها ٦ آيات · صفحة ٦٠٣ | 109 Al-Kaafiroon Meccan · 6 ayahs · page 603 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5416، 166×88 | 14px |
| 442 | نص | ١٠٩ | 109 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5443، 34×34 | 50% |
| 443 | نص | الكَافِرُونَ | Al-Kaafiroon |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5427، 101×25 |  |
| 444 | نص | مكية · آياتها ٦ آيات · صفحة ٦٠٣ | Meccan · 6 ayahs · page 603 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5453، 101×40 |  |
| 445 | زر | ١١٠ النَّصۡرِ مدنية · آياتها ٣ آيات · صفحة ٦٠٣ | 110 An-Nasr Medinan · 3 ayahs · page 603 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5416، 166×88 | 14px |
| 446 | نص | ١١٠ | 110 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5443، 34×34 | 50% |
| 447 | نص | النَّصۡرِ | An-Nasr |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5427، 101×25 |  |
| 448 | نص | مدنية · آياتها ٣ آيات · صفحة ٦٠٣ | Medinan · 3 ayahs · page 603 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5453، 101×40 |  |
| 449 | زر | ١١١ المَسَدِ مكية · آياتها ٥ آيات · صفحة ٦٠٣ | 111 Al-Masad Meccan · 5 ayahs · page 603 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5512، 166×88 | 14px |
| 450 | نص | ١١١ | 111 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5540، 34×34 | 50% |
| 451 | نص | المَسَدِ | Al-Masad |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5523، 101×25 |  |
| 452 | نص | مكية · آياتها ٥ آيات · صفحة ٦٠٣ | Meccan · 5 ayahs · page 603 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5549، 101×40 |  |
| 453 | زر | ١١٢ الإِخۡلَاصِ مكية · آياتها ٤ آيات · صفحة ٦٠٤ | 112 Al-Ikhlaas Meccan · 4 ayahs · page 604 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5512، 166×88 | 14px |
| 454 | نص | ١١٢ | 112 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5540، 34×34 | 50% |
| 455 | نص | الإِخۡلَاصِ | Al-Ikhlaas |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5523، 101×25 |  |
| 456 | نص | مكية · آياتها ٤ آيات · صفحة ٦٠٤ | Meccan · 4 ayahs · page 604 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5549، 101×40 |  |
| 457 | زر | ١١٣ الفَلَقِ مكية · آياتها ٥ آيات · صفحة ٦٠٤ | 113 Al-Falaq Meccan · 5 ayahs · page 604 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 5609، 166×88 | 14px |
| 458 | نص | ١١٣ | 113 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 5636، 34×34 | 50% |
| 459 | نص | الفَلَقِ | Al-Falaq |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 5620، 101×25 |  |
| 460 | نص | مكية · آياتها ٥ آيات · صفحة ٦٠٤ | Meccan · 5 ayahs · page 604 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 5645، 101×40 |  |
| 461 | زر | ١١٤ النَّاسِ مكية · آياتها ٦ آيات · صفحة ٦٠٤ | 114 An-Naas Meccan · 6 ayahs · page 604 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 5609، 166×88 | 14px |
| 462 | نص | ١١٤ | 114 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 5636، 34×34 | 50% |
| 463 | نص | النَّاسِ | An-Naas |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 5620، 101×25 |  |
| 464 | نص | مكية · آياتها ٦ آيات · صفحة ٦٠٤ | Meccan · 6 ayahs · page 604 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 5645، 101×40 |  |

### 25. الفهرس بالأجزاء

- الغرض: 30 جزءًا على عمودين.
- يُفتح من: زر «بالأجزاء» في الفهرس.
- الرجوع: «→ رجوع» إلى المصحف.
- السلوك: اختيار الجزء يفتح أول صفحة فيه.
- الصور: screens/25-index-juz--ar.webp، screens/25-index-juz--dark.webp، screens/25-index-juz--en.webp، screens/25-index-juz-2--ar.webp، screens/25-index-juz-2--dark.webp، screens/25-index-juz-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | الفهرس | Index |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | زر | بالسور | By surah | الفهرس بالسور | IBM Plex Sans Arabic 16px / 700 | #26221F | #DACFBE | 197، 168، 112×44 | 999px |
| 8 | زر | بالأجزاء | By juz | الفهرس بالأجزاء | IBM Plex Sans Arabic 16px / 700 | #FBF8F2 | #463E37 شفافية 55 | 81، 168، 112×44 | 999px |
| 9 | زر | ١ الجزء الأول من أول سورة ٱلْفَاتِحَةِ · صفحة ١ | 1 Juz 1 From the start of Surah Al-Faatiha · page 1 | القراءة: الفاتحة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 230، 166×88 | 14px |
| 10 | نص | ١ | 1 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 257، 34×34 | 50% |
| 11 | نص | الجزء الأول | Juz 1 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 241، 101×25 |  |
| 12 | نص | من أول سورة ٱلْفَاتِحَةِ · صفحة ١ | From the start of Surah Al-Faatiha · page 1 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 267، 101×40 |  |
| 13 | زر | ٢ الجزء الثاني سورة البَقَرَةِ ١٤٢ · صفحة ٢٢ | 2 Juz 2 Surah Al-Baqara 142 · page 22 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 230، 166×88 | 14px |
| 14 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 257، 34×34 | 50% |
| 15 | نص | الجزء الثاني | Juz 2 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 241، 101×25 |  |
| 16 | نص | سورة البَقَرَةِ ١٤٢ · صفحة ٢٢ | Surah Al-Baqara 142 · page 22 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 267، 101×40 |  |
| 17 | زر | ٣ الجزء الثالث سورة البَقَرَةِ ٢٥٣ · صفحة ٤٢ | 3 Juz 3 Surah Al-Baqara 253 · page 42 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 326، 166×88 | 14px |
| 18 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 353، 34×34 | 50% |
| 19 | نص | الجزء الثالث | Juz 3 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 337، 101×25 |  |
| 20 | نص | سورة البَقَرَةِ ٢٥٣ · صفحة ٤٢ | Surah Al-Baqara 253 · page 42 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 363، 101×40 |  |
| 21 | زر | ٤ الجزء الرابع سورة آلِ عِمۡرَانَ ٩٣ · صفحة ٦٢ | 4 Juz 4 Surah Aal-i-Imraan 93 · page 62 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 326، 166×88 | 14px |
| 22 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 353، 34×34 | 50% |
| 23 | نص | الجزء الرابع | Juz 4 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 337، 101×25 |  |
| 24 | نص | سورة آلِ عِمۡرَانَ ٩٣ · صفحة ٦٢ | Surah Aal-i-Imraan 93 · page 62 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 363، 101×40 |  |
| 25 | زر | ٥ الجزء الخامس سورة النِّسَاءِ ٢٤ · صفحة ٨٢ | 5 Juz 5 Surah An-Nisaa 24 · page 82 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 422، 166×88 | 14px |
| 26 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 449، 34×34 | 50% |
| 27 | نص | الجزء الخامس | Juz 5 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 433، 101×25 |  |
| 28 | نص | سورة النِّسَاءِ ٢٤ · صفحة ٨٢ | Surah An-Nisaa 24 · page 82 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 459، 101×40 |  |
| 29 | زر | ٦ الجزء السادس سورة النِّسَاءِ ١٤٨ · صفحة ١٠٢ | 6 Juz 6 Surah An-Nisaa 148 · page 102 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 422، 166×88 | 14px |
| 30 | نص | ٦ | 6 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 449، 34×34 | 50% |
| 31 | نص | الجزء السادس | Juz 6 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 433، 101×25 |  |
| 32 | نص | سورة النِّسَاءِ ١٤٨ · صفحة ١٠٢ | Surah An-Nisaa 148 · page 102 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 459، 101×40 |  |
| 33 | زر | ٧ الجزء السابع سورة المَائـِدَةِ ٨٢ · صفحة ١٢١ | 7 Juz 7 Surah Al-Maaida 82 · page 121 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 518، 166×88 | 14px |
| 34 | نص | ٧ | 7 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 545، 34×34 | 50% |
| 35 | نص | الجزء السابع | Juz 7 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 529، 101×25 |  |
| 36 | نص | سورة المَائـِدَةِ ٨٢ · صفحة ١٢١ | Surah Al-Maaida 82 · page 121 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 555، 101×40 |  |
| 37 | زر | ٨ الجزء الثامن سورة الأَنۡعَامِ ١١١ · صفحة ١٤٢ | 8 Juz 8 Surah Al-An'aam 111 · page 142 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 518، 166×88 | 14px |
| 38 | نص | ٨ | 8 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 545، 34×34 | 50% |
| 39 | نص | الجزء الثامن | Juz 8 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 529، 101×25 |  |
| 40 | نص | سورة الأَنۡعَامِ ١١١ · صفحة ١٤٢ | Surah Al-An'aam 111 · page 142 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 555، 101×40 |  |
| 41 | زر | ٩ الجزء التاسع سورة الأَعۡرَافِ ٨٨ · صفحة ١٦٢ | 9 Juz 9 Surah Al-A'raaf 88 · page 162 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 614، 166×88 | 14px |
| 42 | نص | ٩ | 9 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 641، 34×34 | 50% |
| 43 | نص | الجزء التاسع | Juz 9 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 625، 101×25 |  |
| 44 | نص | سورة الأَعۡرَافِ ٨٨ · صفحة ١٦٢ | Surah Al-A'raaf 88 · page 162 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 651، 101×40 |  |
| 45 | زر | ١٠ الجزء العاشر سورة الأَنفَالِ ٤١ · صفحة ١٨٢ | 10 Juz 10 Surah Al-Anfaal 41 · page 182 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 614، 166×88 | 14px |
| 46 | نص | ١٠ | 10 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 641، 34×34 | 50% |
| 47 | نص | الجزء العاشر | Juz 10 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 625، 101×25 |  |
| 48 | نص | سورة الأَنفَالِ ٤١ · صفحة ١٨٢ | Surah Al-Anfaal 41 · page 182 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 651، 101×40 |  |
| 49 | زر | ١١ الجزء الحادي عشر سورة التَّوۡبَةِ ٩٣ · صفحة ٢٠١ | 11 Juz 11 Surah At-Tawba 93 · page 201 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 710، 166×113 | 14px |
| 50 | نص | ١١ | 11 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 750، 34×34 | 50% |
| 51 | نص | الجزء الحادي عشر | Juz 11 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 721، 101×50 |  |
| 52 | نص | سورة التَّوۡبَةِ ٩٣ · صفحة ٢٠١ | Surah At-Tawba 93 · page 201 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 772، 101×40 |  |
| 53 | زر | ١٢ الجزء الثاني عشر سورة هُودٍ ٦ · صفحة ٢٢٢ | 12 Juz 12 Surah Hud 6 · page 222 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 710، 166×113 | 14px |
| 54 | نص | ١٢ | 12 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 750، 34×34 | 50% |
| 55 | نص | الجزء الثاني عشر | Juz 12 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 734، 101×25 |  |
| 56 | نص | سورة هُودٍ ٦ · صفحة ٢٢٢ | Surah Hud 6 · page 222 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 759، 101×40 |  |
| 57 | زر | ١٣ الجزء الثالث عشر سورة يُوسُفَ ٥٣ · صفحة ٢٤٢ | 13 Juz 13 Surah Yusuf 53 · page 242 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 831، 166×113 | 14px |
| 58 | نص | ١٣ | 13 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 870، 34×34 | 50% |
| 59 | نص | الجزء الثالث عشر | Juz 13 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 842، 101×50 |  |
| 60 | نص | سورة يُوسُفَ ٥٣ · صفحة ٢٤٢ | Surah Yusuf 53 · page 242 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 893، 101×40 |  |
| 61 | زر | ١٤ الجزء الرابع عشر من أول سورة الحِجۡرِ · صفحة ٢٦٢ | 14 Juz 14 From the start of Surah Al-Hijr · page 262 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 831، 166×113 | 14px |
| 62 | نص | ١٤ | 14 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 870، 34×34 | 50% |
| 63 | نص | الجزء الرابع عشر | Juz 14 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 854، 101×25 |  |
| 64 | نص | من أول سورة الحِجۡرِ · صفحة ٢٦٢ | From the start of Surah Al-Hijr · page 262 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 880، 101×40 |  |
| 65 | زر | ١٥ الجزء الخامس عشر من أول سورة الإِسۡرَاءِ · صفحة ٢٨٢ | 15 Juz 15 From the start of Surah Al-Israa · page 282 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 952، 166×113 | 14px |
| 66 | نص | ١٥ | 15 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 991، 34×34 | 50% |
| 67 | نص | الجزء الخامس عشر | Juz 15 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 963، 101×50 |  |
| 68 | نص | من أول سورة الإِسۡرَاءِ · صفحة ٢٨٢ | From the start of Surah Al-Israa · page 282 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1013، 101×40 |  |
| 69 | زر | ١٦ الجزء السادس عشر سورة الكَهۡفِ ٧٥ · صفحة ٣٠٢ | 16 Juz 16 Surah Al-Kahf 75 · page 302 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 952، 166×113 | 14px |
| 70 | نص | ١٦ | 16 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 991، 34×34 | 50% |
| 71 | نص | الجزء السادس عشر | Juz 16 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 963، 101×50 |  |
| 72 | نص | سورة الكَهۡفِ ٧٥ · صفحة ٣٠٢ | Surah Al-Kahf 75 · page 302 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1013، 101×40 |  |
| 73 | زر | ١٧ الجزء السابع عشر من أول سورة الأَنبِيَاءِ · صفحة ٣٢٢ | 17 Juz 17 From the start of Surah Al-Anbiyaa · page 322 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1073، 166×133 | 14px |
| 74 | نص | ١٧ | 17 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1122، 34×34 | 50% |
| 75 | نص | الجزء السابع عشر | Juz 17 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1094، 101×50 |  |
| 76 | نص | من أول سورة الأَنبِيَاءِ · صفحة ٣٢٢ | From the start of Surah Al-Anbiyaa · page 322 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1144، 101×40 |  |
| 77 | زر | ١٨ الجزء الثامن عشر من أول سورة المُؤۡمِنُونَ · صفحة ٣٤٢ | 18 Juz 18 From the start of Surah Al-Muminoon · page 342 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1073، 166×133 | 14px |
| 78 | نص | ١٨ | 18 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1122، 34×34 | 50% |
| 79 | نص | الجزء الثامن عشر | Juz 18 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1084، 101×50 |  |
| 80 | نص | من أول سورة المُؤۡمِنُونَ · صفحة ٣٤٢ | From the start of Surah Al-Muminoon · page 342 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1134، 101×60 |  |
| 81 | زر | ١٩ الجزء التاسع عشر سورة الفُرۡقَانِ ٢١ · صفحة ٣٦٢ | 19 Juz 19 Surah Al-Furqaan 21 · page 362 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1214، 166×113 | 14px |
| 82 | نص | ١٩ | 19 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1253، 34×34 | 50% |
| 83 | نص | الجزء التاسع عشر | Juz 19 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1225، 101×50 |  |
| 84 | نص | سورة الفُرۡقَانِ ٢١ · صفحة ٣٦٢ | Surah Al-Furqaan 21 · page 362 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1275، 101×40 |  |
| 85 | زر | ٢٠ الجزء العشرون سورة النَّمۡلِ ٥٦ · صفحة ٣٨٢ | 20 Juz 20 Surah An-Naml 56 · page 382 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1214، 166×113 | 14px |
| 86 | نص | ٢٠ | 20 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1253، 34×34 | 50% |
| 87 | نص | الجزء العشرون | Juz 20 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1237، 101×25 |  |
| 88 | نص | سورة النَّمۡلِ ٥٦ · صفحة ٣٨٢ | Surah An-Naml 56 · page 382 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1263، 101×40 |  |
| 89 | زر | ٢١ الجزء الحادي والعشرون سورة العَنكَبُوتِ ٤٦ · صفحة ٤٠٢ | 21 Juz 21 Surah Al-Ankaboot 46 · page 402 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1334، 166×113 | 14px |
| 90 | نص | ٢١ | 21 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1374، 34×34 | 50% |
| 91 | نص | الجزء الحادي والعشرون | Juz 21 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1345، 101×50 |  |
| 92 | نص | سورة العَنكَبُوتِ ٤٦ · صفحة ٤٠٢ | Surah Al-Ankaboot 46 · page 402 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1396، 101×40 |  |
| 93 | زر | ٢٢ الجزء الثاني والعشرون سورة الأَحۡزَابِ ٣١ · صفحة ٤٢٢ | 22 Juz 22 Surah Al-Ahzaab 31 · page 422 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1334، 166×113 | 14px |
| 94 | نص | ٢٢ | 22 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1374، 34×34 | 50% |
| 95 | نص | الجزء الثاني والعشرون | Juz 22 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1345، 101×50 |  |
| 96 | نص | سورة الأَحۡزَابِ ٣١ · صفحة ٤٢٢ | Surah Al-Ahzaab 31 · page 422 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1396، 101×40 |  |
| 97 | زر | ٢٣ الجزء الثالث والعشرون سورة يسٓ ٢٨ · صفحة ٤٤٢ | 23 Juz 23 Surah Yaseen 28 · page 442 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1455، 166×113 | 14px |
| 98 | نص | ٢٣ | 23 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1495، 34×34 | 50% |
| 99 | نص | الجزء الثالث والعشرون | Juz 23 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1466، 101×50 |  |
| 100 | نص | سورة يسٓ ٢٨ · صفحة ٤٤٢ | Surah Yaseen 28 · page 442 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1517، 101×40 |  |
| 101 | زر | ٢٤ الجزء الرابع والعشرون سورة الزُّمَرِ ٣٢ · صفحة ٤٦٢ | 24 Juz 24 Surah Az-Zumar 32 · page 462 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1455، 166×113 | 14px |
| 102 | نص | ٢٤ | 24 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1495، 34×34 | 50% |
| 103 | نص | الجزء الرابع والعشرون | Juz 24 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1466، 101×50 |  |
| 104 | نص | سورة الزُّمَرِ ٣٢ · صفحة ٤٦٢ | Surah Az-Zumar 32 · page 462 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1517، 101×40 |  |
| 105 | زر | ٢٥ الجزء الخامس والعشرون سورة فُصِّلَتۡ ٤٧ · صفحة ٤٨٢ | 25 Juz 25 Surah Fussilat 47 · page 482 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1576، 166×113 | 14px |
| 106 | نص | ٢٥ | 25 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1616، 34×34 | 50% |
| 107 | نص | الجزء الخامس والعشرون | Juz 25 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1587، 101×50 |  |
| 108 | نص | سورة فُصِّلَتۡ ٤٧ · صفحة ٤٨٢ | Surah Fussilat 47 · page 482 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1638، 101×40 |  |
| 109 | زر | ٢٦ الجزء السادس والعشرون من أول سورة الأَحۡقَافِ · صفحة ٥٠٢ | 26 Juz 26 From the start of Surah Al-Ahqaf · page 502 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1576، 166×113 | 14px |
| 110 | نص | ٢٦ | 26 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1616، 34×34 | 50% |
| 111 | نص | الجزء السادس والعشرون | Juz 26 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1587، 101×50 |  |
| 112 | نص | من أول سورة الأَحۡقَافِ · صفحة ٥٠٢ | From the start of Surah Al-Ahqaf · page 502 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1638، 101×40 |  |
| 113 | زر | ٢٧ الجزء السابع والعشرون سورة الذَّارِيَاتِ ٣١ · صفحة ٥٢٢ | 27 Juz 27 Surah Adh-Dhaariyat 31 · page 522 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1697، 166×113 | 14px |
| 114 | نص | ٢٧ | 27 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1736، 34×34 | 50% |
| 115 | نص | الجزء السابع والعشرون | Juz 27 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1708، 101×50 |  |
| 116 | نص | سورة الذَّارِيَاتِ ٣١ · صفحة ٥٢٢ | Surah Adh-Dhaariyat 31 · page 522 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1759، 101×40 |  |
| 117 | زر | ٢٨ الجزء الثامن والعشرون من أول سورة المُجَادلَةِ · صفحة ٥٤٢ | 28 Juz 28 From the start of Surah Al-Mujaadila · page 542 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1697، 166×113 | 14px |
| 118 | نص | ٢٨ | 28 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1736، 34×34 | 50% |
| 119 | نص | الجزء الثامن والعشرون | Juz 28 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1708، 101×50 |  |
| 120 | نص | من أول سورة المُجَادلَةِ · صفحة ٥٤٢ | From the start of Surah Al-Mujaadila · page 542 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1759، 101×40 |  |
| 121 | زر | ٢٩ الجزء التاسع والعشرون من أول سورة المُلۡكِ · صفحة ٥٦٢ | 29 Juz 29 From the start of Surah Al-Mulk · page 562 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 199، 1818، 166×113 | 14px |
| 122 | نص | ٢٩ | 29 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 320، 1857، 34×34 | 50% |
| 123 | نص | الجزء التاسع والعشرون | Juz 29 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 210، 1829، 101×50 |  |
| 124 | نص | من أول سورة المُلۡكِ · صفحة ٥٦٢ | From the start of Surah Al-Mulk · page 562 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 210، 1879، 101×40 |  |
| 125 | زر | ٣٠ الجزء الثلاثون من أول سورة النَّبَإِ · صفحة ٥٨٢ | 30 Juz 30 From the start of Surah An-Naba · page 582 | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1818، 166×113 | 14px |
| 126 | نص | ٣٠ | 30 |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 146، 1857، 34×34 | 50% |
| 127 | نص | الجزء الثلاثون | Juz 30 |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #F3EDE3 | 36، 1841، 101×25 |  |
| 128 | نص | من أول سورة النَّبَإِ · صفحة ٥٨٢ | From the start of Surah An-Naba · page 582 |  | IBM Plex Sans Arabic 11.84px / 600 | #544D45 | #F3EDE3 | 36، 1867، 101×40 |  |

### 26. تحديد الورد

- الغرض: من أين يبدأ الورد وكم مقداره كل يوم.
- يُفتح من: المصحف ← حدّد وردك بنفسك.
- الرجوع: «→ رجوع» أو «إلغاء» إلى المصحف.
- السلوك: لا يتغير الورد إلا بعد «حفظ».
- الصور: screens/26-wird-setup--ar.webp، screens/26-wird-setup--dark.webp، screens/26-wird-setup--en.webp، screens/26-wird-setup-2--ar.webp، screens/26-wird-setup-2--dark.webp، screens/26-wird-setup-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | حدّد وردك بنفسك | Set your own portion |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | نص بارز | وردك الحالي: ٢٠ آية كل يوم | Your current portion: 20 ayahs every day |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #DACFBE | 185، 178، 164×24 |  |
| 8 | فقرة | لسه ما بدأتش ورد النهاردة. | You haven't started today's portion yet. |  | IBM Plex Sans Arabic 14.08px / 600 | #544D45 | #DACFBE | 41، 208، 309×26 |  |
| 9 | عنوان فرعي | يبدأ وردك منين؟ | Where does your portion start? |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، 264، 337×25 |  |
| 10 | زر | من مكان ما وقفت من أول المصحف | Where I stopped From the beginning of the Quran | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #DACFBE | 200، 299، 165×70 | 16px |
| 11 | نص صغير | من أول المصحف | From the beginning of the Quran |  | IBM Plex Sans Arabic 12.48px / 600 | #783724 | #DACFBE | 214، 335، 137×21 |  |
| 12 | زر | من سورة أختارها من أولها أو من أي آية فيها | From a surah I choose From its beginning or any ayah in it | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 299، 165×70 | 16px |
| 13 | نص صغير | من أولها أو من أي آية فيها | From its beginning or any ayah in it |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، 335، 137×21 |  |
| 14 | عنوان فرعي | ووردك قد إيه كل يوم؟ | And how much every day? |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، 386، 337×25 |  |
| 15 | زر | ٥ آيات | 5 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، 421، 165×56 | 16px |
| 16 | زر | ١٠ آيات | 10 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 421، 165×56 | 16px |
| 17 | زر | ٢٠ آية | 20 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #DACFBE | 200، 487، 165×56 | 16px |
| 18 | زر | ٥٠ آية | 50 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 487، 165×56 | 16px |
| 19 | زر | صفحة واحدة وجه واحد من المصحف | One page One page of the Mushaf | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، 553، 165×70 | 16px |
| 20 | نص صغير | وجه واحد من المصحف | One page of the Mushaf |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 214، 589، 137×21 |  |
| 21 | زر | ربع حزب وجهان ونصف | Quarter hizb Two and a half pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 553، 165×70 | 16px |
| 22 | نص صغير | وجهان ونصف | Two and a half pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، 589، 137×21 |  |
| 23 | زر | حزب واحد ١٠ أوجه | One hizb 10 pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، 633، 165×70 | 16px |
| 24 | نص صغير | ١٠ أوجه | 10 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 214، 669، 137×21 |  |
| 25 | زر | جزء واحد ٢٠ وجهًا | One juz 20 pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 633، 165×70 | 16px |
| 26 | نص صغير | ٢٠ وجهًا | 20 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، 669، 137×21 |  |
| 27 | زر | عايز مقدار تاني؟ حدّد وردك بنفسك، على قد مقدرتك ‹ | Want a different amount? Set your own, at your own pace ‹ | تحديد الورد: مقدار آخر | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 714، 341×64 | 14px |
| 28 | نص بارز | عايز مقدار تاني؟ | Want a different amount? |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 57، 725، 294×23 |  |
| 29 | نص صغير | حدّد وردك بنفسك، على قد مقدرتك | Set your own, at your own pace |  | IBM Plex Sans Arabic 12.8px / 600 | #544D45 | #F3EDE3 | 57، 748، 294×19 |  |
| 30 | نص | ‹ |  |  | IBM Plex Sans Arabic 22.4px / 400 | #783724 | #F3EDE3 | 40، 735، 7×22 |  |
| 31 | نص بارز | وردك كل يوم: ٢٠ آية | Your daily portion: 20 ayahs |  | IBM Plex Sans Arabic 16px / 900 | #35302B | #EADACB | 225، 808، 124×24 |  |
| 32 | نص | وردك: من موضعك الحالي (سورة ٱلْفَاتِحَةِ، الآية ١) ﴿بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ﴾ إلى سورة البَقَرَةِ، الآية ١٣ | Your portion: from where you are (Surah Al-Faatiha, ayah 1) to Surah Al-Baqara, ayah 13 |  | IBM Plex Sans Arabic 15.68px / 700 | #26221F | #EADACB | 41، 838، 309×61 |  |
| 33 | نص | من صفحة ١ إلى صفحة ٣. | From page 1 to page 3. |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #EADACB | 41، 899، 309×25 |  |
| 34 | زر | حفظ | Save | المصحف: الرئيسية | IBM Plex Sans Arabic 17.28px / 700 | #FBF8F2 | #463F39 شفافية 53 | 201، 749، 164×60 | 16px |
| 35 | زر | إلغاء | Cancel | المصحف: الرئيسية | IBM Plex Sans Arabic 17.28px / 700 | #26221F | #F3EDE3 | 25، 749، 166×60 | 16px |

### 27. تحديد الورد: مقدار آخر

- الغرض: اختيار عدد آيات أو صفحات أو أرباع أو أحزاب أو أجزاء.
- يُفتح من: «عايز مقدار تاني؟» في الشاشة السابقة.
- الرجوع: نفس الشاشة السابقة.
- السلوك: اختيار واحد فقط يُحسب.
- الصور: screens/27-wird-setup-more--ar.webp، screens/27-wird-setup-more--dark.webp، screens/27-wird-setup-more--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | حدّد وردك بنفسك | Set your own portion |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | نص بارز | وردك الحالي: ٢٠ آية كل يوم | Your current portion: 20 ayahs every day |  | IBM Plex Sans Arabic 16px / 700 | #35302B | #DACFBE | 185، -439، 164×24 |  |
| 8 | فقرة | لسه ما بدأتش ورد النهاردة. | You haven't started today's portion yet. |  | IBM Plex Sans Arabic 14.08px / 600 | #544D45 | #DACFBE | 41، -409، 309×26 |  |
| 9 | عنوان فرعي | يبدأ وردك منين؟ | Where does your portion start? |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، -353، 337×25 |  |
| 10 | زر | من مكان ما وقفت من أول المصحف | Where I stopped From the beginning of the Quran | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #DACFBE | 200، -318، 165×70 | 16px |
| 11 | نص صغير | من أول المصحف | From the beginning of the Quran |  | IBM Plex Sans Arabic 12.48px / 600 | #783724 | #DACFBE | 214، -282، 137×21 |  |
| 12 | زر | من سورة أختارها من أولها أو من أي آية فيها | From a surah I choose From its beginning or any ayah in it | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، -318، 165×70 | 16px |
| 13 | نص صغير | من أولها أو من أي آية فيها | From its beginning or any ayah in it |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، -282، 137×21 |  |
| 14 | عنوان فرعي | ووردك قد إيه كل يوم؟ | And how much every day? |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، -231، 337×25 |  |
| 15 | زر | ٥ آيات | 5 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، -196، 165×56 | 16px |
| 16 | زر | ١٠ آيات | 10 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، -196، 165×56 | 16px |
| 17 | زر | ٢٠ آية | 20 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #DACFBE | 200، -130، 165×56 | 16px |
| 18 | زر | ٥٠ آية | 50 ayahs | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، -130، 165×56 | 16px |
| 19 | زر | صفحة واحدة وجه واحد من المصحف | One page One page of the Mushaf | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، -64، 165×70 | 16px |
| 20 | نص صغير | وجه واحد من المصحف | One page of the Mushaf |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 214، -28، 137×21 |  |
| 21 | زر | ربع حزب وجهان ونصف | Quarter hizb Two and a half pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، -64، 165×70 | 16px |
| 22 | نص صغير | وجهان ونصف | Two and a half pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، -28، 137×21 |  |
| 23 | زر | حزب واحد ١٠ أوجه | One hizb 10 pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 200، 16، 165×70 | 16px |
| 24 | نص صغير | ١٠ أوجه | 10 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 214، 52، 137×21 |  |
| 25 | زر | جزء واحد ٢٠ وجهًا | One juz 20 pages | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 15.2px / 700 | #26221F | #F3EDE3 | 25، 16، 165×70 | 16px |
| 26 | نص صغير | ٢٠ وجهًا | 20 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 39، 52، 137×21 |  |
| 27 | زر | عايز مقدار تاني؟ حدّد وردك بنفسك، على قد مقدرتك ‹ | Want a different amount? Set your own, at your own pace ‹ | تحديد الورد: مقدار آخر | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 97، 341×64 | 14px |
| 28 | نص بارز | عايز مقدار تاني؟ | Want a different amount? |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 57، 108، 294×23 |  |
| 29 | نص صغير | حدّد وردك بنفسك، على قد مقدرتك | Set your own, at your own pace |  | IBM Plex Sans Arabic 12.8px / 600 | #544D45 | #F3EDE3 | 57، 131، 294×19 |  |
| 30 | نص | ‹ |  |  | IBM Plex Sans Arabic 22.4px / 400 | #783724 | #F3EDE3 | 32، 126، 22×7 |  |
| 31 | فقرة | غيّر أي قائمة والباقي هيتظبط معاها. الجزء = حزبان = ٨ أرباع = ٢٠ وجهًا، والحزب = ٤ أرباع = ١٠ أوجه، والربع = وجهان ونصف. | Change any list and the rest will follow. 1 juz = 2 hizbs = 8 quarters = 20 pages. 1 hizb = 4 quarters = 10 pages. 1 quarter = 2.5 pages. |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F5F0E6 | 27، 173، 337×52 |  |
| 32 | اسم حقل | بالآيات | By ayahs |  | IBM Plex Sans Arabic 15.68px / 700 | #35302B | #DACFBE | 168، 246، 183×45 |  |
| 33 | نص صغير | عدد الآيات كل يوم | Ayahs per day |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #DACFBE | 168، 271، 183×20 |  |
| 34 | قائمة اختيار | اختر ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠ ١١ ١٢ ١٣ ١٤ ١٥ ١٦ ١٧ ١٨ ١٩ ٢٠ ٢١ ٢٢ ٢٣ ٢٤ ٢٥ ٢٦ ٢٧ ٢٨ ٢٩ ٣٠ ٣١ ٣٢ ٣٣ ٣٤ ٣٥ ٣٦ ٣٧ ٣٨ ٣٩ ٤٠ ٤١ ٤٢ ٤٣ ٤٤ ٤٥ ٤٦ ٤٧ ٤٨ ٤٩ ٥٠ ٥١ ٥٢ ٥٣ ٥٤ ٥٥ ٥٦ ٥٧ ٥٨ ٥٩ ٦٠ ٦١ ٦٢ ٦٣ ٦٤ ٦٥ ٦٦ ٦٧ ٦٨ ٦٩ ٧٠ ٧١ ٧٢ ٧٣ ٧٤ ٧٥ ٧٦ ٧٧ ٧٨ ٧٩ ٨٠ ٨١ ٨٢ ٨٣ ٨٤ ٨٥ ٨٦ ٨٧ ٨٨ ٨٩ ٩٠ ٩١ ٩٢ ٩٣ ٩٤ ٩٥ ٩٦ ٩٧ ٩٨ ٩٩ ١٠٠ ١١٠ ١٢٠ ١٣٠ ١٤٠ ١٥٠ ١٧٥ ٢٠٠ ٢٥٠ ٣٠٠ ٣٥٠ ٤٠٠ ٤٥٠ ٥٠٠ ٦٠٠ ٧٠٠ ٨٠٠ ٩٠٠ ١٠٠٠ ١٢٥٠ ١٥٠٠ ٢٠٠٠ ٢٥٠٠ ٣٠٠٠ ٣٥٠٠ ٤٠٠٠ ٤٥٠٠ ٥٠٠٠ ٥٥٠٠ ٦٠٠٠ ٦٢٣٦ | Choose 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 110 120 130 140 150 175 200 250 300 350 400 450 500 600 700 800 900 1000 1250 1500 2000 2500 3000 3500 4000 4500 5000 5500 6000 6236 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #F2D5C7 | #35302B | 40، 245، 116×48 | 999px |
| 35 | اسم حقل | بالأوجه | By pages |  | IBM Plex Sans Arabic 15.68px / 700 | #35302B | #F3EDE3 | 168، 324، 183×45 |  |
| 36 | نص صغير | الوجه صفحة واحدة من المصحف | One page of the Mushaf |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 168، 349، 183×20 |  |
| 37 | قائمة اختيار | اختر ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠ ١١ ١٢ ١٣ ١٤ ١٥ ١٦ ١٧ ١٨ ١٩ ٢٠ ٢١ ٢٢ ٢٣ ٢٤ ٢٥ ٢٦ ٢٧ ٢٨ ٢٩ ٣٠ ٣١ ٣٢ ٣٣ ٣٤ ٣٥ ٣٦ ٣٧ ٣٨ ٣٩ ٤٠ ٤١ ٤٢ ٤٣ ٤٤ ٤٥ ٤٦ ٤٧ ٤٨ ٤٩ ٥٠ ٥١ ٥٢ ٥٣ ٥٤ ٥٥ ٥٦ ٥٧ ٥٨ ٥٩ ٦٠ ٦١ ٦٢ ٦٣ ٦٤ ٦٥ ٦٦ ٦٧ ٦٨ ٦٩ ٧٠ ٧١ ٧٢ ٧٣ ٧٤ ٧٥ ٧٦ ٧٧ ٧٨ ٧٩ ٨٠ ٨١ ٨٢ ٨٣ ٨٤ ٨٥ ٨٦ ٨٧ ٨٨ ٨٩ ٩٠ ٩١ ٩٢ ٩٣ ٩٤ ٩٥ ٩٦ ٩٧ ٩٨ ٩٩ ١٠٠ ١٠١ ١٠٢ ١٠٣ ١٠٤ ١٠٥ ١٠٦ ١٠٧ ١٠٨ ١٠٩ ١١٠ ١١١ ١١٢ ١١٣ ١١٤ ١١٥ ١١٦ ١١٧ ١١٨ ١١٩ ١٢٠ ١٢١ ١٢٢ ١٢٣ ١٢٤ ١٢٥ ١٢٦ ١٢٧ ١٢٨ ١٢٩ ١٣٠ ١٣١ ١٣٢ ١٣٣ ١٣٤ ١٣٥ ١٣٦ ١٣٧ ١٣٨ ١٣٩ ١٤٠ ١٤١ ١٤٢ ١٤٣ ١٤٤ ١٤٥ ١٤٦ ١٤٧ ١٤٨ ١٤٩ ١٥٠ ١٥١ ١٥٢ ١٥٣ ١٥٤ ١٥٥ ١٥٦ ١٥٧ ١٥٨ ١٥٩ ١٦٠ ١٦١ ١٦٢ ١٦٣ ١٦٤ ١٦٥ ١٦٦ ١٦٧ ١٦٨ ١٦٩ ١٧٠ ١٧١ ١٧٢ ١٧٣ ١٧٤ ١٧٥ ١٧٦ ١٧٧ ١٧٨ ١٧٩ ١٨٠ ١٨١ ١٨٢ ١٨٣ ١٨٤ ١٨٥ ١٨٦ ١٨٧ ١٨٨ ١٨٩ ١٩٠ ١٩١ ١٩٢ ١٩٣ ١٩٤ ١٩٥ ١٩٦ ١٩٧ ١٩٨ ١٩٩ ٢٠٠ ٢٠١ ٢٠٢ ٢٠٣ ٢٠٤ ٢٠٥ ٢٠٦ ٢٠٧ ٢٠٨ ٢٠٩ ٢١٠ ٢١١ ٢١٢ ٢١٣ ٢١٤ ٢١٥ ٢١٦ ٢١٧ ٢١٨ ٢١٩ ٢٢٠ ٢٢١ ٢٢٢ ٢٢٣ ٢٢٤ ٢٢٥ ٢٢٦ ٢٢٧ ٢٢٨ ٢٢٩ ٢٣٠ ٢٣١ ٢٣٢ ٢٣٣ ٢٣٤ ٢٣٥ ٢٣٦ ٢٣٧ ٢٣٨ ٢٣٩ ٢٤٠ ٢٤١ ٢٤٢ ٢٤٣ ٢٤٤ ٢٤٥ ٢٤٦ ٢٤٧ ٢٤٨ ٢٤٩ ٢٥٠ ٢٥١ ٢٥٢ ٢٥٣ ٢٥٤ ٢٥٥ ٢٥٦ ٢٥٧ ٢٥٨ ٢٥٩ ٢٦٠ ٢٦١ ٢٦٢ ٢٦٣ ٢٦٤ ٢٦٥ ٢٦٦ ٢٦٧ ٢٦٨ ٢٦٩ ٢٧٠ ٢٧١ ٢٧٢ ٢٧٣ ٢٧٤ ٢٧٥ ٢٧٦ ٢٧٧ ٢٧٨ ٢٧٩ ٢٨٠ ٢٨١ ٢٨٢ ٢٨٣ ٢٨٤ ٢٨٥ ٢٨٦ ٢٨٧ ٢٨٨ ٢٨٩ ٢٩٠ ٢٩١ ٢٩٢ ٢٩٣ ٢٩٤ ٢٩٥ ٢٩٦ ٢٩٧ ٢٩٨ ٢٩٩ ٣٠٠ ٣٠١ ٣٠٢ ٣٠٣ ٣٠٤ ٣٠٥ ٣٠٦ ٣٠٧ ٣٠٨ ٣٠٩ ٣١٠ ٣١١ ٣١٢ ٣١٣ ٣١٤ ٣١٥ ٣١٦ ٣١٧ ٣١٨ ٣١٩ ٣٢٠ ٣٢١ ٣٢٢ ٣٢٣ ٣٢٤ ٣٢٥ ٣٢٦ ٣٢٧ ٣٢٨ ٣٢٩ ٣٣٠ ٣٣١ ٣٣٢ ٣٣٣ ٣٣٤ ٣٣٥ ٣٣٦ ٣٣٧ ٣٣٨ ٣٣٩ ٣٤٠ ٣٤١ ٣٤٢ ٣٤٣ ٣٤٤ ٣٤٥ ٣٤٦ ٣٤٧ ٣٤٨ ٣٤٩ ٣٥٠ ٣٥١ ٣٥٢ ٣٥٣ ٣٥٤ ٣٥٥ ٣٥٦ ٣٥٧ ٣٥٨ ٣٥٩ ٣٦٠ ٣٦١ ٣٦٢ ٣٦٣ ٣٦٤ ٣٦٥ ٣٦٦ ٣٦٧ ٣٦٨ ٣٦٩ ٣٧٠ ٣٧١ ٣٧٢ ٣٧٣ ٣٧٤ ٣٧٥ ٣٧٦ ٣٧٧ ٣٧٨ ٣٧٩ ٣٨٠ ٣٨١ ٣٨٢ ٣٨٣ ٣٨٤ ٣٨٥ ٣٨٦ ٣٨٧ ٣٨٨ ٣٨٩ ٣٩٠ ٣٩١ ٣٩٢ ٣٩٣ ٣٩٤ ٣٩٥ ٣٩٦ ٣٩٧ ٣٩٨ ٣٩٩ ٤٠٠ ٤٠١ ٤٠٢ ٤٠٣ ٤٠٤ ٤٠٥ ٤٠٦ ٤٠٧ ٤٠٨ ٤٠٩ ٤١٠ ٤١١ ٤١٢ ٤١٣ ٤١٤ ٤١٥ ٤١٦ ٤١٧ ٤١٨ ٤١٩ ٤٢٠ ٤٢١ ٤٢٢ ٤٢٣ ٤٢٤ ٤٢٥ ٤٢٦ ٤٢٧ ٤٢٨ ٤٢٩ ٤٣٠ ٤٣١ ٤٣٢ ٤٣٣ ٤٣٤ ٤٣٥ ٤٣٦ ٤٣٧ ٤٣٨ ٤٣٩ ٤٤٠ ٤٤١ ٤٤٢ ٤٤٣ ٤٤٤ ٤٤٥ ٤٤٦ ٤٤٧ ٤٤٨ ٤٤٩ ٤٥٠ ٤٥١ ٤٥٢ ٤٥٣ ٤٥٤ ٤٥٥ ٤٥٦ ٤٥٧ ٤٥٨ ٤٥٩ ٤٦٠ ٤٦١ ٤٦٢ ٤٦٣ ٤٦٤ ٤٦٥ ٤٦٦ ٤٦٧ ٤٦٨ ٤٦٩ ٤٧٠ ٤٧١ ٤٧٢ ٤٧٣ ٤٧٤ ٤٧٥ ٤٧٦ ٤٧٧ ٤٧٨ ٤٧٩ ٤٨٠ ٤٨١ ٤٨٢ ٤٨٣ ٤٨٤ ٤٨٥ ٤٨٦ ٤٨٧ ٤٨٨ ٤٨٩ ٤٩٠ ٤٩١ ٤٩٢ ٤٩٣ ٤٩٤ ٤٩٥ ٤٩٦ ٤٩٧ ٤٩٨ ٤٩٩ ٥٠٠ ٥٠١ ٥٠٢ ٥٠٣ ٥٠٤ ٥٠٥ ٥٠٦ ٥٠٧ ٥٠٨ ٥٠٩ ٥١٠ ٥١١ ٥١٢ ٥١٣ ٥١٤ ٥١٥ ٥١٦ ٥١٧ ٥١٨ ٥١٩ ٥٢٠ ٥٢١ ٥٢٢ ٥٢٣ ٥٢٤ ٥٢٥ ٥٢٦ ٥٢٧ ٥٢٨ ٥٢٩ ٥٣٠ ٥٣١ ٥٣٢ ٥٣٣ ٥٣٤ ٥٣٥ ٥٣٦ ٥٣٧ ٥٣٨ ٥٣٩ ٥٤٠ ٥٤١ ٥٤٢ ٥٤٣ ٥٤٤ ٥٤٥ ٥٤٦ ٥٤٧ ٥٤٨ ٥٤٩ ٥٥٠ ٥٥١ ٥٥٢ ٥٥٣ ٥٥٤ ٥٥٥ ٥٥٦ ٥٥٧ ٥٥٨ ٥٥٩ ٥٦٠ ٥٦١ ٥٦٢ ٥٦٣ ٥٦٤ ٥٦٥ ٥٦٦ ٥٦٧ ٥٦٨ ٥٦٩ ٥٧٠ ٥٧١ ٥٧٢ ٥٧٣ ٥٧٤ ٥٧٥ ٥٧٦ ٥٧٧ ٥٧٨ ٥٧٩ ٥٨٠ ٥٨١ ٥٨٢ ٥٨٣ ٥٨٤ ٥٨٥ ٥٨٦ ٥٨٧ ٥٨٨ ٥٨٩ ٥٩٠ ٥٩١ ٥٩٢ ٥٩٣ ٥٩٤ ٥٩٥ ٥٩٦ ٥٩٧ ٥٩٨ ٥٩٩ ٦٠٠ ٦٠١ ٦٠٢ ٦٠٣ ٦٠٤ | Choose 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 241 242 243 244 245 246 247 248 249 250 251 252 253 254 255 256 257 258 259 260 261 262 263 264 265 266 267 268 269 270 271 272 273 274 275 276 277 278 279 280 281 282 283 284 285 286 287 288 289 290 291 292 293 294 295 296 297 298 299 300 301 302 303 304 305 306 307 308 309 310 311 312 313 314 315 316 317 318 319 320 321 322 323 324 325 326 327 328 329 330 331 332 333 334 335 336 337 338 339 340 341 342 343 344 345 346 347 348 349 350 351 352 353 354 355 356 357 358 359 360 361 362 363 364 365 366 367 368 369 370 371 372 373 374 375 376 377 378 379 380 381 382 383 384 385 386 387 388 389 390 391 392 393 394 395 396 397 398 399 400 401 402 403 404 405 406 407 408 409 410 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 430 431 432 433 434 435 436 437 438 439 440 441 442 443 444 445 446 447 448 449 450 451 452 453 454 455 456 457 458 459 460 461 462 463 464 465 466 467 468 469 470 471 472 473 474 475 476 477 478 479 480 481 482 483 484 485 486 487 488 489 490 491 492 493 494 495 496 497 498 499 500 501 502 503 504 505 506 507 508 509 510 511 512 513 514 515 516 517 518 519 520 521 522 523 524 525 526 527 528 529 530 531 532 533 534 535 536 537 538 539 540 541 542 543 544 545 546 547 548 549 550 551 552 553 554 555 556 557 558 559 560 561 562 563 564 565 566 567 568 569 570 571 572 573 574 575 576 577 578 579 580 581 582 583 584 585 586 587 588 589 590 591 592 593 594 595 596 597 598 599 600 601 602 603 604 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #26221F | #DACFBE | 40، 323، 116×48 | 999px |
| 38 | اسم حقل | بالأرباع | By quarters |  | IBM Plex Sans Arabic 15.68px / 700 | #35302B | #F3EDE3 | 168، 402، 183×45 |  |
| 39 | نص صغير | الربع وجهان ونصف | A quarter is two and a half pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 168، 427، 183×20 |  |
| 40 | قائمة اختيار | اختر ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠ ١١ ١٢ ١٣ ١٤ ١٥ ١٦ ١٧ ١٨ ١٩ ٢٠ ٢١ ٢٢ ٢٣ ٢٤ ٢٥ ٢٦ ٢٧ ٢٨ ٢٩ ٣٠ ٣١ ٣٢ ٣٣ ٣٤ ٣٥ ٣٦ ٣٧ ٣٨ ٣٩ ٤٠ ٤١ ٤٢ ٤٣ ٤٤ ٤٥ ٤٦ ٤٧ ٤٨ ٤٩ ٥٠ ٥١ ٥٢ ٥٣ ٥٤ ٥٥ ٥٦ ٥٧ ٥٨ ٥٩ ٦٠ ٦١ ٦٢ ٦٣ ٦٤ ٦٥ ٦٦ ٦٧ ٦٨ ٦٩ ٧٠ ٧١ ٧٢ ٧٣ ٧٤ ٧٥ ٧٦ ٧٧ ٧٨ ٧٩ ٨٠ ٨١ ٨٢ ٨٣ ٨٤ ٨٥ ٨٦ ٨٧ ٨٨ ٨٩ ٩٠ ٩١ ٩٢ ٩٣ ٩٤ ٩٥ ٩٦ ٩٧ ٩٨ ٩٩ ١٠٠ ١٠١ ١٠٢ ١٠٣ ١٠٤ ١٠٥ ١٠٦ ١٠٧ ١٠٨ ١٠٩ ١١٠ ١١١ ١١٢ ١١٣ ١١٤ ١١٥ ١١٦ ١١٧ ١١٨ ١١٩ ١٢٠ ١٢١ ١٢٢ ١٢٣ ١٢٤ ١٢٥ ١٢٦ ١٢٧ ١٢٨ ١٢٩ ١٣٠ ١٣١ ١٣٢ ١٣٣ ١٣٤ ١٣٥ ١٣٦ ١٣٧ ١٣٨ ١٣٩ ١٤٠ ١٤١ ١٤٢ ١٤٣ ١٤٤ ١٤٥ ١٤٦ ١٤٧ ١٤٨ ١٤٩ ١٥٠ ١٥١ ١٥٢ ١٥٣ ١٥٤ ١٥٥ ١٥٦ ١٥٧ ١٥٨ ١٥٩ ١٦٠ ١٦١ ١٦٢ ١٦٣ ١٦٤ ١٦٥ ١٦٦ ١٦٧ ١٦٨ ١٦٩ ١٧٠ ١٧١ ١٧٢ ١٧٣ ١٧٤ ١٧٥ ١٧٦ ١٧٧ ١٧٨ ١٧٩ ١٨٠ ١٨١ ١٨٢ ١٨٣ ١٨٤ ١٨٥ ١٨٦ ١٨٧ ١٨٨ ١٨٩ ١٩٠ ١٩١ ١٩٢ ١٩٣ ١٩٤ ١٩٥ ١٩٦ ١٩٧ ١٩٨ ١٩٩ ٢٠٠ ٢٠١ ٢٠٢ ٢٠٣ ٢٠٤ ٢٠٥ ٢٠٦ ٢٠٧ ٢٠٨ ٢٠٩ ٢١٠ ٢١١ ٢١٢ ٢١٣ ٢١٤ ٢١٥ ٢١٦ ٢١٧ ٢١٨ ٢١٩ ٢٢٠ ٢٢١ ٢٢٢ ٢٢٣ ٢٢٤ ٢٢٥ ٢٢٦ ٢٢٧ ٢٢٨ ٢٢٩ ٢٣٠ ٢٣١ ٢٣٢ ٢٣٣ ٢٣٤ ٢٣٥ ٢٣٦ ٢٣٧ ٢٣٨ ٢٣٩ ٢٤٠ | Choose 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 61 62 63 64 65 66 67 68 69 70 71 72 73 74 75 76 77 78 79 80 81 82 83 84 85 86 87 88 89 90 91 92 93 94 95 96 97 98 99 100 101 102 103 104 105 106 107 108 109 110 111 112 113 114 115 116 117 118 119 120 121 122 123 124 125 126 127 128 129 130 131 132 133 134 135 136 137 138 139 140 141 142 143 144 145 146 147 148 149 150 151 152 153 154 155 156 157 158 159 160 161 162 163 164 165 166 167 168 169 170 171 172 173 174 175 176 177 178 179 180 181 182 183 184 185 186 187 188 189 190 191 192 193 194 195 196 197 198 199 200 201 202 203 204 205 206 207 208 209 210 211 212 213 214 215 216 217 218 219 220 221 222 223 224 225 226 227 228 229 230 231 232 233 234 235 236 237 238 239 240 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #26221F | #DACFBE | 40، 401، 116×48 | 999px |
| 41 | اسم حقل | بالأحزاب | By hizbs |  | IBM Plex Sans Arabic 15.68px / 700 | #35302B | #F3EDE3 | 168، 480، 183×45 |  |
| 42 | نص صغير | الحزب ١٠ أوجه | A hizb is 10 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 168، 505، 183×20 |  |
| 43 | قائمة اختيار | اختر ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠ ١١ ١٢ ١٣ ١٤ ١٥ ١٦ ١٧ ١٨ ١٩ ٢٠ ٢١ ٢٢ ٢٣ ٢٤ ٢٥ ٢٦ ٢٧ ٢٨ ٢٩ ٣٠ ٣١ ٣٢ ٣٣ ٣٤ ٣٥ ٣٦ ٣٧ ٣٨ ٣٩ ٤٠ ٤١ ٤٢ ٤٣ ٤٤ ٤٥ ٤٦ ٤٧ ٤٨ ٤٩ ٥٠ ٥١ ٥٢ ٥٣ ٥٤ ٥٥ ٥٦ ٥٧ ٥٨ ٥٩ ٦٠ | Choose 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 49 50 51 52 53 54 55 56 57 58 59 60 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #26221F | #DACFBE | 40، 479، 116×48 | 999px |
| 44 | اسم حقل | بالأجزاء | By juz |  | IBM Plex Sans Arabic 15.68px / 700 | #35302B | #F3EDE3 | 168، 558، 183×45 |  |
| 45 | نص صغير | الجزء ٢٠ وجهًا | A juz is 20 pages |  | IBM Plex Sans Arabic 12.48px / 600 | #544D45 | #F3EDE3 | 168، 583، 183×20 |  |
| 46 | قائمة اختيار | اختر ١ ٢ ٣ ٤ ٥ ٦ ٧ ٨ ٩ ١٠ ١١ ١٢ ١٣ ١٤ ١٥ ١٦ ١٧ ١٨ ١٩ ٢٠ ٢١ ٢٢ ٢٣ ٢٤ ٢٥ ٢٦ ٢٧ ٢٨ ٢٩ ٣٠ | Choose 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16.8px / 700 | #26221F | #DACFBE | 40، 557، 116×48 | 999px |
| 47 | نص بارز | وردك كل يوم: ٢٠ آية | Your daily portion: 20 ayahs |  | IBM Plex Sans Arabic 16px / 900 | #35302B | #EADACB | 225، 645، 124×24 |  |
| 48 | نص | وردك: من موضعك الحالي (سورة ٱلْفَاتِحَةِ، الآية ١) ﴿بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ﴾ إلى سورة البَقَرَةِ، الآية ١٣ | Your portion: from where you are (Surah Al-Faatiha, ayah 1) to Surah Al-Baqara, ayah 13 |  | IBM Plex Sans Arabic 15.68px / 700 | #26221F | #EADACB | 41، 675، 309×61 |  |
| 49 | نص | من صفحة ١ إلى صفحة ٣. | From page 1 to page 3. |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #EADACB | 41، 736، 309×25 |  |
| 50 | زر | حفظ | Save | المصحف: الرئيسية | IBM Plex Sans Arabic 17.28px / 700 | #FBF8F2 | #463F39 شفافية 53 | 201، 749، 164×60 | 16px |
| 51 | زر | إلغاء | Cancel | المصحف: الرئيسية | IBM Plex Sans Arabic 17.28px / 700 | #26221F | #F3EDE3 | 25، 749، 166×60 | 16px |

### 28. مراجعة الحُفّاظ

- الغرض: خمسة برامج مراجعة.
- يُفتح من: المصحف ← مراجعة الحُفّاظ.
- الرجوع: «→ رجوع» إلى المصحف.
- السلوك: اختيار برنامج يفتح شرحه وجدوله.
- الصور: screens/28-huffaz--ar.webp، screens/28-huffaz--dark.webp، screens/28-huffaz--en.webp، screens/28-huffaz-2--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | مراجعة الحُفّاظ | Hifz review |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | فقرة | برامج ختمة مراجعة لمن حفظ القرآن ويريد أن يثبّت حفظه ولا ينساه. اختر البرنامج الذي يناسب وقتك وقوة حفظك، وابدأه، وهنحسب لك مراجعة كل يوم ونتابع تقدمك يومًا بيوم. | Revision plans for those who memorized the Quran and want to keep it firm. Choose the plan that fits your time and strength, and we will work out each day's review and follow your progress. |  | IBM Plex Sans Arabic 14.72px / 600 | #544D45 | #F5F0E6 | 27، 162، 337×115 |  |
| 8 | زر | ١ صاحب الخمس ٥ أجزاء كل يوم · ختمة كل ٦ أيام للحافظ المتقن الذي يريد ألا ينسى ‹ | 1 Five juz a day 5 juz a day · a khatma every 6 days For the firm hafiz who wants never to forget ‹ | برنامج مراجعة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 291، 341×101 | 16px |
| 9 | نص | ١ | 1 |  | IBM Plex Sans Arabic 15.2px / 700 | #F2D5C7 | #35302B | 311، 321، 40×40 | 50% |
| 10 | نص بارز | صاحب الخمس | Five juz a day |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #F3EDE3 | 56، 305، 244×26 |  |
| 11 | نص صغير | ٥ أجزاء كل يوم · ختمة كل ٦ أيام | 5 juz a day · a khatma every 6 days |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 331، 244×23 |  |
| 12 | نص صغير | للحافظ المتقن الذي يريد ألا ينسى | For the firm hafiz who wants never to forget |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 354، 244×23 |  |
| 13 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 330، 7×22 |  |
| 14 | زر | ٢ فمي بشوق نحو ٤ أجزاء ونصف كل يوم · ختمة في ٧ أيام تحزيب السلف لختمة كل أسبوع ‹ | 2 Seven-day khatma About 4.5 juz a day · a khatma in 7 days The early generations' division for a weekly khatma ‹ | برنامج مراجعة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 401، 341×101 | 16px |
| 15 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 15.2px / 700 | #F2D5C7 | #35302B | 311، 431، 40×40 | 50% |
| 16 | نص بارز | فمي بشوق | Seven-day khatma |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #F3EDE3 | 56، 415، 244×26 |  |
| 17 | نص صغير | نحو ٤ أجزاء ونصف كل يوم · ختمة في ٧ أيام | About 4.5 juz a day · a khatma in 7 days |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 441، 244×23 |  |
| 18 | نص صغير | تحزيب السلف لختمة كل أسبوع | The early generations' division for a weekly khatma |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 464، 244×23 |  |
| 19 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 441، 7×22 |  |
| 20 | زر | ٣ ختمة العشر ٣ أجزاء كل يوم · ختمة كل ١٠ أيام ثلاث ختمات في الشهر، لتثبيت الحفظ الجديد ‹ | 3 Ten-day khatma 3 juz a day · a khatma every 10 days Three khatmas a month, to firm up new memorization ‹ | برنامج مراجعة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 512، 341×101 | 16px |
| 21 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 15.2px / 700 | #F2D5C7 | #35302B | 311، 542، 40×40 | 50% |
| 22 | نص بارز | ختمة العشر | Ten-day khatma |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #F3EDE3 | 56، 526، 244×26 |  |
| 23 | نص صغير | ٣ أجزاء كل يوم · ختمة كل ١٠ أيام | 3 juz a day · a khatma every 10 days |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 552، 244×23 |  |
| 24 | نص صغير | ثلاث ختمات في الشهر، لتثبيت الحفظ الجديد | Three khatmas a month, to firm up new memorization |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 575، 244×23 |  |
| 25 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 551، 7×22 |  |
| 26 | زر | ٤ ختمة النصف شهر جزآن كل يوم · ختمة كل ١٥ يومًا ختمتان في الشهر، توازن طيب ‹ | 4 Half-month khatma 2 juz a day · a khatma every 15 days Two khatmas a month, a good balance ‹ | برنامج مراجعة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 622، 341×101 | 16px |
| 27 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 15.2px / 700 | #F2D5C7 | #35302B | 311، 652، 40×40 | 50% |
| 28 | نص بارز | ختمة النصف شهر | Half-month khatma |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #F3EDE3 | 56، 636، 244×26 |  |
| 29 | نص صغير | جزآن كل يوم · ختمة كل ١٥ يومًا | 2 juz a day · a khatma every 15 days |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 662، 244×23 |  |
| 30 | نص صغير | ختمتان في الشهر، توازن طيب | Two khatmas a month, a good balance |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 685، 244×23 |  |
| 31 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 662، 7×22 |  |
| 32 | زر | ٥ ختمة الشهر جزء واحد كل يوم · ختمة كل ٣٠ يومًا أخف البرامج وأثبتها للمشغول ‹ | 5 Monthly khatma 1 juz a day · a khatma every 30 days The lightest and steadiest plan for busy people ‹ | برنامج مراجعة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 733، 341×101 | 16px |
| 33 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 15.2px / 700 | #F2D5C7 | #35302B | 311، 763، 40×40 | 50% |
| 34 | نص بارز | ختمة الشهر | Monthly khatma |  | IBM Plex Sans Arabic 16.8px / 700 | #35302B | #F3EDE3 | 56، 747، 244×26 |  |
| 35 | نص صغير | جزء واحد كل يوم · ختمة كل ٣٠ يومًا | 1 juz a day · a khatma every 30 days |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 773، 244×23 |  |
| 36 | نص صغير | أخف البرامج وأثبتها للمشغول | The lightest and steadiest plan for busy people |  | IBM Plex Sans Arabic 13.28px / 600 | #544D45 | #F3EDE3 | 56، 796، 244×23 |  |
| 37 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #783724 | #F3EDE3 | 39، 772، 7×22 |  |

### 29. برنامج مراجعة

- الغرض: شرح البرنامج وجدول أيامه.
- يُفتح من: اختيار برنامج.
- الرجوع: «→ رجوع» إلى البرامج.
- السلوك: الضغط على يوم يسجله أو يلغيه.
- الصور: screens/29-huffaz-detail--ar.webp، screens/29-huffaz-detail--dark.webp، screens/29-huffaz-detail--en.webp، screens/29-huffaz-detail-2--ar.webp، screens/29-huffaz-detail-2--dark.webp، screens/29-huffaz-detail-2--en.webp، screens/29-huffaz-detail-3--ar.webp، screens/29-huffaz-detail-3--dark.webp، screens/29-huffaz-detail-3--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | صاحب الخمس | Five juz a day |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | مراجعة الحُفّاظ | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | عنوان فرعي | صاحب الخمس | Five juz a day |  | IBM Plex Sans Arabic 20.8px / 700 | #35302B | #F5F0E6 | 27، 164، 337×33 |  |
| 8 | نص | ختمة كل ٦ أيام | a khatma every 6 days |  | IBM Plex Sans Arabic 14.08px / 700 | #783724 | #EADACB | 248، 205، 115×35 | 999px |
| 9 | نص | ٥ أجزاء كل يوم | 5 juz a day |  | IBM Plex Sans Arabic 14.08px / 700 | #783724 | #EADACB | 127، 205، 113×35 | 999px |
| 10 | فقرة | أقوى برامج المراجعة وأشهرها بين الحُفّاظ، ومقولتهم المشهورة: «من قرأ الخمسة لم ينسَ» — وهي مقولة حُفّاظ لا حديث عن النبي صلى الله عليه وسلم. تراجع خمسة أجزاء كل يوم فتختم القرآن كاملًا كل ستة أيام، وإن جعلت اليوم السابع راحة صارت ختمتك أسبوعية ثابتة. يناسب الحافظ المتقن الذي يريد أن يبقى حفظه حاضرًا لا يغيب. |  |  | IBM Plex Sans Arabic 16px / 400 | #26221F | #F3EDE3 | 43، 269، 305×230 |  |
| 11 | نص بارز | ابدأ البرنامج | Start plan |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #DACFBE | 41، 539، 309×30 |  |
| 12 | فقرة | ابدأه وهنحسب لك مراجعة كل يوم ونتابع تقدمك يومًا بيوم لحد ما تتم الختمة. | Start it and we will work out each day's review and follow your progress until the khatma is complete. |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #DACFBE | 41، 575، 309×52 |  |
| 13 | زر | ابدأ صاحب الخمس | Start: Five juz a day | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 700 | #F2D5C7 | #35302B | 41، 639، 309×50 | 999px |
| 14 | عنوان فرعي | جدول الأيام | Schedule |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، 722، 337×25 |  |
| 15 | زر | ١ اليوم ١ الأجزاء ١–٥ · من الفاتحة إلى النساء ١٤٧ | 1 Day 1 الأجزاء 1–5 · Al-Faatiha to النساء 147 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 757، 341×67 | 14px |
| 16 | نص | ١ | 1 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 773، 36×36 | 50% |
| 17 | نص بارز | اليوم ١ | Day 1 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 767، 266×24 |  |
| 18 | نص صغير | الأجزاء ١–٥ · من الفاتحة إلى النساء ١٤٧ | الأجزاء 1–5 · Al-Faatiha to النساء 147 |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 790، 266×24 |  |
| 19 | زر | ٢ اليوم ٢ الأجزاء ٦–١٠ · من النساء ١٤٨ إلى التوبة ٩٢ | 2 Day 2 الأجزاء 6–10 · النساء 148 to التوبة 92 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 832، 341×67 | 14px |
| 20 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 848، 36×36 | 50% |
| 21 | نص بارز | اليوم ٢ | Day 2 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 842، 266×24 |  |
| 22 | نص صغير | الأجزاء ٦–١٠ · من النساء ١٤٨ إلى التوبة ٩٢ | الأجزاء 6–10 · النساء 148 to التوبة 92 |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 866، 266×24 |  |
| 23 | زر | ٣ اليوم ٣ الأجزاء ١١–١٥ · من التوبة ٩٣ إلى الكهف ٧٤ | 3 Day 3 الأجزاء 11–15 · التوبة 93 to الكهف 74 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 908، 341×67 | 14px |
| 24 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 923، 36×36 | 50% |
| 25 | نص بارز | اليوم ٣ | Day 3 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 918، 266×24 |  |
| 26 | نص صغير | الأجزاء ١١–١٥ · من التوبة ٩٣ إلى الكهف ٧٤ | الأجزاء 11–15 · التوبة 93 to الكهف 74 |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 941، 266×24 |  |
| 27 | زر | ٤ اليوم ٤ الأجزاء ١٦–٢٠ · من الكهف ٧٥ إلى العنكبوت ٤٥ | 4 Day 4 الأجزاء 16–20 · الكهف 75 to العنكبوت 45 | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 983، 341×67 | 14px |
| 28 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 999، 36×36 | 50% |
| 29 | نص بارز | اليوم ٤ | Day 4 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 993، 266×24 |  |
| 30 | نص صغير | الأجزاء ١٦–٢٠ · من الكهف ٧٥ إلى العنكبوت ٤٥ | الأجزاء 16–20 · الكهف 75 to العنكبوت 45 |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 1017، 266×24 |  |
| 31 | زر | ٥ اليوم ٥ الأجزاء ٢١–٢٥ · من العنكبوت ٤٦ إلى آخر سورة الجاثية | 5 Day 5 الأجزاء 21–25 · العنكبوت 46 to end of Surah Al-Jaathiya | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1058، 341×91 | 14px |
| 32 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 1086، 36×36 | 50% |
| 33 | نص بارز | اليوم ٥ | Day 5 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 1068، 266×24 |  |
| 34 | نص صغير | الأجزاء ٢١–٢٥ · من العنكبوت ٤٦ إلى آخر سورة الجاثية | الأجزاء 21–25 · العنكبوت 46 to end of Surah Al-Jaathiya |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 1092، 266×48 |  |
| 35 | زر | ٦ اليوم ٦ الأجزاء ٢٦–٣٠ · من الأحقاف إلى آخر سورة الناس | 6 Day 6 الأجزاء 26–30 · Al-Ahqaf to end of Surah An-Naas | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 25، 1157، 341×67 | 14px |
| 36 | نص | ٦ | 6 |  | IBM Plex Sans Arabic 14.4px / 700 | #35302B | #DACFBE | 315، 1173، 36×36 | 50% |
| 37 | نص بارز | اليوم ٦ | Day 6 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 39، 1167، 266×24 |  |
| 38 | نص صغير | الأجزاء ٢٦–٣٠ · من الأحقاف إلى آخر سورة الناس | الأجزاء 26–30 · Al-Ahqaf to end of Surah An-Naas |  | IBM Plex Sans Arabic 13.6px / 600 | #544D45 | #F3EDE3 | 39، 1191، 266×24 |  |
| 39 | عنوان فرعي | خطة مراجعة مبسطة | A simple review plan |  | IBM Plex Sans Arabic 16.32px / 700 | #35302B | #F5F0E6 | 27، 1243، 337×25 |  |
| 40 | بند | اقرأ وردك غيبًا من حفظك، ولا تفتح المصحف إلا إذا تعثّرت، ثم أعد الموضع الذي تعثّرت فيه حتى يثبت. | Recite your portion from memory, and only open the Mushaf when you get stuck. Then repeat that place until it is firm. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #F3EDE3 | 43، 1287، 305×109 |  |
| 41 | بند | قسّم الأجزاء الخمسة على الصلوات الخمس: جزء بعد كل صلاة، فيتوزع الورد على يومك ولا يثقل عليك دفعة واحدة. | Spread the five juz over the five prayers, one after each, so it never feels heavy. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #F3EDE3 | 43، 1396، 305×109 |  |
| 42 | بند | علّم على المواضع التي تتعثر فيها كثيرًا، وكرّرها وحدها في آخر اليوم. | Mark the places where you often stumble and repeat them on their own at the end of the day. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #F3EDE3 | 43، 1504، 305×79 |  |
| 43 | بند | سمّع على شيخ أو صاحب حافظ مرة في الأسبوع، ولو جزءًا واحدًا من ختمتك، فالتسميع يكشف ما لا تكشفه القراءة وحدك. | Recite to a teacher or a fellow hafiz once a week, even a single juz. It reveals what reading alone does not. |  | IBM Plex Sans Arabic 15.36px / 400 | #26221F | #F3EDE3 | 43، 1583، 305×108 |  |

### 30. فضل قراءة القرآن

- الغرض: أحاديث في فضل القراءة.
- يُفتح من: المصحف ← فضل قراءة القرآن.
- الرجوع: «→ رجوع» إلى المصحف.
- السلوك: «المرجع» و«السند» يُفتحان بالضغط.
- الصور: screens/30-fadl-quran--ar.webp، screens/30-fadl-quran--dark.webp، screens/30-fadl-quran--en.webp، screens/30-fadl-quran-2--ar.webp، screens/30-fadl-quran-2--dark.webp، screens/30-fadl-quran-2--en.webp، screens/30-fadl-quran-3--ar.webp، screens/30-fadl-quran-3--dark.webp، screens/30-fadl-quran-3--en.webp، screens/30-fadl-quran-4--ar.webp، screens/30-fadl-quran-4--dark.webp، screens/30-fadl-quran-4--en.webp، screens/30-fadl-quran-5--ar.webp، screens/30-fadl-quran-5--dark.webp، screens/30-fadl-quran-5--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | القائمة | Menu | القائمة الجانبية | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 286، 9، 94×40 | 999px |
| 2 | نص | القائمة | Menu |  | IBM Plex Sans Arabic 14.4px / 600 | #35302B | #F3EDE3 | 299، 18، 38×22 |  |
| 3 | فقرة | الأربعاء، ٢١ رجب ١٤٤٨ هـ | Wednesday, Rajab 21, 1448 AH |  | IBM Plex Sans Arabic 13.26px / 600 | #783724 | #E8E1D5 | 64، 19، 214×21 |  |
| 4 | زر | [الرجوع للشاشة الرئيسية] |  | الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F3EDE3 | 10، 6، 46×46 | 999px |
| 5 | نص | فضل قراءة القرآن | Virtue of reciting the Quran |  | Aref Ruqaa 21.6px / 700 | #35302B | #E8E1D5 | 10، 54، 371×32 |  |
| 6 | زر | → رجوع | ← Back | المصحف: الرئيسية | IBM Plex Sans Arabic 14.08px / 700 | #35302B | #F3EDE3 | 287، 117، 79×39 | 999px |
| 7 | نص | ١ | 1 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 177، 34×34 | 50% |
| 8 | نص | الحديث الأول | First hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 226، 181، 79×26 |  |
| 9 | فقرة | عن عثمان بن عفان رضي الله عنه عن رسول الله صلى الله عليه وسلم قال: «خيركم من تعلم القرآن وعلمه». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 215، 309×126 |  |
| 10 | فقرة | رواه البخاري (٥٠٢٧) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 351، 309×37 |  |
| 11 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 397، 97×40 | 999px |
| 12 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 397، 91×40 | 999px |
| 13 | نص | ٢ | 2 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 478، 34×34 | 50% |
| 14 | نص | الحديث الثاني | Second hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 226، 482، 79×26 |  |
| 15 | فقرة | عن أبي أمامة الباهلي رضي الله عنه قال: سمعت رسول الله صلى الله عليه وسلم يقول: «اقرؤوا القرآن، فإنه يأتي يوم القيامة شفيعًا لأصحابه، اقرؤوا الزهراوين: البقرة وسورة آل عمران، فإنهما تأتيان يوم القيامة كأنهما غمامتان، أو كأنهما غيايتان، أو كأنهما فرقان من طير صواف، تحاجان عن أصحابهما، اقرؤوا سورة البقرة، فإن أخذها بركة، وتركها حسرة، ولا تستطيعها البطلة». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 516، 309×378 |  |
| 16 | فقرة | رواه مسلم (٨٠٤) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 904، 309×37 |  |
| 17 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 950، 97×40 | 999px |
| 18 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 950، 91×40 | 999px |
| 19 | نص | ٣ | 3 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 1031، 34×34 | 50% |
| 20 | نص | الحديث الثالث | Third hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 219، 1035، 87×26 |  |
| 21 | فقرة | عن عبد الله بن مسعود رضي الله عنه قال: قال رسول الله صلى الله عليه وسلم: «من قرأ حرفًا من كتاب الله فله به حسنة، والحسنة بعشر أمثالها، لا أقول الم حرف، ولكن ألف حرف ولام حرف وميم حرف». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 1069، 309×210 |  |
| 22 | فقرة | رواه الترمذي (٢٩١٠) وقال: حسن صحيح |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 1289، 309×37 |  |
| 23 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 1335، 97×40 | 999px |
| 24 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 1335، 91×40 | 999px |
| 25 | نص | ٤ | 4 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 1416، 34×34 | 50% |
| 26 | نص | الحديث الرابع | Fourth hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 224، 1420، 81×26 |  |
| 27 | فقرة | عن عائشة رضي الله عنها قالت: قال رسول الله صلى الله عليه وسلم: «الماهر بالقرآن مع السفرة الكرام البررة، والذي يقرأ القرآن ويتتعتع فيه، وهو عليه شاق، له أجران». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 1454، 309×168 |  |
| 28 | فقرة | متفق عليه، البخاري (٤٩٣٧) ومسلم (٧٩٨) واللفظ لمسلم |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 1632، 309×65 |  |
| 29 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 1706، 97×40 | 999px |
| 30 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 1706، 91×40 | 999px |
| 31 | نص | ٥ | 5 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 1787، 34×34 | 50% |
| 32 | نص | الحديث الخامس | Fifth hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 206، 1791، 99×26 |  |
| 33 | فقرة | عن عبد الله بن عمرو رضي الله عنهما قال: قال رسول الله صلى الله عليه وسلم: «يقال لصاحب القرآن: اقرأ، وارتق، ورتل كما كنت ترتل في الدنيا، فإن منزلك عند آخر آية تقرؤها». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 1825، 309×168 |  |
| 34 | فقرة | رواه أبو داود (١٤٦٤) والترمذي (٢٩١٤) وقال: حسن صحيح |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 2003، 309×65 |  |
| 35 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 2076، 97×40 | 999px |
| 36 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 2076، 91×40 | 999px |
| 37 | نص | ٦ | 6 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 2157، 34×34 | 50% |
| 38 | نص | الحديث السادس | Sixth hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 205، 2161، 101×26 |  |
| 39 | فقرة | عن أبي موسى الأشعري رضي الله عنه قال: قال رسول الله صلى الله عليه وسلم: «مثل المؤمن الذي يقرأ القرآن كمثل الأترجة، ريحها طيب وطعمها طيب، ومثل المؤمن الذي لا يقرأ القرآن كمثل التمرة، لا ريح لها وطعمها حلو، ومثل المنافق الذي يقرأ القرآن مثل الريحانة، ريحها طيب وطعمها مر، ومثل المنافق الذي لا يقرأ القرآن كمثل الحنظلة، ليس لها ريح وطعمها مر». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 2195، 309×336 |  |
| 40 | فقرة | متفق عليه، البخاري (٥٤٢٧) ومسلم (٧٩٧) |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 2541، 309×37 |  |
| 41 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 2587، 97×40 | 999px |
| 42 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 2587، 91×40 | 999px |
| 43 | نص | ٧ | 7 |  | IBM Plex Sans Arabic 14.72px / 700 | #F2D5C7 | #35302B | 315، 2668، 34×34 | 50% |
| 44 | نص | الحديث السابع | Seventh hadith |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #F3EDE3 | 216، 2672، 89×26 |  |
| 45 | فقرة | عن عبد الله بن عمر رضي الله عنهما عن النبي صلى الله عليه وسلم قال: «لا حسد إلا في اثنتين: رجل آتاه الله القرآن، فهو يقوم به آناء الليل وآناء النهار، ورجل آتاه الله مالًا، فهو ينفقه آناء الليل وآناء النهار». |  |  | Amiri Quran 19.52px / 400 | #26221F | #F3EDE3 | 41، 2706، 309×210 |  |
| 46 | فقرة | متفق عليه، البخاري (٥٠٢٥) ومسلم (٨١٥) واللفظ لمسلم |  |  | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 2926، 309×65 |  |
| 47 | رابط | المرجع | Reference | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 140، 3000، 97×40 | 999px |
| 48 | رابط | السند | Chain | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.4px / 700 | #783724 | #F3EDE3 | 41، 3000، 91×40 | 999px |

### 31. القراءة: الفاتحة

- الغرض: صفحة المصحف مع أدوات الخط والإضاءة.
- يُفتح من: اختيار السورة من الفهرس.
- الرجوع: سهم الرجوع فوق يعود إلى المصحف.
- السلوك: الأدوات تختفي وحدها وترجع بلمسة. السحب يقلب الصفحة. الضغط الطويل على آية يحفظ علامة.
- الصور: screens/31-reader-fatiha--ar.webp، screens/31-reader-fatiha--dark.webp، screens/31-reader-fatiha--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | [علاماتك المرجعية: حفظ مكانك أو الرجوع لعلامة] |  | علامات المصحف | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 332، 6، 48×48 | 14px |
| 2 | زر | [بحث في المصحف بالسورة أو الكلمة] |  | البحث في المصحف | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 282، 6، 48×48 | 14px |
| 3 | زر | [فتح القائمة] |  | القائمة الجانبية | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 232، 6، 48×48 | 14px |
| 4 | نص بارز | سورة ٱلْفَاتِحَةِ | Surah Al-Faatiha |  | Aref Ruqaa 17.92px / 700 | #000000 شفافية 0 | #F2D5C7 شفافية 201 | 64، 8، 162×26 |  |
| 5 | نص صغير | · |  |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 64، 34، 162×17 |  |
| 6 | نص | صفحة ١ من ٦٠٤ | Page 1 of 604 |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 152، 33، 72×18 |  |
| 7 | نص | الورد ٧ من ٢٠ آية | Portion 7 of 20 ayahs |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 67، 33، 75×18 |  |
| 8 | زر | [الرجوع لفهرس السور] |  | المصحف: الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 10، 6، 48×48 | 14px |
| 9 | نص | الجزء ١ |  |  | IBM Plex Sans Arabic 12.8px / 700 | #783724 | #F5F0E6 | 335، 28، 32×19 |  |
| 10 | نص | ٱلْفَاتِحَةِ |  |  | Aref Ruqaa 15.2px / 700 | #35302B | #F5F0E6 | 23، 27، 31×22 |  |
| 11 | نص | نزولها |  |  | IBM Plex Sans Arabic 11.408px / 700 | #783724 | #3246D0 شفافية 138 | 298، 75، 26×17 |  |
| 12 | نص | مكية |  |  | IBM Plex Sans Arabic 15.872px / 700 | #35302B | #3246D0 شفافية 138 | 296، 94، 30×23 |  |
| 13 | عنوان صفحة | سُورَةُ ٱلْفَاتِحَةِ |  |  | Aref Ruqaa 26.784px / 700 | #35302B | #3246D0 شفافية 138 | 143، 68، 103×39 |  |
| 14 | فقرة | ترتيبها ١ |  |  | IBM Plex Sans Arabic 11.904px / 700 | #783724 | #3246D0 شفافية 138 | 166، 106، 58×19 |  |
| 15 | نص | آياتها |  |  | IBM Plex Sans Arabic 11.408px / 700 | #783724 | #3246D0 شفافية 138 | 68، 75، 22×17 |  |
| 16 | نص | ٧ |  |  | IBM Plex Sans Arabic 15.872px / 700 | #35302B | #3246D0 شفافية 138 | 75، 94، 9×23 |  |
| 17 | نص | بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 140، 348×88 | 9px |
| 18 | نص | ﴿١﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 23، 140، 72×88 |  |
| 19 | نص | ٱلْحَمْدُ لِلَّهِ رَبِّ ٱلْعَٰلَمِينَ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 218، 348×88 | 9px |
| 20 | نص | ﴿٢﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 23، 218، 72×88 |  |
| 21 | نص | ٱلرَّحْمَٰنِ ٱلرَّحِيمِ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 119، 297، 250×88 | 9px |
| 22 | نص | ﴿٣﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 131، 297، 72×88 |  |
| 23 | نص | مَٰلِكِ يَوْمِ ٱلدِّينِ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 297، 348×167 | 9px |
| 24 | نص | ﴿٤﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 229، 375، 72×88 |  |
| 25 | نص | إِيَّاكَ نَعْبُدُ وَإِيَّاكَ نَسْتَعِينُ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 375، 348×167 | 9px |
| 26 | نص | ﴿٥﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 203، 454، 72×88 |  |
| 27 | نص | ٱهْدِنَا ٱلصِّرَٰطَ ٱلْمُسْتَقِيمَ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 454، 348×167 | 9px |
| 28 | نص | ﴿٦﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 185، 533، 72×88 |  |
| 29 | نص | صِرَٰطَ ٱلَّذِينَ أَنْعَمْتَ عَلَيْهِمْ غَيْرِ ٱلْمَغْضُوبِ عَلَيْهِمْ وَلَا ٱلضَّآلِّينَ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 21، 533، 348×245 | 9px |
| 30 | نص | ﴿٧﴾ |  |  | Amiri Quran 35.696px / 400 | #26221F | #F5F0E6 | 88، 690، 72×88 |  |
| 31 | نص | ١ |  |  | IBM Plex Sans Arabic 13.6px / 700 | #783724 | #F5F0E6 | 21، 800، 348×20 |  |
| 32 | زر | أ− | A− | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 252، 747، 38×40 | 9px |
| 33 | زر | ملاءمة الصفحة | Fit page | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #F2D5C7 | #35302B | 142، 747، 107×40 | 9px |
| 34 | زر | أ+ | A+ | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 100، 747، 38×40 | 9px |
| 35 | نص | إضاءة الصفحة | Page brightness |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #F3EDE3 شفافية 0.94 | 300، 797، 78×33 |  |
| 36 | نص صغير | داخل التطبيق | inside the app |  | IBM Plex Sans Arabic 10.88px / 600 | #544D45 | #F3EDE3 شفافية 0.94 | 300، 816، 78×15 |  |
| 37 | حقل | 100 |  | وظيفة داخل الشاشة نفسها | Arial 13.3333px / 400 | #101010 | #F3EDE3 شفافية 0.94 | 106، 797، 161×34 |  |
| 38 | زر | ١٠٠٪ | 100% | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 12، 794، 54×40 | 10px |

### 32. القراءة: البقرة

- الغرض: مثال لصفحة كاملة مع رأس السورة.
- يُفتح من: اختيار السورة من الفهرس.
- الرجوع: سهم الرجوع فوق.
- السلوك: آخر موضع يُحفظ وحده.
- الصور: screens/32-reader-baqarah--ar.webp، screens/32-reader-baqarah--dark.webp، screens/32-reader-baqarah--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | زر | [علاماتك المرجعية: حفظ مكانك أو الرجوع لعلامة] |  | علامات المصحف | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 332، 6، 48×48 | 14px |
| 2 | زر | [بحث في المصحف بالسورة أو الكلمة] |  | البحث في المصحف | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 282، 6، 48×48 | 14px |
| 3 | زر | [فتح القائمة] |  | القائمة الجانبية | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 232، 6، 48×48 | 14px |
| 4 | نص بارز | سورة البَقَرَةِ | Surah Al-Baqara |  | Aref Ruqaa 17.92px / 700 | #000000 شفافية 0 | #F2D5C7 شفافية 201 | 64، 8، 162×26 |  |
| 5 | نص صغير | · |  |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 64، 34، 162×17 |  |
| 6 | نص | صفحة ٢ من ٦٠٤ | Page 2 of 604 |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 151، 33، 75×18 |  |
| 7 | نص | الورد ١٢ من ٢٠ آية | Portion 12 of 20 ayahs |  | IBM Plex Sans Arabic 11.84px / 600 | #CFC7BA | #463E37 شفافية 55 | 64، 33، 78×18 |  |
| 8 | زر | [الرجوع لفهرس السور] |  | المصحف: الرئيسية | IBM Plex Sans Arabic 13.3333px / 400 | #F5F0E7 | #463E37 شفافية 55 | 10، 6، 48×48 | 14px |
| 9 | نص | الجزء ١ |  |  | IBM Plex Sans Arabic 12.8px / 700 | #783724 | #F5F0E6 | 335، 28، 32×19 |  |
| 10 | نص | البَقَرَةِ |  |  | Aref Ruqaa 15.2px / 700 | #35302B | #F5F0E6 | 23، 27، 25×22 |  |
| 11 | نص | نزولها |  |  | IBM Plex Sans Arabic 11.408px / 700 | #783724 | #3246D0 شفافية 138 | 296، 75، 26×17 |  |
| 12 | نص | مدنية |  |  | IBM Plex Sans Arabic 15.872px / 700 | #35302B | #3246D0 شفافية 138 | 290، 94، 36×23 |  |
| 13 | عنوان صفحة | سُورَةُ البَقَرَةِ |  |  | Aref Ruqaa 26.784px / 700 | #35302B | #3246D0 شفافية 138 | 149، 68، 93×39 |  |
| 14 | فقرة | ترتيبها ٢ |  |  | IBM Plex Sans Arabic 11.904px / 700 | #783724 | #3246D0 شفافية 138 | 165، 106، 60×19 |  |
| 15 | نص | آياتها |  |  | IBM Plex Sans Arabic 11.408px / 700 | #783724 | #3246D0 شفافية 138 | 71، 75، 22×17 |  |
| 16 | نص | ٢٨٦ |  |  | IBM Plex Sans Arabic 15.872px / 700 | #35302B | #3246D0 شفافية 138 | 69، 94، 25×23 |  |
| 17 | فقرة | بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 21، 145، 348×71 |  |
| 18 | نص | الٓمٓ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 257، 219، 112×80 | 9px |
| 19 | نص | ﴿١﴾ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 270، 219، 65×80 |  |
| 20 | نص | ذَٰلِكَ ٱلْكِتَٰبُ لَا رَيْبَ ۛ فِيهِ ۛ هُدًۭى لِّلْمُتَّقِينَ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 21، 219، 348×151 | 9px |
| 21 | نص | ﴿٢﴾ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 91، 290، 65×80 |  |
| 22 | نص | ٱلَّذِينَ يُؤْمِنُونَ بِٱلْغَيْبِ وَيُقِيمُونَ ٱلصَّلَوٰةَ وَمِمَّا رَزَقْنَٰهُمْ يُنفِقُونَ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 21، 290، 348×222 | 9px |
| 23 | نص | ﴿٣﴾ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 98، 433، 65×80 |  |
| 24 | نص | وَٱلَّذِينَ يُؤْمِنُونَ بِمَآ أُنزِلَ إِلَيْكَ وَمَآ أُنزِلَ مِن قَبْلِكَ وَبِٱلْءَاخِرَةِ هُمْ يُوقِنُونَ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 21، 433، 348×294 | 9px |
| 25 | نص | ﴿٤﴾ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 304، 646، 65×80 |  |
| 26 | نص | أُو۟لَٰٓئِكَ عَلَىٰ هُدًۭى مِّن رَّبِّهِمْ ۖ وَأُو۟لَٰٓئِكَ هُمُ ٱلْمُفْلِحُونَ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 21، 646، 348×151 | 9px |
| 27 | نص | ﴿٥﴾ |  |  | Amiri Quran 32.368px / 400 | #26221F | #F5F0E6 | 65، 718، 65×80 |  |
| 28 | نص | ٢ |  |  | IBM Plex Sans Arabic 13.6px / 700 | #783724 | #F5F0E6 | 21، 800، 348×20 |  |
| 29 | زر | أ− | A− | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 252، 747، 38×40 | 9px |
| 30 | زر | ملاءمة الصفحة | Fit page | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #F2D5C7 | #35302B | 142، 747، 107×40 | 9px |
| 31 | زر | أ+ | A+ | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 14.08px / 700 | #26221F | #DACFBE | 100، 747، 38×40 | 9px |
| 32 | نص | إضاءة الصفحة | Page brightness |  | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #F3EDE3 شفافية 0.94 | 300، 797، 78×33 |  |
| 33 | نص صغير | داخل التطبيق | inside the app |  | IBM Plex Sans Arabic 10.88px / 600 | #544D45 | #F3EDE3 شفافية 0.94 | 300، 816، 78×15 |  |
| 34 | حقل | 100 |  | وظيفة داخل الشاشة نفسها | Arial 13.3333px / 400 | #101010 | #F3EDE3 شفافية 0.94 | 106، 797، 161×34 |  |
| 35 | زر | ١٠٠٪ | 100% | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.6px / 700 | #35302B | #DACFBE | 12، 794، 54×40 | 10px |

### 33. علامات المصحف

- الغرض: ثلاث علامات: ذهبية، وزمردية، وعنابية.
- يُفتح من: أيقونة العلامة في شريط القراءة.
- الرجوع: علامة ✕.
- السلوك: يمكن تغيير اسم كل علامة.
- الصور: screens/33-bookmarks-sheet--ar.webp، screens/33-bookmarks-sheet--dark.webp، screens/33-bookmarks-sheet--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | عنوان فرعي | علاماتك المرجعية | Your bookmarks |  | Aref Ruqaa 20.8px / 700 | #35302B | #F3EDE3 | 66، 482، 308×31 |  |
| 2 | زر | ✕ |  | القراءة: البقرة | IBM Plex Sans Arabic 16.32px / 700 | #783724 | #EADACB | 16، 478، 40×40 | 12px |
| 3 | فقرة | مكانك الحالي: سورة البَقَرَةِ، الآية ١ · صفحة ٢ — اضغط على علامة لحفظه فيها. | مكانك الحالي: سورة البَقَرَةِ، الآية 1 · صفحة 2 — اضغط على علامة لحفظه فيها. |  | IBM Plex Sans Arabic 13.92px / 600 | #544D45 | #F3EDE3 | 18، 520، 354×53 |  |
| 4 | زر | [حفظ مكانك الحالي في العلامة الذهبية، وهي فاضية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #F5F0E6 | 17، 586، 356×72 | 16px |
| 5 | نص بارز | العلامة الذهبية | Gold bookmark |  | IBM Plex Sans Arabic 15.52px / 700 | #26221F | #F5F0E6 | 221، 600، 92×23 |  |
| 6 | زر | [تعديل اسم العلامة الذهبية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F5F0E6 | 185، 595، 34×34 | 50% |
| 7 | نص صغير | فاضية — اضغط لحفظ مكانك هنا | Empty. Tap to save your place here |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #F5F0E6 | 28، 629، 285×20 |  |
| 8 | زر | [حفظ مكانك الحالي في العلامة الزمردية، وهي فاضية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #F5F0E6 | 17، 668، 356×72 | 16px |
| 9 | نص بارز | العلامة الزمردية | Emerald bookmark |  | IBM Plex Sans Arabic 15.52px / 700 | #26221F | #F5F0E6 | 219، 682، 94×23 |  |
| 10 | زر | [تعديل اسم العلامة الزمردية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F5F0E6 | 183، 677، 34×34 | 50% |
| 11 | نص صغير | فاضية — اضغط لحفظ مكانك هنا | Empty. Tap to save your place here |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #F5F0E6 | 28، 711، 285×20 |  |
| 12 | زر | [حفظ مكانك الحالي في العلامة العنابية، وهي فاضية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #000000 | #F5F0E6 | 17، 749، 356×72 | 16px |
| 13 | نص بارز | العلامة العنابية | Burgundy bookmark |  | IBM Plex Sans Arabic 15.52px / 700 | #26221F | #F5F0E6 | 224، 764، 89×23 |  |
| 14 | زر | [تعديل اسم العلامة العنابية] |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 13.3333px / 400 | #783724 | #F5F0E6 | 188، 758، 34×34 | 50% |
| 15 | نص صغير | فاضية — اضغط لحفظ مكانك هنا | Empty. Tap to save your place here |  | IBM Plex Sans Arabic 13.12px / 600 | #544D45 | #F5F0E6 | 28، 792، 285×20 |  |

### 34. البحث في المصحف

- الغرض: بحث باسم سورة أو رقمها أو كلمة من آية.
- يُفتح من: أيقونة البحث في شريط القراءة.
- الرجوع: علامة ✕.
- السلوك: النتيجة تنقل إلى الآية.
- الصور: screens/34-mushaf-search--ar.webp، screens/34-mushaf-search--dark.webp، screens/34-mushaf-search--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | حقل | الكهف |  | وظيفة داخل الشاشة نفسها | IBM Plex Sans Arabic 16px / 400 | #26221F | #F3EDE3 | 64، 15، 272×44 |  |
| 2 | زر | ✕ |  | القراءة: البقرة | IBM Plex Sans Arabic 16.32px / 700 | #783724 | #EADACB | 20، 17، 40×40 | 12px |
| 3 | فقرة | سورة واحدة | 1 surah |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #E8E1D5 شفافية 245 | 16، 88، 358×26 |  |
| 4 | زر | ١٨ الكَهۡفِ مكية · آياتها ١١٠ آية · صفحة ٢٩٣ ‹ | 18 Al-Kahf Meccan · 110 ayahs · page 293 ‹ | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #E8E1D5 شفافية 245 | 14، 122، 362×71 | 12px |
| 5 | نص | ١٨ | 18 |  | IBM Plex Sans Arabic 15.2px / 700 | #35302B | #DACFBE | 328، 136، 42×42 | 50% |
| 6 | نص | الكَهۡفِ | Al-Kahf |  | IBM Plex Sans Arabic 17.28px / 700 | #35302B | #E8E1D5 شفافية 245 | 40، 133، 275×27 |  |
| 7 | نص | مكية · آياتها ١١٠ آية · صفحة ٢٩٣ | Meccan · 110 ayahs · page 293 |  | IBM Plex Sans Arabic 12.8px / 600 | #544D45 | #E8E1D5 شفافية 245 | 40، 161، 275×20 |  |
| 8 | نص | ‹ |  |  | IBM Plex Sans Arabic 21.6px / 400 | #544D45 | #E8E1D5 شفافية 245 | 20، 146، 7×22 |  |
| 9 | فقرة | آيات فيها «الكهف» — ٤ نتائج | Ayahs containing "Al-Kahf": 4 results |  | IBM Plex Sans Arabic 14.72px / 700 | #783724 | #E8E1D5 شفافية 245 | 16، 207، 358×26 |  |
| 10 | زر | سورة الكَهۡفِ · الآية ٩ · صفحة ٢٩٤ أَمْ حَسِبْتَ أَنَّ أَصْحَٰبَ ٱلْكَهْفِ وَٱلرَّقِيمِ كَانُوا۟ مِنْ ءَايَٰتِنَا عَجَبًا | Surah Al-Kahf · Ayah 9 · page 294 أَمْ حَسِبْتَ أَنَّ أَصْحَٰبَ ٱلْكَهْفِ وَٱلرَّقِيمِ كَانُوا۟ مِنْ ءَايَٰتِنَا عَجَبًا | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 14، 241، 362×140 | 16px |
| 11 | نص | سورة الكَهۡفِ · الآية ٩ · صفحة ٢٩٤ | Surah Al-Kahf · Ayah 9 · page 294 |  | IBM Plex Sans Arabic 13.44px / 700 | #35302B | #F3EDE3 | 30، 254، 330×22 |  |
| 12 | نص | أَمْ حَسِبْتَ أَنَّ أَصْحَٰبَ وَٱلرَّقِيمِ كَانُوا۟ مِنْ ءَايَٰتِنَا عَجَبًا |  |  | Amiri Quran 20.48px / 400 | #26221F | #F3EDE3 | 30، 279، 330×88 |  |
| 13 | mark | ٱلْكَهْفِ |  |  | Amiri Quran 20.48px / 400 | #26221F | #EADACB | 149، 276، 56×50 | 6px |
| 14 | زر | سورة الكَهۡفِ · الآية ١٠ · صفحة ٢٩٤ إِذْ أَوَى ٱلْفِتْيَةُ إِلَى ٱلْكَهْفِ فَقَالُوا۟ رَبَّنَآ ءَاتِنَا مِن لَّدُنكَ رَحْمَةًۭ وَهَيِّئْ لَنَا مِنْ أَمْرِنَا رَشَدًۭا | Surah Al-Kahf · Ayah 10 · page 294 إِذْ أَوَى ٱلْفِتْيَةُ إِلَى ٱلْكَهْفِ فَقَالُوا۟ رَبَّنَآ ءَاتِنَا مِن لَّدُنكَ رَحْمَةًۭ وَهَيِّئْ لَنَا مِنْ أَمْرِنَا رَشَدًۭا | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 14، 390، 362×140 | 16px |
| 15 | نص | سورة الكَهۡفِ · الآية ١٠ · صفحة ٢٩٤ | Surah Al-Kahf · Ayah 10 · page 294 |  | IBM Plex Sans Arabic 13.44px / 700 | #35302B | #F3EDE3 | 30، 403، 330×22 |  |
| 16 | نص | إِذْ أَوَى ٱلْفِتْيَةُ إِلَى فَقَالُوا۟ رَبَّنَآ ءَاتِنَا مِن لَّدُنكَ رَحْمَةًۭ وَهَيِّئْ لَنَا مِنْ أَمْرِنَا رَشَدًۭا |  |  | Amiri Quran 20.48px / 400 | #26221F | #F3EDE3 | 30، 427، 330×88 |  |
| 17 | mark | ٱلْكَهْفِ |  |  | Amiri Quran 20.48px / 400 | #26221F | #EADACB | 172، 424، 56×50 | 6px |
| 18 | زر | سورة الكَهۡفِ · الآية ١١ · صفحة ٢٩٤ فَضَرَبْنَا عَلَىٰٓ ءَاذَانِهِمْ فِى ٱلْكَهْفِ سِنِينَ عَدَدًۭا | Surah Al-Kahf · Ayah 11 · page 294 فَضَرَبْنَا عَلَىٰٓ ءَاذَانِهِمْ فِى ٱلْكَهْفِ سِنِينَ عَدَدًۭا | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 14، 538، 362×96 | 16px |
| 19 | نص | سورة الكَهۡفِ · الآية ١١ · صفحة ٢٩٤ | Surah Al-Kahf · Ayah 11 · page 294 |  | IBM Plex Sans Arabic 13.44px / 700 | #35302B | #F3EDE3 | 30، 551، 330×22 |  |
| 20 | نص | فَضَرَبْنَا عَلَىٰٓ ءَاذَانِهِمْ فِى سِنِينَ عَدَدًۭا |  |  | Amiri Quran 20.48px / 400 | #26221F | #F3EDE3 | 30، 576، 330×44 |  |
| 21 | mark | ٱلْكَهْفِ |  |  | Amiri Quran 20.48px / 400 | #26221F | #EADACB | 153، 573، 56×50 | 6px |
| 22 | زر | سورة الكَهۡفِ · الآية ١٦ · صفحة ٢٩٥ وَإِذِ ٱعْتَزَلْتُمُوهُمْ وَمَا يَعْبُدُونَ إِلَّا ٱللَّهَ فَأْوُۥٓا۟ إِلَى ٱلْكَهْفِ يَنشُرْ لَكُمْ رَبُّكُم مِّن رَّحْمَتِهِۦ وَيُهَيِّئْ لَكُم مِّنْ أَمْرِكُم مِّرْفَقًۭا | Surah Al-Kahf · Ayah 16 · page 295 وَإِذِ ٱعْتَزَلْتُمُوهُمْ وَمَا يَعْبُدُونَ إِلَّا ٱللَّهَ فَأْوُۥٓا۟ إِلَى ٱلْكَهْفِ يَنشُرْ لَكُمْ رَبُّكُم مِّن رَّحْمَتِهِۦ وَيُهَيِّئْ لَكُم مِّنْ أَمْرِكُم مِّرْفَقًۭا | القراءة: البقرة | IBM Plex Sans Arabic 13.3333px / 400 | #26221F | #F3EDE3 | 14، 643، 362×184 | 16px |
| 23 | نص | سورة الكَهۡفِ · الآية ١٦ · صفحة ٢٩٥ | Surah Al-Kahf · Ayah 16 · page 295 |  | IBM Plex Sans Arabic 13.44px / 700 | #35302B | #F3EDE3 | 30، 656، 330×22 |  |
| 24 | نص | وَإِذِ ٱعْتَزَلْتُمُوهُمْ وَمَا يَعْبُدُونَ إِلَّا ٱللَّهَ فَأْوُۥٓا۟ إِلَى يَنشُرْ لَكُمْ رَبُّكُم مِّن رَّحْمَتِهِۦ وَيُهَيِّئْ لَكُم مِّنْ أَمْرِكُم مِّرْفَقًۭا |  |  | Amiri Quran 20.48px / 400 | #26221F | #F3EDE3 | 30، 680، 330×132 |  |
| 25 | mark | ٱلْكَهْفِ |  |  | Amiri Quran 20.48px / 400 | #26221F | #EADACB | 304، 721، 56×50 | 6px |

## التثبيت والتحديث والإشعارات

### 35. خطوات التثبيت: كمبيوتر

- الغرض: تظهر إذا لم يفتح المتصفح نافذة التثبيت بنفسه.
- يُفتح من: «ثبّت التطبيق على جهازك» في الرئيسية.
- الرجوع: «تمام، فهمت» أو ✕.
- السلوك: الخطوات تختلف حسب المتصفح.
- الصور: screens/35-install-sheet--ar.webp، screens/35-install-sheet--dark.webp، screens/35-install-sheet--en.webp

العناصر بالترتيب من أول الصفحة:

| ترتيب | النوع | النص كما هو | English | يفتح | الخط والمقاس والوزن | لون النص | لون الخلفية | الموضع والمقاس | استدارة الحواف |
|---|---|---|---|---|---|---|---|---|---|
| 1 | عنوان صفحة | ثبّت «تِلاد» على شاشتك الرئيسية | Install Tilad on your home screen |  | IBM Plex Sans Arabic 18.24px / 700 | #35302B | #E8E1D5 | 71، 412، 236×60 |  |
| 2 | زر | ✕ |  | الرئيسية | IBM Plex Sans Arabic 16px / 400 | #544D45 | #F3EDE3 | 21، 423، 38×38 | 50% |
| 3 | فقرة | ثبّت «تِلاد» كتطبيق على جهازك من المتصفح: | Install Tilad as an app from your browser: |  | IBM Plex Sans Arabic 15.04px / 400 | #544D45 | #E8E1D5 | 21، 482، 348×29 |  |
| 4 | نص بارز | اضغط أيقونة التثبيت في شريط العنوان | Click the install icon in the address bar |  | IBM Plex Sans Arabic 16px / 700 | #26221F | #E8E1D5 | 23، 533، 277×26 |  |
| 5 | نص صغير | أو افتح قائمة المتصفح ⋮ ودوّر على خيار التثبيت. | Or open the browser menu ⋮ and look for the install option. |  | IBM Plex Sans Arabic 13.6px / 400 | #544D45 | #E8E1D5 | 23، 561، 277×24 |  |
| 6 | نص بارز | اختر «تثبيت تِلاد» | Choose "Install Tilad" |  | IBM Plex Sans Arabic 16px / 700 | #26221F | #E8E1D5 | 23، 614، 277×26 |  |
| 7 | نص صغير | هيظهر لك تأكيد التثبيت من المتصفح نفسه. | The browser will ask you to confirm. |  | IBM Plex Sans Arabic 13.6px / 400 | #544D45 | #E8E1D5 | 23، 642، 277×24 |  |
| 8 | نص بارز | أكّد «تثبيت» | Confirm "Install" |  | IBM Plex Sans Arabic 16px / 700 | #26221F | #E8E1D5 | 23، 695، 277×26 |  |
| 9 | نص صغير | «تِلاد» هيبقى تطبيق على جهازك يفتح في نافذته الخاصة. | Tilad becomes an app on your device that opens in its own window. |  | IBM Plex Sans Arabic 13.6px / 400 | #544D45 | #E8E1D5 | 23، 723، 277×24 |  |
| 10 | زر | تمام، فهمت | OK, got it | الرئيسية | IBM Plex Sans Arabic 16px / 700 | #35302B | #E8E1D5 | 21، 771، 348×53 | 16px |

### 45. خطوات التثبيت: آيفون

- الغرض: ثلاث خطوات لسفاري.
- يُفتح من: زر التثبيت على الآيفون.
- الرجوع: «تمام، فهمت» أو ✕.
- السلوك: محاكاة آيفون على الكمبيوتر.
- الصور: screens/45-install-iphone--ar.webp

### 46. خطوات التثبيت: أندرويد

- الغرض: ثلاث خطوات لكروم.
- يُفتح من: زر التثبيت على أندرويد إذا لم تفتح نافذة التثبيت.
- الرجوع: «تمام، فهمت» أو ✕.
- السلوك: محاكاة أندرويد على الكمبيوتر.
- الصور: screens/46-install-android--ar.webp

### 43. شريط التحديث

- الغرض: يخبر المستخدم أن نسخة أحدث جاهزة.
- يُفتح من: يظهر وحده بعد نزول نسخة جديدة.
- الرجوع: ✕ للتأجيل.
- السلوك: «حدّث الآن» يعيد فتح التطبيق بالنسخة الجديدة. لا يظهر في غير ذلك. أُظهر يدويًا للتصوير.
- الصور: screens/43-update-bar--ar.webp

### 44. طلب الإشعارات

- الغرض: يشرح الإشعارات قبل نافذة إذن الجهاز.
- يُفتح من: يظهر بعد ضغطة من المستخدم، ومن الإعدادات.
- الرجوع: «لاحقًا» أو ✕.
- السلوك: لا يظهر في أول فتح. أُظهر يدويًا للتصوير.
- الصور: screens/44-notif-sheet--ar.webp

## المقاسات الأخرى

### 50. تابلت: الرئيسية

- الغرض: مقاس 820×1180.
- السلوك: الخط أكبر والمحتوى بعرض الصفحة.
- الصور: screens/50-tablet-home--ar.webp

### 51. تابلت: بطاقة ذكر

- الغرض: مقاس 820×1180.
- السلوك: النص في وسط المساحة.
- الصور: screens/51-tablet-card--ar.webp

### 52. تابلت: القراءة

- الغرض: مقاس 820×1180.
- السلوك: حجم الصفحة يُضبط وحده.
- الصور: screens/52-tablet-reader--ar.webp

### 53. موبايل بالعرض: الرئيسية

- الغرض: مقاس 844×390.
- السلوك: الصفحة تتمرر.
- الصور: screens/53-landscape-home--ar.webp

### 54. موبايل بالعرض: بطاقة ذكر

- الغرض: مقاس 844×390.
- السلوك: زر القراءة ثابت تحت.
- الصور: screens/54-landscape-card--ar.webp

### 55. كمبيوتر: الرئيسية

- الغرض: مقاس 1280×800.
- السلوك: المحتوى في الوسط.
- الصور: screens/55-desktop-home--ar.webp

### 56. كمبيوتر: بطاقة ذكر

- الغرض: مقاس 1280×800.
- الصور: screens/56-desktop-card--ar.webp
