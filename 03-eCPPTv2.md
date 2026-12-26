# 🛡️ eCPPT: Penetration Testing Professional


# 📚 الفهرس

- **Section 01:** Penetration Testing System Security (Architecture Fundamentals)
- **Section 02:** Buffer Overflow & Exploit Development
- **Section 03:** Metasploit Framework
- **Section 04:** Penetration Testing Linux Exploitation
- **Section 05:** Penetration Testing Web App Security

---

# 🔹 Section 01: Penetration Testing System Security

## Module 01: Architecture Fundamentals

### 🧠 CPU (Central Processing Unit)
البروسيسور بتاع الجهاز، وهو المسؤول عن **تنفيذ أي برنامج أو أمر**. لكن الـ CPU **مش بيفهم اللغة البشرية**، فبيحوّلها لحاجة اسمها **Machine Code**.

```mermaid
flowchart LR
    HC["Human Code<br/>(C, Python, etc.)"] -->|Compiler| ASM["Assembly<br/>Human-Readable Instructions"]
    ASM -->|Assembler| MC["Machine Code<br/>Hexadecimal / Binary"]
    MC -->|ينفذه| CPU["🧠 CPU"]
```

| المصطلح | الشرح |
| --- | --- |
| **Machine Code** | مجموعة الأوامر اللي الـ CPU بيفهمها مباشرة، وشكلها **Hexadecimal** |
| **Assembly** | التمثيل اللي بيوصف الـ Machine Code بشكل **قريب من البشر (Human-Readable)** وأسهل في القراءة |
| **Register** | مساحة تخزين **صغيرة وسريعة جداً** جوه الـ CPU نفسه، بيخزن فيها الـ Instructions والقيم المؤقتة وهو شغال |

> ⚠️ **ملحوظة:** كل CPU مختلف عن التاني، لأن كل واحد بيحوّل لـ **Machine Language** خاصة بيه (Instruction Set Architecture) زي `x86` و `x64` و `ARM`.

### أنواع الـ Registers

عشان نفهم الـ Buffer Overflow والـ Reverse Engineering بعدين، لازم نعرف أهم الـ Registers في معمارية **x86**:

| Register | الاستخدام |
| --- | --- |
| **EIP** (Instruction Pointer) | بيشاور على **الأمر اللي جاي نفذه** — أهم Register في الاستغلال (Exploitation) |
| **ESP** (Stack Pointer) | بيشاور على **أعلى نقطة في الـ Stack** |
| **EBP** (Base Pointer) | بيشاور على **قاعدة الـ Stack Frame** الحالية |
| **EAX / EBX / ECX / EDX** | Registers عامة لتخزين القيم المؤقتة والعمليات الحسابية |

> **على معمارية x64** نفس الأسماء بس بحرف `R` بدل `E` (زي `RIP`, `RSP`, `RBP`, `RAX`).

### الذاكرة: Stack vs Heap

```mermaid
flowchart TD
    subgraph MEM["Process Memory Layout"]
        direction TB
        S["Stack<br/>بينزل لتحت ⬇️<br/>المتغيرات المحلية + Return Addresses"]
        H["Heap<br/>بيطلع لفوق ⬆️<br/>الذاكرة المحجوزة ديناميكياً (malloc)"]
        D["Data Segment<br/>المتغيرات العامة (Global)"]
        T["Text/Code Segment<br/>كود البرنامج نفسه"]
    end
```

| المنطقة | الوصف |
| --- | --- |
| **Stack** | بتتخزن فيها المتغيرات المحلية، وعنوان الرجوع (**Return Address**) بعد ما الـ Function تخلص. بتشتغل بنظام **LIFO** (Last In First Out) |
| **Heap** | ذاكرة بتتحجز وقت التشغيل (Dynamic Memory) زي `malloc` |

> 💡 **ليه ده مهم؟** لأن **Buffer Overflow** بيحصل لما أكتب بيانات أكتر من المساحة المحجوزة في الـ Stack، فبكده أقدر أكتب فوق الـ **Return Address** وأتحكم في الـ **EIP** وأوجّه البرنامج ينفذ الكود بتاعي.

### Endianness
طريقة ترتيب الـ Bytes في الذاكرة:

| النوع | الترتيب |
| --- | --- |
| **Little Endian** (x86/x64) | الـ Byte الأقل قيمة أولاً |
| **Big Endian** | الـ Byte الأكبر قيمة أولاً |

---

# 🔹 Section 02: Buffer Overflow & Exploit Development

> القسم ده **أساسي جداً في eCPPT**. ده ملخص سريع للمبادئ الأساسية (التفاصيل الكاملة محتاجة Lab عملي).

## ما هو Buffer Overflow؟

