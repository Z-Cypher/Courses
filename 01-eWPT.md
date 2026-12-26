# 🛡️ eWPT: Web Application Penetration Testing

> بسم الله الرحمن الرحيم

---

# 📚 الفهرس

- **Section 02:** مقدمة في Web App Security
- **Section 03:** Information Gathering
- **Section 04:** Web Proxies
- **Section 05:** XSS
- **Section 06:** SQL Injection
- **Section 07:** Common Attacks
- **Section 08:** File & Resource Attacks
- **Section 09:** Web Services
- **Section 10:** CMS Pentesting
- **Section 11:** Encoding & Filtering & Evasion

---

# 📘 Section 02: مقدمة في Web App Security Testing

## 2.1 مقدمة

### الفرق بين المصطلحات الأساسية

| المصطلح | يعني إيه |
| --- | --- |
| **Web Application** | برنامج شغال على ويب سيرفر. بيتميز إنه Interactive و Dynamic، وكمان Cross-Platform يعني تشغله من أي OS وفي أي وقت |
| **Web Server** | السيرفر اللي عليه الـ Application اللي بتتصفحها |
| **Web Site** | موقع Static، بيعرض شوية معلومات وبس من غير تفاعل |

### الويب أب بيشتغل إزاي؟

بيشتغل بنظام **Client / Server**:

```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Web Server
    C->>S: 1 HTTP Request
    S->>S: 2 Processing (Business Logic + DB)
    S->>C: 3 HTTP Response
```

1. الـ Client بيبعت **Request** للويب سيرفر
2. الويب سيرفر (اللي عليه الويب أب) بيرد عليه بـ **Response**

---

### 🔐 Web App Security يعني إيه؟

هو إزاي أحمي الويب أب من التهديدات المختلفة وأحقق الـ **CIA**:

```mermaid
flowchart LR
    CIA["🔐 CIA Triad"]
    C["Confidentiality<br/>السرية"]
    I["Integrity<br/>سلامة الداتا"]
    A["Availability<br/>استمرارية الخدمة"]
    CIA --> C
    CIA --> I
    CIA --> A
```

وكمان أمنع الـ Unauthorized Access، وأمنع تسريب الداتا (Data Breach)، وأمنع الخسارة المالية.

### المصطلحات اللي لازم تفرق بينها

| المصطلح | المعنى |
| --- | --- |
| **Threat** | التهديد اللي ممكن يجي من الأتاكر، نجح ولا لأ. زي DoS Attacks |
| **Vulnerability** | ثغرة (نقطة ضعف) في أي حاجة |
| **Attack** | الاستغلال الفعلي للثغرة |
| **Risk** | الضرر الناتج لما التهديد ينجح |
| **Severity** | خطورة الثغرة نفسها |
| **Impact** | أقصى ضرر ممكن أوصله لو استغلت الثغرة |

> **علشان الصورة توضح:** فيه Vulnerability (ثغرة) + فيه Threat (حد عايز يستغلها) = ممكن يحصل Attack، واللي بينتج عنه هو الـ Risk بحجم يتحدد على أساس الـ Severity والـ Impact.
> 

```mermaid
flowchart LR
    V["Vulnerability<br/>ثغرة موجودة"] --> AT["Attack<br/>الاستغلال الفعلي"]
    T["Threat<br/>حد عايز يستغلها"] --> AT
    AT --> IM["Impact<br/>أقصى ضرر"]
    IM --> R["Risk<br/>الضرر المحتمل<br/>حسب الـ Severity والـ Impact"]
```

---

### ✅ Web App Security Practices

دي الحاجات اللي بطبقها على الويب أب عشان أأمنه:

- **Authentication & Authorization**: انت مين؟ وإيه صلاحياتك؟
- **Input Validation**: مبثقش في أي Input جاي من اليوزر
- **Secure Communications**: أستخدم بروتوكولات آمنة (زي HTTPS) عشان الداتا تتشفر وهي مسافرة
- **WAF (Web Application Firewall)**: بيمنع أو بيخفف الأتاكات اللي بتحصل على الويب أب

---

### 🔍 Web App Security Testing

دي المرحلة اللي بقيّم فيها الـ Security عشان أكتشف أي Vulnerabilities. وليها أنواع:

