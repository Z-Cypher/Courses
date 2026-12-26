# 🎯 eCTHP: Threat Hunting Professional

> بسم الله الرحمن الرحيم
> 

---

# 📘 Section 01: Introduction to Threat Hunting

## 1.1 مقدمة في الـ Threat Hunting

### 🔎 يعني إيه Threat Hunting؟

هو إنك **تدور بشكل استباقي** على أي تهديد (Attacker) ممكن يكون دخل الشبكة وإنت لسه ماتعرفش، أو إنك توقف الأتاك قبل ما يوصل لهدفه. يعني مش بستنى الـ Alert يجيلي، أنا اللي بروح أدور.

### 🕵️ مين هو الـ Threat Hunter؟

شخص شغله إنه طول الوقت يتابع الأتاكات والتكنيكس الجديدة، ويشوف حلها إيه، أو بمعنى تاني إزاي ماتحصلش عندنا.

**ليه محتاجينه؟** الشركات بتصرف كتير على الـ Security ومع كده بيحصل اختراقات، لأن دايماً فيه أتاكات جديدة زي الـ **CVEs** و **Zero-Days**. وده دور الـ Threat Hunter.

> ⏱️ **Dwell Time**: الوقت بين لحظة الاختراق ولحظة اكتشافه. كل ما الوقت ده يقل، كل ما كان أحسن 🙂
> 

### شغل الـ Threat Hunter

- بيحلل الـ **Logs**، بس مش هيحلل ترافيك الشبكة كلها. هيركز على الأجهزة المهمة جداً زي السيرفر الرئيسي
- لازم يفكر زي الأتاكر بالظبط (**Attacker Mindset**)
- بيستخدم مواقع وأدوات الـ **Threat Intelligence**
- هدفه يمسك أي حد بيحاول يبدأ يعمل حاجة، يكشفه ويوقفه ويطرده من الشبكة

### مصطلحات مهمة

| المصطلح | المعنى |
| --- | --- |
| **Risk Assessment** | عملية تقييم المخاطر. بتوصف الشركة Secure ولا لأ. غالباً بتبقى من مسؤوليات الـ Threat Hunter |
| **Vital Systems** | أهم الأجهزة في الشركة |
| **Assets** | أي حاجة ليها قيمة جوه الشركة |

---

## 1.2 Threat Hunting Terminology

### 1️⃣ APT (Advanced Persistent Threat)

- **التهديد المتقدم المستمر**
- غالباً بيكون أتاك مدعوم من **دولة** مش من أشخاص عاديين
- بيستهدف حكومات ومؤسسات وشركات كبيرة
- عشان يتصنف APT لازم يكون **مستمر (Persistent)**، ومش شرط يكون متقدم أوي

> 💡 **للمعرفة:** **Stuxnet** كان Malware ضرب أجهزة التحكم في أجهزة الطرد المركزي في منشأة نطنز النووية الإيرانية.
> 

**أشهر الـ APTs:** `APT1` ← `PLA (Unit 61398)` ← بيتسمى كمان `Comment Panda`

### 2️⃣ مصطلحات تانية

| المصطلح | المعنى |
| --- | --- |
| **Adversary** | المتسبب في الأتاك |
| **Threat Map** | موقع بيعرض الأتاكات بشكل لايف. زي Check Point و Fortinet و FireEye |
| **TTPs** | Tactics, Techniques & Procedures: الأسلوب والتكنيكس والخطوات اللي الأتاكر بيعملها عشان ينفذ الأتاك |
| **IOC** | Indicator of Compromise: أي دليل أو أثر بيقولي إن فيه اختراق حصل. زي hash لملف خبيث، أو IP، أو Domain، أو اسم ملف |

**الـ Threat Map بتتحدث إزاي؟** مثلاً شركة زي Kaspersky عندها منتج في دول كتير. لما المنتج ده بيتعرض لأتاك بيبعت بيانات، والـ Map بتتحدث 🙂

> 📌 **TTPs vs IOCs:** الـ TTPs هي **الطريقة** اللي الأتاكر بيشتغل بيها، والـ IOCs هي **الآثار** اللي بتسيبها الطريقة دي.
> 

---

