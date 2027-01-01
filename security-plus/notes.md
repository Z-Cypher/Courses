# CompTIA Security+ Notes

### نوت المذاكرة، إنجليزي تقني وجنبه الشرح بالمصري

**Mostafa Mohamed**

### إزاي تقرا الكتاب ده

النوت دي متجمّعة من 27 صفحة مكتوبة بإيدك. كل موضوع هنا بنفس ترتيبك ونفس كلامك، إلا حاجتين:

1. **اللي كان غلط اتصلح**، وكل تصحيح متسجل في **الملحق أ** بالأصل والصح جنب بعض.
2. **اللي كان فاضي أو عناوين بس اتكمّل**، وكل حاجة زودتها عليك في بوكس واضح اسمه «إضافة (مش من ملاحظاتك)». فاللي مش من إيدك مش هيبان كإنه من إيدك، والملحق ب فيه قايمة بكل اللي اتزاد.

المواضيع اللي اتكمّلت: 5 و6 و10 و12 و13 و14 و16 و18 و19.

| الموضوع | الصفحة في النوتبوك |
|---|---|
| 1. Security Roles and Controls | 2 و3 |
| 2. Threat Actors and Threat Intelligence | 4 و5 |
| 3. Security Assessments | 6 و7 و8 |
| 4. Social Engineering and Malware | 9 و10 |
| 5. Cryptographic Concepts | 11 |
| 6. Public Key Infrastructure | 12 |
| 7. Authentication Controls | 13 و14 |
| 8. Identity and Account Management | 15 و16 |
| 9. Secure Network Designs | 17 و18 |
| 10. Security Appliances | 19 |
| 11. Secure Network Protocols | 20 |
| 12. Host Security Solutions | 21 |
| 13. Secure Mobile Solutions | 22 |
| 14. Secure Application Concepts | 23 |
| 16. Privacy and Data Classification | 24 |
| 17. Incident Response | 25 |
| 18. Digital Forensics | 26 |
| 19. Risk Management | 27 |

> **ملاحظة**: صفحة المحتويات في النوتبوك فيها 13 موضوع، بس انت كمّلت لحد Topic 19. الصور فيها كل حاجة من 1 لـ 19 ما عدا **Topic 15**، مفيش له صفحة في الصور فمش موجود هنا.

---

## Topic 1: Comparing Security Roles and Controls

### أمن المعلومات (Information Security)

- **Information Security**: هي حماية معلومات الشركة من الـ damage والـ theft والـ attack والـ unauthorized access.
- **Note**: البيانات ممكن تكون vulnerable بسبب طريقة تخزينها (the way it is stored) أو طريقة نقلها (the way it is transferred).

### الـ CIA Triad

الـ CIA هي الـ three pillars اللي أي security بيتقيس بيهم:

- **Confidentiality**: مين يقدر يعمل access على البيانات.
- **Integrity**: مين يقدر يعدل على البيانات.
- **Availability**: إن البيانات تكون موجودة ومتاحة وقت الحاجة.

- **Non-repudiation**: عدم الإنكار، يعني الشخص مايقدرش ينكر إنه عمل حاجة.

### سياسة الأمن (Security Policy)

- **Security Policy**: هي عبارة عن وصف للـ structure الداخلية للشركة، يعني إزاي بتشتغل الشركة ككل ومحتاجة إيه، والشروط اللي بتحكم العمل جوه الشركة.

### وحدات الأمن في الشركة (Security Business Units)

- **SOC**: هو مكان في الشركة فيه مجموعة أشخاص قاعدين بيراقبوا اللوجات اللي بتحصل أول بأول.
- **Incident Response**: فريق للرد على الهجمات، مهمتهم إنهم يتعاملوا مع الحادثة.

### أنواع الكنترولز (Security Controls Types)

- **Preventive** (like IPS): بيمنع الـ attack.
- **Detective** (like IDS): بيكتشف الـ attack.
- **Corrective** (used after attack): بصلّح اللي حصل، زي الـ backup.

### تصنيف تاني للكنترولز (Security Controls)

- **Physical**: زي أجهزة الإنذار.
- **Deterrent**: زي يافطة «ممنوع التصوير».
- **Compensating**: زي واحد بيشتغل مكان التاني.

> **إضافة (مش من ملاحظاتك)**: الكنترولز بتتقسم كمان حسب طبيعتها: **Technical** (firewall, IPS, encryption)، **Managerial** (policies, risk assessment)، **Operational** (training, guards, procedures). وفيه نوع رابع مهم في الشغل: **Directive** (policy أو لافتة بتقول المطلوب إيه) و**Recovery** (restore من backup، إعادة تشغيل الخدمة). الـ SOC L1 بيشوف Preventive و Detective أكتر من غيرهم، لأن شغله هو الـ detection.

> **إضافة (مش من ملاحظاتك)**: مثل لكل ضلع من الـ CIA بشكل تشوفه في اللوجز: **Confidentiality** اتكسرت لما بيانات عملاء اتسربت أو لما ملف اتفتح من غير تصريح؛ **Integrity** اتكسرت لما مهاجم عدّل في سجلات أو غيّر hash ملف؛ **Availability** اتكسرت في DDoS أو ransomware قفل السيرفرات.

---

## Topic 2: Explaining Threat Actors and Threat Intelligence

### الثغرة (Vulnerability)

- **Vulnerability**: هي ثغرة أو ضعف في النظام، ممكن تتغلب عليها (تتستغل).
- **Examples of Vulnerabilities**: weak password، مفيش antivirus.

### المصطلحات الأساسية

- **Threat**: أي حاجة ممكن تسبب ضرر، سواء شخص أو عطل أو كارثة طبيعية. **(متصححة، شوف الملحق)**
- **Threat Actor**: الشخص اللي بيعمل استغلال للثغرة.
- **Attack Vector**: الطريقة اللي بتوصّل للثغرة.
- **Risk**: حجم التأثير الناتج عن الاختراق.

### أنواع الـ Threat Actor

- **Internal**: شخص جوه الشركة وعنده access.
- **External**: شخص من برا الشركة.
- **Intent**: نية الهاكر.
- **Motivation**: الدافع.

### أنواع الهاكرز (Types of Hackers)

- **Hacker**: الشخص اللي عنده مهارات اللي بيستخدمها.
- **Black hat hacker**: بيدخل بشكل غير قانوني.
- **White hat hacker**: بيدخل بإذن، بيدوّر على الثغرات ويبلّغ.
- **Gray Hat**: بيدخل من غير إذن بس بيبلّغ (bug bounty hunters).
- **Script Kiddies**: بيستخدم أدوات جاهزة وهو مش فاهم.
- **APT**: فريق hacking متقدم وممول.

### أنواع الـ Attack Vector

- **Direct Access**
- **Removable Media**
- **Email**
- **Remote**

### مصادر بحث التهديدات (Threat Research Sources)

- **Darknet**: هي الشبكات اللي مش متاحة للوصول عن طريق الويب العادي، ومحتاجة برامج أو تصريح مخصوص.
- **Dark Web**: هو المحتوى اللي موجود على الـ darknet ومحتاج برنامج زي Tor عشان توصله.

> **إضافة (مش من ملاحظاتك)**: Threat Intelligence بتتقسم أربع درجات، وكل درجة بتستخدمها في مكان مختلف: **Strategic** (توجهات عامة للإدارة)، **Tactical** (TTPs بتاعة المهاجم)، **Operational** (هجمات معمولة أو جاية)، **Technical** (IoC بالأرقام: IPs، domains، file hashes). والـ **IoC** هي الأدلة اللي بتدور عليها في اللوجز، والـ **TTP** هي أسلوب المهاجم نفسه.

> **إضافة (مش من ملاحظاتك)**: أنواع threat actors اللي بتقابلها في تقارير الـ SOC: **Nation-state** (ممول من دولة، صبر طويل)، **Organized crime** (ransomware مقابل فلوس)، **Hacktivist** (دافع أيديولوجي)، **Insider** (موظف أو متعاقد جوه)، **Unskilled attacker** (script kiddie). وفيه كمان **Shadow IT**: أنظمة بتستخدم في الشركة من غير علم فريق الأمن، وهي مصدر خطر كبير.

---

## Topic 3: Performing Security Assessments

### الاستطلاع (Reconnaissance)

- **Reconnaissance**: هي إنه يجمع معلومات عن الشركة، يعني يعرف الـ topology ويعرف إيه الموجود في الشبكة بتاعتهم.

### أوامر لازم تعرفها (Some Commands)

- **ipconfig**: بيظهر الـ IP.
- **arp**: بيعرض الـ MAC والـ ARP cache.
- **route**: بيعرض الـ routing table.
- **tracert**: بيعرض كل الـ hops بينك وبين الهدف.
- **netstat**: بيوريك الاتصالات المفتوحة على جهازك.
- **nslookup** و **dig**: الاتنين بيجيبوا الـ IP بتاع الموقع.