- **Vulnerability Scanning**: بستخدم أدوات تقولي لو فيه ثغرات في الويب أب
- **Penetration Testing**: بعمل محاكاة لهجمات حقيقية (Real-World Attacks)
- **Code Review**: براجع الكود وأدور على Bugs
- **Authentication & Authorization Testing**: بتأكد إنهم شغالين صح
- **Input Validation Testing**: بركز على اللي اليوزر بيدخله وأشوف الفلترة متطبقة صح ولا لأ

### 🎯 Web Application Penetration Testing

ده نوع من أنواع الـ Web App Security Testing، وفيه التركيز كله إني **أستغل (Exploit)** كل الثغرات اللي لقيتها.

---

## 2.2 Web Application Architecture (مكونات الويب أب)

الويب أب بنقسمه لجزئين:

```mermaid
flowchart LR
    subgraph Client["💻 Client (Front-End)"]
        H["HTML"]
        C["CSS"]
        J["JavaScript"]
    end
    subgraph Server["🖥️ Server (Back-End)"]
        WS["Web Server<br/>Apache / IIS"]
        PL["Programming Language<br/>PHP"]
        FW["Framework"]
        DB[("Database<br/>MySQL")]
    end
    Client <-->|HTTP Request / Response| WS
    WS --> PL --> FW --> DB
```

### 💻 Client (Front-End)

- ده اليوزر اللي بيتواصل مع السيرفر وبيبعتله الريكويستس
- الـ Front-End فيه: **HTML & CSS & JavaScript**
- مسؤول عن استقبال الـ Input من اليوزر وعرض الصفحات

### 🖥️ Server (Back-End)

- ده السيرفر اللي عليه الويب أب
- بيعالج الـ **Business Logic**
- بيستقبل ريكويستس اليوزر ويبعت الـ Responses

### المكونات بالتفصيل

| الجزء | التقنيات |
| --- | --- |
| **Client-Side** | HTML, CSS, JS, Cookies |
| **Server-Side** | Web Server (Apache, IIS) + لغة برمجة (PHP) + Framework + Database (MySQL) |

---

## 2.3 HTTP Protocol Fundamentals

**HTTP** بروتوكول شغال في الـ **Application Layer** (في TCP/IP)، وهو المسؤول عن نقل الداتا بين الـ Client والـ Server.

> 📌 HTTP هو **Stateless protocol**: يعني السيرفر مش بيفتكر أي حاجة عن الريكويست اللي فات. كل ريكويست بيتعامل معاه كأنه أول مرة. وعشان كده بنحتاج Sessions و Cookies.
> 

### 📤 HTTP Request (3 مكونات)

```mermaid
flowchart TD
    R["HTTP Request"]
    RL["1️⃣ Request Line<br/>Method + URL + Version"]
    RH["2️⃣ Request Headers<br/>Header: Value"]
    RB["3️⃣ Request Body<br/>Parameter=Value"]
    R --> RL
    R --> RH
    R --> RB
```

#### 1. Request Line

أول سطر في الريكويست، وبيتقسم لـ 3 حاجات:

- **HTTP Method**: زي `GET`, `POST`, `PUT`, `DELETE`
- **URL**: الـ Resource اللي عايز أفتحه من الويب سيرفر
- **HTTP Version**: إصدار البروتوكول اللي هستخدمه

#### 2. Request Headers

معلومات أساسية عن الريكويست، على شكل `Header: Value`

| Header | بيعمل إيه |
| --- | --- |
| **User-Agent** | المتصفح اللي اليوزر جاي منه |
| **Host** | اسم الويب أب اللي عايز أفتحه |
| **Accept** | نوع الداتا اللي بقبلها في الرد |
| **Cookie** | بتشيل الـ Session ID اللي بيعرّف السيرفر إنت مين من غير ما تدخل يوزر وباسورد تاني |

#### 3. Request Body

الداتا اللي ببعتها للسيرفر، وبنستخدمه حسب الـ Method (زي `POST`). غالباً بيكون على شكل `Parameter=Value`.

#### مثال على ريكويست كامل

```
POST /login HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: session=abc123

username=admin&password=1234
```

---

### 📥 HTTP Response

#### 1. Status Line