## 1.3 Pyramid of Pain

**Pyramid of Pain** شكل بيساعدني أطلع العلامات اللي أكتشف بيها الأتاك وأوقفه.

> 🔑 الفكرة: كل ما طلعت لفوق في الهرم، كل ما بقى **أوجع للأتاكر** لما أكتشفه، لأنه هيضطر يغير حاجات أصعب. وكل ما نزلت لتحت، الأتاكر بيغير الحاجة دي بسهولة.
> 

```
          /\        TTPs                       🔴 Tough
         /  \       Tools                      🟠 Challenging
        /    \      Network & Host Artifacts   🟡 Annoying
       /      \     Domain Names               🟢 Simple
      /        \    IP Addresses               🟢 Easy
     /__________\   Hash Values                🟢 Trivial
```

### 🔹 1. Hash Values (أسفل الهرم)

- الـ Hash قيمة بتطلع لما أي ملف يعدي على Hash Algorithm (زي MD5 و SHA-256)
- بستخدمه كـ Unique Identifier للملف
- كـ Threat Hunter لو مسكت Hash معين، أعمل عليه Search وأشوف هو لملف خبيث ولا لأ
- **المشكلة:** الـ Hash **Unreliable** لأن الهاكر يغير فيه بسهولة. مثلاً يفتح ملف الفيرس ويضيف مساحة فاضية، فالـ Hash كله يتغير 🙂

### 🔹 2. IP Addresses

- الـ Adversary ياما بيدخل بالـ IP بتاعه ياما بيغيره، وغالباً بيستخدم **Proxy أو VPN أو Tor**
- مثال: لو فيه Incident وفريق الـ IR بلغني بـ IP، هعمل Search على الـ IP ده وأشوف إيه اللي عمله

### 🔹 3. Domain Names

- فيه أتاك أكتر تقدماً اسمه **Punycode**: بيحول الـ Domains اللي فيها حروف **Unicode** (زي صيني أو عربي) لصيغة ASCII (بتبدأ بـ `xn--`)
- الأتاكرز بيستخدموه يعملوا دومين شكله شبه دومين حقيقي (**Homograph Attack**)

### 🔹 4. Network & Host Artifacts

الأدلة اللي الأتاكر بيسيبها وراه:

- **Network Scan:** استخدم nmap فجالي ريكويستات كتير في الشبكة
- رفع Malware بعد الاختراق ونسي يمسحه
- جاي بـ **User-Agent** غريب

### 🔹 5. Tools

الأدوات اللي الأتاكر بيستخدمها: `nmap`, `sqlmap`, `Mimikatz`, `Metasploit`, `Cobalt Strike`

### 🔹 6. TTPs (قمة الهرم)

طرق الأتاك نفسها. هتتعلمها مع الخبرة والتدريب، ودي أصعب حاجة الأتاكر يغيرها.

---

## 1.4 Cyber Kill Chain & Diamond Model

### ⛓️ Cyber Kill Chain

نظام بيوصف **المراحل المختلفة للأتاك**، وأهميته إنه بيجاوب على أسئلة كتير بشكل منظم. (من Lockheed Martin)

```
Recon → Weaponize → Deliver → Exploit → Install → C&C → Action
```

| # | المرحلة | الشرح |
| --- | --- | --- |
| 1 | **Recon** | تجميع معلومات عن التارجت، Passive أو Active |
| 2 | **Weaponize** | الأتاكر بيجهز السلاح: بيدمج الـ Exploit مع Payload زي **RAT** (Remote Access Tool) جوه ملف، مثلاً مستند Office أو PDF ملغم |
| 3 | **Deliver** | بيوصل السلاح للضحية إزاي؟ إيميل Phishing، أو USB، أو لينك على Social Media، أو موقع مصاب |
| 4 | **Exploit** | الاختراق الفعلي. الثغرة بتتستغل والكود الخبيث بيتنفذ |
| 5 | **Install** | بيزرع **Malware** هدفه الـ **Persistence**، عشان الأتاكر يفضل موجود حتى لو اتكشف جزء منه |
| 6 | **C&C** | **Command & Control**: الأتاكر بيتحكم في الجهاز المخترق وينفذ أوامر عن بعد |
| 7 | **Action** | الهدف الأساسي: يسرق ملفات، أو يشفرها، أو يخرب |