ثغرة بتحصل لما برنامج يكتب بيانات في **Buffer (مساحة تخزين محجوزة)** أكبر من حجمها الأصلي، فالبيانات الزيادة **تفيض (Overflow)** على المناطق المجاورة في الذاكرة.

```mermaid
flowchart LR
    B["Buffer<br/>مساحة محجوزة (مثلاً 100 byte)"] --> O["Overflow<br/>بندخل 500 byte"]
    O --> RA["هنكتب فوق Return Address"]
    RA --> EIP["نتحكم في EIP"]
    EIP --> EXEC["ننفذ كود تحكمنا فيه (Shellcode)"]
```

## مراحل استغلال Buffer Overflow (منهجية عامة)

1. **Fuzzing:** أبعت كمية كبيرة من البيانات للبرنامج عشان أخليه **يقع (Crash)**.
2. **Finding the Offset:** أحدد بالظبط بعد كام byte بتكتب على الـ **EIP** (باستخدام أدوات زي `pattern_create` / `pattern_offset`).
3. **Overwriting EIP:** أتأكد إني أقدر أتحكم في الـ EIP بالكامل.
4. **Finding Bad Characters:** أحدد الـ Characters اللي ممكن **تبوظ الـ Payload** (زي `\x00`).
5. **Finding the Right Module (JMP ESP):** أدوّر على تعليمة `JMP ESP` في مكتبة ماعندهاش حماية (ASLR/DEP) عشان أوجّه التنفيذ للـ Shellcode.
6. **Generating Shellcode:** باستخدام أداة زي `msfvenom`.
7. **Getting Root/Shell:** أنفذ الـ Shellcode وأحصل على Shell على الجهاز الضحية.

> ⚠️ **Protections ضد الأتاك ده:** `ASLR` (Address Space Layout Randomization), `DEP` (Data Execution Prevention), `Stack Canaries`.

---

# 🔹 Section 03: Metasploit Framework

> ده كمان قسم أساسي في eCPPT.

**Metasploit Framework (MSF):** أداة **Open Source** بتسهّل عملية الـ **Exploitation**، فيها قاعدة بيانات ضخمة من الـ **Exploits** و **Payloads** الجاهزة.

### المكونات الأساسية

| المكون | الوظيفة |
| --- | --- |
| **Exploit** | الكود اللي بيستغل الثغرة |
| **Payload** | الكود اللي هيتنفذ بعد نجاح الاستغلال (زي Reverse Shell) |
| **Auxiliary** | أدوات مساعدة (Scanning, Fuzzing) من غير ما تدي Shell |
| **Encoder** | بيعمل Encode للـ Payload عشان يتهرب من الـ Antivirus |
| **NOP** | تعليمات "مافيش حاجة" بتستخدم في الـ Buffer Overflow عشان تظبط المحاذاة |

### Payload Types

```mermaid
flowchart LR
    P["Payload Types"]
    B["Bind Shell<br/>الضحية بتفتح بورت وتستنى<br/>الأتاكر يتصل بيها"]
    R["Reverse Shell<br/>الضحية هي اللي بتتصل<br/>بجهاز الأتاكر"]
    P --> B
    P --> R
```

> 💡 **Reverse Shell أفضل غالباً** لأنها بتتخطى الفايروول (الفايروول عادةً بيسمح بالـ Outbound أكتر من الـ Inbound).

### أهم الأوامر

```bash
msfconsole
search <exploit_name>
use <exploit_path>
set RHOSTS <target_ip>
set PAYLOAD <payload_path>
show options
exploit
```

**Meterpreter:** Payload متقدم بيدّيني بيئة تحكم كاملة بعد الاختراق (ملفات، صلاحيات، Pivoting، إلخ).

---

# 🔹 Section 04: Penetration Testing Linux Exploitation

## Module 01: Information Gathering

**Information Gathering:** جمع معلومات عن التارجت، وهنا التركيز على **أجهزة Linux**.

**Remote Enumeration:** البروسيس اللي بنجمع فيها معلومات عن التارجت **عن طريق النتورك**.

### 🔍 أول تكنيك: أعرف هل التارجت Linux ولا لأ (Fingerprinting)

```bash
nmap -O --osscan-guess <Target>
```

### 🔍 تاني تكنيك: تحديد نوع النظام بناءً على الـ Services الشغالة

```bash
nmap -v -sS -sU -sV -n <IP>
```

> ✏️ **تصحيح:** `-sS` هي SYN Scan (TCP) و `-sU` هي UDP Scan و `-sV` بتجيب Version الخدمات، و`-n` بتمنع الـ DNS Resolution عشان السرعة.

---

### 📁 NFS (Network File System) — Port 2049

**NFS:** بروتوكول **File Sharing** موجود في Linux، مسؤول عن مشاركة الملفات بين الأجهزة.

