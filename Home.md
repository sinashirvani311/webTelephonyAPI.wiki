W3C

Web Telephony API
یادداشت گروه کاری W3C 02 ژوئن 2015

. ترجمه و ویرایش : سینا ترک شیروانی مرداد 1401

این نسخه:
http://www.w3.org/TR/2015/NOTE-telephony-20150602/

آخرین نسخه منتشر شده:

http://www.w3.org/TR/telephony/
نسخه پیشین:

http://www.w3.org/TR/2013/WD-telephony-20130620/
آخرین پیش نویس سردبیر:

http://www.w3.org/2012/sysapps/telephony/
ویراستاران:
مارکوس کاسرس، موزیلا
خوزه ام. کانترا، تلفونیکا
ادواردو فولیا، Telefónica
زولتان کیس، اینتل
جان لایل، دانشگاه آکسفورد
مخزن:
ما در Github هستیم.
یک اشکال را ثبت کنید.
تاریخ ساز شوید

این سند شامل مطالبی است که از پیش نویس ویرایشگر W3C از API تلفنی از 14 اکتبر 2014 کپی شده است. حق چاپ © 2015 W3C® (MIT، ERCIM، Keio، Beihang)، کلیه حقوق محفوظ است. مسئولیت W3C، علائم تجاری و قوانین مجوز سند مجاز اعمال می شود.
***

خلاصه
برای مدیریت تماس های تلفنی میتوان از پروتکل HTTP استفاده کرد , برای این کار میتوانیم از   Web Telephony API استفاده کنیم و ما حتی میتوانیم یک برنامه شماره گیر هم داشته باشیم!!! و به دنبال آن تماسهای کنفرانس و سایر خدمات مخابراتی را  بر بستر web راه اندازی کنیم.
وضعیت این سند
این بخش وضعیت این سند را در زمان انتشار آن شرح می دهد. اسناد دیگر ممکن است این سند را بی اعتبار کنند. فهرستی از انتشارات فعلی W3C و آخرین ویرایش این گزارش فنی را می‌توانید در فهرست گزارش‌های فنی W3C در http://www.w3.org/TR/ بیابید.
ممکن است برای اجرای این برنامه در ایران به مجوز نیاز داشته باشیم و بنده هیچ مسئولیتی بر عهده نمیگیرم ولی دانش این در دنیای امروز با توجه به سطح دانشمندانی که این مخزن را تهیه کردند بسیار مهم است.

این سند توسط کارگروه برنامه های کاربردی سیستم تهیه شده است. اعضای این گروه کاری موافقت کرده‌اند که مشخصات API تلفنی را به‌عنوان یک سند مسیر توصیه‌ای توسعه ندهند، در عوض آن را به‌عنوان یک یادداشت گروه کاری آموزنده تحت یک مجوز مجاز منتشر کنند تا 
بتواند مبنای کار بعدی را تشکیل دهد. دیگران، به عنوان مثال در یک گروه اجتماعی W3C.

"لطفا توجه کنید که ما با ایالات متحده در بسیاری از موارد سیاسی به تفاهم نرسیدیم و اجرای سر خود این برنامه میتواند به حیثیت ملی و سیاسی دولت جمهوری اسلامی ایران خدشه وارد کند"


W3C این اسناد را فقط تحت شرایط مجزوش منتشر کرده است و انتشار دوباره آن به معنی عضویت نیست 
W3C این سند را فقط تحت شرایط مجوز نرم‌افزار و سند W3C مطابق با خط‌مشی W3C برای مجوز مجدد مشخصات ناتمام W3C در دسترس قرار می‌دهد. انتشار به عنوان یادداشت گروه کاری به معنای تایید عضویت W3C نیست. این یک سند پیش نویس است و ممکن است در هر زمانی با اسناد دیگر به روز، جایگزین یا منسوخ شود. ذکر این سند به عنوان غیر از کار در حال انجام نامناسب است.
این سند توسط گروهی تهیه شده استپ که تحت سیاست ثبت اختراع W3C در 5 فوریه 2004 فعالیت می کند. W3C فهرستی عمومی از هرگونه افشای حق ثبت اختراع را که در ارتباط با محصولات قابل تحویل گروه است، نگهداری می‌کند. آن صفحه همچنین شامل دستورالعمل هایی برای افشای یک پتنت است. فردی که اطلاعات واقعی از حق اختراعی دارد که به عقیده فرد حاوی ادعا(های) اساسی است، باید اطلاعات را مطابق با بخش 6 W3C افشا کند.
این اثر "همانطور که هست" ارائه می شود و دارندگان حق نسخه برداری هیچ گونه نمایندگی یا ضمانت نامه ای، صریح یا ضمنی، شامل اما نه محدود به ضمانت نامه های تجاری یا مناسبی با توجه به توانایی های ایالات متحده ارائه نمی دهند. اختراعات شخص ثالث، حقوق کپی رایت، علائم تجاری یا سایر حقوق.
پس برای استفاده شخصی از این نرم افزار موارد اخلاقی را رعایت کنید چون ایالات متحده در حال حاضر بسیاری از موارد این چنینی ایرانیان را نادیده میگیرد ...