> 🛡️ **IR** (Incident Response): مهمته يوقف الأتاكر قبل ما يحقق هدفه.
> 🎯 **Threat Hunter**: مهمته يكشف الأتاكر قبل ما يحقق هدفه.
> 

### 💎 The Diamond Model

ده **موديل تاني** لتحليل الأتاك (مش نسخة مبسطة من الـ Kill Chain، هما بيكملوا بعض). بيتكون من 4 أطراف:

| الطرف | المعنى |
| --- | --- |
| **Adversary** | مين السبب في الأتاك |
| **Capability** | الأدوات والـ Malware والتكنيكس اللي استخدمها |
| **Infrastructure** | البنية اللي الأتاكر بيستخدمها: IPs و Domains وسيرفرات الـ C2 |
| **Victim** | الضحية (شخص أو قسم أو جهاز اتصاب) |

---

## 1.5 Threat Hunting Mindset

طريقة تفكير الـ Threat Hunter ليها اتجاهين:

1. **Indicator-Based Detection** ← مبني على الـ **Threat Intelligence**
2. **Anomaly-Based Detection** ← مبني على الـ **Digital Forensics**

### 🧠 أولاً: Threat Intelligence

**Threat Intelligence** يعني معلومات عن التهديدات، جاية من مصادر كتير. زي آخر الـ CVEs وأحدث طرق الـ Phishing.

الداتا اللي بجمعها: `IP Addresses` | `Domains` | `MD5 Hashes` | `APTs`

> ⚠️ الداتا دي لوحدها **مالهاش فايدة**. عشان تتحول لـ Intelligence لازم أعملها **Analyze**.
> 

#### أنواع الـ Threat Intelligence

| النوع | بيجاوب على | ملاحظات |
| --- | --- | --- |
| **Strategic** | Who, Why & Where | مهم، لأن ده غالباً اللي المدير بيطلبه |
| **Tactical** | What & When | تفاصيل فنية زي الـ IOCs |
| **Operational** | How | إزاي الأتاكر بيشتغل |

> 📝 ملحوظة: بعض المصادر بتوزع الأسئلة دي بشكل مختلف شوية، فامشي بتقسيم الكورس في الامتحان.
> 

### 🔬 تانياً: Digital Forensics

بيركز على الـ **Network** و **Host** و **Memory** Forensics.

**الداتا اللي بحللها:**

- Network, VPN, Firewall Logs
- Disk
- Passive DNS

#### تكنيكين للـ Hunting

| التكنيك | الشرح |
| --- | --- |
| **Attack-Based Hunting** | بعمل Search وأشوف هل فيه أتاك معين حصل ولا لأ |
| **Analytics-Based Hunting** | بحلل الـ Logs وأشوف هل فيه حاجة مش مظبوطة |

### 📚 مصادر الـ Threat Intelligence

**Reports & Research:**

`FireEye` | `CrowdStrike` | `Verizon` | `Palo Alto` | `TrustWave` | `F-Secure`

**Threat Sharing & Exchange** (مشاركة معلومات التهديدات):

`EG-CERT` | `ISAC` | `OTX` | `ThreatConnect` | `MISP`

### 🧬 IOC

داتا صغيرة زي Hash لملف معين، بتعرفني لو فيه **Malicious Activity**. ممكن تكون: `IPs` | `Hashes` | `Domains`

**أجيبها منين؟** من المصادر اللي فاتت، زي ISAC و OTX.

---

## 1.6 Threat Hunting Hypothesis

### 🗺️ MITRE ATT&CK

**Framework** عبارة عن قاعدة معرفة فيها كل **تكتيكس وتكنيكس الأتاكرز** مبنية على أتاكات حقيقية. بيساعدني أكتشف الأتاك بعد الاختراق، وهو المرجع اللي برجعله دايماً. من خلاله بفهم الأتاك شغال إزاي.

### 💭 الـ Hypothesis

الـ Hypothesis هي **فرضية** ببدأ بيها الـ Hunt. مثال: *"أتاكر ممكن يستخدم PowerShell عشان يثبت نفسه في الجهاز"*. وبعدين أجمع داتا وأختبر الفرضية دي.

