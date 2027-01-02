# Network+ · ملاحظات الكورس

**المصدر:** 29 صفحة من ملاحظاتك المكتوبة بخط إيدك، من Topic 1 لحد Topic 13 وصفحة Network Security.

**إزاي الكتاب ده متقسم:**

- كل كلامك مكتوب زي ما هو، بنفس صياغتك ونفس عربيتك، من غير أي إعادة صياغة.
- أي معلومة غلط في ملاحظاتك، صحّحتها في مكانها وبترقيم متسلسل، وكلها مجموعة في **ملحق أ** بالشكل: الأصل ← التصحيح.
- أي جزء إنت كتبته عنوان بس أو سيبته ناقص، كمّلته في صندوق مكتوب عليه **إضافة (مش من ملاحظاتك)**، وكل الإضافات متجمعة في **ملحق ب**.
- الترقيم في المتن هو اللي بيرجّعك للملحقين.

## Topic 1 · Network Introduction


**يعني إيه Network؟**
هي عبارة عن مجموعة أجهزة متوصلة ببعضها، بتبدل البيانات والموارد.

**أهمية الـ Network؟**
إنها بتخلي share للـ devices والـ resources.

**مزايا الـ Network:**
1. Save a lot of Money
2. Protect Company data
3. Increase workgroup Collaboration

**Network Components**

**مكونات الـ Network:**
- Computer system
- Network Media
- Network Interface
- Network Protocol


**Network types**
الـ Network بنقسمها لتصنيفين:
1. Geographical Area
2. Host Role

**أنواع الـ Network حسب الـ geographical area:** Lan ← → Wan

**الـ LAN:** هي عبارة عن عدد أجهزة قليل في مكان واحد أو مبنى.
**الـ WAN:** هي مجموعة من الـ LAN، وبيبقى شبكة كبيرة.

**أنواع الـ Network حسب الـ Host Role:** Peer to peer ← → Client\Server

**الـ Peer:** النوع ده بيبقى لا مركزية، كل جهاز بيبقى server وفي نفس الوقت client.
**الـ Server:** بمعنى إن كل جهاز بيبقى فيه جهاز كبير بيقدم خدمات.
**مين الـ Client؟** هو الجهاز اللي بيطلب خدمة.
**مين الـ Server؟** هو الجهاز اللي بيقدم الخدمة.

1. **LAN:** مجموعة أجهزة متوصلة ببعض داخل مساحة جغرافية.
2. **WLAN:** نفس الـ LAN بس طريقة التوصيل wireless.
3. **CAN:** مجموعة من الـ LAN في مكان واحد زي الجامعة.
4. **MAN:** تجميع الـ LAN في مكانين مختلفين في نفس المدينة.
5. **WAN:** شبكة كبيرة في العالم.

**Network Topology**

**تعريف الـ Network topology:** هو الشكل التنظيمي للشبكة.

**Types of network topology**
1. **Bus Topology:** بيعتمد على كابل واحد متوصل بكل الأجهزة.
2. **Ring Topology:** الأجهزة متوصلة ببعضها في شكل حلقة.
3. **Mesh Topology:** كل جهاز متوصل بكل الأجهزة.
4. **Star topology:** النوع ده بيستخدم أكتر، وفيها الأجهزة بتتوصل لـ central device زي switch.

## Topic 2 · Network terms


**Internet:** هي مجموعة من الـ LANs المختلفة متربوطين ببعض.
**Intranet:** هي عبارة عن LAN لكن فيها خدمات الإنترنت زي الويب بروسس.
**Workstation:** هو جهاز كمبيوتر خاص بيستخدم داخل الشبكة.
**Client:** هو أي جهاز داخل الشبكة بيطلب service معينة.
**Server:** هو أي جهاز داخل الشبكة بيقدم service معينة.
**Note:** الكلام ده بيتم حسب الجهاز، مش حسب الـ OS.

**Server Roles**
1. **File Server:** وبيخزن ملفات كل الـ network، وكل الـ network بتوصل لملفاتها.
2. **Web Server:** هو عبارة عن بيقدم / بيعمل Host للـ Website.
3. **Mail Server:** هو خاص بالـ mail، بيبعت الـ emails.
4. **Proxy Server:** هو بيوصل بين الـ network والإنترنت.

**Some terms**
**Host:** اي جهاز داخل الـ network بيتاخد IP.
**IPv4:** عنوان الشبكة.

## Topic 3 · OSI Model


