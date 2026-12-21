# مختبر جدولة قرص التخزين وحركة رأس القراءة | Disk Scheduling & Seek Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة كمبيوتر | Computer Engineering

جدولة قرص حقيقية في المتصفح مثل مختبرات أنظمة تشغيل الجامعات الأمريكية: ست خوارزميات
(FCFS / SSTF / SCAN / C-SCAN / LOOK / C-LOOK) على طابور طلباتك أنت، مع لوحة تحكم
بـ8 مؤشرات محسوبة فعلياً (إجمالي حركة الرأس، متوسط البحث، متوسط وأقصى انتظار، الوقت
التقديري، الإنتاجية، الكفاءة مقابل الأمثل النظري الدقيق، أفضل خوارزمية)، مسار رأس
متحرك خطوة بخطوة، مقارنة مرتبة للخوارزميات الست، جدول خطوات، تصدير CSV/JSON،
ومساعد صابونة AI 🔴 داخل المشروع. ثنائي اللغة عربي RTL / English LTR، وبياناتك لا
تغادر جهازك (أسئلة صابونة العامة فقط تذهب لخادم صابونة).

Real disk scheduling in your browser, like US university operating-systems labs: six
algorithms (FCFS / SSTF / SCAN / C-SCAN / LOOK / C-LOOK) on your own request queue,
with an 8-indicator dashboard computed from your inputs (total head movement, avg
seek, avg & max wait, estimated time, throughput, efficiency vs the exact theoretical
optimum, best algorithm), an animated step-by-step head path, a ranked comparison of
all six, a steps table, CSV/JSON export, and the Sabouna AI 🔴 assistant inside.
Fully bilingual Arabic RTL / English LTR; your data never leaves your device (only
general Sabouna questions go to the Sabouna server).

## المعاينة | Live preview
https://murtaza-omr.github.io/disk-scheduling-seek-lab/

## طريقة الاستخدام | How to use
1. اكتب أسطوانات الطلبات مفصولة بفواصل/مسافات، أو ارفع ملف CSV/TXT، أو جرّب المثال
   الجامعي (رأس 53، قرص 200) أو طابوراً عشوائياً موسوماً.
   Type request cylinders separated by commas/spaces, upload a CSV/TXT file, or try
   the textbook example (head 53, 200 cylinders) or the labeled random queue.
2. حدّد موضع الرأس وحجم القرص والاتجاه الابتدائي وأزمنة البحث/الدوران/النقل.
   Set head position, disk size, initial direction and seek/rotation/transfer times.
3. اختر خوارزمية لعرض مسارها وخطواتها؛ قارن الست في الجدول المرتب وانتبه لأقصى انتظار.
   Pick an algorithm to see its path and steps; compare all six in the ranked table
   and watch max wait (starvation).
4. صدّر الخطوات CSV أو النتائج JSON أو انسخ الملخص. اسأل صابونة AI عن نتائجك.
   Export steps CSV or results JSON, or copy the summary. Ask Sabouna AI about your results.

اتفاقيات معلنة: SCAN يصل لنهاية القرص الفيزيائية قبل الانعكاس، LOOK ينعكس عند آخر طلب،
قفزة عودة C-SCAN/C-LOOK تُحسب في الحركة، تعادل SSTF للأصغر، الانتظار = الحركة المتراكمة
قبل الخدمة، الوقت تقدير من مدخلاتك.
Stated conventions: SCAN reaches the physical end before reversing, LOOK reverses at
the last request, C-SCAN/C-LOOK return jumps count in movement, SSTF ties go to the
smaller cylinder, wait = cumulative movement before service, time is estimated from
your inputs.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone / WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المبرمج مرتضى / Programmer Mortada
