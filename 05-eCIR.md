# 🚨 eCIR: Incident Response

> بسم الله الرحمن الرحيم

# 📘 Section 01: Incident Handling

## 1.1 تعريف الـ Incident Handling

### يعني إيه Incident؟

أي **Event له تبعات سلبية**. زي: System Crash، Packet Floods، Brute Force Attack، إلخ. يعني أي Bad Event اسمه Incident.

> 📌 مش شرط الأتاك يجي من برة. ممكن يجي من **جوه الشركة** (**Insider Threat**). مثال: حد بيحاول يوصل لحاجة مش Authorized إنه يشوفها.

**شغلي اليومي في الـ SOC:** بقعد طول الوقت أراقب الشبكة، وأشوف فيه أتاكات ولا لأ، وأتعامل معاها.

> ⛓️ **Cyber Kill Chain**: النظام اللي الأتاكر بيمشي عليه عشان يعمل الاختراق أو الـ Incident بشكل عام.

### 🔄 The Incident Handling Process (4 مراحل)

```mermaid
flowchart LR
    A["1. Preparation"] --> B["2. Detection & Analysis"]
    B --> C["3. Containment, Eradication & Recovery"]
    C --> D["4. Post-Incident (Lessons Learned)"]
    D -.->|"نتعلم ونحسن"| A
```

### 1️⃣ Preparation (التحضير)

| العنصر | الشرح |
|---|---|
| **الناس** | توزيع المهام على الأفراد، وكلهم **Skilled** وخدوا **Training** |
| **Documentation** | الـ Policies اللي بنطبقها، ومنها بنعرف الـ Normal من الـ Abnormal |
| **Policies (أمثلة)** | ممنوع حد يعمل Scan. ممنوع أكتر من 3 محاولات دخول فاشلة |
| **Response Procedures** | مين هيتواصل مع مين لو حصل Incident. يعني أفراد الـ SOC هيتكلموا مع بعض إزاي |

---

## 1.2 Detection Phase

**Detection**: المرحلة اللي فيها أي حاجة مرتبطة بالكشف.

### ملخص المرحلة

1. **الـ Escalation**: أنا كـ SOC Tier 1 هعمل Escalate لمين؟ ومين البديل لو الشخص ده مشغول أو بيتعامل مع Incident تانية؟
2. **Safeguard Information Sharing**: إجراءات احترازية. يعني البنية اللي فريق الـ SOC بيتواصل بيها (زي السويتش) ماينفعش تقع أو تتعطل وقت الـ Incident
3. **Categorization**: أقسّم الشبكة وأصنف الأجهزة. أدوات الـ **SIEM** بتوفر ده
4. **Establish a Baseline**: الـ Baseline هو **الشكل الطبيعي** للترافيك على حسب اللي بشوفه كل يوم. أي حاجة بتخرج عنه تبقى مشبوهة

### 🗺️ تقسيمة تحليل الترافيك (مستويات الفحص)

| المستوى | يعني إيه |
|---|---|
| **Network Perimeter** | الشبكة كلها، الترافيك الداخل والخارج من حدودها (Firewall, Router) |
| **Host Perimeter** | جهاز واحد بيتعرض للأتاك، وبفحص الترافيك عند حدود الجهاز ده |
| **Host-Level** | جوه الجهاز نفسه: الـ Processes والملفات والـ Logs |
| **Application-Level** | الـ Application نفسه: الـ Logs بتاعته أو لو فيه Malware جواه |

> 🛠️ **Netstat**: أمر بيعرض كل الـ Connections على الجهاز.
>
> ```cmd
> netstat -ano
> ```

---

## 1.3 Containment & Eradication & Recovery

| المرحلة | الشرح |
|---|---|
| **Containment** | أسيطر على الأتاك وأمنع انتشاره |
| **Eradication** | أدمر الـ **Root Cause** اللي سبب الـ Incident |
| **Recovery** | أرجّع السيستم للوضع الطبيعي قبل الـ Incident |

### 🧱 Containment

**أهم حاجة:**

- أحدد مصدر الأتاك: **من جوه ولا من برة**
- أعزل المكان اللي حصل فيه الأتاك عن باقي الشبكة
- أصنف الـ Incident: **Type + Impact + Extent** (النوع، التأثير، حجم الانتشار)

> 💡 لو فهمت الـ **Impact** بدري، هتعرف تتصرف إزاي وتعمل إيه.

**Incident Management Tools:** أدوات بتدير الـ Incidents زي **RTIR** (Request Tracker for Incident Response).

> 🤫 في الـ Containment **اوعى تخلي الأتاكر يعرف إنه اتكشف**.
>
> 🍯 كـ SOC ممكن أعمل **Honeytoken** (لينك أو ملف مغري) وأحطه على الجهاز المصاب، وأستنى الأتاكر يدوس عليه وتجيلي معلومات عنه.

#### الـ Containment ليه 3 مراحل فرعية (بالترتيب)

```mermaid
flowchart LR
    A["Short Term"] --> B["System Back-up"] --> C["Long Term"]
```

**1. Short Term:** أوقف الأتاك حالاً. ممكن:

- أعزل الجهاز (Isolate)
- أحطه في VLAN معزولة
- أغير الـ DNS

**2. System Back-up:** لما نسيطر على الأتاك:

1. آخد **Copy** من الداتا اللي على الأجهزة المصابة
2. آخد **Copy من الـ Copy**، وأشتغل على النسخة التانية عشان أحلل وأفهم الأتاك دخل إزاي
3. الأصل يفضل زي ما هو (دليل)

> 💡 ترتيب أهم حاجات آخد منها Copy (**Order of Volatility**): الأكتر تطايراً الأول
>
> `Registers` ← `CPU Cache` ← `RAM` ← `HDD` ← `External Hard`

**طريقتين آخد بيهم Copy للداتا:**

| الطريقة | الشرح |
|---|---|
| **Imaging** | بستخدم أداة بتاخد نسخة **Bit-by-Bit** من الهارد (Image File). أحسن للـ Forensics |
| **Cloning** | بنقل الداتا من هارد لهارد تاني |

> 🔐 لازم أعمل **Hash** للنسخة وأتأكد إنها مطابقة للأصل، وأحافظ على الـ **Chain of Custody**.

**3. Long Term:** لو مش عارف **دوافع الأتاكر**، الأحسن أسيب الجهاز وأعمله **مراقبة**. وممكن:

- أعمل Update للأجهزة
- أغير الباسوردات
- أعمل **Drop** للـ Packets اللي جاي منها الأتاك