> ⚠️ **NFS محتاج Service تانية تشتغل معاه عشان يعمل، وهي RPC.**

**RPC — Port 111:** Service موجودة في Linux بتستلم **الاتصالات الـ Remote**، وهي اللي بتوريني الملفات المعمول لها Share والـ NFS بيدّيني Access عليها.

```mermaid
flowchart LR
    C["Client"] -->|1 يسأل RPC: فين الـ NFS Service؟| RPC["RPC — Port 111"]
    RPC -->|2 يرد بعنوان NFS| C
    C -->|3 يطلب الملفات| NFS["NFS — Port 2049"]
    NFS -->|4 يدي Access للملفات Shared| C
```

> 💡 الملفات اللي بتتعمل لها Share في Linux اسمها **Exports**.

**مسار إعدادات الـ Exports:** تحديد مين من حقه ياخد الملفات المشتركة.

```
/etc/exports
```

> ✏️ **تصحيح بسيط:** المسار ملف مش فولدر، فمفيش `/` في الآخر.

### Enumerating NFS

```bash
nmap --script nfs-ls <ip>
```

بعد كده أقدر أعمل **Mount** للملفات المشتركة:

```bash
mount -t nfs <target_ip>:/shared_folder /mnt/nfs
```

---

### 🪟 Samba — Ports 137, 138, 139, 445

**Samba:** بيعادل بروتوكول **SMB**، وبيعمل **File Sharing لأجهزة ويندوز**، وبيقابل خدمة **NetBIOS** على ويندوز، لكنه شغال على Linux.

**هنا محتاج أعرف:**
- ايه الملفات المعمول لها Share؟
- مين اليوزرز اللي من حقهم ياخدوا الـ Share؟
- هل الـ Guest Access مسموح؟

### Enumerating Samba

```bash
nmap --script smb-enum-shares <ip>
smbclient -L <target>
smbmap -H <target>
enum4linux <target>
```


---

## Module 02: Exploitation

مرحلة الاختراق الفعلية لأجهزة Linux.

### 1️⃣ Password Spray Attack
تكنيك باستخدم فيه **باسورد واحد (أو كذا باسورد شائع) على يوزرز مختلفين** (Different Users)، باستخدام اليوزرز اللي جبتهم من مرحلة الـ Enumeration.

> 💡 **ليه أفضل من Brute Force عادي؟** لأنه بيتفادى **Account Lockout** (بدل ما أجرب 1000 باسورد على يوزر واحد، بجرب باسورد واحد على 1000 يوزر).

### 2️⃣ Samba Exploitation

**ازاي أخترق Linux عن طريق Samba؟**

- **Identify Samba Version** وأدوّر على **Exploit** للإصدار ده (خصوصاً الإصدارات **أقدم من 4.6.4**).
- **Samba Symlink Directory Traversal:** ثغرة بتستغل الملفات المعمول لها Share، بس **بشرط إن يكون عندي صلاحية Write** على الـ Share.

```mermaid
flowchart LR
    A["1 أعمل Enumerate لـ Samba Shares"] --> B["2 أتأكد عندي صلاحية Write"]
    B --> C["3 أعمل Symlink من جوه الـ Share<br/>لـ / (الروت)"]
    C --> D["4 أقدر أدخل وأقرا/أعدّل<br/>أي ملف على السيستم"]
```

---

# 🔹 Section 05: Penetration Testing Web App Security

## Module 01: HTTP

**Web Application:** برنامج شغال على الـ **Web Server**، أقدر أوصله من خلال **Web Browser**. بيتميز إنه **Dynamic** وفيه **Functions كتير**.

**Web Site:** المحتوى فيه **ثابت** مش بيتغير.

### HTTP Protocol

بروتوكول التصفح، شغال بطريقة **Client/Server**، بينقل الـ Web Pages بين الاتنين، ودايماً **اللي بيبدأ الاتصال هو الـ Client**.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: HTTP Request
    S->>C: HTTP Response