**الـ OSI Model:** هو مجموعة من الطبقات، اللي بيتحرك فيها الـ data من جهاز لجهاز تاني.
**مزايا الـ OSI:** بتنظم البيانات، وبتخلي فهم الشبكات والتواصل فيها أسهل.

**طبقات الـ OSI (من 7 لـ 1):**

| # | الطبقة | وظيفتها |
| --- | --- | --- |
| 7 | Application | البرامج اللي بتتعامل معاها الـ user |
| 6 | Presentation | تحويل شكل البيانات (التشفير، الضغط) |
| 5 | Session | فتح وإغلاق وتنظيم الجلسة بين جهازين |
| 4 | Transport | كيفية إرسال البيانات، بتقسمها لـ chunks وبيتحط port لكل segment |
| 3 | Network | اللي بيتقل البيانات بين الشبكات المختلفة، هنا بيتحط IP وبيعمل routing للـ packet |
| 2 | Data Link | اللي بيتحط فيها الـ MAC، وبتتحط فيها الـ frame |
| 1 | Physical | هنا البيانات بتتحول لإشارات، وبتحولها لكابل |


**OSI Model (تكملة)**

**إيه هو الـ Port؟** هو عبارة عن رقم، الـ OS بيستخدمه عشان يوجه الـ Service.
**الـ DNS:** هي اللي بترجم الـ domain name لـ IP.
**الـ Port اللي بيتحط في الداتا بيحدد انهي خدمة معينة؟** يعني رقم الـ Port هو اللي بيحدد الخدمة.
**الـ Ports اللي بتستخدم = 65535** [تصحيح 1] [إضافة 1]

| الطبقة | Source | Destination |
| --- | --- | --- |
| Transport | Source Port address | Dest. Port Address |
| Network | Source IP | Dest. IP |
| Data Link | Source Mac | Dest. Mac |

**Note:** في حالة إن معروفش الـ dest mac، الـ ARP هيتنفذ وبيجيب الـ dest mac. الـ ARP في الحالة دي بيبعت Broadcast لكل الأجهزة، واللي معاه الـ MAC بيرد.

:::fix 1 · عدد الـ Ports
**اللي مكتوب:** الـ Ports اللي بتستخدم = 65535.

**الصح:** عدد الـ Ports = 65,536، لأن الترقيم بيبدأ من 0 ويخلص عند 65535، يعني 65535 هو آخر رقم port مش عددهم.
:::

:::add 1 · مدى الـ Ports وتقسيمها
الـ Ports بتتقسم 3 أقسام:

| المدى | النوع | أمثلة |
| --- | --- | --- |
| 0-1023 | Well-known Ports | 80 HTTP، 443 HTTPS، 22 SSH، 53 DNS |
| 1024-49151 | Registered Ports | 3389 RDP، 5060 SIP |
| 49152-65535 | Dynamic / Private Ports | الـ OS بيستخدمها مؤقتًا للاتصالات الخارجة |
:::

## Topic 4 · TCP/IP


**Protocol:** هي عبارة عن مجموعة من القواعد اللي بتحدد كيفية انتقال البيانات وتبادلها بين الأجهزة.
مجموعة البروتوكولات معناها **Protocol Suite**.
الـ **TCP/IP** هو الـ Protocol suite اللي مستخدم في الإنترنت.

**TCP\IP protocol suite**
- هي مجموعة كبيرة من الـ Protocols اللي بتستخدم في الإنترنت.
- اتعملت عن طريق الـ DoD (وزارة الدفاع الأمريكية).

**الفرق بين OSI Model و DoD Model**
الـ DoD Model هي النسخة المختصرة من الـ OSI:
1. Process\Application
2. Host to Host
3. Internet
4. Network Access


**TCP\IP · أنواع الـ Protocols**

**HTTP (TCP 80):** هو بروتوكول بيستخدم في نقل صفحات الويب بين الـ client والـ web server.
**HTTPS (TCP 443):** هو الـ HTTP لكن secure.

**Secure Protocols**
- **SSL (TCP 465)**
- **TLS (TCP 993)**

**Transport Protocols**
هي الـ Protocols اللي بتحدد طريقة انتقال البيانات داخل الـ Network:
- **TCP: Connection oriented** — بتبعت تأكيد للبيانات اللي اتبعتت.
- **UDP: Connectionless** — مش بيبعت تأكيد إن البيانات اتبعتت.

**Note:** الـ Transport protocol ده بيبقى موجود في طبقة الـ Transport.