```
ipconfig
arp -a
route print
tracert example.com
netstat -ano
nslookup example.com
dig example.com
```

> **إضافة (مش من ملاحظاتك)**: الأمر لوحده مش كفاية للـ SOC. المهم المهاجم بيعمل بيه إيه، وهو بيبان فين في اللوجز:

| الأمر | بيقول إيه | المهاجم بيستخدمه إزاي | بيبان فين |
|---|---|---|---|
| ipconfig | إعدادات الشبكة والـ gateway | يعرف الـ subnet والـ DNS اللي على الجهاز | Process execution logs، EDR |
| arp -a | ربط IP بـ MAC | يشوف الأجهزة اللي اتكلمت معاه قبل كده (discovery) | بعدها ARP spoofing في الشبكة |
| route | جداول الراوتنج | يرسم خريطة الشبكة ويختار طريق | Execution logs |
| tracert | الـ hops للهدف | يعرف الـ firewalls والمسارات | Firewall / router logs |
| netstat | الاتصالات والـ ports المفتوحة | يكشف الاتصال العكسي (reverse shell) | EDR / network flow |
| nslookup / dig | استعلام DNS | يجمع subdomains ويكشف السيرفرات المخفية | DNS query logs |

> **إضافة (مش من ملاحظاتك)**: `tracert` على ويندوز، و`traceroute` على لينكس. و`netstat` بقى عليه بدائل حديثة: `ss -tulpn` على لينكس و`Get-NetTCPConnection` في PowerShell.

### التقاط الترافيك (Network Traffic Capture)

- الـ packet capture لازم يكون مفعّل خاصية الـ **SPAN** على السويتش، وفي أدوات تانية بتستخدمها.
- **Tools for Sniffing**: Wireshark و tcpdump.
- **Packet Injection**: حقن باكيتات في الاتصال.
- **DoS Attack**: تعطيل الخدمة بالكتر من الطلبات.
- **Exploit Framework**: أدوات استغلال الثغرات.
- **RAT**: أدوات malware بيتثبت في الجهاز عشان أقدر أتحكم فيه remotely.
- **Metasploit**: exploit framework.
- **Netcat**: أداة بتستخدمها عشان أتواصل مع الـ victim.

> **إضافة (مش من ملاحظاتك)**: RAT اختصار **Remote Access Trojan**، وده الفرق المهم: هو trojan بيدي تحكم عن بعد. و**tcpdump** أمره الأساسي `tcpdump -i eth0 -w capture.pcap` وبعدها تفتح الملف في Wireshark.

> **إضافة (مش من ملاحظاتك)**: أنواع التقييم الأمني اللي بتفرق في الشغل: **Vulnerability scan** (أداة بتطلع قايمة احتمالات، فيها false positives)، **Penetration test** (محاولة استغلال فعلية بإذن)، **Audit** (مطابقة لمعيار أو سياسة)، **Threat hunting** (بحث استباقي من غير تنبيه). والـ **CVSS score** هو اللي بيرتب الثغرة: 9.0 وفوق Critical.

### أنواع الثغرات (Vulnerabilities)

- **Operating System**: ثغرة في الـ OS kernel.
- **Firmware**: ثغرات ممكن تكون في الـ BIOS أو UEFI.
- **Zero-Day**: ثغرة موجودة ومفيش لها patch معروف.
- **Weak Host Configuration**: إعدادات افتراضية للجهاز (default config).
- **Open Ports & Services**: البورتات اللي مفتوحة والخدمات اللي شغالة عليها.
- **Insecure Protocol**: بروتوكول بينقل البيانات cleartext.
- **Weak Encryption**: التشفير ضعيف أو المفتاح قصير.
- **Errors**: رسائل الخطأ اللي بتظهر للمستخدم بتدّي المهاجم معلومات عن النظام.

### تأثير الثغرات (Impact from Vulnerabilities)

- **Data Breach**: تسريب بيانات الشركة.
- **Identity Theft**: سرقة الهوية.
- **Financial and Reputation**: خسارة فلوس وسمعة.

> **إضافة (مش من ملاحظاتك)**: في تقرير الـ scan بتشوف كذا رقم لازم تفرق بينهم: **False positive** (الأداة قالت فيه ثغرة ومفيش)، **False negative** (فيه ثغرة والأداة ماشافتهاش)، وده الأخطر. والـ **Exposure** غير الـ **Vulnerability**: البورت مفتوح = exposure، والكود اللي فيه العيب = vulnerability.

---

## Topic 4: Identifying Social Engineering and Malware

### الهندسة الاجتماعية (Social Engineering)

- **Social engineering**: هي إنه ياخد معلومات من شخص بالكلام أو الإقناع، مش بالاختراق التقني.

- **1. Impersonation**: الانتحال، إنه يدّعي إنه حد تاني (مثلاً فني دعم أو مدير).
- **2. Dumpster Diving**: إنه يفتش في الزبالة بتاعة الشركة ورق ومستندات.
- **3. Tailgating**: إنه يدخل ورا حد بيدخل المكان من غير ما يكون معاه تصريح.
- **4. Identity Fraud**: تزوير هوية للدخول.
- **5. Shoulder Surfing**: إنه يبص على الشاشة أو الكيبورد وهو بتكتب الباسورد.
- **6. Phishing**: رسالة مزيفة بتوهم المستخدم إنها من جهة موثوقة، والهدف إنه يضغط على لينك أو يدّي بيانات. الـ victim بيتفتن ما بيفتحش لينك، ممكن يفتح مرفق.

### أنواع الـ Phishing

- **1. Spear Phishing**: بيستهدف شخص معين بالاسم والتفاصيل.
- **2. Whaling**: بيستهدف الـ executives أو الإدارة العليا.
- **3. Vishing**: عن طريق مكالمة تليفونية.

> **إضافة (مش من ملاحظاتك)**: فيه أنواع تانية بتشوفها في تنبيهات الـ phishing: **Smishing** (رسالة SMS)، **Pharming** (توجيه الـ DNS لموقع مزيف من غير ما المستخدم يضغط لينك)، **Pretexting** (قصة مُحضّرة بالكامل: «أنا من الـ IT وبحتاج الباسورد عشان التحديث»)، **Watering hole** (اختراق موقع بيرتاده الموظفين)، **Business Email Compromise** (انتحال بريد مدير أو مورد وطلب تحويل فلوس).

> **إضافة (مش من ملاحظاتك)**: علامات الرسالة المشبوهة اللي بتدور عليها في الـ SOC: دومين قريب من الأصلي بحرف واحد، Reply-To مختلف عن From، SPF/DKIM/DMARC فاشلة، لينك بيوجّه لدومين تاني، مرفق فيه macro، أو طلب استعجال وتحويل. وفي الشغل بتبلّغ بالـ **Report Phishing** وبتحفظ الـ headers كاملة.

### البرمجيات الخبيثة (Malware)

- **Malware**: (malicious software) برنامج خبيث أو ملف خبيث.

### أنواع الـ Malware

- **Virus**: الفيروس لازم action من المستخدم عشان يتنقل وينتشر.
- **Worm**: بيتنقل وينتشر من غير تدخل من المستخدم.
- **Trojan**: البرنامج بيشتغل ويبينت إنه برنامج عادي، وفي نفس الوقت بيفتح backdoor.

### أنواع الـ Virus

- **Non-resident**: الفيروس بيتنقل وبعدين بيوقف، مابيفضلش في الميموري.
- **Memory resident**: الفيروس بيفضل شغال في الميموري.

### مصطلحات تانية

- **Spyware**: برنامج تجسس.
- **Keylogger**: برنامج بيسجل كل ضغطات الكيبورد (keyboard strokes).
- **Backdoor**: هو الطريقة اللي المهاجم بيدخل بيها من غير ما يعدي على نظام الدخول العادي.
- **Bot**: جهاز مخترق وبيتتحكم فيه من بعيد.
- **Rootkit**: برنامج بيتخفى على أعلى صلاحيات في النظام (root أو admin).

> **إضافة (مش من ملاحظاتك)**: أنواع ناقصة مهمة لكل واحد في الـ SOC: **Ransomware** (بيشفّر الملفات ويطلب فدية)، **Logic bomb** (بيشتغل عند شرط معين أو تاريخ)، **Fileless malware** (بيشتغل في الميموري وبيستخدم أدوات النظام زي PowerShell)، **Worm vs Virus** الفرق الأساسي هو الانتشار الذاتي، و**Adware** مش خطير بطبيعته بس بيفتح باب لغيره.