### 📊 Data Collecting & Analysis

المرحلة اللي بجمع فيها الداتا عشان أحللها وأعمل عليها Hunting. لازم أسأل نفسي:

**1. إيه نوع الداتا اللي عندي؟**
مثال: شاكك في **DoS Attack**، فمش هروح أجمع الداتا من الشبكة كلها. هجيب بس الـ **Firewall Logs** لأن أي ريكويست أكيد عدى عليه.

**2. هل الداتا دي صالحة أشتغل عليها؟** (كاملة؟ والوقت متظبط؟)

### 🔄 أجيب الداتا إزاي؟

| الطريقة | الشرح |
| --- | --- |
| **Push** | التارجت هو اللي بيبعتلي الداتا |
| **Pull** | أنا اللي بروح للتارجت وأسحب الداتا |

---

# 📘 Section 02: Hunting The Network (Network Analysis)

## Introduction to Network Hunting

مراحل شغل الـ Threat Hunter:

```
CTI  →  Network  →  Endpoint
```

| المصطلح | الشرح |
| --- | --- |
| **Defense in Depth** | طبقات حماية ورا بعض، لو طبقة وقعت الباقي يحميني |
| **Mirrored Port (SPAN)** | خاصية في السويتش بتبعت **نسخة** من الترافيك لبورت معين عشان أحلله |

---

## 🚦 Suspicious Traffic Hunting

> 🔑 كـ Threat Hunter لازم أعرف الـ **Normal** عشان أعرف الـ **Abnormal**.
> 

### 1️⃣ ARP

بروتوكول بيحول الـ **IP Address** لـ **MAC Address** عشان أعرف أوصل للـ Destination.

| Normal | Suspicious |
| --- | --- |
| كمية معقولة من الـ ARP Requests | كمية كبيرة جداً في وقت قصير |
| غالباً وراها ARP Responses | أغلبه Requests ومفيش Responses |
|  | Responses من غير ما حد يطلبها، أو نفس الـ IP بـ MAC مختلف (**ARP Spoofing**) |

### 2️⃣ ICMP

بروتوكول للـ Troubleshooting، بعرف بيه الأجهزة شايفة بعض ولا لأ.

- بميز الـ Packet عن طريق الـ **Type**
- `Type 8` = Echo Request (ping)
- `Type 0` = Echo Reply

> 🚩 **Suspicious:** Packet **ICMP كبير**. ممكن يكون تسريب داتا (**ICMP Tunneling**).
> 

### 3️⃣ TCP

البروتوكول المسؤول عن نقل الداتا والتأكد إنها وصلت سليمة.

> 🚩 **Suspicious:**
> 
> - **SYN Packets** كتيرة جداً في الترافيك ← شكل الـ **Scan**
> - Host واحد رايح لـ **Ports** كتير مختلفة ← **Port Scan**
> - IP واحد رايح لـ **IPs** كتير مختلفة ← **Network Sweep**
> - **Flags** غريبة زي `RST` و `FIN` بكميات كبيرة أو بتركيبات غريبة (زي Null Scan أو Xmas Scan)

### 4️⃣ DHCP

بروتوكول بيوزع الـ IPs على الأجهزة في الشبكة. شغال على **UDP**، بورتات `67` (Server) و `68` (Client).

> 🚩 **Suspicious:** سيرفر DHCP مش معروف (**Rogue DHCP**)، أو ريكويستات كتير جداً بتخلص الـ IPs (**DHCP Starvation**).
> 

### 5️⃣ DNS

بروتوكول بيحول الـ **Name to IP**. شغال على **UDP Port 53** (وبيستخدم TCP 53 في الـ Zone Transfer).

> 🚩 **Suspicious:**
> 
> - شغال بين **Client و Client**. المفروض Client/Server
> - **DNS Queries** كتيرة جداً (ممكن تكون **DNS Tunneling**)
> - **Transaction ID**: أي Query ليها Transaction ID، والـ Response لازم يرجع بنفس الرقم. لو الرقم مش بيتطابق يبقى فيه مشكلة (**DNS Spoofing**)
> - Query من نوع **AXFR** ← **DNS Zone Transfer**. طبيعي بين سيرفرين DNS بس، غير كده يبقى أتاك