### 🧹 Eradication

بشوف الـ Root Cause إيه وأشيله:

- لو فيه **Malware** ← أحذفه
- لو الأتاكر دخل بـ **Credentials** ← أغيرها

وممكن كمان:

- أعمل **Isolate** للأجهزة
- أعمل **Improve for Defense**: Update و Patching و Configuration جديدة

> ⚠️ **ملحوظة:** اوعى تعمل **Format** عادي للهارد وبعدين تثبت الويندوز. الـ Format العادي مش بيمسح الداتا فعلاً. لازم **Drive Wiping** (مسح آمن)، وبعدين Reinstall من Media موثوقة.

### 🔁 Recovery

بعد الـ Eradication، الأجهزة اللي اتفصلت عن الشبكة هترجع **Production**. بنعمل 3 حاجات:

| الخطوة | الشرح |
|---|---|
| **System Recovery** | نرجع السيستم تاني للجهاز بعد الـ Wiping |
| **Restore Operation** | ناخد موافقة إن الجهاز يطلع Production |
| **Monitoring** | نراقب الجهاز: نحلل الـ Logs والـ Events والـ Network Traffic |

---

## 1.4 Post-Incident (Lessons Learned)

آخر مرحلة في الـ Life Cycle. بكتب **Report** وأوضح **نقاط الضعف (Weak Points)**.

**الفايدة؟** نوقف نفس الأتاك ده في المستقبل.

---

### 🧰 أدوات ومصطلحات إضافية

| المصطلح | الشرح |
|---|---|
| **GRR** (GRR Rapid Response) | مشروع **Open Source** من Google على GitHub. بيسمحلي أدخل **Remotely** على الأجهزة اللي عليها Incident وأعمل Live Forensics وأجمع Artifacts |
| **Artifacts** | الآثار اللي الهاكر سابها لما دخل على الجهاز. مثلاً: Rootkit، Backdoor |

> 👀 **أول حاجة ببص عليها:** `Connections` ← `Processes` ← `Registry`

### 🏁 نهاية Section 1

---

# 📘 Section 02: Network Traffic & Flow Analysis

## 2.1 Intrusion Detection by Analyzing Traffic (Part 1)

التركيز هنا على **وظيفة بروتوكولات TCP/IP** وإيه الأتاكات اللي ممكن تتعمل عليها.

**Communication Model:** نموذج التواصل بين الأنظمة، زي **TCP/IP**.

```mermaid
flowchart TB
    A["Application Layer: HTTP, DNS, SMTP"] --> B["Transport Layer: TCP, UDP"]
    B --> C["Internet Layer: IP, ICMP"]
    C --> D["Network Access Layer: Ethernet, ARP, WiFi"]
```

### 🔌 Network Access Layer

- شغال فيها **Ethernet** أو **802.11** (WiFi)
- أقصى حجم للـ Frame تقريباً **1518 Byte**
- الـ Header بتاعها حجمها **14 Byte** وفيها: `Src MAC` + `Dst MAC` + `Type`
- الـ MAC Address = **48 bit = 6 Bytes**

### 📡 ARP

بروتوكول بيستخدمه الجهاز لما يعوز يكلم جهاز تاني **جوه الشبكة** ومايعرفش الـ MAC بتاعه. بيجيب الـ **MAC** بدلالة الـ **IP**.

> ⚠️ الـ ARP **مش بيتحقق** من أي حاجة، عشان كده بيتضرب بسهولة. وهو **Stateless**: أي جهاز يقدر في أي وقت يبعت Reply حتى لو محدش سأل، والجهاز هيصدقه.

**Gratuitous ARP Reply Attack:** الأتاكر يبعت لجهاز: "يا باشا غيّرلي الـ MAC بتاع الـ IP كذا" والجهاز فعلاً بيسمع الكلام.

### 🎭 ARP Spoofing / ARP Poisoning

**ARP Cache Table:** جدول على أي جهاز فيه `IPs + MAC Addresses`.

الأتاكر بيبعت ARP Replies مزورة بتخلي الضحية يفتكر إن الـ MAC بتاع الأتاكر هو الـ Gateway. فالترافيك كله بيعدي على الأتاكر.

> 🔑 **MITM** هو الأتاك، و**ARP Poisoning** هو الـ Technique.

```mermaid
flowchart LR
    V["Victim"] -->|"ترافيك"| A["Attacker (MITM)"]
    A -->|"بيمرر الترافيك"| G["Gateway / Router"]
    A -. "ARP Reply مزور" .-> V
```

**IP Forwarding:** خاصية بتخلي الترافيك يكمل ومايقفش عند الأتاكر (عشان الضحية ماتحسش إن النت قطع).

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

**أداة:** `arpspoof` (من حزمة dsniff)، وكمان Ettercap و Bettercap.

#### 🛡️ الحماية

- **Static ARP Entries:** أسجل الـ ARP Cache بشكل ثابت
- **Dynamic ARP Inspection (DAI):** خاصية في السويتش بتتحقق من الـ ARP Packets وبتلغي المزور منها
- مع إن فكرة "ماخليش الأجهزة تحتفظ بكاش" صعب تتطبق عملياً

### 🌊 MAC Flooding

أتاك بنملي فيه **MAC Table** (CAM Table) في السويتش لحد ما تتملي، فالسويتش يتحول لـ **Hub** ويبعت الترافيك لكل البورتات.

**الحماية:** تفعيل **Port Security** في السويتش.

### 🌐 The IP Layer

مسؤولة عن نقل الـ Packet من **Src** لـ **Dst**، وفيها `Src IP` و `Dst IP`.

**Protocol Number:** رقم في Header الـ IP بيعرّف الطبقة اللي فوق البروتوكول المستخدم:

| الرقم | البروتوكول |
|---|---|
| 1 | ICMP |
| 6 | TCP |
| 17 | UDP |

---

## 2.2 Intrusion Detection by Analyzing Traffic (Part 2)

### 🚚 Transport Layer

الطبقة اللي بتحدد **الداتا هتتبعت إزاي**: **TCP** ولا **UDP**.

**TCP:** عشان جهاز يتصل بجهاز تاني لازم الاتصال يتأسس بالـ **Three-Way Handshake**:

```mermaid
sequenceDiagram
    participant S as Source
    participant D as Destination
    S->>D: SYN
    D->>S: SYN + ACK
    S->>D: ACK
    Note over S,D: الاتصال اتأسس
```