أول سطر في الرد، فيه: **الـ Protocol Version + الـ Status Code + الوصف**

#### Common HTTP Status Codes

| Code | المعنى |
| --- | --- |
| **200 OK** | الريكويست نجح |
| **302 Found** | الـ Resource موجود في URL تاني (Redirect) |
| **403 Forbidden** | السيرفر فاهم الريكويست بس إنت معندكش صلاحية |
| **404 Not Found** | الـ Resource مش موجود |
| **500 Internal Server Error** | السيرفر معرفش يعالج الريكويست |

> **خريطة سريعة للتذكر:** 2xx = نجح | 3xx = اتحول لمكان تاني | 4xx = غلطة من عندك (Client) | 5xx = غلطة من عند السيرفر.
> 

#### 2. Response Headers

| Header | بيعمل إيه |
| --- | --- |
| **Date** | تاريخ ووقت رد السيرفر |
| **Cache-Control** | بيخلي الموقع أسرع، لأنه بيخزن حاجات أساسية عند الـ Client |
| **Content-Type** | نوع الداتا اللي السيرفر بيبعتها |
| **Content-Encoding** | بيقول إن الداتا مضغوطة (Compressed) بإيه |
| **Content-Length** | حجم الرد بالـ Bytes |

#### 3. Response Body

الداتا اللي طلبتها، وغالباً بتكون **HTML**.

---

# 📘 Section 03: Information Gathering

## 3.1 Web Enumeration & Information Gathering

دي **أول خطوة** في الـ Pentesting. بجمع كل المعلومات الممكنة عن التارجت، وكل ما أجمع معلومات أكتر كل ما الأتاك ينجح أكتر.

وهي نوعين:

```mermaid
flowchart TD
    IG["Information Gathering"]
    P["🕵️ Passive<br/>من غير تواصل مباشر"]
    AC["⚡ Active<br/>تواصل مباشر مع التارجت"]
    IG --> P
    IG --> AC
    P --> P1["Whois, Netcraft,<br/>dnsrecon, Google Dorks..."]
    AC --> A1["nmap, dig, dnsenum,<br/>ffuf, Nikto..."]
```

## 🕵️ 1) Passive

بجمع معلومات عن التارجت **من غير ما أتواصل معاه مباشرة**. زي:

- Domain Names
- WAF Detection
- Identify Subdomains
- Identify Web Technologies

### Tools

| الأداة | بتعمل إيه |
| --- | --- |
| **Whois** | بروتوكول بجيب بيه معلومات عن الـ Registered Domains |
| **Netcraft** | Web App Fingerprint |
| **dnsrecon** | أداة DNS Enumeration |
| **dnsdumpster** | موقع لعمل DNS Recon |
| **robots.txt** | ملف موجود في أي ويب أب بيقول لمحركات البحث الحاجات اللي ماتعملهاش Indexing |
| **sitemap.xml** | ملف فيه شجرة الموقع ومحتوياته |
| **Google Dorks** | Advanced Search عشان أفلتر النتايج |
| **Passive Crawling** | أستخدم Burp Suite عشان أجمع كل الـ URLs |
| **Wappalyzer** | بيعرفني التقنيات المستخدمة في الموقع |
| **wafw00f** | أداة على Linux بتكشف الـ WAF |
| **EyeWitness** | أداة على Linux بتاخد Screenshots للمواقع |
| **Sublist3r / Subfinder / Assetfinder / Findomain** | Subdomain Enumeration |

> ⚠️ ملحوظة: أدوات زي `wafw00f` و `EyeWitness` بتبعت ريكويستس فعلية للتارجت، فناس كتير بتحسبها **Active**. خد بالك.
> 

## ⚡ 2) Active

بجمع معلومات عن التارجت **بشكل لايف**، يعني بتواصل معاه فعلاً. زي:

- Port Scanning & Service Discovery
- DNS Zone Transfer
- Web Server Fingerprinting
- Web App Scanning

### Tools

| الأداة | بتعمل إيه |
| --- | --- |
| **dig** | أداة على Linux لتجربة DNS Zone Transfer |
| **dnsenum** | أداة على Linux لتجربة DNS Zone Transfer |
| **nmap** | بسكان التارجت وأعرف الـ Open Ports والـ Services |
| **Nikto & Nessus** | Vulnerability Scanning |
| **ffuf & dirb** | Directory Enumeration |