> **إضافة (مش من ملاحظاتك)**: الـ malware بيدخل البيت من كذا باب: مرفق إيميل، crack أو نسخة مكركة، USB، لينك، أو vulnerability في خدمة مكشوفة. الـ **C2 (Command and Control)** هو السيرفر اللي البوت بيتكلم معاه، وده اللي بتدور عليه في الـ network logs (DNS beaconing أو اتصال دوري على بورت غريب).

---

## Topic 5: Summarizing Basic Cryptographic Concepts

### من نوتك

- **التشفير**: تحويل البيانات أو أثناء عملية النقل، بحيث اللي يشوفها ميفهمهاش، وده اللي بيحصل بمفتاح التشفير.
- **التشفير بشكل عادي**: هو اللي بيحتاج مفتاح التشفير.
- **Types of encryption**: Symmetric و Asymmetric.

> **إضافة (مش من ملاحظاتك)**: الفصل ده كان فاضي في النوتبوك، فاتكمّل هنا. الهدف منه إنك تعرف تفرّق بين أربع حاجات الناس بتلخبطهم: **Symmetric**، **Asymmetric**، **Hashing**، **Digital signature**.

### Symmetric Encryption

- **Symmetric**: مفتاح واحد بس، هو نفسه اللي بيشفّر وهو نفسه اللي بيفك، فالطرفين لازم يكون معاهم نفس المفتاح.
- **مثال**: **AES** (وهو المعيار الحالي)، **3DES** و **DES** (قديمين وضعفاء).
- **المميزات**: سريع جداً، ومناسب للكميات الكبيرة والملفات والفيديو.
- **المشكلة**: إزاي توصّل المفتاح للطرف التاني بأمان (key distribution)، ولو اتسرب المفتاح كل حاجة بقت مكشوفة. وكل ما عدد الناس يزيد، عدد المفاتيح يزيد بسرعة.

### Asymmetric Encryption

- **Asymmetric**: مفتاحين لكل شخص: **public key** بيتوزع على الناس، و**private key** بيفضل مع صاحبه ومحدش يشوفه.
- **الاستخدام**: اللي عايز يبعتلك حاجة بيشفّر بالـ public key بتاعك، وانت بس اللي تقدر تفك بالـ private key بتاعك.
- **مثال**: **RSA**، **ECC** (أخف وأسرع بمفتاح أقصر)، **Diffie-Hellman** (بيتفقوا على مفتاح مشترك من غير ما يبعتوه).
- **المميزات**: بيحل مشكلة توصيل المفتاح، وبيسمح بالـ digital signature والـ non-repudiation.
- **المشكلة**: بطيء جداً، فمش بيتستخدم لتشفير ملفات كبيرة.

### Hashing

- **Hashing**: مش تشفير. هو تحويل أي بيانات لـ قيمة ثابتة الطول (hash) باتجاه واحد، ومفيش فك.
- **مثال**: **SHA-256**، **MD5** و **SHA-1** (اتكسروا، ومش بيتستخدموا للأمان).
- **الاستخدام**: التأكد من سلامة الملف (integrity)، وتخزين الباسوردات (مع salt)، وكشف التعديل.
- **ليه الـ hashing مش تشفير**: التشفير بيترجع الأصل بالمفتاح، والـ hash مابيرجعش الأصل خالص. ولما تلاقي ملفين مختلفين ليهم نفس الـ hash، دي **collision** ومعناها إن الخوارزمية اتكسرت.

### Digital Signature

- **Digital signature**: توقيع إلكتروني بيتم بالـ **private key** بتاع صاحب الرسالة، وأي حد بيتحقق منه بالـ **public key** بتاعه.
- **بيضمن حاجتين**: إن الرسالة من صاحبها فعلاً (authentication + non-repudiation)، وإنها ماتغيرتش في الطريق (integrity).
- **الطريقة**: بيتعمل hash للرسالة، والـ hash ده بيتشفّر بالـ private key. المستلم بيفك بالـ public key ويقارن الـ hash.
- **ملحوظة مهمة**: التوقيع مش بيشفّر الرسالة. الرسالة بتتبعت زي ما هي، والتوقيع دليل عليها بس.

### مقارنة سريعة

| | Symmetric | Asymmetric | Hashing |
|---|---|---|---|
| عدد المفاتيح | مفتاح واحد مشترك | مفتاحين (public + private) | مفيش مفتاح |
| السرعة | سريع جداً | بطيء | سريع |
| الفك | ممكن بالمفتاح | ممكن بالـ private key | مستحيل |
| بيحمي إيه | السرية | السرية والتوقيع | السلامة (integrity) |
| مثال | AES | RSA, ECC | SHA-256 |

> **إضافة (مش من ملاحظاتك)**: في الواقع الاتنين بيشتغلوا مع بعض في **TLS** (اللي هو HTTPS). الاتصال بيبدأ بـ asymmetric عشان يتفقوا على مفتاح session، وبعد كده البيانات نفسها بتتبعت بـ symmetric (لأنه أسرع). وده اللي اسمه **hybrid encryption**.

> **إضافة (مش من ملاحظاتك)**: حاجات لازم تعرفها كمصطلحات: **Key length** (كل ما يطول أقوى)، **Salt** (قيمة عشوائية بتتضاف للباسورد قبل الـ hash عشان يمنع الـ rainbow tables)، **Nonce/IV** (رقم بيتستخدم مرة واحدة عشان نفس المفتاح ماينتجش نفس الناتج)، **Key escrow** (مفتاح محفوظ عند جهة تالتة)، و**Steganography** (إخفاء البيانات جوه ملف صورة أو صوت، مش تشفير).

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: لو لقيت بروتوكول بيشتغل cleartext (HTTP، FTP، Telnet، SMTP من غير TLS) دي ثغرة سرية مباشرة. والشهادة المنتهية أو الـ self-signed في اللوجز بتبان كـ TLS handshake failure، والـ cipher suite ضعيف (RC4, 3DES, TLS 1.0) بيتفلاج في أي scan.

---

## Topic 6: Implementing Public Key Infrastructure

### من نوتك

- **PKI**: بندور فيها إننا نعمل البنية التحتية للـ public key، وبنعمل فيها **digital certificate** بتربط الـ public key بالهوية.
- **Certificate Authority**: هي الجهة اللي بتصدر الشهادة.

> **إضافة (مش من ملاحظاتك)**: الفصل ده كان تلات سطور في النوتبوك، فاتكمّل هنا بالمصطلحات اللي بتيجي في أي شغل SOC أو interview.

### المكونات

- **CA (Certificate Authority)**: الجهة اللي بتصدر الشهادات وتوقّعها بمفتاحها الخاص. هي أصل الثقة كلها.
- **Root CA**: أعلى شهادة في الهرم، وموجودة في الـ trust store بتاع النظام أو المتصفح.
- **Intermediate CA**: CA وسيطة موقّعة من الـ root، وبتصدر شهادات المواقع. وجودها بيحمي الـ root key لأنه بيفضل offline.
- **Certificate**: ملف بيربط الـ public key بهوية (اسم الموقع أو الشخص) وبيحتوي على تاريخ صلاحية والـ issuer والـ serial number.
- **CSR (Certificate Signing Request)**: الطلب اللي بيتبعت للـ CA فيه الـ public key والبيانات، وبيتوقّع بالـ private key.
- **Chain of trust**: السلسلة من شهادة الموقع للـ intermediate للـ root. لو أي حلقة فيها مش موثوقة، المتصفح بيطلع تحذير.

### إلغاء الشهادات (Revocation)

- **CRL (Certificate Revocation List)**: ليستة بالشهادات الملغية، المتصفح بينزّلها ويدور فيها.
- **OCSP**: استعلام لحظي على شهادة واحدة، أسرع من الـ CRL.
- **Expiry**: الشهادة بتنتهي بتاريخ، والانتهاء مش إلغاء.
- **Reasons for revocation**: تسريب الـ private key، أو الشهادة اتصدرت غلط، أو الموقع اتمسح.

### أنواع الشهادات اللي بتقابلها

| النوع | معناها |
|---|---|
| DV | Domain Validation، بتتحقق من ملكية الدومين بس |
| OV | Organization Validation، بتتحقق من الشركة |
| EV | Extended Validation، تحقق كامل، وكانت بتظهر بشريط أخضر |
| Wildcard | `*.example.com`، بتغطي الـ subdomains كلها |
| SAN | شهادة واحدة بتغطي أكتر من دومين |
| Self-signed | موقّعة من صاحبها، ومش موثوقة عند المتصفح |

> **إضافة (مش من ملاحظاتك)**: **Certificate pinning**: التطبيق بيقبل شهادة واحدة محددة بس، وده بيمنع MITM حتى لو المهاجم معاه شهادة موثوقة. و**mTLS**: الطرفين بيتحققوا من بعض، مش العميل بس.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC، أهم علامة على MITM أو DNS hijacking هي شهادة غلط: **issuer** غير معروف، **self-signed**، **hostname mismatch**، أو شهادة منتهية. في الـ proxy بتاع الشركة بتبان نفس العلامات، فبتفرّق بينهم بالـ policy وبالـ issuer.