### 🚩 إزاي أكتشف TCP Traffic خبيث؟

1. **Excessive SYN Packets:** رسايل SYN كتيرة جداً في الشبكة
2. **Flags غريبة:** تركيبات مش طبيعية من الـ Flags (`SYN, ACK, FIN, PSH, URG, RST`) زي `SYN+FIN`، أو كلها متفعلة، أو ولا واحدة
3. **Single Host to Multiple Ports/Hosts:**
   - جهاز واحد بيروح لكل الأجهزة في الشبكة (**Network Sweep**)
   - أو جهاز واحد بيكلم جهاز واحد بس على كل البورتات (**Port Scan**)
4. **Sequence Number ثابت:** المفروض عشوائي، لو ثابت يبقى مشبوه جداً
5. **استخدام نفس البورت لاتصالات كتير** مع بورتات مختلفة

### ⚔️ أتاكات TCP

| الأتاك | الشرح |
|---|---|
| **TCP RST Attack** | حد في الشبكة بيحاول يقطع الاتصال بين نقطتين عن طريق إنه يبعت **RST Packet** مزور وكأنه طرف في الاتصال |
| **TCP Session Hijacking** | الهاكر بيسرق الجلسة الخاصة بالتارجت (بيتوقع أو بيعرف الـ Sequence Number) |

---

## 2.3 ICMP Protocol

بروتوكول بيتستخدم في الـ **Network Troubleshooting**، بتأكد بيه إن الأجهزة شايفة بعض. مش بيعتمد عليه 100% لأن ناس كتير بتقفله في الـ Firewall.

- مالوش **Port** لأنه شغال في الـ **Internet Layer**
- فيه حوالي **40 نوع (Type)**
- `Type 8` = Echo Request | `Type 0` = Echo Reply

### ⚔️ أتاكات ICMP

| # | الأتاك | الشرح |
|---|---|---|
| 1 | **Ping Sweep** | أعمل Mapping للـ **Live Hosts** في الشبكة. وبـ **ICMP Address Mask Request** أعرف الـ Subnet Mask بتاع جهاز |
| 2 | **Smurf Attack** | أتاك **DoS**: بتنتحل **IP الضحية** وبتبعت Requests لـ **Broadcast Address**، فكل الشبكة ترد على الضحية وتغرقه |
| 3 | **ICMP Tunneling** | بحمل جوه الـ ICMP ترافيك مش مسموح بيه (تسريب داتا أو C2). أداة: **Ptunnel** |
| 4 | **Abusing ICMP Redirect** | الأتاكر بينتحل **الراوتر** (ياخد الـ IP بتاعه) ويبعت للضحية **Redirect Message** يقوله "فيه طريق أسرع" فالترافيك يعدي عليه |

---

## 2.4 Application Layer

**أشهر البروتوكولات:** HTTP, SMTP, DNS (شغالين على أي سيستم).

### 🪟 NetBIOS (خاص بويندوز)

مجموعة بروتوكولات على البورتات `137` و `138` و `139`:

| البورت | الخدمة | الشرح |
|---|---|---|
| **137** | **Name Service (NBNS)** | بتحول الاسم لـ IP، بتربط الـ IPs باسم الجهاز |
| **138** | **Datagram Service (NBDS)** | للاتصال من غير Connection (Broadcast) |
| **139** | **Session Service (NBSS)** | لما Hosts عايزين يكلموا بعض بيتواصلوا عبره |

### 📂 SMB (Server Message Block)

- بروتوكول الـ **Sharing** على أجهزة ويندوز (ملفات وطابعات)
- شغال على بورت **445** (مباشرة) وبورت **139** (فوق NetBIOS)

### 🖥️ RDP و RPC

| البروتوكول | البورت | الشرح |
|---|---|---|
| **RDP** | **3389** | Remote Desktop: بيسمح بـ Remote Connection على ويندوز |
| **RPC** | **135** | Remote Procedure Call: بروتوكول داخلي في ويندوز |

### 🌍 HTTP

بروتوكول الويب بين Client/Server، حافظينه 🙂

**كراجل SOC كل اللي يهمني Malicious HTTP Traffic:**

- واحد بيستخدم **PUT** عشان يرفع **Web Shell**
- واحد بيعمل **Port Scan** على الويب سيرفر
- واحد جاي للـ **IP مباشرة** بدل اسم الموقع (مش طبيعي)

### 📧 SMTP

بروتوكول **توصيل الإيميلات** (بورت 25، و587 / 465 مع التشفير).

### 🔎 DNS (بورت 53)

بيربط أسماء المواقع بالـ IPs.

**إزاي أكتشف DNS Traffic مشبوه؟**

1. **DNS على TCP بدل UDP** على بورت 53 (ممكن يكون Zone Transfer أو Tunneling)
2. **DNS مش رايح لـ DNS Servers**
3. **Queries كتيرة من غير Responses**

---

## 🕵️ Suricata Fundamentals

أداة **Open Source** (من OISF)، Network Framework بتشتغل كـ **IDS** و **IPS** و **Network Monitoring**.

### الأوضاع (Modes)

| الوضع | الشرح |
|---|---|
| **IDS (Passive)** | بياخد **Copy** من الترافيك. ميزته إنه مابيأخرش الترافيك، عيبه إنه **مش بيقدم حماية** (بيكتشف بس) |
| **IPS (Active)** | شغال **Inline** في طريق الترافيك. بيحمي ويقدر يحجب، لكن بيأخر الترافيك شوية لحد ما يتأكد إنه مش مضر |
| **Hybrid** | شغال كأنه IDS + IPS |
| **Network Security Monitoring (NSM)** | بياخد Copy من الترافيك وبيسجل معلومات عنه (زي Flows و DNS و HTTP)، من غير ما يمنع أو يعمل Alerts على قواعد |

### 📁 مسارات مهمة

| الشرح | المسار |
|---|---|
| الـ Rules | `/etc/suricata/rules` |
| ملف الـ Configuration | `/etc/suricata/suricata.yaml` |
| ناتج الفحص (Logs) | `/var/log/suricata` |

> 💡 عشان أوقف Rule معينة بحط قبلها `#` (Comment).

### 📜 Suricata Rule

**Rule** عبارة عن **Instructions** بديها لـ Suricata عشان تطلع Alerts أو Detection. بتتكون من 3 أجزاء:

```mermaid
flowchart LR
    H["1. Header: Action + Protocol + Src → Dst"] --> M["2. Message & Content: msg, flow, dsize, content"]
    M --> D["3. Metadata: sid, rev"]
```