### 🌐 DNS Zone Transfer Attack

الـ Zone Transfer خاصية الـ DNS Server بيستخدمها عشان ينسخ الداتا لسيرفرات DNS تانية **مصرح لها بس**.

لو الأدمن عامل **Misconfiguration** وسمح لأي حد يعمل Zone Transfer، الأتاكر يقدر يشوف كل الداتا والـ Topology بتاعة التارجت: كل الـ **IPs و Subdomains و Internal Servers**.

```bash
dig axfr example.com @ns1.example.com
```

---

# 📘 Section 04: Web Proxies

## 4.1 Web Proxies

**Web Proxy**: أداة بتعترض الطلبات بين الـ Client والـ Server، وبتسمحلي أشوف الريكويست وأحلله وأعدل فيه قبل ما يوصل.

```mermaid
flowchart LR
    C["Browser"] -->|1 Request| P["🧰 Burp Suite Proxy<br/>127.0.0.1:8080"]
    P -->|2 Intercept / Edit| P
    P -->|3 Forward| S["Web Server"]
    S -->|4 Response| P
    P -->|5 Forward Back| C
```

**ليه بستخدمه؟** كهاكر، بيخليني أحلل الريكويستس وأفهم وظايف الويب أب المختلفة.

**Tools:** Burp Suite & ZAP Proxy

### الفرق بينه وبين Proxy Server

**Proxy Server** ده سيرفر بيكون للشبكة كلها، والهدف الأساسي منه **Traffic Filtering**.

### Setup & Configuration

1. أظبط البروكسي في المتصفح على `127.0.0.1:8080`
2. أنزل شهادة Burp (CA Certificate) وأثبتها في المتصفح عشان أقدر أعترض HTTPS

### 🔧 Burp Features

| Feature | بيعمل إيه |
| --- | --- |
| **Intruder** | Fuzzing & Brute-Force Attacks |
| **Repeater** | أحلل وأجرب الريكويستس وأعيد إرسالها |
| **Decoder** | Encode & Decode |

---

# 📘 Section 05: Cross Site Scripting (XSS)

## 5.1 XSS

**XSS** من أشهر الثغرات في الويب أب، وهي **Client-Side Attack** لأنها بتصيب الـ Client مش الـ Server.

**الأتاك:** الهاكر ينفذ أكواد JavaScript على المتصفح بتاع الضحية.

### ❓ ليه الثغرة بتحصل؟

لأن الويب أب **مش بيفلتر الـ User Input**.

### 📍 بتحصل فين؟

في أي مكان فيه Input من اليوزر:

1. أي Comment
2. أي Form أو Field
3. أي GET أو POST Parameter
4. أي User Input

### 💥 الخطورة (Impact)

- **Cookie Stealing / Session Hijacking**
- **Key Logging**: تسجيل اللي بيتكتب على الكيبورد
- **Phishing**: أحط Login Form مزيف جوه الموقع

### مثال بسيط

```html
<script>alert(1)</script>
```

لو الـ Alert ظهر، يبقى الموقع بينفذ الجافا سكريبت اللي بتدخلها.

### 🧩 أنواع XSS

| النوع | الشرح |
| --- | --- |
| **Reflected** | الأسهل والأكتر انتشاراً. الـ Payload بيكون في الـ URL (غالباً GET) وبيرجع في الرد على طول. **محتاج اليوزر يضغط على اللينك** |
| **Stored** | الـ Payload بيتخزن عند الويب أب (في الداتا بيز أو السيرفر) وبيتنفذ على **أي حد** يزور المكان المصاب |
| **DOM-Based** | شبه الـ Reflected، بس المشكلة في كود الـ JavaScript بتاع الصفحة نفسها على الـ Client، مش في الرد اللي جاي من السيرفر |

> **فرق بالصورة بين Reflected و Stored:**
> 

```mermaid
sequenceDiagram
    participant V as Victim
    participant A as Attacker
    participant S as Server
    Note over A,S: Reflected XSS
    A->>V: 1 يبعت لينك فيه Payload
    V->>S: 2 يدوس على اللينك
    S->>V: 3 الـ Payload بيرجع ويتنفذ فوراً

    Note over A,S: Stored XSS
    A->>S: 1 يحط Payload في Comment مثلاً
    S->>S: 2 الـ Payload اتخزن في الداتابيز
    V->>S: 3 أي حد يفتح الصفحة
    S->>V: 4 الـ Payload بيتنفذ تلقائي على كل زائر
```