### 6️⃣ HTTP/S

بروتوكول التصفح اللي حافظينه خلاص 🙂

**إمتى يكون Suspicious؟**

- ريكويست رايح لـ **IP** بدل **FQDN** (زي `http://11.22.33.44`)، وبالذات لو الـ IP ده خارجي مش Internal. مثال: جهاز `192.168.1.1` رايح لـ `11.22.33.44`
- **Long URL** ممكن يكون SQLi
- الـ **User-Agent**: ممكن تلاقي `sqlmap` أو `nikto` أو `python-requests`

### 7️⃣ Unknown Traffic

مثال: ترافيك على **HTTPS Port 443** بس لما فتحته لقيته **مش Encrypted**!
ده مشبوه جداً، ممكن يكون **C2** بيستخبى على بورت مشهور.

> 🛠️ **NetworkMiner**: أداة بتاخد ملفات **PCAP** وتطلع منها الملفات والـ Hosts والـ Credentials.
> 

---

## 🕷️ Hunting WebShells

الـ **WebShell** سكريبت بترفعه عند الـ Victim بيسمحلي أنفذ أوامر عن بعد. لازم يكون مكتوب بلغة السيرفر بيدعمها:

| السيرفر | اللغة |
| --- | --- |
| Apache | PHP |
| IIS | ASP / ASPX |

### 🛠️ الأدوات

| الأداة | بتعمل إيه |
| --- | --- |
| **LOKI** | بتدور على أي ملف في الويب سيرفر وتشوف لو فيه علامات WebShell. بتقارن الـ Hashes بقاعدة بيانات Malicious Files (وفيها كمان YARA Rules) |
| **NeoPI** | Python Script بيطلع الملفات اللي ممكن تكون WebShell (بيدور على كود مشفر أو Obfuscated) |
| **BackdoorMan** | Python برضه، بيساعدني أكتشف الـ Malicious و Hidden PHP Scripts |
| **Web Shell Detector** | من أحسن الأدوات لأنها بتدعم أنواع WebShells مختلفة |
| **pspy** | بتراقب وتسجل الـ Processes اللي بتشتغل لايف من غير ما تحتاج root، فبتشوف الـ Command اللي الويب سيرفر شغّله حتى لو العملية خلصت بسرعة |

### 🔍 أدور على WebShell إزاي؟

1. أحلل **Logs** السيرفرات (Apache و IIS) بأداة زي **Log Parser Studio**
2. ألاقي حاجات زي:
    - ملف عمله **POST** كتير وهو مش مفروض
    - ملف جديد أو اتعدل مؤخراً
    - **User-Agent** غريب
    - ملف عليه ريكويستات قليلة جداً من IP واحد

> 💡 **Obfuscated** يعني مخفي أو مش واضح (الكود ملخبط عمداً عشان مايتكشفش).
> 

### 🐧 Linux Command

```bash
find . -type f -name '*.php' -mtime -1
```

| الجزء | معناه |
| --- | --- |
| `.` | ابدأ من المكان الحالي |
| `-type f` | الملفات بس |
| `-name '*.php'` | ملفات PHP |
| `-mtime -1` | اتعدلت في آخر 24 ساعة |

---

# 📘 Section 03: Hunting The Endpoint

## Module 01: Introduction to Endpoint

كـ Threat Hunter اللي بيحركني الـ **Threat Intel**، بس جزء من شغلي إني **مستناش**. بروح أعمل Check بشكل دوري على الـ Endpoints.

**Endpoint:** Server | PC | Laptop

| المصطلح | الشرح |
| --- | --- |
| **Process** | برنامج شغال دلوقتي، ممكن يشتغل ويقفل |
| **Service** | Process شغالة في الخلفية دايماً وبتبدأ مع الويندوز |

### 🪟 أهم الـ Windows Processes