#### 1️⃣ Header

```
action protocol from_ip port -> to_ip port
```

**الـ Actions:**

| Action | بيعمل إيه |
|---|---|
| **Alert** | بيطلع Alert بس بيعدي الترافيك ومايمنعوش |
| **Log** | بياخد Copy من الترافيك بس |
| **Pass** | بيعدي الترافيك من غير Log ولا Alert |
| **Drop** | بيوقف الـ Packet. لازم Suricata تكون شغالة **IPS Mode** |
| **Reject** | بيوقف الـ Packet وبيبعت **TCP RST** |

**Protocol:** `TCP, UDP, ICMP, IP, HTTP, TLS, SMB, DNS`

**Variables** في ملف الـ Configuration:

```
$HOME_NET       ← الشبكة الداخلية
$EXTERNAL_NET   ← أي شبكة خارجية
```

#### 2️⃣ Rule Message & Content

| العنصر | الشرح |
|---|---|
| **msg** | الرسالة اللي بتظهر في الـ Alert وبتوصف الأتاك |
| **flow** | بتوضح **حالة الـ Session**: هل لسه بيبدأ (SYN) ولا اتأسس (Established)؟ |
| **dsize** | حجم الـ Packet. مثلاً `dsize:>100` يعني ماتشتغلش غير لو الحجم أكبر من 100 byte |
| **content** | كلمة بحث معينة بدور عليها جوه الـ Packet |
| **pcre** | **Regex** مثلاً عشان أعمل Alert لأي حاجة فيها `.php` |

**أنواع الـ Flow:** `established` | `to_server` | `from_server` | `to_client` | `from_client`

#### 3️⃣ Rule Metadata

فيها **sid** (رقم الـ Rule) و **rev** (رقم النسخة).

> 📝 الـ Rules اللي بتكتبها بنفسك الأفضل يبدأ الـ `sid` بتاعها من `1000000`، عشان مايتعارضش مع Rules جاهزة.

#### مثال كامل

```
alert http $EXTERNAL_NET any -> $HOME_NET any (msg:"PHP file requested from outside"; flow:established,to_server; http.uri; content:".php"; sid:1000001; rev:1;)
```

---

## 🦓 Zeek (Bro)

أداة **Open Source** لتحليل الترافيك. شبه Suricata بس **مافيهاش IPS**، وبتركز على إنها تسجل تفاصيل كتير عن الاتصالات (`conn.log` و `dns.log` و `http.log`).

**بتشتغل إزاي؟**

```mermaid
flowchart LR
    A["Network Traffic"] --> B["Event Engine: بيقسم الترافيك لـ Events"]
    B --> C["Policy Script Interpreter"]
    C --> D["Logs & Alerts"]
```

---

## Module 03: Network Flow

**Network Flow:** أي جهازين في الشبكة بيتواصلوا مع بعض، الترافيك بينهم ده اسمه **Flow**.

**بيتكون من:** `Src IP` + `Dst IP` + `TCP/UDP` + عدد الـ **Bytes** اللي اتستهلكت.

> ⚠️ الـ Flow **مابيجيبش الـ Body** بتاع الـ Packet، بيجيب الـ **Header بس** (Metadata).

### NetFlow Protocol

البروتوكول اللي بيسجل الـ Flow. وفيه أنواع زي: **NetFlow** (Cisco) و **sFlow** و **jFlow** و **IPFIX** (معيار موحد).

### مكونات NetFlow (3)

```mermaid
flowchart LR
    E["Exporter: Router / Switch / Firewall"] --> C["Collector: مكان تجميع البيانات"] --> A["Analyzer: برنامج التحليل"]
```

| المكون | الشرح |
|---|---|
| **Exporter** | الجهاز اللي بنسجل منه الـ Flow زي Firewall و Router و Switch |
| **Collector** | المكان اللي بنبعت عليه الـ Flow ويخزنه |
| **Analyzer** | البرنامج اللي بنحلل بيه (Analysis Tool) |

### أهمية الـ Network Flow

- **Capturing Communications:** عندي سجل للاتصالات أرجع له وأحلله في أي وقت
- **Baseline:** بعرف حجم الترافيك الطبيعي

**Network Flow Analysis Toolkit:** `YAF` | `SiLK` | `FlowViewer`

---

# 📘 Section 03: Practical Incident Handling

## Module 01: Preparing & Defending against Recon & Info Gathering

> 📝 مش هعيد شرح حاجات الأتاكر لأني بالفعل Hacker 🙂 هتكلم على اللي المفروض أعمله **كراجل SOC**.

## 3.1 Recon & Info Gathering

أول مرحلة في الـ **Cyber Kill Chain**. الأتاكر بيجمع معلومات عن التارجت.

### 🕵️ Passive Recon: تكنيكات ودفاعها

| # | التكنيك | الحماية (كـ SOC) |
|---|---|---|
| 1 | **Whois Service** | أراقب الـ **DNS Servers** بتاعتي: مين بيبعتلها وبحجم قد إيه. وأستخدم **Whois Privacy Service** |
| 2 | **Analyzing SSL Certificate** | كل موقع على النت ليه **Certificate** من الـ **CA**، والـ Certificate بتتسجل علانية (**Certificate Transparency Logs** زي crt.sh)، فالهاكر يدور بيها ويطلع **كل الـ Subdomains**، حتى Internal Assets مكشوفة غلط. الحماية: كل فترة أعمل زي اللي الأتاكر بيعمله وأشوف فيه حاجة مكشوفة ولا لأ |
| 3 | **Advanced Search (Google Dorking)** | أعمل نفس الـ Search كل فترة وأشوف الأتاكر ممكن يوصل لإيه |
| 4 | **DNS Zone Transfer** | أتأكد إن **مفيش حد** (غير سيرفرات DNS المصرح لها) يقدر يعمل Zone Transfer |
| 5 | **OWA Attack** (صفحة Web Mail) | أتأكد إن الـ Login Page فيها **Rate Limit** ضد Brute Force (و**MFA**) |

---

## 3.2 Recon & Info Scanning

تاني مرحلة في الـ Kill Chain. الهاكر بيبدأ **يتواصل مع التارجت**.