---

# 📘 Section 06: SQL Injection

## 6.1 SQL

| المصطلح | المعنى |
| --- | --- |
| **SQL** | اللغة اللي الويب سيرفر بيتواصل بيها مع الداتا بيز |
| **Database** | المكان اللي الويب سيرفر بيخزن فيه الداتا زي بيانات دخول اليوزرز |
| **DBMS** | برنامج إدارة قواعد البيانات. بيخليني أعمل Manage و Create و Update، وهو الـ Interface بين اليوزر والداتا بيز |

**أمثلة DBMS:** MySQL, MariaDB, Oracle Database, PostgreSQL

### 💉 SQLi

ثغرة بتحصل لما الهاكر بيعمل **Inject لـ SQL Statement** جوه الداتا بيز، وبيحاول يجيب معلومات منها.

### ❓ ليه الثغرة بتحصل؟

لأن الويب أب **مش بيفلتر الـ User Input** قبل ما يحطه في الـ Query.

### 📍 بتحصل فين؟

في أي Parameter بيتحط في Query:

1. أي Parameter فيه ID
2. Search Box
3. Login Form
4. Update Info

### مثال بسيط

```sql
' OR 1=1-- -
```

### 💥 الخطورة (Impact)

1. Unauthorized Access to Sensitive Data
2. Authentication Bypass
3. في بعض الحالات **RCE**

### 🧩 أنواع SQLi

```mermaid
flowchart TD
    SQLi["SQL Injection"]
    IB["📗 In-Band<br/>بشوف النتيجة في الصفحة"]
    BL["📕 Blind<br/>مش بشوف النتيجة"]
    SQLi --> IB
    SQLi --> BL
    IB --> EB["Error Based<br/>من رسايل الـ Error"]
    IB --> UB["Union Based<br/>بـ UNION"]
    BL --> BB["Boolean Based<br/>أسئلة True/False"]
    BL --> TB["Time Based<br/>تأخير الرد"]
```

#### 📗 In-Band: بشوف نتيجة الـ Statement في الصفحة

1. **Error Based**: بدور على رسايل الـ Error اللي بتكشف معلومات
2. **Union Based**: بستخدم `UNION` عشان أدمج نتيجة Query بتاعتي مع الـ Query الأصلية فتظهر في الصفحة

#### 📕 Blind: مش بشوف نتيجة الـ Statement

1. **Boolean Based**: بسأل أسئلة True / False وأحلل الصفحة بتتغير إزاي
2. **Time Based**: بخلي الويب أب يتأخر في الرد لو الشرط صح

### 🛠️ Tools

`sqlmap` | `Ghauri`

---

# 📘 Section 07: Common Attacks

## Module 7.1: HTTP Method Tampering

أتاك بتلاعب فيه بالـ **HTTP Verb**، بغير الـ Method عشان أعمل حاجة ليها Impact. زي:

- أرفع Web Shell بـ Method `PUT`
- أمسح حاجة من الويب أب بـ Method `DELETE`
- أقرأ Sensitive Data بـ `GET` وهي مش المفروض تتقرأ

**Impact:** Sensitive Data Exposure | Delete Data

---

## Module 7.2: Sensitive Data Exposure

**Information Disclosure**: مشكلة في الويب أب بتتسبب في تسريب الداتا.

في الأتاك بحاول أوصل لملفات موجودة على الويب سيرفر زي ملفات فيها داتا عن اليوزرز أو ملفات الـ Backup.

الأتاك ده عبارة عن **Directory Enumeration**.

**Tools:** ffuf & dirb

**Impact:** Data Breach | Unauthorized Access to Files

---

## Module 7.3: Broken Authentication

أتاك **Brute-Force** لحد ما أعمل Login Success. **الشرط إن مايكونش فيه Rate Limit.**

- Attacking Login Form
- Attacking Login Form with OTP

**Impact:** Unauthorized Access

---

## Module 7.4: Session Management