**File Transfer Protocol**
الـ protocols اللي بتستخدم في انتقال الملفات داخل الشبكة:
- **FTP (TCP 20,21)** — تنزيل ورفع الملفات (في الاتجاهين).
- **TFTP (UDP 69)** — تنزيل ورفع الملفات.
- **SFTP (TCP 22)** — secure.

**E-mail Transfer Protocol**
- **SMTP (TCP 25)** — الـ Email بيتبعت من الـ server للـ server.
- **POP3 (TCP 110)** — تنزيل الـ Email من الـ server للجهاز. [إضافة 2]

**Network Services Protocols**
دي الـ Protocols اللي بتقدم خدمات معينة في الشبكة:
- **DHCP (UDP 67)** — بيشتغل على كل جهاز، بيوزع IPs وبيعمل إعدادات.
- **DNS (TCP&UDP 53)** — تحويل الـ domain name لـ IPs.
- **NTP (UDP 123)** — مزامنة الوقت بين الأجهزة.

:::add 2 · IMAP
- **IMAP (TCP 143):** زي POP3 بس بيسيب الإيميل على السيرفر وبيزامن الفولدرز على أكتر من جهاز، و IMAPS شغال على 993.
:::


**Network Management Protocols**
- **SNMP (UDP 161)** — مراقبة وإدارة أجهزة الشبكة.
- **Telnet (TCP 23)** — الوصول للأجهزة والتحكم فيها عن بعد (cmd).
- **SSH (TCP 22)** — زي اللي فوق لكن secure.
- **RDP (TCP 3389)** — اتصال وتحكم في جهاز عن طريق GUI.

**Control Protocols**
- **ICMP** — تنظيم الاتصال.
- **IGMP** — هو بروتوكول بيقدم للجهاز إعلام إنه بيستخدم في الـ multicasting.

**Multimedia Protocols**
- **SIP (TCP\UDP 5060)** — بيستخدم في الفيديو والـ streaming.
- **RTP** — بيستخدم في الـ Video, audio.


**TCP Protocol**
هو بروتوكول بيشتغل في طبقة الـ Transport، ووظيفته نقل البيانات بشكل منظم بين جهازين.
1. Connection oriented
2. Sequencing and Checksum
3. Flow Control — الاتفاق على سرعة الاتصال

**TCP Three-Way Handshake**
بيبدأ الاتصال، وبيتأكد إن الطرف التاني جاهز:
1. **SYN** — A → B: seq#14 , ACK#0
2. **SYN-ACK** — B → A: ACK#14+1 , seq#69
3. **ACK** — A → B: seq#15 , ACK#70

**Flow Control**
- **Windowing:** لما الطرف التاني يقول للجهاز إنه مستعد يستقبل كمية معينة.
- **Acknowledgments:** بيعرف إن البيانات كاملة ووصلت.

## Topic 5 · Network cables


**bandwidth:** كمية البيانات اللي ممكن تتنقل خلال وقت معين.
**Throughput:** المعدل الفعلي لنقل البيانات خلال وحدة زمنية.

**Transmission Flaws**
الـ Noise أو المشاكل اللي ممكن تحصل أثناء نقل البيانات:
- **Noise:** تشويش في الإشارة، وبيتأثر بالـ EMI أو الـ crosstalk.
- **Attenuation:** ضعف الإشارة، وبيحصل مع المسافة.
- **Latency:** التأخير في وصول البيانات.

**Duplex, Half-Duplex and Simplex**
- **Duplex:** الجهازين متوصلين بشكل كامل وبيقدروا يبعتوا ويستقبلوا في نفس الوقت.
- **Half-Duplex:** بيحصل بالتبادل، واحد بيبعت والتاني بيستقبل.
- **Simplex:** البيانات بتمشي في اتجاه واحد بس.

**انواع الـ Cables**
**Copper cables:** الـ cables النحاسية.
**Coaxial cable:** أقدم نوع.


**Twisted-pair cable**
- أقدم نوع.
- القطر تقريبًا 8mm والسرعة بتوصل 100mbs.
- أنواع الـ cable: standard / Throughput / bandwidth rate:

| النوع | Throughput | Bandwidth rate |
| --- | --- | --- |
| Cat 3 | 10 mbps | 16 |
| Cat 5 | 100 mbps | 100 |
| Cat 5e | 1000 Mbps | 100 [تصحيح 2] |
| Cat 6 | 10 gbps | 250 |