> **إضافة (مش من ملاحظاتك)**: في TLS handshake العميل بيطلب الشهادة، بيتحقق من السلسلة والصلاحية والإلغاء، وبعدها بيتفقوا على مفتاح الـ session (symmetric) اللي البيانات بتتبعت بيه. الحاجات اللي بتكسر العملية دي: شهادة منتهية، ساعة الجهاز غلط، root CA مش موجودة، أو اعتراض من proxy.

---

## Topic 7: Implementing Authentication Controls

### نظام التحكم في الوصول (Access Control System)

- **Access control system**: هي الطريقة اللي بيتحكم بها في الوصول للموارد.
- **Subject**: اليوزر أو الجهاز اللي بيطلب access.
- **Object**: المورد اللي بيتحكم فيه (ملف، سيرفر، تطبيق).
- **IAM**: هو اللي بيعمل التنظيم ده من خلال أربع حاجات:

- **Identification**: إعلان الهوية (اسم المستخدم).
- **Authentication**: التحقق من الهوية (الباسورد أو البصمة).
- **Authorization**: التحقق من الصلاحيات (مسموح له بإيه).
- **Accounting**: متابعة اللي حصل وبيعمل إيه (اللوجز).

### عوامل التحقق (Authentication Factors)

- **1. Something you know**: زي الـ password.
- **2. Something you have**: زي الـ hard token.
- **3. Something you are**: biometric، زي الـ fingerprint.

> **إضافة (مش من ملاحظاتك)**: فيه عاملين كمان: **Somewhere you are** (الموقع الجغرافي أو الـ IP) و**Something you do** (أسلوب الكتابة أو المشي). ولما تجمع عاملين مختلفين من دول، ده **MFA**؛ ولما تجمع نفس النوع مرتين (باسورد + PIN) ده مش MFA، ده عامل واحد مكرر.

> **إضافة (مش من ملاحظاتك)**: مصطلحات بتقابلها في الشغل: **SSO** (تسجيل واحد لكل الأنظمة)، **Kerberos** (نظام تكتات في الدومين، وهو أساس تسجيل الدخول في Active Directory)، **SAML** و **OAuth** و **OIDC** (بروتوكولات تسجيل دخول وتفويض بين التطبيقات)، **RADIUS** و **TACACS+** (تحقق مركزي للأجهزة والشبكة)، **FIDO2/WebAuthn** (مفاتيح أمان passwordless)، و**PAP** (بيتبعت الباسورد cleartext) ضد **CHAP** (تحدي بدون إرسال الباسورد).

### هجمات الباسورد (Password Attack)

- **Plaintext Attack**: لو الباسورد متخزن أو بيتنقل غير مشفّر (clear text) فالمهاجم بياخده زي ما هو.
- **Online Attack**: بيجرب الباسورد على اليوزر نفسه على النظام الحقيقي.
- **Offline Attack**: بيبقى معاه الداتا بيز بالباسوردات المشفرة، وبيبدأ يفكها على جهازه، وبيبقى أسرع بكتير ومش بيتقفل منه أكونت.

### أنواع الهجوم (Types of Attack)

- **Brute force**: بيجرب كل الاحتمالات، بطيء جداً لكنه مضمون في الآخر.
- **Dictionary Attack**: بيجرب كلمات من قاموس أو ليستة باسوردات مشهورة.
- **Rainbow table**: داتا بيز فيها hash جاهز لكل باسورد شائع، فبيبحث بالـ hash مباشرة.
- **Hybrid Attack**: بيخلط الاتنين: كلمة من القاموس + أرقام أو رموز.

### أدوات (Tools)

- **Hashcat**
- **John the Ripper**
- **Hydra**

> **إضافة (مش من ملاحظاتك)**: الأدوات دي مش كلها نفس النوع. **Hashcat** و **John the Ripper** بيفكوا hashes offline، يعني محتاجين ملف باسوردات مسروق. أما **Hydra** فهو أداة **online** بتجرب على خدمة شغالة (SSH، FTP، RDP، HTTP login)، وبيعمل صوت على الشبكة وبيتقفل منه الأكونت بسرعة.

> **إضافة (مش من ملاحظاتك)**: أنواع تانية مهمة: **Password spraying** (بيجرب باسورد واحد شائع على كل اليوزرز، وده اللي بيعدي سياسة القفل)، **Credential stuffing** (باسوردات مسربة من موقع تاني بيتجربوا عندك)، و**On-path/kerberoasting** في بيئة Active Directory.

> **إضافة (مش من ملاحظاتك)**: دفاعات لازم تعرفها: **Account lockout** بعد عدد محاولات، **Salting** للباسوردات المخزنة، **Rate limiting**، **MFA**، وكشف تسجيل الدخول من مكان أو وقت غريب. و**passwordless** (مفاتيح أمان أو biometric) هو الاتجاه اللي بيقفل الباب ده أصلاً.

---

## Topic 8: Implementing Identity and Account Management

### إدارة الهوية (Identity Management)

- **Background check**: بيتم عمل فحص لخلفية الموظف قبل ما يتوظف.
- **Onboarding**: المرحلة اللي بيبدأ فيها الموظف شغله، وبيتم فيها إنشاء الحساب وإعطاؤه الصلاحيات، وبيتم عن طريق **HR & IT** مع بعض.
- **NDA (Non-Disclosure Agreement)**: عدم الإفصاح، وده بيكون اتفاق بين الشركة والموظف بيمنع تسريب معلومات الشركة.

### إدارة الصلاحيات (Privilege Management)

- **Separation of Duties**: توزيع المهام، وده بيمنع إن الشخص يبقى مسيطر على العملية كلها لوحده. يعني محدش يقدر يعمل حاجة كاملة من أولها لآخرها.
- **Least Privilege**: أقل صلاحيات ممكنة، واللي بتكفي إنه يعمل شغله.
- **Job Rotation**: التبديل الوظيفي (إجبارياً)، يعني الموظف بيتنقل بين مهام مختلفة بشكل دوري.
- **Mandatory Vacation**: إجازة إجبارية مدفوعة، وده بيساعد إنه يكتشف أي حاجة غلط بتحصل لو حد مكانه.
- **Offboarding**: إنهاء الخدمة، بيتم فيها إلغاء الحساب وسحب الصلاحيات.

### سياسات الحساب (Account Policies)

- كل account بيتم عملها على الأقل بتكوين **SID** خاص بيه.
- الـ account بياخد صلاحياته من الـ role اللي هو فيه.

### تدقيق الحسابات (Account Audits)

- بيتم عمل مراجعة بشكل دوري على الحسابات والأذونات.

> **إضافة (مش من ملاحظاتك)**: الـ **SID** (Security Identifier) رقم فريد لكل حساب في ويندوز، والصلاحيات مربوطة بالـ SID مش بالاسم، فلو حد غيّر اسم الحساب صلاحياته مابتتغيرش.

> **إضافة (مش من ملاحظاتك)**: أنواع الحسابات: **User**، **Administrator/root** (لازم تكون محصورة)، **Service account** (بتشغل خدمة وبتكون صلاحياتها واسعة من غير مراقبة، وده هدف مفضل للمهاجم)، **Shared account** (خطر لأنه بيمنع المحاسبة)، **Guest** (لازم تكون مقفولة). و**PAM** (Privileged Access Management) هي طبقة بتخزن صلاحيات الأدمن وتمنحها وقت الحاجة بس (**Just-in-Time**).

> **إضافة (مش من ملاحظاتك)**: في نهاية الخدمة الترتيب المهم: قفل الحساب فوراً، سحب الـ tokens والجلسات، استرجاع الأجهزة والمفاتيح، وتغيير أي باسورد مشترك كان يعرفه. تعطيل الحساب (disable) أفضل من مسحه (delete) في الأول، لأن المسح بيضيّع أثر اللي عمله في اللوجز.

> **إضافة (مش من ملاحظاتك)**: موديلات الصلاحيات: **RBAC** (بالدور)، **ABAC** (بالصفات: القسم، الوقت، الجهاز)، **Rule-based** (بقواعد)، **MAC** (تصنيف إجباري، زي military)، **DAC** (المالك بيحدد). و**Account audit** بيدور على حسابات قديمة مش مستخدمة، حسابات من غير مالك، وصلاحيات زيادة.

---

## Topic 9: Implementing Secure Network Designs

### أنواع الهجمات (Attack Types)

- **1. Man in the Middle Attack**: هو إن الـ attacker يبقى في النص بين الطرفين، فيقدر يقرأ أو يعدّل. وبيستغل حاجات زي الـ ARP spoofing أو DNS، أو يوجّه الترافيك لموقع خبيث.

