# 6 الخدمات و systemd مين بيشغّل الحاجات في الخلفية

لما الجهاز يقوم أول حاجة بتشتغل هي عملية رقمها 1  
دي مسؤولة إنها تشغّل كل حاجة تانية وتراقبها وتوقفها  
البرنامج ده اسمه **init system**  
وفي أغلب التوزيعات الحديثة اسمه **systemd**  

قبل systemd كانت فيه أنظمة أبسط زي SysVinit  
وكانت بتقرا سكربتات شل طويلة بالترتيب  
الـ systemd بقى بيتعامل مع حاجات اسمها **units**  
كل unit ملف بيوصف حاجة واحدة  
خدمة أو نقطة تركيب أو مؤقت أو socket  

## أنواع الوحدات

| الامتداد | معناه |
|---|---|
| `.service` | خدمة بتشتغل وتفضل شغالة |
| `.socket` | مقبس بيستنى اتصال ويشغّل الخدمة لما ييجي |
| `.timer` | مؤقت بيشغّل حاجة في وقت معين |
| `.mount` | نقطة تركيب لقرص |
| `.target` | مجموعة وحدات بتتجمع مع بعض |

الملف الأكثر شيوعاً هو `.service` وهو اللي هتتعامل معاه أكتر  

## ليه start مش زي enable

دي أشهر نقطة بتلخبط الناس  
الأمر `systemctl start` بتشغل الخدمة دلوقتي بس وما بتخليهاش تشتغل بعد إعادة التشغيل  
الأمر `systemctl enable` بتخليها تشتغل تلقائي بعد إعادة التشغيل بس ما بتشغلهاش دلوقتي  
لو عايز الاتنين تكتب الأمرين أو تستخدم `--now`  

والعكس في الإيقاف  
الأمر `stop` بتوقفها دلوقتي  
الأمر `disable` بتشيلها من التشغيل التلقائي  
و`mask` بتخليها مستحيل تتشغل حتى لو حاجة تانية حاولت تشغلها  

الأمر `mask` أقوى من `disable` ودي حاجة بيحتاجها اللي بيقفل خدمة مش عايزها ترجع أبداً  

## الوحدة بتتوصف إزاي

ملف الوحدة بيبقى فيه أقسام  
قسم `[Unit]` فيه الوصف والاعتماديات والترتيب  
قسم `[Service]` فيه الأمر اللي بيتنفذ ونوعه وإعدادات إعادة التشغيل والصلاحيات  
قسم `[Install]` فيه إيه اللي يتعمل لما تعمل `enable`  

الأقسام دي مش شكل  
الأمر `After` و `Requires` في `[Unit]` هما اللي بيحددوا الترتيب  
و`Restart=always` في `[Service]` هو اللي بيرجع الخدمة لو وقعت  
و`WantedBy` في `[Install]` هو اللي بيحدد إمتى تتشغل تلقائي  

## التمرين

### الخطوة 1: اعرف نسخة systemd على جهازك

```
systemctl --version | head -1
```

المخرجات الحقيقية:  

```
systemd 249 (249.11-0ubuntu3.17)
```

اللي بيثبته: إن systemd مثبت على الجهاز كبرنامج  
والنسخة بتحدد الخيارات المتاحة والسلوك الافتراضي  

اللي بيتغير عندك: هو الرقم  

### الخطوة 2: جرّب تسأل systemd عن حالة النظام

```
systemctl status
```

في بيئتي الأمر ده بيفشل ومخرجاته الحقيقية  

```
System has not been booted with systemd as init system (PID 1). Can't operate.
Failed to connect to bus: Host is down
```

السبب إن العملية رقم 1 في البيئة اللي شغلت عليها مش systemd  
فما فيش **bus** يرد على الأمر  

وده اللي بيثبته:  
الأمر `systemctl` مش برنامج بيقرا ملفات  
هو عميل بيتكلم مع خدمة تانية اسمها `systemd` عن طريق قناة اسمها D-Bus  
لو الخدمة دي مش شغالة الأمر بيفشل حتى لو الملفات موجودة  

اللي بيتغير عندك:  
على جهازك systemd هو PID 1 فالأمر هيرجع لك جدول فيه حالة النظام والوحدات الفاشلة  
ما شفتش المخرجات دي بعيني فمش هألفها لك  

### الخطوة 3: بص على ملفات الوحدات اللي على القرص

```
ls /lib/systemd/system/*.service | head -4
```

المخرجات الحقيقية:  

```
/lib/systemd/system/ModemManager.service
/lib/systemd/system/apparmor.service
/lib/systemd/system/apport-autoreport.service
/lib/systemd/system/apport-forward@.service
```

اللي بيثبته: إن الوحدات ملفات نصية على القرص  
مفيش سحر  
اللي بيشغلها هو systemd وانت تقدر تقراها وتفهمها  

والاسم اللي فيه `@` معناه إن الوحدة دي **template**  
بتتشغل بأكتر من نسخة وكل نسخة بتاخد وسيط في الاسم  

اللي بيتغير عندك: هو القائمة  
جهازك فيه خدمات أكتر أو أقل حسب اللي مثبت  