| Process | وظيفتها | إيه الطبيعي؟ | 🚩 Hunting Tip |
| --- | --- | --- | --- |
| **smss.exe** | Session Manager. بتعمل Sessions جديدة وبتشتغل أول ما الويندوز يفتح | Instance واحدة، بتشتغل بـ SYSTEM | لو اليوزر اللي مشغلها مش SYSTEM، أو فيه أكتر من واحدة |
| **csrss.exe** | بتدير الـ Console Windows والـ Threads | غالباً Instance لكل Session (أكتر من واحدة طبيعي)، بـ SYSTEM | لو اليوزر مش SYSTEM أو المسار مش `System32` |
| **wininit.exe** | بتشغل الـ Services الأساسية (services.exe و lsass.exe) | Instance واحدة، SYSTEM | لو موجودة مرتين |
| **services.exe** | Service Control Manager. بتحمل وتشغل كل الـ Services | Instance واحدة، الـ Parent بتاعها wininit.exe | لو موجودة مرتين أو Parent غريب |
| **winlogon.exe** | بتدير الـ Login والـ Logout | SYSTEM | لو مشغلها حد غير SYSTEM |
| **lsass.exe** | الـ Authentication (محلي وDomain/AD) وبتطبق Security Policy | Instance واحدة بس | لو أكتر من واحدة. وبرضه الأتاكرز بيهاجموها عشان يسرقوا Passwords (**Credential Dumping** زي Mimikatz) |
| **svchost.exe** | بتشغل كذا Service جواها | أكتر من Instance طبيعي، الـ Parent بتاعها services.exe | بص على الـ **Executable Path** (لازم `C:\Windows\System32`) ومين مشغلها |
| **explorer.exe** | الـ User Desktop | بيشتغل بالـ User العادي | بص على الـ **Executable Path** (لازم `C:\Windows`) |

> ⚠️ الأتاكرز بيسموا الـ Malware بأسماء شبه دي زي `svch0st.exe` أو `scvhost.exe`. دقق في الإملاء.
> 

---

## 📏 Baseline

**Baseline** ملف أو لقطة للحالة الطبيعية بقارن بيها عشان أعرف **إيه اللي اتغير**.

**ممكن أعمل Baseline لـ:** Services | Processes | Users | Folders

**Tools:** `SCCM` | `AlienVault` | `SecureTrust`

---

## Module 02: Malware Overview

**Malware** اختصار لـ **Malicious Software**: كود برمجي خبيث هدفه ينفذ حاجة تخريبية.

### 🦠 Malware Classifications

| النوع | الشرح |
| --- | --- |
| **Virus** | بيعمل Copy لنفسه وبينتشر لما اليوزر يتعامل مع الملف المصاب |
| **Worm** | زي الفيرس بس **مش بيحتاج اليوزر** يتفاعل، وبينتشر في الشبكة لوحده |
| **Rootkit** | أداة بتخفي الـ Malware + Hide Process + Backdoor |
| **Bootkit** | زي الـ Rootkit بس بيصيب ملفات الـ **Boot** (MBR) بتاعة السيستم |
| **Trojan** | شكله تطبيق عادي ومفيد بس هو خبيث. مثلاً نسخة مزيفة من تطبيق مشهور |
| **Backdoor** | هدفه يديني **Unauthorized Access** و **Persistence** |
| **RAT** | أداة بتخلي الهاكر ينفذ أوامر عن بعد. بتتكون من Server و Client |
| **Spyware** | بيسجل ويجمع معلومات عن اليوزر |
| **Keylogger** | بيسجل اللي بيتكتب على الكيبورد |
| **Botnet** | شبكة كبيرة من الأجهزة المخترقة، والأتاكر يبعتلها أوامر |
| **Ransomware** | بيعمل **Encrypt** للملفات ويطلب فدية |

### 📦 Malware Delivery (ممكن يوصل إزاي؟)

| الطريقة | الشرح |
| --- | --- |
| **Physical Media** | زي الـ USB |
| **Email** | Attachment خبيث |
| **URL Link** | حد فتح لينك وحصل Download للـ Malware |
| **Drive-by Downloads** | مواقع بمجرد ما تفتحها بتحمل ملف خبيث |
| **Software Vulnerability** | ثغرات موجودة في برامج على الأجهزة |
| **Social Media** | لينكات كتير ممكن تكون خبيثة |