**Fiber optic cable**
النوع ده من الكابلات مش بيعمل بأي موجات كهرومغناطيسية، بيتم نقل البيانات عن طريق إشارات ضوئية.
المميزات والعيوب: Extremely high Throughput، Very high resistance to noise، Excellent security.
فيه منه نوعين: SMF (Single mode fiber)، MMF (Multi mode fiber). [تصحيح 3] [إضافة 3]

:::fix 2 · Bandwidth rate بتاع Cat 5e
**اللي مكتوب:** Cat 5e · 1000 Mbps · 350.

**الصح:** الـ bandwidth rate بتاع Cat 5e هو 100 MHz. رقم 350 MHz مش من مواصفات الـ Cat 5e خالص.
:::

:::fix 3 · اسم SMF
**اللي مكتوب:** SMF (Simple mode fiber).

**الصح:** SMF = **Single mode fiber**، يعني «وضع واحد» مش «simple».
:::

:::add 3 · الفرق بين SMF و MMF
| النوع | قطر الـ core | المسافة | مصدر الضوء |
| --- | --- | --- | --- |
| SMF | 8-10 ميكرون | كيلومترات (10km وأكتر) | Laser |
| MMF | 50-62.5 ميكرون | مئات الأمتار (لغاية 550m تقريبًا) | LED |
:::

## Topic 6 · Network Devices


**Network adapter**
1. Network Interface Card (بتعمل تحويل للبيانات عن طريق الوسائط التقليدية)
2. Modem (بيحول الداتا لـ Analog أو العكس)

**Network Devices**
1. Hub (بيقوم بتوصيل كل الأجهزة، بيشتغل على كل الأجهزة، الـ Hub بيشتغل في طبقة الـ Physical)
2. Bridge (بيوصل بين 2 Hubs، المميزات إنه بيقسم الـ segment اللي بيتكلم على MAC اللي بيعتبروه نفس الشبكة)
3. Switch (بيوصل الأجهزة، وبيشتغل بـ unicast، بيشتغل بالـ MAC وعارف كل جهاز في الشبكة)