| # | الأتاك | الشرح | الحماية |
|---|---|---|---|
| 1 | **War Dialing** | الأتاكر بيتصل بأرقام تليفونات الشركة ويدور على أي **Voice System / Modem** | أراقب وأقفل الـ Modems والخطوط اللي مش لازمة |
| 2 | **War Driving** | الأتاكر بيتمشى بجهاز Scan (زي كارت **Alfa**) ويدور على أي **Unsecured Wireless LAN** | استخدم **WPA2/WPA3** قوي. (إخفاء الـ SSID لوحده مش حماية حقيقية) وراقب الـ **Rogue Access Points** |
| 3 | **Nmap & Nessus Scans** | الأتاكر بيعرف إيه الأجهزة الشغالة والبورتات المفتوحة ويدور على Exploits | أعمل Scan للشبكة بتاعتي زيه، وأقفل أي Service مش لازمة، وأظبط الـ Firewall يحجب ويفلتر، وأستخدم **TCP Wrappers** لحماية Services على Linux |
| 4 | **WebRTC** | تقنية في المتصفحات للاتصال المباشر (بدأت من Google)، ممكن **تسرب الـ IP الحقيقي** حتى وراء VPN | أوقفها (Disable) لو مش محتاجها |

---

## 3.3 Preparing & Defending against Exploitation

المرحلة اللي الأتاكر بيحاول فيها **Gain Access** على جهازي.

### التكنيكات

1. BGP
2. Passive & Active Sniffing
3. Remote Exploits
4. NetNTLM Hash Capturing & Replaying
5. Remote Linux Host Attacks
6. Remote Denial of Service Attacks
7. Malicious Macros

### 1️⃣ BGP Attack

| المصطلح | الشرح |
|---|---|
| **BGP** | **Border Gateway Protocol**: Routing Protocol بيربط الشبكات الكبيرة ببعض على مستوى الإنترنت |
| **Autonomous System (AS)** | شبكة (أو مجموعة شبكات) تحت إدارة واحدة ولها رقم AS خاص بيها وواصلة بالإنترنت |
| **Edge Router** | الراوتر اللي على حدود الشبكة وواصل على الإنترنت |

**الأتاك (BGP Hijacking):** الأتاكر يعلن إنه هو الطريق الأقصر لشبكتك فالترافيك يعدي عليه.

**الحماية:** أستخدم `traceroute` وأشوف هل **مسار الترافيك اتغير**. وكمان أستخدم أدوات مراقبة BGP.

### 2️⃣ Passive & Active Sniffing

| النوع | الشرح |
|---|---|
| **Passive** | متوصل بالشبكة وفاتح **Wireshark** وبشوف وأحلل الترافيك. أي ترافيك **مش Encrypted** (HTTP و FTP و Telnet) ممكن أطلع منه Credentials |
| **Active** | بتواصل مع الأجهزة بنفسي وأعمل **ARP Poisoning** أو **MAC Flooding** |

**أداة:** `dsniff`

**الحماية:** **Static ARP Table** + **DAI** + **Port Security** على السويتش + تشفير الترافيك.

### 3️⃣ Remote Exploits

هدف الهاكر **RCE** (Remote Code Execution) أيا كانت الطريقة (Database أو Web App).

**الحماية:** دايماً **Update & Patch** للـ Applications وحدّث **Signatures Database** للـ IDS/IPS.

### 4️⃣ NetNTLM Hash Capturing & Replaying

الأتاكر بيسمّم طلبات **LLMNR / NBT-NS** (لما الجهاز مايلاقيش اسم في الـ DNS) بأداة زي **Responder**، فالضحية تبعتله الـ Hash بتاعها (Net-NTLM). وبعدين يعمله **Crack** أو **Relay**.

**الحماية:** أوقف **LLMNR** و **NBT-NS**، وفعل **SMB Signing**.

### 5️⃣ Remote Linux Host Attacks

| الأتاك | الشرح |
|---|---|
| **Password Spraying** | **باسورد واحد** (أو كام باسورد شائع) بيتجرب على **مجموعة يوزرز** |
| **Samba Vulnerabilities** | Samba هي File Sharing على Linux. الـ **CVE-2007-2447** ثغرة بتسمح للأتاكر بتنفيذ أوامر عن بعد عن طريق الـ Username |

**الحماية:** أظبط **Firewall** أو **SIEM** يطلعلي Alert.

### 6️⃣ Remote Denial of Service

الهاكر عايز يوقع الشبكة عن طريق إغراقها بالترافيك:

| الطريقة | الشرح |
|---|---|
| **DNS Amplification** | الأتاكر بيبعت ريكوستات لـ DNS Servers **منتحل IP الضحية**، فالسيرفرات ترد على الضحية بـ **Large DNS Responses** |
| **Botnet-Based Attacks** | الأتاكر معاه **Botnet** بيبعت منها ريكوستات كتير للضحية (**DDoS**) |

**الحماية:** **WAF** + **Source Rate Limiting** + **Sinkhole / Blackhole** + خدمات **Anti-DDoS**.

### 7️⃣ Malicious Macros

**Macros (VBA)** جوه ملفات **Office** (Word و Excel) بتشتغل أول ما اليوزر يفتح الملف ويفعّل الـ Macros، وبتحمل أو تشغل **Malware**.

**الحماية والكشف:**

- أمنع الـ Macros في الملفات اللي جاية من الإنترنت (Group Policy)
- أراقب الـ **Registry** بتاعة Office وأشوف هل فيه قيمة اتغيرت (زي إعدادات `VBAWarnings`)
- أراقب لو **Word** أو **Excel** شغّل `cmd.exe` أو `powershell.exe` (Parent/Child Process)

---

## 3.4 Preparing & Defending against Post-Exploitation

**Post-Exploitation:** مرحلة ما بعد الاختراق. غالباً: نقل ملفات، تحميل Software عشان يقدر يدخل في أي وقت.

> 🎯 دوري كـ SOC إني أعرف الهاكر بيعمل إيه بعد الاختراق كويس، عشان أعرف أدور عليه وأطلعه من الـ SIEM.

### المراحل بالترتيب

```mermaid
flowchart LR
    A["Privilege Escalation"] --> B["Credential Theft"] --> C["Remote User Enumeration"] --> D["Lateral Movement"] --> E["Persistence"]
```

> 💡 أول حاجة الهاكر بيعملها بعد الاختراق هي **Privilege Escalation** لأن أغلب الوقت بيدخل بصلاحيات قليلة.

---

## 🪟 1) Windows Privilege Escalation

### 1.1 Stored Credentials

ملفات **منسية** ممكن يكون متخزن فيها Credentials لبرامج اتثبتت.

**Detection:**