---

## 🥷 Malware Evasion Techniques

### 1️⃣ Alternate Data Streams (ADS)

خاصية في نظام ملفات **NTFS** بتسمحلي أخزن محتوى مخفي جوه ملف.

**نفهمها بمثال:** عندي ملف اسمه `file.txt` والمحتوى اللي جواه `this is the data`

| المصطلح | في المثال |
| --- | --- |
| **Original (Primary) Data Stream** | الملف نفسه `file.txt` |
| **Data Stream** | المحتوى `this is the data` |
| **Alternate Data Stream** | محتوى تاني مخفي مربوط بنفس الملف ومش بيظهر عادي |

#### أعملها إزاي؟

```bash
echo "This is not ADS" > file.txt
echo "This is hidden" > file.txt:stream1
```

> 📝 تقدر تعمل stream2 و stream3 وهكذا.
> 

#### أشوفها إزاي؟

```bash
dir /r
more < file.txt:stream1
```

وفيه أداة اسمها **streams** من حزمة **Sysinternals** بتدور على الداتا المخفية:

```bash
streams.exe -s C:\Users
```

### 🏷️ Zone Identifier (Mark of the Web)

مايكروسوفت بتستخدم الـ ADS في حاجة اسمها **Zone.Identifier**. هو Stream فيه قيمة (`ZoneId`) بتعرّف الملف ده **جاي منين**.

| ZoneId | المصدر |
| --- | --- |
| 0 | الجهاز نفسه |
| 1 | Intranet |
| 2 | Trusted Sites |
| 3 | **الإنترنت** |
| 4 | Restricted Sites |

> 🚩 الملف اللي نازل من النت المفروض يبقى عليه `ZoneId=3`. لو **اتشال**، يبقى ده يستحق الشك، لأن الأتاكرز بيشيلوه عشان يتخطوا تحذيرات الويندوز. (مش دايماً دليل قاطع، بس يستاهل تبص عليه.)
> 

---

## 📜 Event IDs & Logging & SIEM

### إيه هي الـ Event Logs؟

أي حاجة بتحصل على السيستم بتتخزن كـ **Event Log**، وفيها معلومات مهمة جداً.

### أهم 3 مصادر

| الـ Log | فيه إيه |
| --- | --- |
| **Application** | Events الخاصة بأي Application عندي |
| **System** | Events الخاصة بالسيستم نفسه زي الـ Configurations والـ Services |
| **Security** | **أهم واحد**. فيه Events الـ Login، ومين كان يوزر وبقى أدمن 🙂 |

### 🔢 أشهر الـ Windows Event IDs

#### الأساسيات

| Event ID | المعنى |
| --- | --- |
| **4720** | اتعمل User Account جديد |
| **4722** | اتفعل User Account |
| **4724** | محاولة Reset لباسورد |
| **4728** | اتضاف عضو لـ Security-Enabled Global Group |
| **4732** | اتضاف عضو لـ Security-Enabled Local Group |
| **4752** | اتشال عضو من Security-Disabled Global Group |

#### 🎁 إضافات مهمة جداً للـ Hunting

| Event ID | المعنى |
| --- | --- |
| **4624** | Logon ناجح |
| **4625** | Logon فاشل (مهم لـ Brute Force) |
| **4672** | Logon بصلاحيات خاصة (Admin) |
| **4688** | اتعمل Process جديد |
| **4698** | اتعمل Scheduled Task (Persistence) |
| **7045** | اتثبت Service جديد (System Log) |
| **1102** | الـ Audit Log اتمسح 🚩 |

---

## 🧰 Tools for Hunting Endpoints

| الأداة | الشرح |
| --- | --- |
| **Sysmon** | من Sysinternals، بيسجل تفاصيل أكتر بكتير من الويندوز العادي: Process Creation و Network Connections وإنشاء الملفات |
| **SIEM** | بيجمع الـ Logs من كل الأجهزة في مكان واحد ويحللها ويطلع Alerts (زي Splunk و QRadar) |
| **ELK Stack** | **E**lasticsearch + **L**ogstash + **K**ibana: جمع وتخزين وعرض الـ Logs |

---

### 🏁 THE END