**Session**: المدة الزمنية اللي بيحصل فيها Interaction بين اليوزر والويب سيرفر. يعني الجلسة اللي بيني وبين الويب أب.

### مكونات الـ Session

| المكون | الشرح |
| --- | --- |
| **Session ID** | Unique Identifier متخزن عندي كيوزر، بيعرّف الويب أب أنا مين |
| **Session Data** | معلومات عن اليوزر زي التفضيلات (مثلاً Dark Mode)، وبتكون عند الويب أب |
| **Session Cookie** | الكوكي اللي بتشيل معلومات الـ Session زي الـ Session ID ووقت الانتهاء إلخ |

### 🎭 Session Hijacking

سرقة السيشن، يعني كأني عملت **Account Takeover**. ممكن أعمله عن طريق **XSS**.

```mermaid
sequenceDiagram
    participant V as Victim
    participant A as Attacker
    participant S as Server
    V->>S: Login
    S->>V: Session Cookie
    Note over A: الأتاكر بيسرق الكوكي<br/>(مثلاً عن طريق XSS)
    A->>S: يستخدم نفس الـ Session Cookie
    S->>A: يعامله كإنه اليوزر الأصلي 😱
```

**Impact:** ATO | Data Theft | Data Manipulation

---

## Module 7.5: CSRF

**Cross-Site Request Forgery**: أخدع اليوزر عشان يعمل حاجة Malicious من غير ما يعرف، زي إنه يمسح الأكونت أو يغير الباسورد بتاعه.

**Impact:** تغييرات في إعدادات الأكونت من غير إذن | Malicious Actions

---

# 📘 Section 08: File & Resource Attacks

## Module 8.1: File Upload Vulnerability

**Arbitrary File Upload**: ثغرة رفع وتنفيذ ملفات خبيثة.

- **ليه بتحصل؟** لأن الويب أب مش بيتحقق من الـ Extension (ونوع الملف)
- **بتحصل فين؟** في أي مكان بيطلب File Upload، زي صورة البروفايل

**الخطورة** ممكن توصلني لأكتر من حاجة:

1. RCE
2. Path Traversal
3. DoS
4. XSS

---

## Module 8.2: Path Traversal

**Directory Traversal**: تكنيك التنقل بين المسارات، بيسمحلي بـ Unauthorized Access لملفات ومجلدات مش المفروض أوصلها.

- **ليه بتحصل؟** Improper Input Handling، الويب أب مش بيتحقق من الـ Inputs
- **بتحصل فين؟** في أي User Input بيبقى File Name

```
../../../../etc/passwd
```

**الخطورة:** غالباً تسريب معلومات

- Data Leakage
- Unauthorized Access to Sensitive Files

---

## Module 8.3: Local File Inclusion (LFI)

ثغرة بتسمحلي أقرأ ملفات على الويب سيرفر، وكمان **أنفذها** لو كانت PHP مثلاً.

- **ليه بتحصل؟** لأن الويب أب بيستخدم Functions زي `include`, `include_once`, `require`, `require_once` من غير ما يفلتر الـ Input
- **بتحصل فين؟** في أي User Input بيبقى File Name

**الخطورة:**

1. Information Disclosure
2. RCE
3. Path Traversal

---

## Module 8.4: Local File Disclosure (LFD)

ثغرة بتسمحلي أقرأ ملفات على الويب سيرفر **بس من غير ما أنفذها**. ده الفرق بينها وبين الـ LFI.

- **ليه بتحصل؟** لأن الويب أب مش بيفلتر الـ Input اللي بيحدد الملف اللي هيتقرأ
- **بتحصل فين؟** في أي User Input بيبقى File Name

**الخطورة:**

1. Information Disclosure (ملفات Config، سورس كود، بيانات دخول)
2. Path Traversal

> **خريطة سريعة للفرق بين الأربعة:**
> 

```mermaid
flowchart TD
    FA["File & Path Attacks"]
    PT["Path Traversal<br/>أوصل لملفات بره الفولدر المسموح"]
    LFD["LFD<br/>أقرأ الملف بس من غير تنفيذ"]
    LFI["LFI<br/>أقرأ وأنفذ الملف (لو PHP مثلاً)"]
    FU["File Upload<br/>أرفع ملف خبيث جديد"]
    FA --> PT
    FA --> LFD
    FA --> LFI
    FA --> FU
```

