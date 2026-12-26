# OSCP (PWK / PEN-200) — Complete Study Notes

## شرح بالعامية المصرية

---

## فهرس المحتويات

1. [مقدمة عن Penetration Testing](#1-%D9%85%D9%82%D8%AF%D9%85%D8%A9-%D8%B9%D9%86-penetration-testing)
2. [Getting Comfortable with Kali Linux](#2-getting-comfortable-with-kali-linux)
3. [Command Line Fun](#3-command-line-fun)
4. [Practical Tools](#4-practical-tools)
5. [Bash Scripting](#5-bash-scripting)
6. [Passive Information Gathering](#6-passive-information-gathering)
7. [Active Information Gathering](#7-active-information-gathering)
8. [Vulnerability Scanning](#8-vulnerability-scanning)
9. [Web Application Attacks](#9-web-application-attacks)
10. [Introduction to Buffer Overflows](#10-introduction-to-buffer-overflows)
11. [Windows Buffer Overflows](#11-windows-buffer-overflows)
12. [Linux Buffer Overflows](#12-linux-buffer-overflows)
13. [Client-Side Attacks](#13-client-side-attacks)
14. [Locating Public Exploits](#14-locating-public-exploits)
15. [Fixing Exploits](#15-fixing-exploits)
16. [File Transfers](#16-file-transfers)
17. [Antivirus Evasion](#17-antivirus-evasion)
18. [Privilege Escalation](#18-privilege-escalation)
19. [Password Attacks](#19-password-attacks)
20. [Port Redirection and Tunneling](#20-port-redirection-and-tunneling)
21. [Active Directory Attacks](#21-active-directory-attacks)
22. [The Metasploit Framework](#22-the-metasploit-framework)
23. [PowerShell Empire](#23-powershell-empire)
24. [Assembling the Pieces: Penetration Test Breakdown](#24-assembling-the-pieces-penetration-test-breakdown)
25. [Trying Harder: The Labs](#25-trying-harder-the-labs)
26. [منهجية الشغل والتوثيق](#26-%D9%85%D9%86%D9%87%D8%AC%D9%8A%D8%A9-%D8%A7%D9%84%D8%B4%D8%BA%D9%84-%D9%88%D8%A7%D9%84%D8%AA%D9%88%D8%AB%D9%8A%D9%82)
27. [Glossary](#27-glossary)

---

# 1. مقدمة عن Penetration Testing

## يعني إيه Penetration Testing؟

ببساطة، الـ Penetration Testing أو اختبار الاختراق هو تقييم أمني بنعمله بتصريح علشان نعرف هل فيه نقاط ضعف ممكن تأثر على سرية البيانات أو سلامتها أو توافر الخدمة.

إحنا مش هدفنا «نكسر السيستم» وخلاص؛ الهدف إننا نكتشف الخطر، نثبت تأثيره بشكل آمن، نوثّق الأدلة، ونساعد صاحب النظام يصلّح المشكلة.

## المراحل الأساسية

```mermaid
flowchart TD
 A[تحديد النطاق والتصريح] --> B[Information Gathering]
 B --> C[Enumeration]
 C --> D[Vulnerability Analysis]
 D --> E[Controlled Validation]
 E --> F[Impact Assessment]
 F --> G[Reporting]
 G --> H[Retest]
```

- **Scope:** إيه الأنظمة المسموح اختبارها؟ وإيه الممنوع؟
- **Reconnaissance:** جمع معلومات عن الهدف.
- **Enumeration:** فهم الخدمات والمستخدمين والموارد اللي ظهرت.
- **Vulnerability Analysis:** ربط المعلومات باحتمالات وجود ضعف.
- **Validation:** التأكد من وجود المشكلة بأقل تأثير ممكن.
- **Reporting:** كتابة المشكلة وتأثيرها والدليل وطريقة الإصلاح.
- **Retest:** التأكد إن الإصلاح عالج المشكلة.

## مصطلحات لازم تفرق بينها

| المصطلح | معناه |
| --- | --- |
| Vulnerability | ضعف أو خطأ أمني |
| Exploit | طريقة تستغل ضعفًا معينًا |
| Payload | الجزء اللي بينفّذ وظيفة بعد تحقق شرط الاستغلال |
| Proof of Concept (PoC) | إثبات محدود ومنضبط إن المشكلة موجودة |
| Impact | الضرر المحتمل على النظام أو البيانات |
| False Positive | نتيجة بتقول إن فيه مشكلة لكن التحقق يثبت العكس |
| False Negative | مشكلة موجودة لكن الفحص ما اكتشفهاش |
| Attack Surface | كل نقاط الدخول والتفاعل المتاحة للنظام |

## قواعد الشغل

- ما تختبرش أي نظام من غير تصريح واضح.
- التزم بالنطاق والوقت وقواعد الاختبار.
- ما تجمعش بيانات أكتر من اللازم.
- تجنب تعطيل الخدمات أو تعديل بيانات حقيقية.
- احتفظ بملاحظات دقيقة، وما تكتبش استنتاج على إنه حقيقة قبل التحقق.

---

# 2. Getting Comfortable with Kali Linux

## Kali Linux إيه؟

Kali توزيعة Linux مبنية على Debian ومجهزة بأدوات كتير لاختبارات الأمن والتدريب. هي مش «هاكر بضغطة زر»؛ هي بيئة فيها أدوات، ولازم تفهم كل أداة بتعمل إيه وحدودها.

## Linux Filesystem

| المسار | الاستخدام |
| --- | --- |
| `/` | جذر نظام الملفات |
| `/home` | ملفات المستخدمين |
| `/root` | مجلد المستخدم root |
| `/etc` | ملفات الإعدادات |
| `/var/log` | ملفات السجلات |
| `/tmp` | ملفات مؤقتة |
| `/usr/bin` | برامج وأوامر كثيرة |
| `/opt` | برامج إضافية |

## الصلاحيات

Linux بيستخدم Read وWrite وExecute:

- `r`: قراءة.
- `w`: كتابة.
- `x`: تنفيذ أو دخول المجلد.
- الصلاحيات بتتحدد للـ Owner والـ Group والـ Others.

مثال توضيحي: ملف إعدادات فيه كلمات مرور المفروض مايبقاش متاح لكل المستخدمين. صلاحيات واسعة زيادة ممكن تعمل Exposure.

## أوامر إدارة وفهم النظام

```bash
pwd
whoami
id
uname -a
cat /etc/os-release
ls -la
cd /var/log
find . -maxdepth 2 -type f
```

الأوامر دي بتساعدك تعرف مكانك، المستخدم الحالي، معلومات النظام، وتستعرض الملفات. افهم الـ output بدل ما تحفظ الأمر بس.

## إدارة البرامج والخدمات

```bash
sudo apt update
apt search <package>
sudo apt install <package>
systemctl status <service>
```

`apt update` بيحدّث فهرس الحزم، مش بالضرورة بيحدّث كل البرامج المثبتة. و`systemctl status` بيعرض حالة خدمة على الأنظمة اللي بتستخدم systemd.

---

# 3. Command Line Fun

الـ Command Line بيديك طريقة مباشرة للتعامل مع النظام ودمج أوامر صغيرة في Workflow واحد.

## أساسيات مهمة

```bash
command --help
man command
history
clear
echo "hello"
```

- `man`: دليل الأمر.
- `--help`: مساعدة مختصرة.
- `history`: الأوامر السابقة في الـ shell.
- `>`: تحويل الناتج لملف مع استبدال المحتوى.
- `>>`: إضافة الناتج لنهاية الملف.
- `|`: تمرير Output أمر كـ Input لأمر تاني.

## Pipes وFiltering

```bash
cat notes.txt | grep -i "error"
sort names.txt | uniq
wc -l notes.txt
```

الفكرة إنك تقسّم المهمة لخطوات صغيرة: اعرض البيانات، فلترها، وبعدها احسب أو رتّب النتائج.

## الملفات والبحث

```bash
file sample.bin
stat sample.bin
head -n 20 notes.txt
tail -n 20 notes.txt
grep -Rni "keyword" ./notes/
```

خلي بالك من الفرق بين اسم الملف ونوعه الفعلي؛ أمر `file` بيساعدك تتعرف على نوع المحتوى.

---

# 4. Practical Tools

## الأدوات الأساسية ودورها

| الأداة | بتساعدك في إيه؟ |
| --- | --- |
| Nmap | اكتشاف الأجهزة والخدمات ومعلومات المنافذ |
| Wireshark | تحليل Network Packets |
| Burp Suite | فحص وتعديل HTTP Requests داخل بيئة اختبار |
| Netcat | اختبار اتصالات TCP/UDP ونقل بيانات في بيئات معملية |
| tcpdump | التقاط وتحليل حركة الشبكة من الطرفية |
| Metasploit | Framework لإدارة واختبار حالات استغلال معروفة |
| Searchsploit | البحث المحلي في قاعدة Exploit-DB |
| John the Ripper | تدقيق كلمات المرور والـ Hashes في نطاق مصرح |
| Python | كتابة Scripts وأتمتة مهام |
| Gobuster / أدوات مشابهة | اكتشاف محتوى ويب في بيئة مصرح باختبارها |

## Nmap: افهم النتيجة

المفاهيم الأساسية:

- **Host Discovery:** هل الجهاز ظاهر على الشبكة؟
- **Port State:** حالة المنفذ، زي open أو closed أو filtered.
- **Service Detection:** محاولة معرفة الخدمة اللي بتستقبل الاتصال.
- **Version Detection:** جمع مؤشرات عن إصدار الخدمة.
- **OS Detection:** تخمين نظام التشغيل من سلوك الشبكة.

مهم: نتيجة الفحص مؤشر، مش حكم نهائي. Firewall أو NAT أو إعدادات الشبكة ممكن تأثر على اللي بتشوفه.

## Wireshark

أهم الحقول:

- Source / Destination
- Source Port / Destination Port
- Protocol
- Length
- Info

افهم الـ Packet وهي ماشية بين الطرفين، وميّز بين DNS وTCP وTLS وHTTP. في الاتصالات المشفرة، مش معنى إنك شايف Packet إنك قادر تقرأ محتواها.

## Burp Suite

الـ Proxy بيقف بين المتصفح والتطبيق في بيئة الاختبار. تقدر تراجع:

- Request Method وURL.
- Headers.
- Cookies.
- Parameters.
- Status Code وResponse Body.

---

# 5. Bash Scripting

## ليه نتعلم Bash؟

علشان نقلل الشغل المتكرر، ونحوّل خطوات بسيطة لسكريبت واضح. مش مطلوب تبدأ ببرنامج ضخم؛ ابدأ بأتمتة حاجة صغيرة.

## مكونات السكريبت

- Shebang: بيحدد الـ Interpreter.
- Variables: تخزين قيم.
- Conditions: اتخاذ قرار.
- Loops: تكرار.
- Functions: تجميع خطوات قابلة لإعادة الاستخدام.
- Exit Status: نتيجة تنفيذ الأمر.

مثال آمن للتعامل مع ملف:

```bash
#!/bin/bash

input_file="hosts.txt"

if [[ ! -f "$input_file" ]]; then
  echo "File not found"
  exit 1
fi

while IFS= read -r line; do
  [[ -z "$line" ]] && continue
  echo "Found entry: $line"
done < "$input_file"
```

## نصايح

- استخدم Quotes حوالين المتغيرات غالبًا.
- اختبر السكريبت على بيانات تجريبية.
- تعامل مع الملفات اللي مش موجودة.
- اكتب تعليقات للأجزاء اللي مش واضحة.
- ما تشغّليش Script مجهول قبل ما تراجعه.

---

# 6. Passive Information Gathering

## الفكرة

Passive Recon يعني تجمع معلومات من مصادر متاحة من غير ما تعمل تفاعل مباشر مع خدمات الهدف. الهدف تكوين صورة أولية عن النطاق والأصول والتقنيات.

## مصادر المعلومات

- الموقع الرسمي والصفحات العامة.
- DNS records المنشورة.
- Certificate Transparency.
- محركات البحث.
- مستودعات الكود العامة.
- وثائق وتقارير عامة.
- بيانات WHOIS المتاحة حسب سياسة الخصوصية.

## أنواع المعلومات

- Domains وSubdomains.
- أسماء وتقنيات عامة.
- عناوين بريد منشورة للعمل.
- أسماء منتجات أو خدمات.
- ملفات ووثائق منشورة بالخطأ.

## DNS بصورة مبسطة

```mermaid
flowchart TD
 A[اسم النطاق] --> B[DNS Resolver]
 B --> C[DNS Records]
 C --> D[A Record: IPv4]
 C --> E[AAAA Record: IPv6]
 C --> F[MX: Mail Server]
 C --> G[NS: Name Servers]
 C --> H[TXT: Text Data]
```

| Record | وظيفته |
| --- | --- |
| A | ربط الاسم بعنوان IPv4 |
| AAAA | ربط الاسم بعنوان IPv6 |
| CNAME | Alias لاسم نطاق آخر |
| MX | خوادم البريد |
| NS | خوادم DNS المسؤولة |
| TXT | نصوص، منها إعدادات تحقق وسياسات بريد |

## مبدأ مهم

وجود Subdomain أو IP في مصدر عام لا يعني تلقائيًا إنه داخل نطاق الاختبار. لازم ترجع للـ Scope.

---

# 7. Active Information Gathering

## الفرق عن Passive

في Active Recon بتتفاعل مباشرة مع أنظمة النطاق المصرح، وده ممكن يظهر في Logs أو أنظمة المراقبة.

## إيه اللي بنحاول نفهمه؟

- الأجهزة والخدمات المتاحة.
- المنافذ اللي بتستقبل اتصالات.
- نوع الخدمة وإصدارها بشكل تقريبي.
- بروتوكولات الاتصال.
- سلوك الخدمة والردود.

## TCP وUDP

- TCP بيعمل Connection-oriented communication وبيعتمد على آليات لضمان ترتيب ووصول البيانات.
- UDP أبسط وConnectionless، ومش بيضمن بنفسه وصول البيانات أو ترتيبها.
- بعض الخدمات بتستخدم TCP، وبعضها UDP، وبعضها الاتنين حسب الوظيفة.

## TCP Three-Way Handshake

```mermaid
sequenceDiagram
 participant C as Client
 participant S as Server
 C->>S: SYN
 S-->>C: SYN-ACK
 C->>S: ACK
 Note over C,S: Connection established
```

## Port vs Service

الـ Port رقم منطقي في طبقة النقل، والـ Service برنامج أو خدمة بتستقبل الاتصال. رقم المنفذ الشائع بيدّي Hint، لكنه مش دليل قاطع على نوع الخدمة.

---

# 8. Vulnerability Scanning

## يعني إيه Vulnerability Scanning؟

عملية آلية أو شبه آلية بتدور على مؤشرات لثغرات أو إعدادات ضعيفة. النتيجة محتاجة مراجعة بشرية.

## مراحل التعامل مع نتيجة Scanner

1. افهم اسم الـ Finding.
2. راجع الـ Affected Asset.
3. افهم سبب التنبيه.
4. راجع الإصدار والإعدادات الفعلية.
5. تحقق من النتيجة في بيئة مصرح بها.
6. قيّم التأثير واحتمالية الاستغلال.
7. وثّق False Positives لو موجودة.

## CVE وCWE وCVSS

- **CVE:** معرّف عام لثغرة منشورة.
- **CWE:** تصنيف لنوع الضعف البرمجي أو التصميمي.
- **CVSS:** نظام لتقدير شدة الثغرة وفق عوامل محددة.

## Scanner مش بديل للفهم

ممكن يحصل:

- False Positive.
- False Negative.
- اختلاف بين نسخة البرنامج المعلنة والنسخة الفعلية.
- وجود Patch من الشركة مع استمرار ظهور Banner قديم.
- إعدادات خاصة بتغير قابلية التأثر.

---

# 9. Web Application Attacks

## المتصفح والسيرفر بيتكلموا إزاي؟

غالبًا التواصل بيتم عن طريق HTTP أو HTTPS. المتصفح بيبعت Request والسيرفر بيرجع Response.

```mermaid
sequenceDiagram
 participant U as Browser
 participant P as Proxy
 participant W as Web Server
 U->>P: HTTP Request
 P->>W: Forward Request
 W-->>P: HTTP Response
 P-->>U: Return Response
```

## مكونات HTTP Request

- Method: زي GET وPOST.
- Path: المسار المطلوب.
- Headers: معلومات إضافية عن الطلب.
- Cookies: بيانات جلسة أو تفضيلات.
- Body: بيانات إضافية، غالبًا مع POST/PUT.

## Status Codes

| Code | المعنى العام |
| --- | --- |
| 200 | الطلب نجح |
| 301 / 302 | Redirect |
| 400 | طلب غير صالح |
| 401 | Authentication مطلوب أو فشل |
| 403 | الوصول مرفوض |
| 404 | المورد غير موجود أو غير مكشوف |
| 500 | خطأ داخلي في السيرفر |

## Authentication vs Authorization

- **Authentication:** إنت مين؟
- **Authorization:** مسموح لك تعمل إيه؟

ممكن المستخدم يسجل دخول بشكل صحيح، ومع ذلك يكون عنده صلاحيات زيادة عن المفروض بسبب خلل Authorization.

## أشهر أنواع Web Vulnerabilities

### SQL Injection

بتظهر لما التطبيق يركّب SQL Query بطريقة غير آمنة اعتمادًا على Input المستخدم. المعالجة الأساسية: Parameterized Queries، والتحقق من المدخلات، وتقليل صلاحيات حساب قاعدة البيانات.

### Cross-Site Scripting (XSS)

خلل يسمح بعرض محتوى غير موثوق بطريقة يتعامل معاها المتصفح ككود نشط. الأنواع الشائعة:

- Reflected XSS.
- Stored XSS.
- DOM-based XSS.

الحماية بتشمل Context-aware Output Encoding، واستخدام قوالب آمنة، وتقليل الاعتماد على إدخال HTML غير موثوق، وContent Security Policy كطبقة إضافية.

### Directory Traversal

خلل في التعامل مع مسارات الملفات ممكن يسمح بالوصول لموارد خارج المجلد المسموح. الحماية: استخدام معرفات ملفات بدل مسارات مباشرة، وتطبيع المسارات، والتحقق من المسار النهائي والصلاحيات.

### File Upload Issues

المشكلة مش في رفع ملف بس؛ الخطر بيتحدد حسب نوع الملف، ومكان التخزين، وطريقة تقديمه، والصلاحيات، وهل السيرفر بيتعامل معاه كملف قابل للتنفيذ. الحماية تشمل Allowlist للأنواع، وفحص المحتوى، وإعادة تسمية الملفات، والتخزين خارج Web Root عند الإمكان.

### Command Injection

بيحصل لما بيانات المستخدم تدخل في أمر نظام بشكل غير آمن. الأفضل استخدام APIs بدل استدعاء Shell، وتجنب تركيب الأوامر من مدخلات المستخدم، وتطبيق أقل صلاحية.

### IDOR / Broken Access Control

المستخدم يقدر يوصل لمورد مش من حقه بسبب غياب تحقق صلاحيات على مستوى السيرفر. تغيير رقم أو معرف في Request مش هو جوهر المشكلة؛ الجوهر إن السيرفر ما تحققش من ملكية المورد وصلاحية المستخدم.

### SSRF

التطبيق بيعمل Request لمكان يحدده المستخدم بشكل غير آمن. الحماية تشمل Allowlist للوجهات، ومنع الوصول لعناوين داخلية حساسة، وضبط Egress Filtering، والتحقق من DNS والـ Redirects.

### CSRF

المتصفح ممكن يرسل طلب مصادق عليه بسبب وجود جلسة المستخدم. الحماية تشمل CSRF Tokens، وSameSite Cookies، والتحقق من Origin/Referer حسب التصميم.

## Session Management

الـ Session بتربط طلبات المستخدم بحالة تسجيل الدخول. لازم:

- Session IDs تكون عشوائية وصعبة التخمين.
- تتغير بعد تسجيل الدخول أو تغيير مستوى الصلاحية.
- تنتهي عند Logout أو انتهاء المدة.
- Cookies الحساسة تستخدم Secure وHttpOnly وSameSite بالشكل المناسب.

## منهجية اختبار Web

1. افهم الوظائف والـ Roles.
2. ارسم خريطة للصفحات والـ API.
3. راقب Requests وResponses.
4. اختبر حدود الصلاحيات بحسابات تجريبية تملكها.
5. راجع التعامل مع Input وOutput.
6. وثّق الأثر بأقل دليل ممكن ومن غير بيانات حقيقية.

---

# 10. Introduction to Buffer Overflows

## الفكرة العامة

الـ Buffer مساحة ذاكرة مخصصة لتخزين بيانات. Buffer Overflow بيحصل لما برنامج يكتب بيانات أكتر من المساحة المتاحة من غير تحقق مناسب.

ممكن ده يسبب Crash أو فساد بيانات، وفي حالات معينة يفتح باب لتغيير مسار تنفيذ البرنامج. دراسة الموضوع هنا لفهم أخطاء إدارة الذاكرة وطرق منعها واختبارها داخل برامج تدريبية.

## Stack وHeap

- **Stack:** ذاكرة مرتبطة باستدعاءات الدوال والمتغيرات المحلية وعناوين الرجوع.
- **Heap:** ذاكرة بتتخصص ديناميكيًا أثناء تشغيل البرنامج.

```mermaid
flowchart TB
 subgraph MEM[Process Memory - Conceptual]
  A[Text / Code]
  B[Data]
  C[Heap - Dynamic allocations]
  D[Free space]
  E[Stack - Function calls]
 end
```

## مصطلحات

- Buffer: مساحة تخزين محدودة.
- Overflow: تجاوز السعة المخصصة.
- Crash: توقف البرنامج أو انهياره.
- Register: مساحة تخزين صغيرة وسريعة داخل CPU.
- Instruction Pointer: سجل مرتبط بعنوان التعليمة التالية.
- Stack Frame: بيانات مرتبطة باستدعاء دالة.

## وسائل الحماية

- Bounds Checking.
- Stack Canaries.
- DEP / NX.
- ASLR.
- Safe Libraries and Memory-safe Languages.
- Compiler Protections.

الفكرة الأساسية: فهم سبب الخطأ، وإثباته بأمان في برنامج تدريبي، ثم فهم الحماية المناسبة.

---

# 11. Windows Buffer Overflows

## الصورة الكبيرة

في Windows x86 التقليدي، دراسة Buffer Overflow بتشرح العلاقة بين الذاكرة والـ Registers وسلوك البرنامج وقت الخطأ.

## مصطلحات أساسية

- **EIP:** سجل عنوان التعليمة التالية في معمارية x86.
- **ESP:** مؤشر قمة الـ Stack.
- **EBP:** سجل يُستخدم تقليديًا كمرجع لإطار الدالة.
- **Bad Characters:** قيم قد تتغير أو تتعامل معاها الخدمة بشكل خاص أثناء معالجة البيانات.
- **DEP:** يمنع تنفيذ تعليمات من مناطق ذاكرة غير مخصصة للتنفيذ.
- **ASLR:** يغيّر أماكن تحميل أجزاء الذاكرة لتقليل قابلية التنبؤ بالعناوين.

## فهم دورة الاختبار

في المختبر التعليمي بنفهم:

1. سلوك البرنامج الطبيعي.
2. إزاي Input غير متوقع ممكن يسبب Crash.
3. إزاي أدوات Debugging بتساعد في فهم حالة البرنامج.
4. ليه وسائل الحماية بتصعّب استغلال أخطاء الذاكرة.
5. إزاي المطور يمنع الخطأ من الأساس.

> الجزء ده حساس تقنيًا؛ خليه في برامج تدريبية محلية فقط، وركّز على تحليل سبب الخطأ والحماية بدل تجربة Payloads على برامج حقيقية.
> 

---

# 12. Linux Buffer Overflows

المفاهيم الأساسية شبه Windows: Buffers، Stack، Registers، Calling Conventions، وحمايات الذاكرة. الاختلاف بيكون في بيئة التشغيل، والـ ABI، وأدوات Debugging، وتفاصيل بناء البرنامج.

## وسائل حماية شائعة

- NX / DEP.
- ASLR.
- Stack Canaries.
- PIE.
- RELRO.

## نقطة الفهم

ما تحفظش أسماء الحمايات بس. افهم كل واحدة بتحاول تمنع إيه:

- NX يمنع تنفيذ بيانات من مناطق غير تنفيذية.
- ASLR يقلل القدرة على توقع أماكن الذاكرة.
- Canary يساعد على اكتشاف تلف بيانات معينة على الـ Stack.
- PIE يسمح بتغيير مكان تحميل البرنامج نفسه.
- RELRO يحمي أجزاء مرتبطة بآليات الربط الديناميكي.

---

# 13. Client-Side Attacks

## يعني إيه Client-Side؟

هنا التركيز على جهاز المستخدم والبرامج اللي بتستقبل محتوى أو ملفات من جهات تانية، بدل التركيز على السيرفر فقط.

## نقاط مهمة

- المتصفح بيطبق Security Model وسياسات Origin.
- الملفات والمرفقات ممكن تكون مصدر خطر.
- الثقة في مصدر الملف أو الرسالة عنصر مهم.
- التحديثات وتقليل الصلاحيات بيقللوا مساحة الخطر.

## HTML Applications (HTA)

كانت HTA تقنية في بيئات Windows تسمح بتشغيل تطبيقات مبنية بتقنيات HTML ضمن سياق مختلف عن صفحة ويب عادية. تاريخيًا اتدرست في سياق Client-Side Security، لكن لازم التعامل مع أي محتوى تنفيذي بحذر شديد وفي مختبر معزول فقط.

## الحماية

- تحديث البرامج.
- تقييد تشغيل الملفات غير الموثوقة.
- Application Control.
- توعية المستخدمين.
- مراقبة سلوك البرامج والعمليات غير المعتاد.

---

# 14. Locating Public Exploits

## ليه بندوّر على Public Exploits؟

لما نعرف اسم المنتج وإصداره، ممكن نراجع قواعد بيانات عامة لمعرفة هل فيه ثغرات منشورة مرتبطة بيه.

## مصادر معلومات

- Advisories من الشركة المنتجة.
- CVE Records.
- NVD.
- Exploit-DB.
- مستودعات الأبحاث الأمنية الموثوقة.

## قبل ما تثق في أي Exploit

اسأل:

1. هل المنتج والإصدار مطابقين؟
2. هل نظام التشغيل والمعمارية مناسبين؟
3. هل شروط الاستغلال متوفرة؟
4. هل فيه Patch أو Mitigation؟
5. هل المصدر موثوق؟
6. هل الاختبار مسموح داخل النطاق؟

## تحذير مهم

وجود Exploit منشور لا يعني إنه آمن أو مناسب للتشغيل. ممكن يكون غير مكتمل أو ضار أو مخصص لبيئة مختلفة. اقرأ الكود وافهمه، واستخدم بيئة اختبار معزولة ومصرح بها.

---

# 15. Fixing Exploits

## المقصود بإصلاح Exploit

المقصود في سياق المنهج هو فهم ليه كود PoC قديم أو منشور مش شغال على بيئة مختلفة، وتحليل الاعتماديات والافتراضات والأخطاء.

## أسباب شائعة لفشل PoC

- اختلاف إصدار المنتج.
- اختلاف نظام التشغيل أو المعمارية.
- Dependency ناقصة.
- تغيّر مسارات الملفات أو أسماء المتغيرات.
- اختلاف إعدادات الشبكة.
- تغيّر طريقة معالجة المدخلات.
- PoC غير موثوق أو غير مكتمل.

## منهجية مراجعة آمنة

- اقرأ الكود قبل تشغيله.
- افهم الوظائف والاعتماديات.
- راجع أي اتصال خارجي أو تعديل ملفات.
- استخدم Snapshot وVM معزولة.
- اختبر على نسخة تدريبية تملكها.
- وثّق سبب عدم التوافق بدل تعديل شيء لا تفهمه.

---

# 16. File Transfers

## ليه نقل الملفات مهم؟

في إدارة الأنظمة والاختبارات المعملية، أحيانًا بنحتاج ننقل Logs أو ملفات إعدادات أو أدوات تشخيص بين جهازين. لازم نفهم البروتوكول والصلاحيات ومخاطر نقل الملفات.

## مفاهيم

- Upload: إرسال ملف من العميل للسيرفر.
- Download: استقبال ملف من السيرفر.
- Integrity: التأكد إن الملف ما اتغيرش.
- Hash: بصمة رقمية للملف.
- Encoding: تمثيل البيانات بطريقة معينة، مش تشفير بالضرورة.

## التحقق من سلامة الملف

```bash
sha256sum file.bin
```

قارن الـ Hash بالقيمة المتوقعة من مصدر موثوق. تطابق الـ Hash بيدعم سلامة الملف، لكنه مش لوحده دليل إن الملف آمن.

## بروتوكولات شائعة

- SCP / SFTP.
- HTTPS.
- SMB في بيئات Windows.
- وسائل مشاركة ملفات داخل المختبر.

اختار وسيلة مشفرة وموثوقة، وحدد الصلاحيات، وما تنقلش بيانات حساسة إلا وفق سياسة واضحة.

---

# 17. Antivirus Evasion

## الهدف من دراسة الموضوع

الجزء ده بيساعدك تفهم إزاي أنظمة الحماية بتكتشف الملفات والسلوكيات المشبوهة، وليه الاعتماد على Signature واحدة مش كفاية.

## طرق الكشف — على مستوى المفهوم

- **Signature-based:** مقارنة الملف أو أجزاء منه بتوقيعات معروفة.
- **Heuristic:** البحث عن خصائص أو أنماط قد تشير لسلوك ضار.
- **Behavior-based:** مراقبة تصرف البرنامج أثناء التشغيل.
- **Reputation / Cloud Analysis:** الاستفادة من سمعة الملف ومعلومات من خدمات الحماية.

## On-Disk vs In-Memory

- On-Disk: فحص الملفات المخزنة.
- In-Memory: مراقبة ما يحدث داخل الذاكرة أثناء التشغيل.

## منظور دفاعي

- حدّث نظام الحماية.
- استخدم EDR عند الحاجة.
- راقب العمليات والـ Parent-Child relationships.
- راجع الاتصالات الخارجة غير المعتادة.
- استخدم Least Privilege.
- فعّل Application Control حيث يناسب البيئة.

> الملاحظات هنا هدفها فهم آليات الكشف والدفاع، مش تقديم طرق لتعطيل الحماية أو إخفاء نشاط ضار.
> 

---

# 18. Privilege Escalation

## يعني إيه Privilege Escalation؟

هو انتقال من مستوى صلاحيات محدود لمستوى أعلى بسبب ضعف في الإعدادات أو التصميم أو إدارة الصلاحيات.

نوعين أساسيين:

- **Vertical:** من مستخدم عادي لصلاحيات أعلى.
- **Horizontal:** الوصول لحساب أو موارد مستخدم آخر في نفس مستوى الصلاحيات.

```mermaid
flowchart TD
 A[Initial low-privilege access] --> B[Review permissions and configuration]
 B --> C[Identify a weakness]
 C --> D[Validate safely in a lab]
 D --> E[Assess impact]
 E --> F[Recommend remediation]
```

## Linux: إيه اللي بنراجعه؟

- المستخدم والمجموعات.
- صلاحيات الملفات والمجلدات.
- الخدمات والعمليات.
- المهام المجدولة.
- إعدادات sudo.
- إصدارات البرامج والنظام.
- ملفات الإعدادات المكشوفة.

## Windows: إيه اللي بنراجعه؟

- المستخدم والمجموعات.
- Privileges الممنوحة.
- Services وService Permissions.
- Scheduled Tasks.
- File and Folder Permissions.
- Registry Permissions.
- Installed Software and Patch Level.
- إعدادات UAC والسياسات.

## أخطاء شائعة

- افتراض إن كل Kernel CVE ينفع على كل إصدار.
- تجاهل Architecture.
- الخلط بين امتلاك صلاحية قراءة ملف وامتلاك صلاحية تنفيذه.
- الاعتماد على أداة آلية من غير فهم النتيجة.
- عدم توثيق الـ Initial Access والـ User Context.

## الحماية

- Patch Management.
- Least Privilege.
- مراجعة صلاحيات الخدمات والملفات.
- تقليل الحسابات الإدارية.
- مراقبة التغييرات الحساسة.

---

# 19. Password Attacks

## أساسيات كلمات المرور

- Password: السر اللي المستخدم بيدخله.
- Hash: ناتج دالة Hashing.
- Salt: قيمة فريدة تضاف قبل التخزين لتقليل مخاطر الجداول المسبقة.
- MFA: عامل إضافي للتحقق من الهوية.

## Hashing vs Encryption

- Hashing مصمم ليكون One-way في الاستخدام المعتاد.
- Encryption قابل للفك بمفتاح مناسب.
- Encoding مجرد تغيير طريقة تمثيل البيانات، ومش حماية.

## أنواع التخزين

كلمات المرور المفروض تتخزن باستخدام Password Hashing Functions مخصصة زي Argon2id أو bcrypt أو scrypt، مع Salt وإعدادات تكلفة مناسبة.

## مخاطر شائعة

- كلمات مرور ضعيفة أو معاد استخدامها.
- غياب MFA.
- تسريب قواعد بيانات.
- تخزين غير آمن.
- عدم وجود Rate Limiting.
- رسائل خطأ تكشف معلومات زيادة.

## الدفاع

- MFA.
- Password Manager.
- كلمات مرور فريدة وطويلة.
- Rate Limiting وAccount Lockout مدروس.
- مراقبة محاولات الدخول.
- تخزين آمن باستخدام خوارزميات Password Hashing مناسبة.

---

# 20. Port Redirection and Tunneling

## الفكرة

Tunneling بيخلّي حركة شبكة تمر عبر اتصال أو قناة تانية. الاستخدامات الشرعية تشمل الإدارة الآمنة والوصول لخدمات داخلية في بيئات مصرح بها.

## مصطلحات

- **Port Forwarding:** تمرير اتصال من منفذ لوجهة أخرى.
- **Local Forwarding:** نقطة الاستقبال على الجهاز المحلي.
- **Remote Forwarding:** نقطة الاستقبال على الطرف البعيد.
- **Dynamic Forwarding:** إنشاء Proxy ديناميكي.
- **Pivoting:** استخدام جهاز وسيط للوصول لشبكة أخرى ضمن نطاق مصرح.

```mermaid
flowchart LR
 A[Admin workstation] --> B[Approved encrypted tunnel]
 B --> C[Jump host]
 C --> D[Internal lab service]
```

## ليه الموضوع مهم؟

ممكن خدمة داخلية ما تكونش متاحة مباشرة من جهازك، لكن تكون متاحة من Jump Host مصرح ليك باستخدامه. الـ Tunnel بينظم الوصول ده.

## اعتبارات أمنية

- استخدم قنوات مشفرة.
- حدد المستخدمين المسموح لهم.
- سجّل الاتصالات.
- اقفل الأنفاق غير المستخدمة.
- ما توسعش الوصول خارج النطاق.

---

# 21. Active Directory Attacks

## Active Directory يعني إيه؟

Active Directory خدمة Directory من Microsoft لإدارة المستخدمين والأجهزة والمجموعات والسياسات داخل Domain Environment.

## مكونات أساسية

- **Domain:** نطاق إدارة مركزي.
- **Domain Controller (DC):** خادم مسؤول عن خدمات الدومين والمصادقة.
- **User:** حساب مستخدم.
- **Computer Account:** حساب جهاز داخل الدومين.
- **Group:** مجموعة لتنظيم الصلاحيات.
- **Organizational Unit (OU):** حاوية تنظيمية لتطبيق الإدارة والسياسات.
- **Group Policy (GPO):** إعدادات وسياسات بتتطبق على مستخدمين وأجهزة.

```mermaid
flowchart TD
 F[Forest] --> D[Domain]
 D --> DC[Domain Controller]
 D --> OU1[OU: Users]
 D --> OU2[OU: Workstations]
 OU1 --> U1[User Accounts]
 OU2 --> C1[Computer Accounts]
```

## Authentication وKerberos

Kerberos بروتوكول مصادقة بيعتمد على Tickets. الفكرة العامة:

1. العميل يطلب إثبات هوية من خدمة المصادقة.
2. يحصل على Ticket Granting Ticket بعد نجاح التحقق.
3. يستخدم الـ TGT لطلب Service Ticket.
4. يقدم Service Ticket للخدمة المطلوبة.

```mermaid
sequenceDiagram
 participant C as Client
 participant K as KDC
 participant S as Service
 C->>K: Authentication request
 K-->>C: TGT
 C->>K: Request service ticket
 K-->>C: Service ticket
 C->>S: Present service ticket
 S-->>C: Access decision
```

## LDAP

LDAP بروتوكول للوصول لخدمات Directory. بيساعد التطبيقات والأجهزة تستعلم عن معلومات زي المستخدمين والمجموعات والخصائص.

## Enumeration — المفهوم

في التقييم المصرح، بنحاول نفهم:

- Domain وForest structure.
- المستخدمين والمجموعات.
- الأجهزة والخوادم.
- علاقات الصلاحيات.
- Group Policy.
- الخدمات والتطبيقات المرتبطة بالدومين.

## مفاهيم أمنية مهمة

- **Least Privilege:** كل حساب ياخد أقل صلاحية تكفي شغله.
- **Lateral Movement:** انتقال بين أنظمة داخل البيئة باستخدام صلاحيات أو علاقات ثقة.
- **Credential Exposure:** ظهور بيانات اعتماد في مكان غير مناسب.
- **Misconfiguration:** إعداد غير آمن.
- **Delegation:** تفويض صلاحيات أو مهام لخدمات/حسابات وفق إعدادات محددة.

## الحماية

- فصل الحسابات الإدارية عن اليومية.
- MFA للحسابات الحساسة.
- تقليل Domain Admin membership.
- مراجعة Delegation وACLs.
- تحديث Domain Controllers.
- مراقبة تسجيل الدخول والتغييرات الإدارية.
- حماية حسابات الخدمات وإدارة أسرارها.

---

# 22. The Metasploit Framework

## Metasploit إيه؟

Framework بيساعد مختصي الأمن في تنظيم والتحقق من حالات اختبار معروفة داخل نطاق مصرح. مش بديل عن الفهم اليدوي.

## مكونات عامة

- **Module:** وحدة وظيفية.
- **Auxiliary:** وظائف مساعدة مثل الفحص أو جمع معلومات.
- **Exploit:** وحدة مرتبطة بحالة استغلال.
- **Payload:** وظيفة تالية ضمن سيناريو الاختبار.
- **Session:** قناة تفاعل ناتجة عن اختبار معين.
- **Post:** وظائف تقييم لاحقة في بيئة مصرح بها.

## إمتى تستخدمه؟

- لما تكون فاهم الخدمة والضعف المراد التحقق منه.
- لما يكون الاختبار داخل Scope واضح.
- لما تكون عارف تأثير الاختبار ومخاطره.
- لما تكون قادر توثّق النتيجة وتوقف الاختبار بأمان.

## إمتى ما تعتمدش عليه؟

- لما تكون مش فاهم الـ Finding.
- لما إصدار الهدف غير مؤكد.
- لما الـ Module ممكن يسبب تعطيل.
- لما التحقق اليدوي الآمن كافي.

---

# 23. PowerShell Empire

## PowerShell

PowerShell بيئة Shell ولغة Scripting قوية لإدارة Windows وأتمتة المهام.

## Empire — في سياق المنهج القديم

PowerShell Empire إطار عمل تاريخي اتدرس في سياق محاكاة أنشطة ما بعد الوصول داخل بيئات اختبار. المهم تفهم:

- ليه PowerShell أداة إدارة قوية.
- إزاي المؤسسات تراقب تنفيذ Scripts.
- أهمية Script Logging وPowerShell Logging.
- دور EDR وApplication Control.
- خطورة تشغيل Scripts مجهولة.

## منظور دفاعي

- فعّل PowerShell Logging المناسب.
- راقب Script Block Logging وفق سياسة المؤسسة.
- راجع Parent Process وCommand Line.
- استخدم Constrained Language Mode عند ملاءمته.
- طبّق Application Control.
- راقب الاتصالات الخارجة والسلوك غير المعتاد.

---

# 24. Assembling the Pieces: Penetration Test Breakdown

الفصل ده بيربط كل المهارات ببعض. الاختبار الحقيقي مش قائمة Tools؛ هو عملية منظمة بتبدأ من فهم النطاق وتنتهي بتقرير مفهوم.

## Workflow كامل

```mermaid
flowchart TD
 A[Rules of Engagement] --> B[Information Gathering]
 B --> C[Service Enumeration]
 C --> D[Manual Analysis]
 D --> E[Prioritize Findings]
 E --> F[Safe Validation]
 F --> G[Impact and Evidence]
 G --> H[Report]
 H --> I[Remediation]
 I --> J[Retest]
```

## إزاي تفكر؟

- عندك معلومة؟ اسأل جت منين وهل موثوقة؟
- عندك Port مفتوح؟ حدد الخدمة، مش مجرد رقم المنفذ.
- عندك Version؟ قارنها بمصدر موثوق.
- عندك Finding؟ تحقق من شروطه.
- عندك وصول؟ قيّم الصلاحيات والنطاق من غير توسيع غير مصرح.
- عندك نتيجة؟ اكتب دليل قابل للتكرار بشكل آمن.

## شكل التقرير

1. Executive Summary.
2. Scope and Methodology.
3. Findings Summary.
4. Technical Details.
5. Evidence.
6. Impact.
7. Remediation.
8. Limitations.
9. Retest Results.

## نموذج Finding

- **Title:** اسم واضح للمشكلة.
- **Severity:** التقييم وسببه.
- **Affected Asset:** الأصل المتأثر.
- **Description:** شرح المشكلة.
- **Impact:** التأثير الواقعي.
- **Evidence:** دليل مختصر بعد إخفاء البيانات الحساسة.
- **Remediation:** خطوات إصلاح عملية.
- **References:** مصادر موثوقة.

---

# 25. Trying Harder: The Labs

## المقصود بـ Trying Harder

مش إنك تفضل تجرب عشوائي. المقصود إنك تتعامل مع المشكلة بمنهجية، وتربط المعلومات ببعض، وتراجع فرضياتك بدل ما تعتمد على أول Tool Output.

## طريقة تدوين كل Lab

| العنصر | تكتب إيه؟ |
| --- | --- |
| Lab Name | اسم الجهاز أو التمرين |
| Date | تاريخ الحل |
| Objective | المطلوب |
| Initial Observations | الملاحظات الأولى |
| Enumeration | الخدمات والمعلومات |
| Hypotheses | الفرضيات |
| Validation | إزاي اتحققت بشكل آمن |
| Lessons Learned | إيه اللي اتعلمته |
| References | مصادر رجعت لها |

## لما تتعطل

1. ارجع للـ Scope والهدف.
2. راجع الملاحظات من البداية.
3. اتأكد إنك فاهم كل خدمة ظهرت.
4. افصل بين الحقائق والفرضيات.
5. راجع الـ Documentation.
6. خُد Break قصيرة لو تركيزك قل.
7. بعد الحل، اكتب ملخص يشرح *ليه* الطريقة نجحت.

## أهم قاعدة

ما تنقلش Write-up من غير فهم. لو شفت حل، اقفله وحاول تعيد شرح الفكرة بكلامك، وبعدها جرّب نفس المفهوم في تمرين مختلف ومصرح.

---

# 26. منهجية الشغل والتوثيق

## Notes Template

```markdown
# Lab Name

## Scope
- Authorized target:
- Allowed actions:
- Restrictions:

## Initial Recon
- Observations:
- Open questions:

## Enumeration
- Service:
- Evidence:
- What it means:

## Analysis
- Hypothesis:
- Why I think so:
- What would disprove it:

## Validation
- Lab-only validation:
- Result:

## Lessons Learned
- New concept:
- Mistake:
- How to recognize it next time:

## References
- Official documentation:
- Research:
```

## Checklist قبل ما تقفل أي Lab

- [ ]  فاهم الهدف والنطاق.
- [ ]  سجلت المعلومات المهمة.
- [ ]  فرّقت بين المؤكد والمحتمل.
- [ ]  فهمت سبب المشكلة.
- [ ]  سجلت الأثر.
- [ ]  كتبت طريقة الإصلاح.
- [ ]  قدرت تشرح الحل من غير الرجوع للـ Write-up.

---

# 27. Glossary

| Term | شرح سريع |
| --- | --- |
| Reconnaissance | جمع معلومات أولية |
| Enumeration | استخراج تفاصيل عن خدمة أو نظام |
| Attack Surface | نقاط التفاعل والدخول المتاحة |
| Scope | حدود الاختبار المسموح |
| Exploit | استغلال ضعف |
| Payload | وظيفة تُنفذ ضمن سيناريو اختبار |
| Shell | واجهة أوامر |
| Reverse Connection | اتصال يبدأ من الطرف البعيد باتجاه جهاز آخر |
| Bind Connection | خدمة تستقبل اتصالًا واردًا |
| Privilege Escalation | رفع مستوى الصلاحيات |
| Pivoting | استخدام جهاز وسيط للوصول لشبكة مصرح بها |
| Tunneling | تمرير اتصال داخل قناة أخرى |
| Lateral Movement | انتقال بين أنظمة داخل بيئة |
| Hash | بصمة ناتجة عن دالة Hash |
| Salt | قيمة إضافية فريدة مع Password Hash |
| Kerberos | بروتوكول مصادقة يعتمد على Tickets |
| LDAP | بروتوكول للتعامل مع Directory Services |
| Domain Controller | خادم إدارة ومصادقة الدومين |
| GPO | سياسات وإعدادات Windows داخل الدومين |
| False Positive | تنبيه غير صحيح |
| Remediation | معالجة المشكلة |
| Retest | إعادة الاختبار بعد الإصلاح |

---

## مراجع للمراجعة

- OffSec — PEN-200 / PWK course information.
- OffSec Course Catalog 2022.
- Microsoft Learn — Windows, PowerShell, Active Directory documentation.
- Kali Linux Documentation.
- Nmap Reference Guide.
- Wireshark User’s Guide.
- OWASP Web Security Testing Guide.
- MITRE CWE and CVE resources.