```

> 📌 HTTP بيعتمد في نقله على بروتوكول **TCP**، وهو **Stateless Protocol** يعني مش بيفتكر مين اللي كلّمه قبل كده.

### HTTP Request

```
GET / HTTP/1.1
```

| Header | المعنى |
| --- | --- |
| **Host** | الموقع |
| **User-Agent** | المتصفح اللي اليوزر جاي منه |
| **Accept** | الـ Format اللي هنتكلم بيه (غالباً HTML) |
| **Accept-Language** | اللغة اللي هنتكلم بيها (EN/AR) |
| **Accept-Encoding** | الترميز (Compression) المتفق عليه بين الـ Browser والـ Server |
| **Connection** | زي `Keep-Alive` |

### HTTP Response

```
HTTP/1.1 200 OK
```

| Header | المعنى |
| --- | --- |
| **Date** | التاريخ والوقت اللي تم فيه الرد من السيرفر |
| **Cache-Control** | بتعرّف الـ Browser هل السيرفر هيعمل Caching ولا لأ |
| **Content-Type** | الـ Format اللي هنتكلم بيه |
| **Content-Encoding** | الترميز اللي هنتكلم بيه |
| **Server** | نوع السيرفر |
| **Content-Length** | حجم الرد بالـ Bytes |

> ✏️ **تصحيح:** `Data` المقصود بيها **Date**، و`Content-Lenth` الصح **Content-Length**.

### HTTP Verbs (Methods)

```mermaid
flowchart LR
    G["GET<br/>قراءة داتا"]
    P["POST<br/>إرسال داتا"]
    D["DELETE<br/>مسح داتا"]
    PU["PUT<br/>رفع داتا"]
    O["OPTIONS<br/>إيه الـ Methods المتاحة"]
    H["HEAD<br/>زي GET بس Headers بس"]
```

| Verb | الاستخدام |
| --- | --- |
| **GET** | For Reading Data |
| **POST** | To Sending Data |
| **DELETE** | For Remove Data |
| **PUT** | Used for Upload Data |
| **OPTIONS** | What Methods can I use |
| **HEAD** | Similar to GET but only Headers |

---

## Module 02: HTTP Cookies

**Cookies:** التكنيك اللي بنخلّي بيه الـ HTTP يبقى **Stateful** (يفتكرني)، وهي عبارة عن معلومات بتتخزن في **Cookie Jar** في الـ Browser.

### Cookie Format

```
Set-Cookie: id=value; Expires=<date>; Path=/example/path; Domain=example.com
```

| الجزء | الشرح |
| --- | --- |
| **Cookie Content** | `id=value` |
| **Expiration Date** | تاريخ انتهاء الكوكي |
| **Path** | المسار اللي الكوكي شغالة فيه |
| **Domain** | الدومين اللي الكوكي تابعة له |

> ✏️ **ملحوظة:** الصيغة الصح للـ Domain هي `Domain=example.com`. ولو شفت دومين تاني زي `evil.com`، فهو مثال توضيحي لخطر سرقة الكوكيز أو التلاعب فيها، مش جزء من الـ Format.

---

## Module 03: Same Origin Policy (SOP)

**SOP:** خاصية (Feature) موجودة في المتصفحات عشان **تحمي الموقع من السرقة**. بتمنع المواقع المختلفة إنها **تتواصل مع بعض**، إلا لو 3 شروط اتحققوا (يبقوا متطابقين):

```mermaid
flowchart TD
    SOP["Same Origin Policy"]
    P1["Protocol<br/>مثال: https"]
    P2["Port<br/>مثال: 443"]
    P3["Hostname<br/>مثال: example.com"]
    SOP --> P1
    SOP --> P2
    SOP --> P3
    P1 & P2 & P3 --> R["لو الثلاثة متطابقين = Same Origin<br/>لو واحد مختلف = Cross Origin ❌"]
```

> 💡 **مثال:** `http://example.com` و `https://example.com` **مختلفين** (Protocol مختلف) حتى لو نفس الاسم.

---

## Module 04: Web Application Attacks

### 🔎 Web Server Fingerprinting

أول حاجة محتاج أتعرّف على **الويب سيرفر** اللي عليه الويب أبليكيشن، ومحتاج أعرف **الـ Services الشغالة** والأبليكيشن اللي مخليه ويب سيرفر.

**ليه مهم؟** لأن لما أتعرّف على الـ Services الشغالة، ممكن يكون إصدارها **قديم** وليه **Exploit** معروف، وعن طريقه أقدر أخترق الويب أبليكيشن.

### Tools

| الأداة | بتعمل إيه |
| --- | --- |
| **Netcat** | أتصل يدوي بالبورت وأشوف الـ Banner |
| **nmap** | Scanning + Service Version Detection |
| **OpenSSL** | فحص شهادات SSL/TLS |
| **httprint** | Web Server Fingerprinting |

### ⚔️ Attacking HTTP Verbs

**`DELETE` و `PUT` من أخطر الـ Methods**، لأنهم ممكن يسمحوا لي بـ:
- رفع ملفات (زي **Web Shell**) باستخدام `PUT`.
- مسح ملفات أو Resources باستخدام `DELETE`.

### 📂 Directory and Files Enumeration

تكنيك بحاول فيه أوصل لـ **Files & Hidden Resources** مش ظاهرة في الموقع العادي.

**Tools:** `ffuf` & `dirb`

```bash
ffuf -u http://target.com/FUZZ -w wordlist.txt
dirb http://target.com
```

---

# ✅ The End
