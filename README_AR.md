# نشر صفحة RACE FUSION

كل اللي بدكم تعدلوه موجود بملف `site.js`: الأسماء، الصور، طرق التواصل واسم المساق.

## 1) الريبو والصفحة
1. اعملوا ريبو جديد **Public** على GitHub، مثلاً `race-fusion`.
2. ارفعوا كل محتويات هاد المجلد: Add file ثم Upload files. (الملفات نفسها لازم تكون بأول الريبو، مش جوّا مجلد.)
3. Settings ثم Pages ثم Source: Deploy from a branch، اختاروا `main` و `/ (root)` ثم Save.
4. بعد دقيقة أو دقيقتين الرابط بيصير `https://USERNAME.github.io/race-fusion/`.

## 2) ملفات التحميل
1. بنفس الريبو: Releases ثم Create a new release، والـ tag يكون `v1.0.0`.
2. ارفعوا `RaceFusion-Windows.zip` و `RaceFusion-macOS.zip` **بنفس الأسماء بالزبط**، ثم Publish release.
3. أزرار الصفحة بتلاقيهم لحالها. ما في داعي تعدلوا روابط.

ليش Release؟ لأنه رفع الملفات من المتصفح للريبو حدّه 25MB للملف.

## 3) سيرفر الـ AI (عشان الـ AI يشتغل عند أي حدا بيحمّل اللعبة)
1. ادخلوا https://render.com بحساب GitHub، ثم New ثم Blueprint، واختاروا الريبو. ملف `render.yaml` جاهز.
2. لما يطلب `OPENAI_COMPAT_API_KEY` حطوا مفتاح Groq. المفتاح بينحط هناك بس، مش بالريبو.
3. افتحوا `https://الرابط/health` وتأكدوا إنه بيرجع `"ok": true`.
4. حطوا الرابط بالمشروع: Project Settings ثم Advanced Settings ثم `ai/backend/url`، وصدّروا اللعبة من جديد وبدّلوا ملفات الـ Release.

الخطة المجانية بتنام بعد فترة بدون استخدام، فافتحوا رابط `/health` قبل العرض بدقيقة.

## 4) التصدير من Godot
1. طبّقوا التعديل على فرعكم: `git am --keep-cr export-presets.patch`
2. Editor ثم Manage Export Templates ثم Download and Install.
3. Project ثم Export: بتلاقوا Windows و macOS جاهزين. اختاروا كل واحد ثم Export Project، وشيلوا الصح عن Export With Debug.

## قبل التسليم
- جرّبوا الزرين على جهاز Windows حقيقي وعلى Mac حقيقي.
- بدّلوا `assets/video/gameplay.mp4` و `assets/video/ai-demo.mp4` بتسجيلاتكم إذا بدكم، بنفس الاسم وبأقل من 25MB.