- أعمل **ملفات مزيفة (Honey Files)** وأراقبها وأشوف مين هيحاول يفتحها
- الأحسن: أحط فيها **Fake Accounts** وأراقب إمتى هيحاول يعمل Login بيها 🙂
- أفعّل **File System Auditing**: أي حد يفتح الملف ده يجيلي Event
- الـ Event ID = **4663**

### 1.2 Insufficiently Secure Service Registry Permissions

- **Registry**: قاعدة بيانات ويندوز اللي بيتخزن فيها البرامج والإعدادات واليوزرز، زي الفهرس
- الأتاكر بيحاول **يعدل Registry Keys** بتاعة Service عشان يخليها تشغل ملفه

**Sysmon** أداة بتراقب أي حاجة بتتعمل: Process Creation و Network Connection و File Creation و Registry Changes، وممكن أربطها بالـ SIEM.

**Detection:** أبص على الـ Event ID وعلى **Command Line Field** وأدور على:

```
reg add HKLM\System\CurrentControlSet\Services\...
```

(وكمان Sysmon Event ID **13** لتغيير قيمة Registry)

### 1.3 Unquoted Service Path

لو مسار Service فيه **مسافات** ومش بين علامات تنصيص، ويندوز هيجرب يشغل أجزاء المسار بالترتيب.

**مثال:**

| | المسار |
|---|---|
| ❌ غلط | `C:\Program Files\My App\service.exe` |
| ✅ صح | `"C:\Program Files\My App\service.exe"` |

ويندوز هيجرب يشغل `C:\Program.exe` الأول. فلو الأتاكر حط ملف بالاسم ده هيتنفذ بصلاحيات الـ Service.

**Detection:** **Sysmon** يبعتلي Event على الـ SIEM (File Creation في المسارات دي).

### 1.4 Insufficiently Protected Service Binary

شبه اللي قبله، بس هنا **صلاحيات الملف التنفيذي نفسه** ضعيفة، فالأتاكر يقدر **يبدّل الـ Executable** بملفه الخبيث.

**Detection:** برضه من **Sysmon** (File Create / Modify).

### 1.5 AlwaysInstallElevated

**Policy** في الـ Group Policy بتخلي ملفات **MSI** تتثبت بصلاحيات **SYSTEM** لأي يوزر. فالأتاكر يعمل MSI خبيث ويحصل على صلاحيات عالية.

**Detection:** **Sysmon Event ID 1** (Process Creation، أدور على `msiexec.exe`).

### 1.6 Exploit Windows Kernel

الهاكر بيعمل **Exploit** للـ Kernel أو لأي Application عشان يعلّي صلاحياته.

**Detection:** **Sysmon Event ID 1**.

### 1.7 Abusing Windows Privileges

اليوزر ممكن يكون عنده **Privileges** معينة (مش بالضرورة Admin) تتستغل. زي:

| الـ Privilege | الاستغلال |
|---|---|
| `SeImpersonatePrivilege` | أتاكات الـ **Potato** (زي PrintSpoofer, JuicyPotato) للوصول لـ SYSTEM |
| `SeDebugPrivilege` | قراءة ذاكرة أي Process زي **lsass** |
| `SeBackupPrivilege` | قراءة أي ملف حتى اللي مش مسموح بيه (زي SAM) |

**Detection:** Event ID **4672** (اتحددت Special Privileges لـ Logon) و **4673 / 4674**.

---

## 🐧 Linux Privilege Escalation

| التكنيك | الشرح |
|---|---|
| **SUID Binaries** | ملفات بتتنفذ بصلاحيات صاحبها (غالباً root) وممكن تتستغل |
| **Sudo Misconfiguration** | يوزر عنده `sudo` على أمر خطير (بيتشاف بـ `sudo -l`) |
| **Cron Jobs** | Job بتشتغل بـ root وملفها أو سكريبتها الأتاكر يقدر يعدل فيه |
| **Kernel Exploits** | استغلال ثغرة في الـ Kernel (زي Dirty COW) |
| **Weak Permissions** | ملفات حساسة (زي `/etc/shadow`) صلاحياتها ضعيفة. ولو `/etc/passwd` نفسه قابل للكتابة دي برضه privesc، لأن أي حد يقدر يضيف يوزر جديد بـ UID 0 |

**Detection:** تفعيل **auditd**، ومراقبة `/var/log/auth.log` وأوامر زي `sudo` و `find / -perm -4000`.

---

## 🔑 2) Credentials Theft & Cracking

الهاكر بيحاول يسحب الـ **Username Credentials**.

### 2.1 Windows Authentication Weaknesses

**NTLM:** الـ Authentication Protocol اللي بيتستخدم بين الـ Clients والسيرفر.

| | الشرح |
|---|---|
| **Workgroup** | كل جهاز هو الأدمن بتاع نفسه. مفيش سيرفر مسؤول عننا |
| **Domain** (زي **Active Directory**) | فيه سيرفر (**Domain Controller**) مركزي كل اليوزرز بيعملوا منه Authentication ويخدوا صلاحيات حسب كل واحد |

#### 🔁 NTLM بيشتغل إزاي؟ (3 خطوات)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: 1. Username (Plaintext)
    S->>C: 2. Challenge (رقم عشوائي)
    C->>S: 3. Challenge مشفر بـ Hash الباسورد
    Note over C,S: السيرفر يتأكد إن الرد صح
```

#### 🔐 الـ Password Hash بيتعمل إزاي؟

فيه نوعين:

**1. LM Hash (قديم وضعيف جداً):**

1. الباسورد بيتحول لـ **Upper Case**
2. بيتضاف **Null Bytes** لحد ما يوصل 14 Byte
3. بيتقسم **7 + 7 Bytes**
4. كل نص بيتعمله Encrypt بـ **Fixed String**، فكل نص يطلع 8 Bytes
5. الاتنين بيتجمعوا فيطلع **16 Byte**

> ⚠️ ضعيف لأن الباسورد بيتحول لحروف كبيرة وبيتقسم لنصين، فالكراك بيبقى سهل جداً.

**2. NTLM Hash (الحديث):** الباسورد بيتحول لـ **MD4 Hash**.

**الـ Hashes متخزنة فين؟**

| المكان | ليه |
|---|---|
| **SAM** | للحسابات المحلية |
| **NTDS.dit** | لحسابات الـ Domain (على الـ Domain Controller) |
| **LSASS Memory** | في الذاكرة وقت ما اليوزر يكون Logged in |

#### 🎯 هدف الأتاكر

يجيب الـ **Password Hash** من عملية الـ Authentication. هيجيبه من الـ **Challenge Response** (الـ Net-NTLM) لأن فيها الـ Hash.

**هيعملها إزاي؟** بإنه **ينتحل شخصية السيرفر** (باستخدام **Responder** مثلاً)، فالـ Client يبعتله الـ Response، وبعدين يعمله **Offline Cracking** أو **Relay**.

### 2.2 SMB Relay

الأتاك ده عشان يتم لازم الأتاكر يكون عامل **MITM**:

1. أول خطوة: يكون عمل **MITM** وشايف الترافيك
2. يستنى لحد ما يشوف **Client بيحاول يعمل Authentication**
3. الهاكر **يمرر (Relay)** الـ Authentication ده لسيرفر تاني ويدخل بيه

```mermaid
flowchart LR
    C["Client"] -->|"Authentication"| A["Attacker (MITM)"]
    A -->|"Relay"| S["Target Server"]