### الخطوة 4: اقرا وحدة حقيقية من أولها

```
sed -n '1,25p' /lib/systemd/system/systemd-timesyncd.service
```

الأمر `sed -n` بتطبع نطاق سطور محدد  
هنا من الأول لـ 25 عشان تشوف قسم `[Unit]` كامل  

المخرجات الحقيقية: مختصرة في الأقسام المهمة  

```
[Unit]
Description=Network Time Synchronization
Documentation=man:systemd-timesyncd.service(8)
ConditionVirtualization=!container
DefaultDependencies=no
After=systemd-sysusers.service
Before=time-set.target sysinit.target shutdown.target
Conflicts=shutdown.target
Wants=time-set.target

[Service]
ExecStart=!!/lib/systemd/systemd-timesyncd
Restart=always
RestartSec=0
User=systemd-timesync
WatchdogSec=3min
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes

[Install]
WantedBy=sysinit.target
Alias=dbus-org.freedesktop.timesync1.service
```

اقرا كل سطر كأنه جملة  
الأمر `Description` اسمها  
و`After` بيقول تشتغل بعد الوحدة دي  
و`Before` بيقول تشتغل قبل الوحدات دي  
و`Conflicts` بيقول لو الوحدة دي اشتغلت لازم التانية تقف  
و`Wants` اعتمادية خفيفة يعني لو الوحدة المطلوبة فشلت دي تكمل  

وفي `[Service]`  
الأمر `ExecStart` هو الأمر اللي بيتنفذ  
و`Restart=always` بيرجعها لو وقعت  
و`User` بيشغلها بمستخدم محدود مش root  
و`ProtectSystem=strict` و`ProtectHome=yes` و`PrivateTmp=yes` بيعزلوا الخدمة عن باقي النظام  

وده اللي بيثبته:  
التأمين في systemd بيتكتب في نفس الملف اللي بيشغل الخدمة  
مش حاجة منفصلة  
والسطور دي هي الفرق بين خدمة مكشوفة وخدمة معزولة  

اللي بيتغير عندك: هو محتوى الوحدة اللي هتقراها  
الشكل والأقسام نفسها  

### الخطوة 5: اعرف إمتى تتشغل الوحدة تلقائي

```
systemctl is-enabled ssh
```

في بيئتي المخرجات الحقيقية  

```
Failed to get unit file state for ssh.service: No such file or directory
```

الرسالة مش عن الصلاحيات  
هي بتقول إن ملف الوحدة مش موجود أصلاً  
عشان كده `is-enabled` ما لقاش حاجة يقراها  

وده اللي بيثبته:  
الأمر `is-enabled` بيسأل عن حالة **التمكين** مش حالة التشغيل  
ودي حاجة مختلفة تماماً عن `is-active` اللي بيسأل هل شغالة دلوقتي  

اللي بيتغير عندك:  
لو ssh مثبت عندك هتلاقي `enabled` أو `disabled`  
ولو مش مثبت هتلاقي رسالة زي اللي فوق  

### الخطوة 6: اقرا سجلات النظام

```
journalctl -n 3
```

الجزء `-n 3` بتعرض آخر تلات سطور  

المخرجات الحقيقية: في بيئتي  

```
No journal files were found.
-- No entries --
```

السبب إن السجل بيتكتب بواسطة systemd-journald  
ولو systemd مش شغال مفيش سجل يتكتب  

وده اللي بيثبته:  
السجل مش ملف نصي عادي  
هو قاعدة بيانات بتكتبها خدمة  
عشان كده لما الخدمة تقف السجل بيقف معاها  

اللي بيتغير عندك:  
على جهازك هتلاقي سطور فيها الوقت واسم الوحدة والرسالة  
و`journalctl -u اسم-الخدمة` بتفلتر على خدمة واحدة  
و`journalctl -b` بتعرض سجل الجلسة الحالية بس  
و`journalctl -p err` بتعرض الأخطاء فقط  

### الخطوة 7: بص على الوحدات اللي انت عدلتها

```
ls /etc/systemd/system | head -5
```

المخرجات الحقيقية:  

```
dbus-fi.w1.wpa_supplicant1.service
dbus-org.freedesktop.Avahi.service
dbus-org.freedesktop.ModemManager1.service
dbus-org.freedesktop.resolve1.service
dbus-org.freedesktop.timesync1.service
```

اللي بيثبته: إن فيه فرق بين المجلدين  
الملف `/lib/systemd/system` فيه وحدات الحزم  
و`/etc/systemd/system` فيه اللي انت عدلته أو عملته بنفسك  
واللي في `/etc` بيغلب اللي في `/lib` لو نفس الاسم  

اللي بيتغير عندك: هو المحتوى  
والقاعدة نفسها على أي توزيع  

## حاجة بتفرق في الشغل

لو خدمة مش راضية تقوم  
ما تبدأش تعدل في ملف الوحدة  
ابدأ بـ `systemctl status` و `journalctl -u` بالترتيب ده  
التلاتة الأولى من السجل بيقولوا السبب في أغلب الحالات  
والملف بيتعدل بعد ما تعرف السبب مش قبل  