---

# 📘 Section 09: Web Services

**Web Service**: سوفتوير معمول عشان الويب أبس تتواصل مع بعضها، وبيتستخدم مثلاً في خدمات الدفع.

الـ Web Service ده خدمة أو خاصية أو بروتوكول، **ملوش GUI**. والويب أب بيستخدمه عن طريق بروتوكولات.

| المصطلح | الشرح |
| --- | --- |
| **WSDL** | Web Services Description Language. ملف **XML** بيوصف الخدمة اللي عند الموقع وإزاي أتكلم معاها وطريقة النقل والبروتوكول |

**Protocols:** SOAP | REST | XML-RPC | JSON-RPC

---

# 📘 Section 10: CMS Pentesting

## Module 10.1: CMS

**CMS** سوفتوير أبليكيشن بيسمحلي أعمل موقع كامل جاهز.

**أشهر الـ CMS:** WordPress | Drupal | Joomla

### Common Attacks

1. Default Login Credentials
2. XSS
3. CSRF
4. SQLi

### Methodology for CMS Pentest

```mermaid
flowchart LR
    S1["1️⃣ Information Gathering<br/>CMS + Version + Plugins + Themes"]
    S2["2️⃣ Vulnerability Scanning<br/>WPScan"]
    S3["3️⃣ Exploitation<br/>CVEs"]
    S1 --> S2 --> S3
```

**1️⃣ Information Gathering**

- Identify CMS & Version
- Identify Plugins and Themes
- Perform Directory Enumeration

**2️⃣ Vulnerability Scanning**

- استخدم **WPScan** للـ Vulnerability Scan

**3️⃣ Exploitation**

- ألاقي الثغرات المعروفة في الـ CMS وأستغلها عن طريق البحث عن **CVEs**

---

# 📘 Section 11: Encoding & Filtering & Evasion

## Module 11.1: Encoding & Filtering

### 🔒 Encryption vs Encoding vs Hashing

| المصطلح | الشرح |
| --- | --- |
| **Encryption** | بيغير شكل الداتا بـ **Key**، ومينفعش حد يرجعها غير اللي معاه الـ Key. الهدف **السرية** |
| **Encoding** | بيغير شكل الداتا لشكل تاني عشان الويب يفهمه، وأي حد يقدر يرجعه. الهدف **نقل وتخزين الداتا** |
| **Hashing** | بيحول الداتا لقيمة ثابتة **في اتجاه واحد** ومينفعش ترجع تاني |

> **أسهل طريقة تفرق بينهم:**
> 

```mermaid
flowchart LR
    E1["Encryption"] -->|محتاج Key للرجوع| E1r["Reversible 🔑"]
    E2["Encoding"] -->|أي حد يرجعها| E2r["Reversible 🔓"]
    E3["Hashing"] -->|مفيش رجوع خالص| E3r["Irreversible ❌"]
```

### 🔤 Encoding

بنستخدمه عشان نحول الـ Special Characters لشكل الويب يقدر يفهمه.

**ليه مهم؟** لأن لو مفيش Encoding، كل المواقع هتبقى مصابة بكل ثغرات الـ Injection.

### Character Set

جدول ترجمة بيعرّف الكمبيوتر كل رقم وحرف بيساوي إيه بالـ Binary.

**أمثلة:** ASCII | Unicode

### 🧱 HTML Encoding

شكل من أشكال الـ Encoding، بيحول فيه الويب أب الـ Special Characters زي `<` و `>` و `"` لشكل مش هيتنفذ كـ HTML.

مثلاً `<` بتبقى `&lt;`

> 🛡️ ده **Security Measure** ضد HTML & XSS Injection
> 

### 🧹 Filtering

شكل من أشكال الحماية، الويب أب بيفلتر الـ User Input بإنه بيحذف أو بيمنع حاجات معينة. زي لو اليوزر كتب `script` أو `<` `>` بيحذفهم تلقائياً.

> ⚠️ الفلترة لوحدها ضعيفة وبتتخطى بسهولة (**Evasion**)، عشان كده الأفضل Encoding + Validation مع بعض.
> 

---

### 🏁 The End