```

**Detection:** **Sysmon Event ID 3** (Network Connection) على **Port 445**، ومراقبة Logon Type 3.

**الحماية:** تفعيل **SMB Signing**.

### 2.3 Pass The Hash

تكنيك هدفه إني أجيب الـ **Hash** وأعمل بيه Login **من غير ما أعمله Crack** (أفك الباسورد الأصلي).

**أدوات:** Mimikatz, PsExec, CrackMapExec.

**Detection:** أدور على Service اسمها **PSEXESVC.exe**، وكمان Event **7045** (اتثبتت Service جديدة) و **4624** (Logon Type 3 بـ NTLM).

### 2.4 Pass The Ticket

الهاكر بيستخدمها لو البيئة بتستخدم **Kerberos** مش NTLM. بيسرق **Ticket** (TGT أو TGS) من الذاكرة (Mimikatz) وبيستخدمه ينتحل صاحبه.

**Detection:** Event **4768 / 4769** غريبة (مدة الـ Ticket، أو Ticket من IP غير معتاد).

### 2.5 Overpass The Hash

بستخدم **NTLM Hash** عشان أطلب **Kerberos TGT** (يعني بحوّل الـ Hash لـ Ticket).

**Detection:** Event **4768** من جهاز مش معتاد، مع استخدام NTLM Hash.

---

## 👥 3) Remote User Enumeration

الهاكر بيحاول يعرف **مين اليوزرز** على الأجهزة، بأوامر زي:

```cmd
net user
net group
net localgroup administrators
net view
```

**Detection:** أدور في الـ SIEM على **Keyword = `net`** في الـ Command Line (Sysmon Event ID 1)، وأشوف مين اللي بيشغل الأمر ده.

---

## 🧭 4) Lateral Movement

الهاكر بيتحرك من جهاز مخترق لأجهزة تانية في الشبكة عشان يوصل للهدف.

| التكنيك | الأداة / الطريقة |
|---|---|
| **PsExec** | تنفيذ أوامر عن بعد عبر SMB |
| **WMI / WinRM** | تنفيذ أوامر عن بعد |
| **RDP** | Remote Desktop |
| **SMB Admin Shares** | الوصول لـ `C$` و `ADMIN$` |

**Detection:**

| Event | الدلالة |
|---|---|
| **4624** (Type 3 أو 10) | Logon عن بعد |
| **4648** | Logon بـ Credentials صريحة |
| **7045** | Service جديدة اتثبتت |
| **5140** | الوصول لـ Network Share |

---

## 📌 5) Persistence

الهاكر بينزل **Backdoor** عشان يفضل متصل بالجهاز حتى بعد Reboot أو لو اتكشف.

| الطريقة | Detection |
|---|---|
| **Registry Run Keys** | Sysmon Event 13 |
| **Scheduled Tasks** | Event **4698** |
| **New Services** | Event **7045** |
| **New User Accounts** | Event **4720** |

---

# 📘 Section 04: SOC Operations & Analytics

## 4.1 SIEM Fundamentals & Open Source Solutions

### يعني إيه SIEM؟

1. **SIEM** اختصار لـ **Security Information and Event Management**
2. نقطة **مركزية** بتجمع فيها **كل الـ Logs** من كل الأجهزة في الشبكة
3. بيعرف يعمل **Analyze** للـ Current Events + Log Data + **Event Correlations** (ترابط الأحداث ببعض) لوحده
4. تقدر تشبهه بقاعدة بيانات أو محرك بحث: بياخد مني **Query** ويديني **Output**

```mermaid
flowchart LR
    A["Firewall"] --> S["SIEM"]
    B["Servers"] --> S
    C["Routers"] --> S
    D["IDS / IPS"] --> S
    E["Applications"] --> S
    S --> F["Alerts & Dashboards & Reports"]
```

### 🎁 Benefits

| الميزة | الشرح |
|---|---|
| **Extended Visibility** | رؤية أحسن للشبكة |
| **Efficient Incident Handling** | بيساعد أحدد الحوادث وأتعامل معاها أحسن |
| **Reducing Impact of Breaches** | أحدد مصدر الـ Breach أسرع |
| **Better Reporting** | Reports مفصلة |
| **IT Compliance** | بيخليني أراقب إن الدنيا مظبوطة. مثلاً: هل الفايروول بيوقف الأتاكات؟ هل ممنوع حد يفتح مواقع معينة؟ |

### أشهر الـ SIEM Solutions

`ArcSight` | `QRadar` | `Splunk` | `ELK Stack` (Open Source) | `Microsoft Sentinel`

---

## 4.2 SIEM Components, Architecture & Capabilities

الـ SIEM Software بنشتريه من الشركات، وعشان يشتغل محتاج **مصادر (Sources)**:

- **Host Systems / Web Servers**
- **Routers**
- **Security Devices:** IPS, IDS, Firewall
- **Applications**

| المصدر | الشرح |
|---|---|
| **Windows Events** | أحداث الأجهزة: مين عمل Login، إيه الـ Application اللي اتثبت |
| **Sysmon Logs** | بتخليني أراقب الـ Processes بتاعة ويندوز |

### 🟧 Splunk

**SIEM Solution** بيجمع ويحلل الداتا ويطلعها بصيغة موحدة. وممكن نستخدمه كـ **Log Management** (مكان تتجمع فيه الـ Logs ونعمل Search جواها).

#### Splunk Architecture (3 أجزاء)

```mermaid
flowchart LR
    F["Forwarder: Agent على كل Host"] --> I["Indexer: Store & Processing"] --> S["Search Head: Splunk UI"]