- **2. MAC Cloning / MAC Spoofing**: بيعمل تغيير للـ MAC بتاعه عشان يبقى شكل جهاز تاني، وده بيعدّي على قواعد الـ switch.

- **3. MAC Flooding Attack**: بيبعت طلبات كتير عشان يملأ الـ CAM table بتاعة الـ switch، ولما الجدول يتملى الـ switch بيبدأ يبعت لكل البورتات، وده بيخلي الـ switch يتقلب hub.

- **حلول الـ Attacks**: **Port Security** على الـ switch.

### هجمات الواي فاي (Wireless Attacks)

- **1. Evil Twin**: نقطة وصول مزيفة بنفس اسم الشبكة الأصلية، المستخدم يتصل بيها والترافيك يعدي على المهاجم.
- **2. Jamming**: التشويش على الإشارة عشان تقطع الشبكة.

> **إضافة (مش من ملاحظاتك)**: من نفس العيلة: **Deauthentication attack** (بيبعت frame بيفصل الأجهزة عن الـ AP، وده بيستخدم لتسريع هجوم الـ evil twin أو التقاط الـ handshake)، **Rogue AP** (AP مش مصرح بيها جوه الشركة)، **On-path** هو الاسم الحديث للـ MITM، و**ARP spoofing** هو أشهر طريقة عملياً لتنفيذه على الشبكة المحلية. دفاعاتها: **Dynamic ARP Inspection**، **802.1X**، و**WPA3**.

### تصميم الشبكة الآمن (Secure Network Design)

- **البيكارية أو المخاطر اللي بتواجه الشبكة بتاعة الشركة**: (الكلمة غير واضحة في الأصل)
- **1. Single Point of Failure**: نقطة واحدة لو وقعت الشبكة كلها بتقع.
- **2. Lack of Documentation**: مفيش توثيق للشبكة، فمحدش يعرف إيه المتصل بإيه.

### أجهزة الشبكة (Network Appliances)

- **1. Switch**
- **2. Access Point**
- **3. Router**
- **4. Firewall**
- **5. Load Balancer**

### الـ DMZ

- **DMZ**: هي منطقة منفصلة في الشبكة بتتحط فيها السيرفرات اللي بتقدم خدمات للناس من برا، زي web server أو mail server، عشان لو اتخترقت مايوصلوش للشبكة الداخلية.

> **إضافة (مش من ملاحظاتك)**: الـ DMZ بتكون بين **external firewall** (ناحية الإنترنت) و**internal firewall** (ناحية الشبكة الداخلية). الـ web server في الـ DMZ بيتكلم مع الـ database الداخلي من خلال قاعدة محددة بس، مش اتصال مفتوح.

> **إضافة (مش من ملاحظاتك)**: أدوات تصميم تانية لازم تعرفها: **Segmentation** (تقسيم الشبكة لـ VLANs أو zones)، **Jump server / bastion host** (نقطة دخول واحدة للإدارة)، **Zero Trust** (مفيش ثقة تلقائية، كل طلب بيتحقق منه)، **NAC** (بيمنع الأجهزة غير المصرح بها إنها تتصل)، و**SDN** (شبكة بتتظبط بالبرمجة).

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: الـ MAC flooding بيبان في لوجز السويتش كـ CAM table full أو MAC flaps. والـ port security بتحل الـ flooding والـ spoofing مع بعض: بتحدد عدد MACs على البورت وتقفل البورت لو حصل تجاوز.

---

## Topic 10: Implementing Security Appliances

### الـ Firewall

- **Firewall**: جهاز بيتركب في شبكة الشركة عشان يحميها.
- **Access Control List**: هي الطريقة اللي بيتحكم بها الـ firewall. وهي عبارة عن **packet filtering**: الـ firewall بيبقى شايف الـ packet وبيطبق عليها القواعد اللي هي **accept** و **deny**.

### طريقة عمل الـ Firewall

- **1. Stateless**: بيبص على كل packet لوحده، ومش فاكر اللي قبله.
- **2. Stateful**: بيفتكر الاتصالات اللي شغالة (state table)، فبيرفض أي packet مش تابع لاتصال بدأ من جوه.

### أجيال الـ Firewall

- **1. Layer 4**: بيشتغل على الـ transport layer، يعني بيبص على الـ IP والـ port.
- **2. Layer 7**: بيشتغل على الـ application layer، يعني بيبص جوه الـ traffic نفسه (زي URL أو application).

> **إضافة (مش من ملاحظاتك)**: الفصل ده كان عناوين بس، فاتكمّل: الـ **Layer 7 firewall** هو اللي بيتسمى **NGFW** (Next-Generation Firewall)، وبيضيف **application awareness**، **IPS**، و**TLS inspection**. وفيه أنواع تانية: **Proxy firewall** (بيقطع الاتصال ويعيد بناءه)، **WAF** (بيحمي الـ web application من SQLi و XSS)، **UTM** (كل حاجة في بوكس واحد)، **IDS** (بيكتشف بس) و**IPS** (بيكتشف ويمنع).

> **إضافة (مش من ملاحظاتك)**: قواعد الـ firewall بتتقرأ من فوق لتحت وأول قاعدة مطابقة هي اللي بتحكم، وفي آخر القايمة **implicit deny**. ترتيب القواعد غلط = ثغرة حقيقية، وده من أشهر أخطاء الـ config اللي بتظهر في الـ audit.

> **إضافة (مش من ملاحظاتك)**: الـ **IDS** بيشتغل **passive** (بيقرأ من SPAN/mirror port) والـ **IPS** بيشتغل **inline** (الترافيك بيعدي منه). الـ IDS بيطلع alerts بس، والـ IPS بيقدر يقطع. و**Honeypot** جهاز طُعم لجذب المهاجم ومراقبة أسلوبه.

> **إضافة (مش من ملاحظاتك)**: في اللوجز، الفرق بين stateless و stateful بيبان في رفض الاتصالات اللي جاية من برا من غير طلب: stateless بيرفضها كويس، بس بيسمح بحركة مش شرعية جوه الاتصال. stateful بيقفل الباب ده لأنه بيتابع الـ handshake.

---

## Topic 11: Implementing Secure Network Protocols

### الـ DHCP

- **DHCP**: بروتوكول بيدّي الـ IPs تلقائياً للأجهزة (Dynamic Host Configuration Protocol).

### هجمات (Some Attacks)

- **DHCP Spoofing**: بيبقى فيه rogue DHCP server بيوزّع إعدادات غلط (gateway أو DNS بتاع المهاجم)، فالعملاء بيمشوا على الترافيك بتاعه، وده طريق لـ MITM.
- **DHCP Starvation**: المهاجم بيستهلك كل عناوين الـ DHCP pool بطلبات وهمية، فلما جهاز جديد يطلب IP مابيلاقيش، وبعدها بيقدر هو يبقى الـ DHCP الوحيد.

### الحل (Solve of the DHCP Attacks)

- **DHCP Snooping**: خاصية على الـ switch، بتحدد بورتات trusted (اللي ناحية الـ DHCP server) وباقي البورتات untrusted، فبيمنع رسائل DHCP من الأجهزة العادية.

### هجمات الـ DNS (DNS Attack)

- **DNS Poisoning**: بيخلي السيرفر يرجّع IP غلط للموقع، فالمستخدم يروح لموقع المهاجم، وده طريق تاني لـ MITM.
- **DNS Client Cache Poisoning**: تعديل على ملف الـ hosts على الجهاز نفسه، فبيتخطى الـ DNS خالص.

### الحل (Solve of DNS Attack)

- **DNSSEC**: بروتوكول بيأمّن DNS عن طريق التوقيع الرقمي للردود، فبيرفض أي رد متعدّل.

> **إضافة (مش من ملاحظاتك)**: حاجات بتكمّل الفصل ده: **RA Guard** (بيمنع إعلانات الراوتر المزيفة)، **Dynamic ARP Inspection** (بيمنع ARP spoofing)، و**DNS over HTTPS / DNS over TLS** (بيشفّروا استعلامات الـ DNS نفسها). و**DNS sinkhole** هو اللي بتحوّل الدومينات الخبيثة لسيرفر ميت.

> **إضافة (مش من ملاحظاتك)**: جدول البروتوكولات الآمنة وبدائلها اللي بتسأل في الانترفيو:

| غير آمن | البديل الآمن |
|---|---|
| HTTP | HTTPS (TLS) |
| Telnet | SSH |
| FTP | SFTP / FTPS |
| SNMP v1/v2 | SNMPv3 |
| LDAP | LDAPS |
| POP3/IMAP | POP3S / IMAPS |
| TFTP | SCP |

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC، الـ DHCP starvation و spoofing بيبانوا في لوجز السويتش كـ DHCP snooping violation، والـ DNS poisoning بيبان كردود DNS فيها IP مختلف لنفس الدومين أو استعلامات كتير لـ domains عشوائية (DGA). و**DNS beaconing** (استعلام دوري منتظم لدومين واحد) من أشهر علامات الـ malware.