**Internetwork devices**
1. Router (الجهاز ده بيوصل بين أكتر من network، وبالتالي يقدر يربط بين أنواع الشبكات المختلفة، بيشتغل في الطبقة الثالثة، اللي بيعتمد على العنوان المنطقي اللي هو الـ IP (والـ MAC عنوان فيزيائي) [تصحيح 4]
2. FireWall (أداة أو جهاز أمني بيشتغل في الشبكة، وظيفته إنه يحمي الأجهزة الداخلية من أي هجمات أو اختراقات من الخارج)
3. MultiLayer switch (زي الـ switch بس بيقدر يتعامل مع الـ IP، وبالتالي يقدر يربط بين شبكات مختلفة)

**Other Devices**
- Load balancer (بيوصل ما بين التلاتة) [إضافة 4]
- Proxy server (privacy: بيحمي الـ client والـ server)
- Encryption devices (أجهزة تشفير)
- Content filter (بيعمل مراقبة للمواقع ويمنع المحتوى)

:::fix 4 · العنوان المنطقي في الـ Router
**اللي مكتوب:** الراوتر بيعتمد على «العنوان المنطقي اللي بيتعرف بالـ MAC».

**الصح:** العنوان المنطقي (Logical Address) هو الـ **IP**، والـ MAC عنوان **فيزيائي** (Physical) بيشتغل في الطبقة التانية. الراوتر بيشتغل في الطبقة التالتة، يعني بالـ IP.
:::

:::add 4 · الـ Load balancer
الـ Load balancer بيقف قدام مجموعة سيرفرات وبيوزع الطلبات الجاية عليهم، فمفيش سيرفر واحد بيقع من الحمل. ولو سيرفر واقع، بيحوّل الطلبات على السيرفرات الباقية.
:::

## Topic 7 · Ethernet


**يعني إيه؟**
هو مجموعة المعايير اللي بتحدد كيفية انتقال الـ data بين الأجهزة وتحديدًا في شبكات الـ LANs.

**Ethernet Architecture**
1. Network Topology: بيبقى نوعين، Bus Topology & Star Topology.
2. Network Media: نوعين، Fiber optics & Twisted pair.
3. Network Media Access: هي عبارة عن مجموعة القواعد اللي بتحدد الأجهزة اللي ممكن تنقل الـ data، وامتى، وإزاي تتقرر تنقل الـ Network media.
4. Frame Type: شكل البيانات.
   Dst.mac | src.mac | Data [إضافة 5]

:::add 5 · شكل الـ Ethernet Frame كامل
الـ Ethernet frame بالترتيب:

| Preamble + SFD | Dest. MAC | Src. MAC | Type/Length | Data | FCS |
| --- | --- | --- | --- | --- | --- |

- **Preamble + SFD:** 8 بايت، وظيفتهم مزامنة استقبال الإشارة.
- **Type:** بيقول البيانات دي بتاعة أنهي بروتوكول (مثلاً IPv4 = 0x0800).
- **FCS:** 4 بايت، فحص إن الـ frame وصل سليم (CRC).
:::

## Topic 8 · IPv4


**الأنظمة العددية**
1. Base 10 Decimal: النظام العشري.
2. Binary 0-1: نظام الكمبيوتر، عدد الاحتمالات = 2^عدد الخانات.
3. Base 16 Hexa-decimal: النظام السادس عشر.

**مثال للتحويل Binary → Decimal**
11010100 → ?

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |

128 + 64 + 16 + 4 = 212

**مثال للتحويل Decimal → Binary**
198 = ?
بنجيب الرقم من الـ magic grid:

| 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 0 | 0 | 0 | 1 | 1 | 0 |

198 = 11000110

**Note:** كل رقم Hexadecimal = 4 أرقام Binary.


**IPv4**
هو عبارة عن عنوان الجهاز، عناوين الأجهزة بتقدر توصل لبعض.
الـ IP بيتكون من 4 octets، كل octet فيه 8 بت، ومجموعهم 32 بت، ومداها من 0 إلى 255.
IP = 192.168.1.12

**Note:** كل octet عبارة عن 8 أرقام Binary، IP = 32 Bit.

**Subnet Mask**
هو رقم بيتم فيه تخصيص جزء من الـ IP للشبكة الرئيسية والباقي بيتوزع على الأجهزة.
بيبقى عبارة عن مجموعة من الأرقام المتتالية بـ 1 ثم 0.
وبتتكتب بـ 3 طرق: 255.255.255.0 & Binary & /20. [تصحيح 5] [إضافة 6]

**أمثلة الـ subnet**

| Binary | Decimal |
| --- | --- |
| 00000000 | 0 |
| 10000000 | 128 |
| 11000000 | 192 |
| 11100000 | 224 |
| 11110000 | 240 |
| 11111000 | 248 |
| 11111100 | 252 |
| 11111110 | 254 |
| 11111111 | 255 |

:::fix 5 · عدد طرق كتابة الـ Subnet Mask
**اللي مكتوب:** وبتتكتب بطريقتين: 255.255.255.0 & Binary & /20.

**الصح:** دي 3 طرق مش اتنين: الـ Dotted Decimal (255.255.255.0)، والـ Binary، والـ CIDR Notation (/20).
:::

:::add 6 · معنى /20
معنى `/20` إن أول 20 بت في الـ Subnet Mask كلهم 1 والباقي 0، يعني:

| CIDR | Dotted Decimal |
| --- | --- |
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /20 | 255.255.240.0 |
| /24 | 255.255.255.0 |

الـ 1 المتتالية دي هي الـ Network bits، والأصفار اللي بعدها هي الـ Host bits.
:::


**IPv4 Classes** [إضافة 7]

| Class | Range | Subnet Mask |
| --- | --- | --- |
| Class A | 0-127 | /8 |
| Class B | 128-191 | /16 |
| Class C | 192-223 | /24 |
| Class D | 224-239 | — |
| Class E | 240-255 | — |

اللي فوق ده توزيع الـ IPs المختلفة، وبيتم تعريف أول octet.

**Summary بالعربي**

**Class A** — N,H,H,H — أول digit = 0
2^7 = 128 = الـ Network، و 2^24 = 16,777,214 = الـ Hosts

**Class B** — N,N,H,H — أول digit = 10
2^14 = 16,384 = الـ Network، و 2^16 = 65,534 = الـ Hosts

**Class C** — N,N,N,H — أول digit = 110
2^21 = 2,097,152 = الـ Network، و 2^8 = 254 = الـ Hosts

:::add 7 · Class D و Class E
- **Class D (224-239):** مخصصة للـ Multicasting، وعشان كده ملهاش Subnet Mask، لأنها مش بتتقسم لشبكات وأجهزة.
- **Class E (240-255):** محجوزة للتجارب والأبحاث، ومش بتتوزع على الأجهزة.
:::


**يعني إيه؟**
هو تقسيم شبكة كبيرة لمجموعة شبكات صغيرة.

**بنعمل subnetting ليه؟**
عشان نقسم شبكة كبيرة لمجموعة شبكات صغيرة:
1. Save Money
2. توفير الـ IPs
3. Security

**قاعدة:** لو عايزين نعرف عدد الـ subnets: 2^x = عدد الـ subnetting.

**Power of 2**

| | |
| --- | --- |
| 2^1 = 2 | 2^6 = 64 |
| 2^2 = 4 | 2^7 = 128 |
| 2^3 = 8 | 2^8 = 256 |
| 2^4 = 16 | 2^9 = 512 |
| 2^5 = 32 | 2^10 = 1024 |


فيه 3 طرق هنا:
1. **Static:** إنك تحدد الـ IP للجهاز بنفسك.
2. **Dynamic:** بيبقى بيتم عن طريق DHCP service، وهو بيتم أوتوماتيك بيوزع IPs للأجهزة.
3. **APIPA:** ده بيبقى الـ OS بيديه لنفسه في حالة إنه مفيش DHCP. [إضافة 8]

**DHCP Process**

| Client | | Server |
| --- | --- | --- |
| | 1 Discover → | |
| | ← 2 Offer | |
| | 3 Request → | |
| | ← 4 ACK | |

:::add 8 · مدى الـ APIPA
مدى الـ APIPA هو `169.254.0.0/16` (من 169.254.0.1 لـ 169.254.255.254). وجود العنوان ده على جهاز معناه إنه ملقاش DHCP server، فدّى نفسه عنوان مؤقت. الجهاز ده يقدر يتكلم مع الأجهزة اللي على نفس المدى بس، ومش هيطلع على الإنترنت.
:::

## Topic 9 · DNS


**يعني إيه؟**
هي عبارة عن إنه بيتم ترجمة الـ Hostname لـ IPs.

**بنستخدمه ليه؟**
عشان تبقى سهلة على الـ user.

**Process of DNS**

```
            Root
       /     |      \
    com     net     gov      = TLDs
   / | \
  x  y  z
```

**From Client to Server**

Client — www.x.com? → DNS

| Client | Server |
| --- | --- |
| 1) Hosts (Name → IP) | 1) Hosts |
| 2) DNS | 2) Zone |