```

| الجزء | الشرح |
|---|---|
| **Forwarder** | **Agent** موجود على كل Host بيجمع الداتا ويبعتها للـ Indexer |
| **Indexer** | المسؤول عن **تخزين ومعالجة** الداتا |
| **Search Head** | الـ **GUI** اللي أنا شايفها وبعمل منها Search |

> 🧩 Splunk بيجي معاه **Add-ons / Apps**.

#### Splunk Users & Roles

| الـ Role | الصلاحيات |
|---|---|
| **Admin** | أعلى صلاحيات، يعمل ويعدل كل حاجة |
| **Power** | أقل شوية من الأدمن |
| **User** | أقل صلاحيات: يغير إعداداته بس، مالوش دعوة بيوزر تاني |

**Data Field:** تقدر تعتبره فلتر. مثلاً `dest_ip` أو `EventCode` كل واحد منهم يعتبر **Field**.

#### Search Modes

| Mode | الشرح |
|---|---|
| **Fast** | الأسرع، أقل تفاصيل |
| **Smart** | الافتراضي، بيتأقلم حسب نوع الـ Search |
| **Verbose** | بيجيب كل الـ Events وكل الـ Fields (أبطأ) |

#### 🔎 مثال Search بسيط

```
index=main EventCode=4625
| stats count by Account_Name, Source_Network_Address
```

---

## 4.3 Logging

الويندوز بيسجل **Events** طول الوقت: Success Login و Failed Login و Install New Software. كل Event ليه رقم هو الـ **Event ID**.

> 💡 لما أشوف ID معين في الـ SIEM أعرف على طول إن ده مثلاً واحد بيعمل **Brute Force** 🙂

- مكان الـ Logs: `C:\Windows\System32\winevt\Logs` (ملفات `.evtx`)
- الـ GUI للسجلات دي اسمه **Event Viewer**
- كـ SOC ببص على: **Security** و **System** و **Application** Events

### 🔢 أهم الـ Event IDs

#### 1.1 Account Management Events

الهاكر لما يدخل هيحاول يعلّي صلاحياته، يحذف يوزرز، يعدل يوزرز.

| Event ID | المعنى |
|---|---|
| **4720** | اتعمل User Account جديد |
| **4722** | اتفعل User Account |
| **4723** | محاولة تغيير باسورد |
| **4724** | محاولة Reset لباسورد |
| **4725** | اتعطل User Account |
| **4726** | اتحذف User Account |
| **4727** | اتعمل Global Security Group |
| **4728** | اتضاف عضو لـ Global Security Group |
| **4729** | اتشال عضو من Global Security Group |
| **4730** | اتحذف Global Security Group |
| **4731** | اتعمل Local Security Group |
| **4734** | اتحذف Local Security Group |

#### 1.2 Account Logon Events

> 👀 ركز على **Failed**.

| Event ID | المعنى |
|---|---|
| **4624** | Logon ناجح |
| **4625** | Logon فاشل |
| **4634** | Logoff |
| **4647** | User بدأ Logoff بنفسه |
| **4648** | Logon بـ Credentials صريحة |
| **4672** | Logon بصلاحيات خاصة (Admin) |
| **4768** | طلب Kerberos TGT |
| **4769** | طلب Kerberos Service Ticket |
| **4771** | فشل Kerberos Pre-Authentication |
| **4776** | التحقق من Credentials بـ NTLM |
| **4778** | الجلسة اتوصلت تاني (Reconnected) |
| **4779** | الجلسة اتفصلت (Disconnected) |

> 📝 **4768** = طلب Kerberos TGT، و**4769** = طلب Service Ticket. خلّي بالك من الفرق بينهم.

#### 1.3 Network Sharing Events

| Event ID | المعنى |
|---|---|
| **5140** | حد دخل على Network Share |
| **5142** | اتضاف Network Share |
| **5143** | اتعدل Network Share |
| **5144** | اتحذف Network Share |

> 📝 ترتيب أحداث الـ Network Share: **5142** إضافة، **5143** تعديل، **5144** حذف.

#### 1.4 Scheduled Task Logging (Task Scheduler Log)

| Event ID | المعنى |
|---|---|
| **106** | اتسجلت Task جديدة |
| **140** | اتعدلت Task |
| **141** | اتحذفت Task |
| **200** | اتنفذ Action بتاع Task |

#### 1.5 Audit & Log Tampering

| Event ID | المعنى |
|---|---|
| **4719** | اتغيرت الـ Audit Policy |
| **1102** | الـ Audit Log **اتمسح** 🚩 |

---

## 4.4 SMTP & DNS & HTTP Analytics

### 📧 SMTP Analytics

**SMTP** بروتوكول إرسال واستلام الإيميلات.

**مصادر الـ SMTP Logs:** `Microsoft Exchange` | `Postfix` | `Sendmail`

> ⚠️ لما أعمل SMTP Query ماجيبش من أكتر من Source في نفس الـ Search.

**أهم الـ Fields في الـ Search:** `From` | `To` | `Subject` | `Size` | `User Agent`

**💡 Search Tip:** أعمل Search بـ **Regex** لكل **الدومينز المشابهة** لدومين الشركة (Typosquatting). مثلاً `company.com` و `cornpany.com`.

**Malicious Attachment:** أبص على الـ Attachments اللي جاية في الإيميل.

### 🔎 DNS Analytics

- ركز على الأجهزة اللي **بتروح للـ Sinkhole**
- مين **الدومينز الجديدة** اللي الناس بدأت تروحلها؟
- الدومينز اللي **أول مرة** تظهر عندك
- مين أكتر **Client** بعت DNS Queries
- **Visualization:** أشوف حجم ترافيك الـ DNS كرسم بياني

> 🕳️ **DNS Sinkhole:** تقنية بتحول الدومينز الخبيثة لـ IP تحت سيطرتي، فالجهاز المصاب مايوصلش للأتاكر، وأعرف مين الأجهزة المصابة.

### 🌍 HTTP Analytics

اللي أركز عليه:

1. **الـ Method:** `GET` و `POST` (و `PUT` المشبوهة)
2. **Status Codes** المهمة: `400` و `401` و `403` و `404` و `500`
3. **User Agent:** ممكن يكون أداة (sqlmap, nikto)
4. **الـ URL الطويلة:** ممكن تكون أتاك زي SQLi

---

## 4.5 Creating a Baseline & Detecting

ببساطة: أعرف الـ **Normal** عشان أعرف الـ **Abnormal**.

---

### 🏁 THE END