---

## Topic 12: Implementing Host Security Solutions

### الـ Host

- **Host**: هو الجهاز اللي بيتعامل معاه الـ user، والـ endpoint.

### التقسية (Hardening)

- **Hardening**: إنك تظبط الجهاز بتاعي بحيث يكون أقوى، وتقفل كل حاجة مش محتاجها.
- الحاجات الأساسية: **إيقاف الخدمات غير المستخدمة**، و**antivirus**، وكل التحديثات.

### الـ Patch

- **Patch**: إنك تختصر إن الجهاز بتاعك يبقى **up to date**.

### حماية الـ Endpoint

- **Endpoint Protection Platform**: إنك تحمي الجهاز بتاعك عن طريق **antivirus** بيتم إدارته مركزياً، وكل حاجة بتتم مراقبتها من مكان واحد.

### منع تسريب البيانات

- **Data Loss Prevention**: الـ DLP هو برنامج بيراقب كل حاجة بتخرج من جهازك، ومثلاً بيوقف عملية نقل بيانات أو معلومات معينة.

> **إضافة (مش من ملاحظاتك)**: الفصل ده كان مختصر، فاتكمّل بالمصطلحات اللي بتفرق: **EDR** (بيراقب السلوك ويقدر يعزل الجهاز ويعمل investigation، وده اللي بيشتغل عليه الـ SOC فعلاً)، **XDR** (نفس الفكرة على مستوى الشبكة والبريد والسحابة)، **HIDS** (كشف على الجهاز نفسه) و**HIPS** (منع)، **Application allowlisting** (مفيش برنامج يشتغل غير اللي في القايمة)، **Full disk encryption** (BitLocker / LUKS)، **Secure Boot** و**TPM** (يضمنوا إن الـ boot مااتعدلش).

> **إضافة (مش من ملاحظاتك)**: **Baseline**: صورة معروفة للحالة الطبيعية للجهاز، وأي انحراف عنها تنبيه. و**Group Policy** في الدومين هو اللي بيطبق الـ hardening على كل الأجهزة مرة واحدة. و**Sandboxing** بيشغّل الملف المشبوه في بيئة معزولة قبل ما يعدي.

> **إضافة (مش من ملاحظاتك)**: الـ DLP بيشتغل على ثلاث حالات: **in use** (على الجهاز)، **in motion** (على الشبكة)، **at rest** (على السيرفر). وبيستخدم **patterns** (أرقام بطايق، PII) و**watermarking** عشان يكتشف البيانات الحساسة.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: أهم مصادر اللوجز على الـ host هي **Windows Event Logs** (خصوصاً 4624 تسجيل دخول ناجح، 4625 فاشل، 4688 عملية جديدة، 4720 حساب جديد)، و**Sysmon**، و**PowerShell logging**. ولو الـ antivirus اتقفل أو الـ patch اتأخر، ده بحد ذاته finding.

---

## Topic 13: Implementing Secure Mobile Solutions

### نشر الأجهزة المحمولة (Mobile Device Deployment)

- **Mobile device deployment**: هي الطريقة اللي بيتم بها access على الـ device بتاع الشركة.
- **BYOD**: الطريقة اللي بيجيب بيها الموظف جهازه الشخصي ويشتغل بيه.
- **COBO**: جهاز الشركة لكن مخصص للشغل بس (Corporate Owned, Business Only).
- **COPE**: زي اللي فوق، ولكن بيبقى فيه استخدام شخصي برضه (Corporate Owned, Personally Enabled).

### إدارة أجهزة الشركة

- **Enterprise Mobility Management (EMM)**: هي المسؤولة عن إدارة الـ devices وبيتم عملها وقت إيه.
- **Mobile Device Management**: بيتحكم في الجهاز نفسه (قفل، مسح، سياسات).
- **Mobile App Management**: بيتحكم في التطبيقات اللي على الجهاز (توزيع، منع نسخ، عزل بيانات الشغل).

> **إضافة (مش من ملاحظاتك)**: فيه موديل كمان: **CYOD** (الموظف يختار من أجهزة معتمدة والشركة بتشتريها)، و**VDI** (الشغل كله على سيرفر والجهاز مجرد شاشة، فمفيش بيانات على الموبايل). و**Containerization** بتفصل بيانات الشغل في وعاء منفصل عن بياناته الشخصية، وده اللي بيخلي BYOD مقبول.

> **إضافة (مش من ملاحظاتك)**: مخاطر الموبايل اللي بتتقفل بـ MDM/MAM: **Jailbreaking / Rooting** (بيكسر حماية النظام)، **Sideloading** (تطبيقات من برا الستور)، **Malicious app** بيطلب صلاحيات زيادة، **Wi-Fi مفتوح** و**evil twin**، **Bluetooth** و**tethering** غير مصرح بيهم، وفقدان الجهاز نفسه. سياسات MDM القياسية: PIN إجباري، تشفير، منع الـ root، مسح عن بعد، ومنع الكاميرا في أماكن معينة.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: **MDM enrollment** لجهاز غريب، أو تطبيق اتشال من الإدارة (unmanaged app)، أو محاولة فك الـ jailbreak، دول كلهم alerts. و**app reputation** و**side-loading detection** بيمنعوا أخطر باب دخول على الموبايلات.

---

## Topic 14: Secure Application Concepts

### مقدمة

- **An application attack** بيستهدف ثغرة في الـ OS أو في الـ application software نفسه.

### التعامل مع الأخطاء (Error Handling)

- **Error handling**: لو حصل error في التطبيق، الرسالة اللي بتظهر للمستخدم لازم تكون عامة ومفيهاش تفاصيل عن النظام أو الـ stack trace، لأن التفاصيل دي بتدّي المهاجم خريطة.

### إدخال البيانات (Improper Input Handling)

- **Improper input handling**: هي إن التطبيق بياخد input من المستخدم من غير تحقق، وده أصل معظم الثغرات.
- الحل: الـ developer لازم يعمل **validation** على كل الـ input اللي جاي، ويتأكد إنه من النوع والطول المتوقعين.

### الـ Overflow Attack

- **Overflow attack**: هو إن المهاجم يبعت input أكبر من حجم الـ buffer المخصص، فالبيانات تزيد وتكتب فوق الذاكرة المجاورة، وده ممكن يخلي البرنامج يقع أو ينفّذ كود.

### الـ Memory Leak

- **Memory leak**: البرنامج بيحجز ذاكرة ومش بيرجّعها للنظام بعد ما يخلص منها، ولو اتكرر كتير الذاكرة تخلص والخدمة تقع. **(متصححة، شوف الملحق)**

> **إضافة (مش من ملاحظاتك)**: أسماء الثغرات اللي بتيجي مع بعض في نفس الباب: **SQL Injection** (input بيعدي لاستعلام قاعدة بيانات)، **XSS** (كود بيتنفذ في متصفح مستخدم تاني)، **CSRF** (طلب بيتعمل باسم المستخدم من غير علمه)، **IDOR** (الوصول لسجل حد تاني بتغيير رقم)، **Race condition** (تنفيذ متزامن بيكسر المنطق)، **Insecure deserialization**، و**Directory traversal** (`../../`).

> **إضافة (مش من ملاحظاتك)**: دفاعات على مستوى التطبيق: **Input validation** (allowlist مش blocklist)، **Output encoding**، **Parameterized queries**، **WAF**، **Code signing**، **Secure SDLC** (الأمان من مرحلة التصميم)، **SAST/DAST** (فحص الكود وفحص التطبيق شغال)، و**Sandboxing**.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: الـ overflow والـ crash بيسيبوا أثر في لوجز التطبيق (exception متكرر، process بيموت)، والـ SQLi بيبان في الـ web logs كطلبات فيها `' OR 1=1` أو `UNION`. و**memory leak** لو سببه خطأ في الكود بيظهر كاستهلاك ذاكرة بيزيد باستمرار لحد ما الـ service تقع.

---

## Topic 16: Privacy and Data Classification

### الخصوصية (Privacy)

- **Privacy**: حقوق الشخص على بياناته: **edit** و **view** و **delete**.

### تصنيف البيانات (Data Classification)

- **Public**: بيانات متاحة لأي حد من غير مشكلة.
- **Confidential**: بيانات مش مسموح بالوصول ليها غير لمصرح لهم بس.
- **Critical**: بيانات لو ظهرت بتضر الشركة بشكل كبير.

### أنواع البيانات (Types of Data)