**Record Type** [إضافة 9]
- **A:** Identify an IP address for hostname.
- **PTR:** Identify hostname for IP.

:::add 9 · باقي أنواع الـ Records
| Record | وظيفته |
| --- | --- |
| A | اسم الدومين ← عنوان IPv4 |
| AAAA | اسم الدومين ← عنوان IPv6 |
| CNAME | اسم ← اسم تاني (Alias) |
| MX | سيرفر الإيميل بتاع الدومين |
| NS | السيرفر المسؤول عن الدومين |
| TXT | نصوص حرة (زي سجلات SPF) |
| SOA | بيانات الدومين الأساسية |

كل الـ records دي بتتخزن في الـ Zone file على الـ DNS server.
:::

## Topic 10 · Routing


**يعني إيه؟**
هو توجيه الـ Packets من شبكة لشبكة تانية عن طريق الراوتر.

**وظائف الراوتر**
1. الربط بين أكتر من شبكة مختلفة.
2. بيشتغل في Layer 3.
3. تحديد أفضل مسار للبيانات.

**Routing table**
**يعني إيه؟** بيانات بيحفظها الراوتر وبتستخدم في التوجيه.
فيه نوعين من الـ Routing: static & dynamic.

**الـ Routing Protocols:** هي عبارة عن مجموعة من البروتوكولات بتستخدمها الراوترات عشان تتبادل معلومات الراوترز. [إضافة 10]

**عوامل تحديد نوع الـ Routing protocol**
1. **Scope:** بتحدد إذا كانت معلومات الراوتر بتشتغل جوه الـ AS ولا بين الـ ASs.
2. **Metric:** هي القيمة اللي بتحدد أفضل مسار، وبتتقاس بـ Hop count، وده بمعنى كام قفزة في الراوتر.

:::add 10 · الـ AS وأنواع الـ Routing Protocols
- **الـ AS (Autonomous System):** مجموعة شبكات كبيرة تحت إدارة واحدة، زي مزود الإنترنت أو شركة كبيرة.
- **IGP:** بروتوكولات شغالة جوه نفس الـ AS، زي RIP و OSPF و EIGRP.
- **EGP:** بروتوكولات بين الـ ASs المختلفة، زي BGP.
:::