. . ----
* 
----

فهرست مطالب

1. مقدمه
2. مجوزها
3. انطباق
4. وابستگی ها
5. منبع وظیفه
6. اصطلاحات
6.1 خدمات تلفن
6.2 شناسه خدمات تلفن
6.3 خدمات تلفن منتخب
6.4 تماس تلفنی
6.5 شناسه حزب از راه دور
6.6 تماس خروجی و ورودی
6.7 شناسه تماس
6.8 وضعیت تماس
6.9 تماس فعال
6.10 تماس کنفرانسی
7. موارد استفاده
7.1 سناریوهای تعامل کاربر
7.2 موارد استفاده فنی
7.3 موارد استفاده حذف شده
8. پسوند شی Navigator
8.1 ویژگی تلفن
9. رابط TelephonyManager
10. تماس های تلفنی
10.1 CallState enum
10.2 دلیل وضعیت تماس
10.2.1 DisconnectReason enum
10.3 انتقال حالت فراخوانی
10.3.1 انتقال وضعیت تماس ورودی
10.3.2 انتقال وضعیت تماس خروجی
10.3.3 انتقال وضعیت تماس کنفرانسی
10.4 رابط تماس تلفنی
10.4.1 ویژگی callId
10.4.2 ویژگی ConferenceId
10.4.3 ویژگی remoteParty
10.4.4 ویژگی serviceId
10.4.5 ویژگی حالت
10.4.6 ویژگی stateReason
10.4.7 ویژگی فناوری
10.4.8 متد ()accept
10.4.9 متد hold().
10.4.10 متد resume().
10.4.11 روش قطع
10.4.12 متد deflect().
10.4.13 متد split().
10.5 رابط CallManager
10.5.1 کنترل کننده رویداد
10.5.1.1 مدیریت رویداد activecallchange
10.5.1.2 مدیریت رویداد callstatechange
10.5.1.2.1 رابط TelephonyCallStateEvent
10.5.1.2.1.1 ویژگی فراخوانی
10.5.1.2.2 رسیدگی به تماس های ورودی (ورودی یا انتظار).
10.5.1.2.3 رسیدگی به قطع تماس
10.5.2 ویژگی activeCall
10.5.3 متد getCalls().
10.5.4 روش dial().
10.5.5 متد ()transfer
10.5.6 متد ()createConference
10.5.7 متد ()getParticipantCalls
11. رابط ToneManager
11.1 متد sendTones().
11.1.1 دیکشنری ToneOptions
11.1.1.1 عضو مدت
11.1.1.2 عضو شکاف
11.2 متد startTone().
11.3 متد stopTone().
12. رابط EmergencyManager
12.1 کنترل کننده رویداد
12.2 متد getEmergencyNumbers().
13. ملاحظات امنیتی و حریم خصوصی
13.1 تهدید
13.2 کاهش
13.3 دستورالعمل های تعامل کاربر
الف. مدیریت سابقه تماس
A.1 رابط CallHistoryEntry
A.1.1 ویژگی remoteParty
A.1.2 ویژگی startTime
الف.1.3 ویژگی مدت
الف.1.4 ویژگی جهت
A.1.5 ویژگی disconnectReason
الف.1.6 ویژگی اضطراری
الف.1.7 ویژگی کنفرانس
A.1.8 ویژگی serviceName
A.2 فهرست CallDirection
ب- خدمات تلفن
B.1 رابط ServiceManager
B.1.1 کنترل کننده رویداد
ب.1.2 رسیدگی به رویدادها برای تغییرات در خدمات تلفن
B.1.3 ویژگی SelectedService
B.1.4 متد selectService().
B.1.5 متد ()getServices
B.2 رابط TelephonyServiceEvent
B.2.1 ویژگی سرویس
B.3 رابط TelephonyServiceChangeEvent
B.3.1 ویژگی changeProperties
B.4 رابط TelephonyProvider
ب.4.1 ویژگی نام
B.4.2 ویژگی RegisterMode
ب.4.3 ویژگی فناوری
ب.4.4 ویژگی فناوری
B.4.5 ویژگی signalStrength
B.4.6 ویژگی dataStrength
B.4.7 ویژگی mobileNetworkCode
B.4.8 ویژگی mobileCountryCode
B.4.9 ویژگی locationAreaCode
B.5 رابط خدمات تلفنی
B.5.1 ویژگی serviceId
B.5.2 ویژگی فعال شده
ب.5.3 خاصیت حالت اضطراری
B.5.4 ویژگی displayName
B.5.5 ویژگی ارائه دهنده
B.5.6 ویژگی serviceType
B.5.7 متد setEnabled().
B.5.8 متد selectProvider().
B.5.9 امکانات گسترش
ج. تغییرات
د. قدردانی
E. مراجع
E.1 مراجع هنجاری