- **Proprietary**: بيانات خاصة بالشركة.
- **Private**: بيانات خاصة بالشخص.
- **Sensitive**: بيانات حساسة، لو ظهرت بتضر صاحبها.

### فئات البيانات (Categories)

- **PII**: بيانات شخصية تعرّف الشخص (اسم، رقم قومي، عنوان).
- **Health Information**: بيانات صحية.
- **Financial Information**: بيانات مالية.

> **إضافة (مش من ملاحظاتك)**: العناوين في نوتك مخلوطة شوية (شوف الملحق). الترتيب الصح: **Labels/levels** هي درجات السرية (Public، Private، Sensitive، Confidential، Critical)، و**Data types** هي نوع البيانات (Proprietary، PII، PHI، Financial). يعني Public/Confidential/Critical مش أنواع بيانات، دول درجات.

> **إضافة (مش من ملاحظاتك)**: **الأدوار**: **Data owner** (المسؤول عن البيانات ويحدد تصنيفها)، **Data controller** (بيحدد ليه وليه بتتجمع)، **Data processor** (بينفذ نيابة عن الـ controller)، **Data custodian** (بيحفظها ويأمّنها تقنياً)، **Data steward** (بيضمن الجودة والالتزام).

> **إضافة (مش من ملاحظاتك)**: مصطلحات لازم تعرفها: **PHI** (بيانات صحية محمية)، **Data sovereignty** (البيانات لازم تفضل جوه حدود الدولة)، **Retention** (مدة الاحتفاظ القانونية)، **Right to be forgotten**، **Data masking** و**Tokenization** (إخفاء القيمة الحقيقية)، و**GDPR** كأشهر تنظيم لحماية البيانات.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: تسريب PII أو PHI هو اللي بيحوّل أي incident لـ **reportable breach**. أول حاجة بتتعمل في التحقيق هي تحديد نوع البيانات اللي اتسربت وعدد السجلات، لأن ده اللي بيحدد الالتزام القانوني.

---

## Topic 17: Incident Response

### الحادثة (Incident)

- **Incident**: هي حاجة مش طبيعية حصلت على الشبكة.

### مراحل التعامل مع الحادثة (Incident Response Process)

- **Preparation**: المراقبة والاستعداد قبل ما تحصل أي حاجة (خطة، أدوات، صلاحيات، تدريب).
- **Identification**: التأكد من اللوج أو الـ event إنه فعلاً فيه خطر، مش إنذار كاذب.
- **Containment**: الاحتواء، بحيث إنه يوقف الـ attack وميتشرش، وده بيكون على مراحل وبعد ما ناخد نسخة من الأدلة.
- **Eradication**: إنه يتخلص من الـ attack ويشيل السبب الأصلي (الملف الخبيث، الحساب المخترق، الثغرة).
- **Recovery**: التأكد إن الأجهزة رجعت للعمل بشكل طبيعي وآمن.
- **Report**: التوثيق والـ (lessons learned)، يعني إيه اللي اتعلمناه وإيه اللي بيتحسن.

### سلسلة القتل (Cyber Kill Chain)

- **1. Recon**: الاستطلاع وجمع المعلومات.
- **2. Weaponization**: تجهيز السلاح (ملف أو exploit جاهز).
- **3. Delivery**: التوصيل للمستخدم.
- **4. Exploitation**: استغلال الثغرة.
- **5. Installation**: تثبيت الـ malware.
- **6. Command**: الاتصال بسيرفر التحكم (C2).
- **7. Objective**: تحقيق الهدف (سرقة بيانات، تشفير، تعطيل).

> **إضافة (مش من ملاحظاتك)**: المراحل القياسية في NIST بتسمى التانية **Detection & Analysis**، والأخيرة **Post-incident Activity**. وفيه قبل الـ containment خطوة **Preservation** (حفظ الأدلة) لأن الاحتواء ممكن يمسح أثر.

> **إضافة (مش من ملاحظاتك)**: أنواع الاحتواء: **Isolation** (عزل الجهاز من الشبكة)، **Account disable**، **Block IP/domain** على الـ firewall، أو **segmentation**. و**Playbook** هو الخطوات المكتوبة لكل نوع حادثة، و**Tabletop exercise** تدريب على خطة بدون حادثة حقيقية.

> **إضافة (مش من ملاحظاتك)**: **Severity** بتتحدد بالـ impact والـ scope: جهاز واحد ولا سيرفر حرج، بيانات اتسربت ولا لأ. و**Escalation** بتروح للـ IR lead أو الـ management حسب الـ playbook. و**MITRE ATT&CK** هي المكتبة اللي بتربط كل خطوة من خطوات المهاجم بالكشف بتاعها.

---

## Topic 18: Digital Forensics

### التحقيق الجنائي الرقمي (Digital Forensics)

- **Digital Forensics**: هو إنه بيعمل نسخة من الهارد أو من البيانات اللي على الجهاز، وبيشتغل عليها بعدين عشان يحلل الهجوم.

> **إضافة (مش من ملاحظاتك)**: الفصل ده كان تعريف بس، فاتكمّل بالمصطلحات اللي بتحكم الشغل ده.

### المبادئ

- **Order of volatility**: ابدأ بالأقل ثباتاً: الميموري (RAM) الأول، بعدها الشبكة والجلسات، بعدها الملفات المؤقتة، وأخيراً القرص. لو عكست الترتيب بتضيّع دليل.
- **Chain of custody**: سجل مين استلم الدليل وامتى وفين، من غير انقطاع. أي فجوة فيه بتضعف الدليل في المحكمة.
- **Write blocker**: جهاز أو أداة بتمنع الكتابة على الدليل الأصلي وقت النسخ.
- **Image / bit-for-bit copy**: نسخة مطابقة بالبايت، وبعدها بيتأكد بـ **hash** (MD5 أو SHA-256) إن النسخة زي الأصل.
- **Legal hold**: منع مسح أي بيانات ليها علاقة بقضية أو تحقيق.
- **E-discovery**: استخراج الأدلة الإلكترونية بشكل منظم للقضية.

### مصادر الأدلة

| المصدر | أمثلة |
|---|---|
| الميموري | العمليات الشغالة، الاتصالات، الـ malware في الذاكرة |
| القرص | ملفات، MFT، recycle bin، prefetch |
| السجلات | Windows Event Logs، Sysmon، application logs |
| الشبكة | pcap، firewall logs، DNS logs |
| الحساب | login history، cloud audit logs |

> **إضافة (مش من ملاحظاتك)**: أول حاجة بيعملها الـ first responder: يعزل الجهاز عن الشبكة من غير ما يقفله (power off بيمسح الميموري)، ويصوّر الشاشة، ويبدأ سجل الـ chain of custody. و**التصوير** أهم من التحليل في الأول، لأن التحليل ممكن يتكرر لكن الدليل بيتمسح مرة واحدة.

> **إضافة (مش من ملاحظاتك)**: من ناحية الـ SOC: التحقيق بيبدأ من **alert** وبيوصل لـ **timeline** للأحداث. بتحط كل حدث بوقته (login، process، اتصال شبكي، تعديل ملف) في خط زمني واحد، وده اللي بيحكي القصة ويثبت مين عمل إيه.

---

## Topic 19: Risk Management

### إدارة المخاطر (Risk Management)

- **Risk Management**: هو المراحل اللي بتمشي فيها الشركة عشان تحمي نفسها من الهجمات.

### المراحل (The Process)

- **1. Identify mission essential functions**: تحديد الوظائف الأساسية للشركة اللي مينفعش تقف، وتحديد الهجمات اللي ممكن تأثر عليها.
- **2. Identify Vulnerabilities**: تحديد أنواع الثغرات اللي ممكن تصيب الشركة.
- **3. Identify Threats**: تحديد إيه الـ exploit اللي ممكن يستغل الثغرة دي.
- **4. Analyze business impacts**: إنك تحلل الـ impact وتحسبه بالفلوس أو بالخسارة.
- **5. Identify risk response**: إنك تحدد إزاي الشركة تقدر تتعامل مع الخطر، وده بيتم على حسب أهميته بالنسبة للشركة.

> **إضافة (مش من ملاحظاتك)**: الردود على المخاطر أربعة: **Mitigate** (تقلل الاحتمال أو التأثير بكنترول)، **Transfer** (تأمين أو تعاقد)، **Avoid** (توقف النشاط نفسه)، **Accept** (تتحملها لأن تكلفة العلاج أكبر). واللي بيفضل بعد الكنترول اسمه **Residual risk**، واللي الشركة مستعدة تتحمله اسمه **Risk appetite / tolerance**.

> **إضافة (مش من ملاحظاتك)**: **Risk register** جدول فيه كل خطر واحتماله وتأثيره ومالكه والرد عليه. و**Risk matrix** بترتبهم (احتمال × تأثير). الحساب الكمي: **SLE** (خسارة الحادثة الواحدة) × **ARO** (عدد مراتها في السنة) = **ALE** (الخسارة السنوية المتوقعة).