## Topic 11 · NAT


**يعني إيه الـ NAT؟**
هو تقنية بيتم من خلالها تحويل العناوين من private لـ IP public عشان تقدر تتصل بالإنترنت. [إضافة 11]

**فوائد الـ NAT**
1. تقليل استخدام الـ IPs.
2. حماية الشبكة الداخلية.

**انواع الـ NAT**
1. **Static NAT:** بياخد IP ثابت بشكل manual.
2. **Dynamic NAT:** بياخد IP من مجموعة IPs.
3. **PAT** (النوع ده): كل واحد بياخد نفس الـ IP.

**إزاي الـ PAT بيشتغل؟** لما بيتم توصيل الإنترنت:
1. IP: 192.168.1.10 Port: 1234 → الجهاز بيبعت الـ Packet.
2. الراوتر بيغير الـ IP الخاص بالـ Packet لـ IP public + بيخزن البورت.
3. الإنترنت بترد على الـ public IP.
4. الراوتر بيرجع الـ Packet للجهاز وبيسترجع البورت.

:::add 11 · العناوين الـ Private
العناوين الـ private اللي بتتحول في الـ NAT هي:

| المدى | الـ Class |
| --- | --- |
| 10.0.0.0-10.255.255.255 | A |
| 172.16.0.0-172.31.255.255 | B |
| 192.168.0.0-192.168.255.255 | C |

العناوين دي مش بتتوجه على الإنترنت، والـ NAT هو اللي بيخليها توصل.
:::

## Topic 12 · IPv6


(الصفحة فيها العنوان بس، مفيش محتوى مكتوب تحته.) [إضافة 12]

:::add 12 · Topic 12 كامل (IPv6)
الصفحة دي في الدفتر فيها العنوان بس، فدي أساسيات الـ IPv6:

- **الطول:** 128 بت، يعني 4 أضعاف الـ IPv4.
- **الشكل:** 8 مجموعات، كل مجموعة 4 أرقام Hexadecimal، بينهم `:`، مثال: `2001:0db8:85a3:0000:0000:8a2e:0370:7334`
- **ليه اتعمل:** عشان نقص عناوين IPv4 (حوالي 4.3 مليار عنوان بس).
- **مميزاته:** عدد عناوين ضخم، مفيش Broadcast، مفيش NAT (كل جهاز بياخد عنوانه الحقيقي)، وفيه SLAAC (الجهاز بيجيب عنوانه لوحده من غير DHCP).
- **الاختصار:** أي مجموعة كلها أصفار بتتكتب `::` مرة واحدة، مثال: `2001:db8::1`
- **الانتقال من IPv4:** Dual Stack (الاتنين مع بعض)، أو Tunneling، أو Translation زي NAT64.
:::

## Topic 13 · Wireless Networks


**يعني إيه؟**
هي عبارة عن استخدام موجات الراديو الموجودة في الهوا للـ نقل البيانات بين الأجهزة.

**أهم الفوائد**
- Convenience
- Flexibility
- Scalability

**The Wireless Spectrum**
هو عبارة عن مدى الترددات الخاص بالـ waves اللي بتنقل البيانات.

**Channel Management**
الـ Channels هي ترددات ضيقة على نفس التردد، وفيها بيحصل تداخل، وده الـ Interference.


**Wireless Topology**

1. **Ad-hoc:** Point to point communication، الأجهزة بتتكلم مع بعضها على الجهاده.
2. **AP:**
   - الـ SSID: اسم الشبكة.
   - Distribution system: إنه بيوزع شبكات الواير والوايرلس.

**CSMA\CA**
**يعني إيه؟** هو بروتوكول بيستخدم في شبكات الـ WiFi عشان منع التصادمات، بيتجنب الازدحام.
1. **Carrier sense:** الجهاز بيشوف الـ channel فاضي ولا لا.
2. **Collision Avoidance:** الجهاز بيستنى وقت عشوائي مدة معينة قبل ما يبعت.
3. **RTS\CTS:** الجهاز بيقول على رايـ Request to send، والرد بيرد Clear to send.


**الـ Wi-Fi:** هو الـ standard اللي بيقدم wireless standards.

**أنواع الـ standards**
802.11b / 802.11a / 802.11g / 802.11n / 802.11ac

**مثال: 802.11b** [إضافة 13]

| standard | band | Throughput | Range |
| --- | --- | --- | --- |
| 802.11b | 2.4GHz | 11Mbps | 100 |
| 802.11a | 5GHz | 54Mbps | 50 |
| 802.11g | 2.4GHz | 54Mbps | 100 |
| 802.11n | 5, 2.4 | 600Mbps | 70-250 |