1. مقدمه
Web Telephony API به برنامه ها اجازه می دهد تا تعامل با سیگنال تماس تلفنی را مدیریت کنند، اما مدیریت کانال های صوتی و کنترل صدا را انجام نمی دهد.
برای مدیریت تماس‌های تلفنی، یک کنترل‌کننده وضعیت تماس باید تعریف شود، که اقدامات مربوط به حالت‌های تماس را تعریف می‌کند، معمولاً عناصر رابط کاربر را به‌روزرسانی می‌کند که تعامل با تماس را ممکن می‌سازد، مطابق آنچه ورودی کاربر در حالت‌های تماس مختلف نیاز دارد. نمونه ای از برقراری و دریافت تماس تلفنی در زیر ارائه شده است.


EXAMPLE 1: Dialing a call
var number = '+1234567890';
navigator.telephony.dial(number).then(
  function(call) {
    console.log("The call to " + number +
      " is controlled by TelephonyCall object with id: " + call.callId);
    console.log("Now hanging up...");
    call.disconnect();
  },
  function (err) {
    console.log("Error making the call: " + err.message);
  });


EXAMPLE 2: Monitoring received and dialed calls
// handle the state changes of both received and dialed calls
function stateHandler(event) {
  var call = event.call;
  var state = call.state;
  if (state == 'incoming' || state == 'waiting') {
    // new TelephonyCall object has been created and added to CallManager
    // display the dialog for incoming/waiting call
    // wait for user input: accept, hangup, hold, deflect
    console.log(state + ' call...');
  } else if (state == 'dialing') {
    console.log('Call is dialing');
  } else if (state == 'alerting') {
    console.log('Outgoing call is alerting the remote party');
  } else if (state == 'ringing') {
    console.log('Incoming call is ringing');
    // wait for user input: accept, hangup, hold, deflect
  } else if (state == 'accepted') {
    console.log('Incoming call is accepted');
  } else if (state == 'held') {
    console.log('Call is on hold');
  } else if (state == 'active') {
    console.log('Call is active');
    if (call.conferenceId)
      console.log('Call is part of a conference call');
  } else if(state == 'disconnected') {
    // the TelephonyCall object has been removed from the CallManager list
    // update call history
    console.log('Call disconnected: ' + call.stateReason);
  }
}

navigator.telephony.addEventListener("callstatechange", stateHandler);


موارد استفاده برای این مشخصات در صفحه ویکی این API جمع آوری شده است.مشخصات زیر از طراحی Web Telephony API خبر میدهد: برای GSM مجموعه [GSM-CALL]، برای IMS/SIP مجموعه [IMS]، برای XMPP مشخصات [JINGLE] باید لحاظ شود. البته توجه داشته باشید که IMS/SIP و XMPP در این نسخه پشتیبانی نمی‌شوند. این احتمال وجود دارد که همان API برای تماس‌های SIP و XMPP نیز کار کند، به استثنای پاسخ  به تماس‌های کنفرانسی، که از تماس‌های چند طرفه سلولی مدل‌سازی شده است. نسخه های آینده این مشخصات احتمالاً پشتیبانی کنفرانس SIP و XMPP را اضافه خواهند کرد.