> **إضافة (مش من ملاحظاتك)**: مصطلحات BCP/DR اللي بتسأل مع الباب ده: **BIA** (تحليل أثر العمل)، **RTO** (أقصى وقت مسموح للانقطاع)، **RPO** (أقصى قدر بيانات ممكن تخسره)، **MTTR** (متوسط وقت الإصلاح)، **MTBF** (متوسط الوقت بين الأعطال). ولازم تفرّق بين **Risk** (احتمال ضرر) و**Threat** (المصدر) و**Vulnerability** (الثغرة) و**Exposure** (اللي مكشوف فعلاً).

---

## الملحق أ: التصحيحات

كل تصحيح هنا مربوط برقم، والرقم ده موجود جنب المكان اللي اتصلح في الموضوع نفسه.

**1. Threat (Topic 2)**
- الأصل: «Threat: يعني أي حاجة، وهي أي شخص بيستغل الثغرة».
- الصح: **Threat** هو أي حاجة ممكن تسبب ضرر: شخص، أو عطل، أو كارثة طبيعية. اللي بيستغل الثغرة اسمه **Threat Actor**، وانت كتبت التعريف ده صح في السطر اللي بعده.

**2. Vulnerability (Topic 2)**
- الأصل: «ثغرة ضعف في النظام ممكن تتغلب عليها».
- الصح: الثغرة هي **ضعف ممكن يتستغل** (يتغلّب عليه من المهاجم). الصياغة الأصلية بتقلب المعنى، كأن النظام هو اللي بيتغلب على الثغرة.

**3. Phishing (Topic 4)**
- الأصل: «الـ victim بيتفتن ما بيفتحش لينك، ممكن يفتح مرفق».
- الصح: الضحية ممكن تضغط على **لينك** أو تفتح **مرفق**، والاتنين بيعملوا نفس الحاجة: تشغيل محتوى خبيث أو تسليم بيانات.

**4. أدوات الباسورد (Topic 7)**
- الأصل: Hashcat و John the Ripper و Hydra مكتوبين مع بعض تحت «Tools».
- الصح: **Hashcat** و **John the Ripper** أدوات **offline** (بتفك hash مسروق)، و**Hydra** أداة **online** بتجرب على خدمة شغالة زي SSH أو RDP. الفرق ده بيسأل عنه في الانترفيو.

**5. DMZ (Topic 9)**
- الأصل: «منطقة بيتحط فيها الـ firewall أو الراوتر، وده اللي بيخلي الناس توصّل للشبكة».
- الصح: **DMZ** منطقة منفصلة بين الـ firewall الخارجي والداخلي، بيتحط فيها السيرفرات اللي بتقدم خدمات للناس من برا (web، mail). الراوتر والـ firewall مش بيستقروا جواها، هما اللي بيعزلواها.

**6. Memory leak (Topic 14)**
- الأصل: «هو إن الـ Attack بيستهلك الـ memory».
- الصح: **Memory leak** عيب في البرمجة: التطبيق بيحجز ذاكرة ومش بيرجّعها. المهاجم ممكن يستغلها (يبعت طلبات تكرر التسريب) لحد ما الخدمة تقع، لكن العيب نفسه مش الهجوم.

**7. تصنيف البيانات (Topic 16)**
- الأصل: العناوين مقلوبة: «Data classification: public / confidential / critical» و«Types of data: proprietary / private / sensitive».
- الصح: **Public / Private / Sensitive / Confidential / Critical** دي **درجات تصنيف** (levels)، و**Proprietary / PII / PHI / Financial** دي **أنواع بيانات**. المحتوى نفسه صح، العناوين بس اللي محتاجة تتظبط.

**8. مراحل الـ Incident Response (Topic 17)**
- الأصل: المراحل اسمها Preparation / Identification / Containment / Eradication / Recovery / Report.
- الصح: الأسماء القياسية (NIST): **Preparation**، **Detection & Analysis**، **Containment, Eradication & Recovery**، **Post-incident Activity**. وكمان **حفظ الأدلة** بيحصل قبل الاحتواء مش بعده، لأن العزل ممكن يمسح أثر.

**9. أجيال الـ Firewall (Topic 10)**
- الأصل: «أجيال الـ firewall: Layer 4 و Layer 7».
- الصح: التقسيم ده بيوصف **نوع الفحص** مش جيل. Layer 4 = بيفحص IP و port، وLayer 7 = بيفحص التطبيق، واللي بيجمع ده مع IPS و TLS inspection اسمه **NGFW**. والأجيال الحقيقية: packet filter، stateful، application/proxy، next-gen.

---

## الملحق ب: اللي اتزاد على نوتك

كل بوكس في الكتاب مكتوب عليه «إضافة (مش من ملاحظاتك)». دي قايمة بكل الأقسام اللي اتزادت، عشان تعرف بالظبط إيه اللي انت كتبته وإيه اللي أنا كمّلته.

| الموضوع | اللي كان في نوتك | اللي اتزاد |
|---|---|---|
| 1 | تعريفات، CIA، policy، SOC/IR، أنواع الكنترولز | تصنيف الكنترولز (technical/managerial/operational)، directive و recovery، أمثلة CIA من اللوجز |
| 2 | تعريفات، أنواع hackers، attack vectors، darknet | درجات الـ threat intel، الـ IoC والـ TTP، أنواع الـ actors (nation-state، insider، hacktivist)، shadow IT |
| 3 | الأوامر، sniffing، أنواع الثغرات | جدول: كل أمر بيبان فين في اللوجز، فرق scan/pentest/audit/hunt، CVSS، false positive/negative، exposure |
| 4 | social engineering وأنواعه، malware وأنواعه | smishing، pharming، pretexting، watering hole، BEC، ransomware، logic bomb، fileless، C2 |
| 5 | سطرين + عناوين فاضية | symmetric، asymmetric، hashing، digital signature، جدول مقارنة، hybrid encryption، salt/IV/escrow، زاوية الـ SOC |
| 6 | تلات سطور | root/intermediate CA، CSR، chain of trust، CRL/OCSP، أنواع الشهادات، pinning، mTLS، TLS handshake |
| 7 | access control، IAM، عوامل، password attacks | MFA والعوامل الخمسة، SSO/Kerberos/SAML/RADIUS، spraying، credential stuffing، salting، lockout |
| 8 | onboarding، NDA، privilege management، offboarding | SID بالتفصيل، أنواع الحسابات، PAM و JIT، ترتيب الخروج من الخدمة، موديلات الصلاحيات (RBAC/ABAC/MAC/DAC) |
| 9 | MITM، MAC attacks، wireless، تصميم، أجهزة | deauth، rogue AP، 802.1X، segmentation، jump server، zero trust، NAC، SDN، زاوية اللوجز |
| 10 | firewall، ACL، stateless/stateful، L4/L7 | NGFW، proxy، WAF، UTM، IDS/IPS passive vs inline، honeypot، ترتيب القواعد و implicit deny |
| 11 | DHCP و DNS attacks وحلولهم | RA Guard، DAI، DoH/DoT، DNS sinkhole، جدول البروتوكولات غير الآمنة وبدائلها، beaconing |
| 12 | host، hardening، patch، EPP، DLP | EDR/XDR، HIDS/HIPS، allowlisting، تشفير القرص، Secure Boot/TPM، baseline، GPO، حالات DLP الثلاثة، Windows event IDs |
| 13 | deployment models، EMM/MDM/MAM | CYOD، VDI، containerization، jailbreak/root، sideloading، سياسات MDM، تنبيهات الـ SOC |
| 14 | error handling، input handling، overflow، memory leak | SQLi/XSS/CSRF/IDOR/race condition، دفاعات التطبيق، SAST/DAST، SDLC آمن |
| 16 | privacy، تصنيفات، فئات | الأدوار (owner/controller/processor/custodian)، PHI، sovereignty، retention، masking، GDPR |
| 17 | incident، 6 مراحل، kill chain | preservation، أنواع الاحتواء، playbook، tabletop، severity/escalation، MITRE ATT&CK |
| 18 | تعريف واحد | order of volatility، chain of custody، write blocker، hashing الدليل، legal hold، e-discovery، مصادر الأدلة |
| 19 | تعريف و5 مراحل | أربع ردود على الخطر، residual risk، risk register/matrix، SLE/ARO/ALE، BIA/RTO/RPO/MTTR/MTBF |

> **الفكرة**: اللي انت كتبته هو العمود الفقري، واللي اتزاد هو الحتة اللي بتفرق في الشغل. لو راجعت الكتاب ده مرة قبل الانترفيو، هتكون غطيت المصطلح اللي بيتسأل عليه واللي بيحصل وراه في اللوجز.