:::add 13 · 802.11ac و 802.11ax
| standard | band | Throughput | Range |
| --- | --- | --- | --- |
| 802.11ac | 5GHz | 1.3Gbps وأكتر | ~35 |

- 802.11ac بيشتغل على 5GHz بس، واسمه التجاري **Wi-Fi 5**.
- اللي بعده 802.11ax اسمه **Wi-Fi 6**، وبيشتغل على 2.4 و 5GHz.
:::

## Network Security


**Authentication:** هي عملية التأكد من الهوية.

**الانواع**
1. Open Authentication
2. Pre-shared Key
3. 802.1X [إضافة 14]

**Security scheme:** هو اللي بيحدد الـ Encryption والـ Authentication.

1. **WEP:** هو أول نوع اتعمل، 1994. encryption: RC4 - Shared Key. [تصحيح 6]
2. **WPA:** نوع التشفير TKIP. encryption: TKIP - Rotating Keys.
3. **WPA2:** نوع التشفير AES. encryption: AES - Rotating Keys.

:::fix 6 · تشفير الـ WEP
**اللي مكتوب:** WEP · encryption: Hashing - Shared Key.

**الصح:** الـ WEP بيشفر بـ **RC4** بمفتاح مشترك (Shared Key). الـ Hashing مش خوارزمية تشفير، ولو كان المقصود فحص السلامة فالـ WEP بيستخدم CRC-32.
:::

:::add 14 · الـ 802.1X و WPA3
- **802.1X:** بيعتمد على سيرفر تحقق خارجي (RADIUS) وبروتوكول EAP، وكل جهاز بيدخل ببياناته هو (username/password أو شهادة)، مش بمفتاح مشترك زي الـ Pre-shared Key.
- **WPA3:** أحدث جيل، بيستخدم AES و SAE بدل الـ PSK العادي، وبيحمي كلمات السر من هجوم التخمين.
:::

## ملحق أ · التصحيحات

كل تصحيح في الكتاب بترقيمه، وأصله وتصحيحه هنا في مكان واحد.

| # | المكان | الأصل | التصحيح |
| --- | --- | --- | --- |
| 1 | Topic 3 · OSI | «الـ Ports اللي بتستخدم = 65535» | عدد الـ Ports = 65,536 (من 0 لـ 65535) |
| 2 | Topic 5 · Cables | «Cat 5e · Bandwidth rate = 350» | Cat 5e · Bandwidth rate = 100 MHz |
| 3 | Topic 5 · Cables | «SMF (Simple mode fiber)» | SMF (Single mode fiber) |
| 4 | Topic 6 · Devices | «العنوان المنطقي بيتعرف بالـ MAC» | العنوان المنطقي هو الـ IP، والـ MAC عنوان فيزيائي |
| 5 | Topic 8 · IPv4 | «وبتتكتب بطريقتين (وذكر 3)» | وبتتكتب بـ 3 طرق |
| 6 | Network Security | «WEP · encryption: Hashing» | WEP · encryption: RC4 |

## ملحق ب · الإضافات

كل صندوق مكتوب عليه «إضافة (مش من ملاحظاتك)» في الكتاب، متجمع هنا بالعنوان والمكان.

| # | المكان | الإضافة |
| --- | --- | --- |
| 1 | Topic 3 · OSI | مدى الـ Ports وتقسيمها |
| 2 | Topic 4 · TCP/IP | IMAP |
| 3 | Topic 5 · Cables | الفرق بين SMF و MMF |
| 4 | Topic 6 · Devices | الـ Load balancer |
| 5 | Topic 7 · Ethernet | شكل الـ Ethernet Frame كامل |
| 6 | Topic 8 · IPv4 | معنى /20 |
| 7 | Topic 8 · IPv4 | Class D و Class E |
| 8 | Topic 8 · IPv4 | مدى الـ APIPA |
| 9 | Topic 9 · DNS | باقي أنواع الـ Records |
| 10 | Topic 10 · Routing | الـ AS وأنواع الـ Routing Protocols |
| 11 | Topic 11 · NAT | العناوين الـ Private |
| 12 | Topic 12 · IPv6 | Topic 12 كامل (IPv6) |
| 13 | Topic 13 · Wireless | 802.11ac و 802.11ax |
| 14 | Network Security | الـ 802.1X و WPA3 |
