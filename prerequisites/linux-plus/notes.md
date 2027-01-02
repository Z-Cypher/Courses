# Linux+ · ملاحظات الكورس

**المصدر:** 23 صفحة من ملاحظاتك المكتوبة بخط إيدك، من Unit 1 لحد Unit 13.

**إزاي الكتاب ده متقسم:**

- كل كلامك مكتوب زي ما هو، بنفس صياغتك ونفس عربيتك، من غير أي إعادة صياغة.
- أي معلومة غلط في ملاحظاتك، صحّحتها في مكانها وبترقيم متسلسل، وكلها مجموعة في **ملحق أ** بالشكل: الأصل ← التصحيح.
- أي وحدة أو جزء إنت كتبته عنوان بس أو سيبته ناقص، كمّلته في صندوق مكتوب عليه **إضافة (مش من ملاحظاتك)**، وكل الإضافات متجمعة في **ملحق ب**.
- الترقيم في المتن هو اللي بيرجّعك للملحقين.

## Unit 1 · مقدمة

**إيه هو لينكس؟**

لينكس هو نظام مفتوح المصدر مبني على الـ Kernel، وبيدير الموارد اللي في الجهاز (البروسيسور، الذاكرة، والهارد ديسك)، وبيشتغل على الأجهزة اللي فيها بروسيسور (زي الكمبيوترات والموبايلات والسيرفرات).

**أهم التوزيعات**

| التوزيعة | الجمهور |
| --- | --- |
| Ubuntu | جماهيري |
| Red Hat | شركات |
| Fedora | جماهيري |
| Debian | حر |

Note: Ubuntu From Debian متفرع.

**File System · أنواع الملفات في لينكس** [تصحيح 1]

1. EXT2
2. EXT3
3. EXT4
4. JFS

:::fix 1 · «أنواع الملفات» في لينكس
**اللي مكتوب:** File System · أنواع الملفات في لينكس.

**الصح:** EXT2 و EXT3 و EXT4 و JFS دي **أنظمة ملفات (File Systems)** مش أنواع ملفات. نظام الملفات هو الطريقة اللي الهارد بيتقسم بيها وبيتخزن عليها الملفات، وإنواع الملفات حاجة تانية خالص (زي الملف العادي، الفولدر، الـ device، والـ link).
:::

:::add 1 · عيلتين التوزيعات
**إضافة (مش من ملاحظاتك):**

كل التوزيعات اللي فوق بتتقسم لعيلتين، والفرق بينهم في شكل الحزمة وأداة التثبيت:

| العيلة | التوزيعات | شكل الحزمة | مدير الحزم |
| --- | --- | --- | --- |
| Debian | Debian, Ubuntu | `.deb` | apt / dpkg |
| Red Hat | Red Hat, Fedora, CentOS | `.rpm` | dnf / yum / rpm |

- Ubuntu متفرع من Debian، وعشان كده بياخد نفس شكل الحزمة `.deb`.
- Fedora هي التوزيعة التجريبية اللي بتسبق Red Hat، وRed Hat هي النسخة المدفوعة للشركات.
:::

## Unit 2 · User Interface

**الـ User Interface**

الـ User Interface هي اللي بتخلي الـ user يتعامل مع الجهاز، وبتتعامل مع الجهاز بطريقتين: Shell أو X Window.

الـ X Window هي اللي بتعرض الـ GUI على الشاشة.

**Desktop Environment**

الـ Desktop Environment هي اللي بتوفر الـ GUI والـ features اللي بتظهر للمستخدم.

Gnome هو الـ Default GUI في Debian, Ubuntu, Fedora.

1. Metacity
2. Nautilus → file manager
3. Firefox
4. Evolution
5. Gnome Terminal

:::fix 2 · أسماء البرامج
**اللي مكتوب:** MetaCity, Nautilis, FileFox.

**الصح:** الأسماء الصح هي **Metacity** (مدير الشبابيك)، **Nautilus** (مدير الملفات في GNOME)، و**Firefox** (المتصفح). الاسم الغلط مش هيتنفذ ولا هتلاقيه لو دورت عليه.
:::

**Multitasking**

لينكس هو نظام Multitasking OS، يعني بيقدر يشغل أكتر من عملية في نفس الوقت.

**Types of shell**

- Bash
- Tc shell
- Z shell

Bash هو الـ Default shell في كل التوزيعات. [تصحيح 3]

:::fix 3 · هل Bash هو الـ Default دايماً؟
**اللي مكتوب:** Bash هو الـ Default shell في كل التوزيعات.

**الصح:** Bash هو الـ Default login shell في **أغلب** التوزيعات (Ubuntu, Debian, Fedora, RHEL)، بس مش في كلها. الـ `/bin/sh` في Debian وUbuntu مش Bash، هو **dash** (نسخة أخف وأسرع)، وكمان فيه توزيعات بتستخدم zsh أو غيرها كـ default. يعني Bash هو الأشهر، مش القانون.
:::

:::fix 4 · اسم الـ shell
**اللي مكتوب:** Tc shell, Z shell.

**الصح:** أسماء الأوامر الحقيقية هي **tcsh** و **zsh**، والاسم الكامل: `tcsh` (TENEX C shell) و `zsh` (Z shell). لو كتبت `tc shell` في الترمنال مش هيتنفذ.
:::

**Shell in CLI**

| Command | -option | arguments |
| --- | --- | --- |
| What to do? | how to do | What to perform |

مثال:

```bash
ls -l /usr
```

**Shell metacharacters**

- `&&` AND
- `||` OR

:::add 2 · باقي الـ metacharacters والـ shell
**إضافة (مش من ملاحظاتك):**

- `;` بينفذ الأمر اللي بعده مهما كانت نتيجة اللي قبله.
- `|` pipe: بياخد output الأمر الأول ويحطه input للتاني.
- `>` و `>>` بيحولوا الـ output لملف (الأول بيمسح الملف، التاني بيضيف في آخره).
- `<` بياخد input من ملف.
- `*` و `?` wildcards للبحث في أسماء الملفات.

فين بيتحدد الـ shell بتاعك:

```bash
echo $SHELL          # الـ shell الحالي
cat /etc/shells      # كل الأصداف المتاحة على النظام
chsh -s /bin/bash    # تغيير الـ shell الافتراضي
```

## Unit 3 · File and Directory

**الـ File System في لينكس** هو المسؤول عن تنظيم الملفات في الـ Partition.

**Filesystem Hierarchy Standard**

```text
/
├── bin
├── dev ── mnt
├── dev
├── etc
├── home ── user1, user2
├── root
├── tmp
└── usr ── share, bin, local, X11
```

**أنواع الـ Directory**

| المسار | الوظيفة |
| --- | --- |
| `/` | الروت، وده اللي فيه كل الملفات |
| `/bin` | فيه الـ Command بتاعة الـ system |
| `/sbin` | فيه أوامر اللي بيتم [تصحيح 5] |
| `/boot` | فيه ملفات الـ Boot اللي بتعمل الـ system |
| `/dev` | devices, partitions |
| `/etc` | ملفات الـ Computer Configuration |
| `/home` | بيحتوي على ملفات وبروفايلات اليوزرز (الآمن) |
| `/root` | الأم |
| `/lib` | مكتبات ضرورية لتشغيل النظام |
| `/mnt` | نقط التحميل (mount) |
| `/tmp` | ملفات مؤقتة |
| `/var` | ملفات متغيرة زي الـ logs |
| `/usr` | برامج وتطبيقات الـ user (مش ملفات اليوزر نفسه) |
| `/media` | ملفات الـ Floppy, CD |

:::fix 5 · أوامر `/sbin`
**اللي مكتوب:** `/sbin` · فيه أوامر اللي بيتم.

**الصح:** الـ `/sbin` فيه **أوامر إدارة النظام (system binaries)** اللي بيستخدمها الـ root، زي `fdisk` و `fsck` و `reboot` و `iptables`. الفرق بينه وبين `/bin` إن `/bin` فيه الأوامر اللي أي user عادي بيحتاجها، و `/sbin` فيها أوامر الإدارة اللي محتاجة صلاحية root.
:::

:::add 3 · باقي مجلدات النظام والـ mounting
**إضافة (مش من ملاحظاتك):**

مجلدات أساسية ناقصة من القايمة:

| المسار | الوظيفة |
| --- | --- |
| `/opt` | برامج إضافية بتتثبت لوحدها (third-party) |
| `/proc` | ملفات وهمية بيعرض فيها الـ kernel معلومات النظام الحية |
| `/sys` | معلومات الأجهزة والـ kernel |
| `/srv` | بيانات الخدمات زي الويب والـ FTP |
| `/lost+found` | ملفات اتلقت بعد check للهارد |

الـ mounting بأوامر:

```bash
mount /dev/sdb1 /mnt/usb     # تحميل partition على نقطة تحميل
umount /mnt/usb              # فك التحميل
df -h                        # المساحات المتاحة والـ mount points
lsblk                        # كل الهاردات والـ partitions
```

**Managing directories**

- Creating: `mkdir`
- Deleting: `rmdir`
- Renaming: `mv`

**Files and directory**

| الأمر | الوظيفة |
| --- | --- |
| `touch` | create an empty file |
| `cat` | show content |
| `tee` | create file to write [تصحيح 6] |
| `cp` | copy content |

:::fix 6 · `tee` مش محرر
**اللي مكتوب:** `tee` → create file to write.

**الصح:** `tee` مش بيفتح ملف تكتب فيه زي المحرر. هو بياخد اللي جاي من الـ input (غالباً من pipe) وبيحطه **في الملف وفي الشاشة في نفس الوقت**. مثال:

```bash
ls -l | tee list.txt
```

الأمر ده بيعرض النتيجة على الشاشة وفي نفس الوقت بيكتبها في `list.txt`. لو عايز تنشئ ملف فاضي استخدم `touch`.
:::

**File information commands**

| الأمر | الوظيفة |
| --- | --- |
| `file` | بيبين نوع الملفات زي txt وخلافه |
| `stat` | بيبين معلومات عن الملف (تاريخ التعديل والوصول) |
| `test` | بيتخدم في scripting |

**Finding files**

| الأمر | الوظيفة |
| --- | --- |
| `find` | بيدور على ملفات معينة النوع |
| `which` | [إضافة 4] |
| `locate` | بيدور في الداتابيز اللي فيها الملفات |
| `whereis` | [إضافة 4] |

:::add 4 · `which` و `whereis`
**إضافة (مش من ملاحظاتك):**

- `which` بيدور على مسار الأمر نفسه اللي بيتنفذ لما تكتبه في الترمنال (بيعتمد على الـ PATH).
- `whereis` بيدور على الأمر ومعاه الـ binary والـ manual page والـ source لو موجودين.
- `locate` سريع جداً لأنه بيدور في داتابيز جاهزة، والداتابيز دي لازم تتحدث بأمر `updatedb`، وإلا مش هيلاقي الملفات الجديدة.

```bash
which ls
whereis ls
find /home -name "*.txt"
locate notes.pdf
```

**Mounting Volumes**

الـ Mount باختصار بيخلي جهاز خارجي اللي بيتم توصيله يتشاف كأنه فولدر جوه الـ file system، وده بيتم في حتة في الـ file system بتسمى الـ mounting point، وملفات الفولدر المكان اللي هي موجودة فيه الـ mounting point.

## Unit 4 · System Administration

في لينكس لما بتعمل Create user بيخش في الـ Built-in group وده بيبقى اسمه primary group بتاعه.

**الـ Permissions**

ملفات ودلائل بتتمثل بثلاث مجموعات من الأذونات:

| `rwx` | `rw-` | `r--` |
| --- | --- | --- |
| The creator | primary group | others |

- `r` Read = 4
- `w` Write = 2
- `x` Execute = 1

Note: في لينكس الـ Default permissions للـ files = 777، وللـ Directory = 666. [تصحيح 7]

:::fix 7 · الـ Default permissions (أهم تصحيح في الكتاب)
**اللي مكتوب:** الـ Default permissions للـ files = 777، وللـ Directory = 666.

**الصح:** العكس تماماً. قبل أي `umask`:

- **الملفات = 666** (read و write للكل، من غير execute، لأن الملف مش برنامج يتنفذ).
- **الدلائل = 777** (لازم execute عشان تقدر تدخل جواها).

واللي بيظهر فعلياً على النظام بعد الـ `umask` الافتراضي (022):

- الملفات = **644** (`rw-r--r--`)
- الدلائل = **755** (`rwxr-xr-x`)

خلاصة تحفظها: الملف بيمنع الـ execute، والدليل بيديه للكل. لو عكستهم هتخلي كل ملف على النظام قابل للتنفيذ، وده ثغرة أمنية حقيقية مش غلطة شكلية.
:::

**Special permissions**

| SUID | SGID | Sticky bit |
| --- | --- | --- |
| = 4 | = 2 | = 1 |

**Add user**

`adduser` → `useradd`

ملف `/etc/adduser.conf` هو الملف اللي فيه الـ Default settings اللي بيضيفها للـ user الجديد. [تصحيح 8]

:::fix 8 · ملف الإعدادات الافتراضية
**اللي مكتوب:** `/etc/adduser.conf` هو الملف اللي فيه الـ Default settings اللي بيضيفها للـ user الجديد.

**الصح:** الأمرين ليهم ملفات مختلفة:

- **`adduser`** (الأمر الودود في Debian/Ubuntu) بياخد إعداداته من `/etc/adduser.conf`.
- **`useradd`** (الأمر الأساسي في كل التوزيعات) بياخد إعداداته من **`/etc/default/useradd`** و **`/etc/login.defs`**.

يعني لو بتشتغل بـ `useradd`، الملف اللي بيتحكم في البيت الافتراضي والـ shell والـ UID range هو `/etc/default/useradd` و `/etc/login.defs`، مش `adduser.conf`.
:::

**Some commands**

| الأمر | الوظيفة |
| --- | --- |
| `chfn` | تغيير معلومات اليوزر |
| `chage` | تغيير الـ Password Policy |
| `usermod` | إضافة يوزر لمجموعة أو lock/unlock للحساب |
| `userdel` | مسح الـ user |
| `groupdel` | مسح الـ primary group [تصحيح 10] |
| `whoami` | بيعرض اليوزر الحالي [تصحيح 9] |
| `groups` | بيعرض الجروبات اللي انت فيها |
| `chown` | تغيير ملكية الملف |
| `chmod` | تغيير الـ permissions |

:::fix 9 · اسم الأمر
**اللي مكتوب:** `Whaomi`.

**الصح:** الأمر اسمه **`whoami`**. أي حرف غلط في اسم الأمر معناه `command not found`.
:::

:::fix 10 · `groupdel` والـ primary group
**اللي مكتوب:** `groupdel` · مسح الـ primary group.

**الصح:** `groupdel` بيمسح **جروب** من النظام، بس مش أي جروب: لو الجروب ده هو الـ primary group بتاع user موجود، الأمر بيرفض وبيقولك `cannot remove the primary group of user`. لازم الأول تغيّر الـ primary group بتاع اليوزر (`usermod -g`) أو تمسح اليوزر نفسه، وبعد كده تمسح الجروب.
:::

:::add 5 · umask والصلاحيات بالحروف وملفات المستخدمين
**إضافة (مش من ملاحظاتك):**

**umask** هو الرقم اللي بيتخصم من الـ default عشان يطلع الصلاحية النهائية:

```bash
umask            # بيعرض الـ umask الحالي، غالباً 022
umask 077        # ملفات تبقى 600 ودلائل 700
```

**chmod بالحروف** (أسهل من الأرقام في التعديل الجزئي):

```bash
chmod u+x script.sh      # صاحب الملف بس
chmod g-w file.txt       # الجروب
chmod o=r file.txt       # الآخرين: read بس
chmod -R 755 /var/www    # recursive
chmod 4755 /usr/bin/passwd   # SUID
chmod 1777 /tmp              # Sticky bit
```

**الملفات اللي بتخزن المستخدمين والجروبات:**

| الملف | فيه إيه |
| --- | --- |
| `/etc/passwd` | بيانات كل يوزر (اسم، UID، home، shell) |
| `/etc/shadow` | الباسوردات المشفرة وسياسة الصلاحية (root بس) |
| `/etc/group` | الجروبات وأعضاؤها |

**الـ special permissions معناها إيه:** SUID بيخلي البرنامج يشتغل بصلاحية صاحب الملف مش اللي شغله (`passwd` مثال كلاسيكي)، SGID في الدلائل بيخلي أي ملف جديد ياخد جروب الدليل، والـ Sticky bit بيمنع أي حد يمسح ملف مش بتاعه (زي `/tmp`).
:::

## Unit 5 · Application Management

**إيه هي أنواع البرامج في اللينكس**

1. **Binaries** · برامج جاهزة بتشتغل على OS معين.
2. **Source code** · مكتوب ولازم يتعملو compile.
3. **Packages** · برامج جاهزة وبتتوزع في شكل حزمة.

**امتدادات الحزم**

- `.deb` · التوزيعات اللي زي Debian
- `.rpm` · التوزيعات اللي زي Red Hat

**Package Manager**

بيعمل download/install للملف، وبيتأكد من الـ Meta data، وعشان كده هو بيعمل install للـ dependencies وبيتحقق منها.

**أشهر الـ Package managers**

| المدير | التوزيعات |
| --- | --- |
| APT | Debian/Ubuntu |
| RPM | Red Hat |
| YUM | RHEL/Centos [تصحيح 11] |

:::fix 11 · yum في RHEL و CentOS
**اللي مكتوب:** YUM → RHEL/Centos.

**الصح:** من RHEL 8 و CentOS 8 (و CentOS Stream)، المدير الرسمي بقى **dnf**، والـ `yum` لسه موجود بس كـ alias بيروح لـ `dnf`. لو بتذاكر لنسخة حديثة، اكتب `dnf install` مش `yum install`.
:::

**Installing software**

- Via GUI
- Via Command line

```bash
apt-get install package_name
dpkg -l package_name        # [تصحيح 12]
```

:::fix 12 · `dpkg -l` مش للتركيب
**اللي مكتوب:** `dpkg -l package_name` مكتوب تحت Installing software.

**الصح:** `dpkg -l` **بيعرض** الحزم المثبتة (list)، مش بيركّب حاجة. التركيب من ملف `.deb` بيتعمل بـ `dpkg -i`:

```bash
sudo dpkg -i package_name.deb   # تركيب
dpkg -l                          # عرض كل المثبت
dpkg -l | grep package_name      # البحث في المثبت
```
:::

**Removing software**

- Via GUI
- Via Command line

```bash
apt-get remove package_name
dkpg -r package name        # [تصحيح 13]
```

:::fix 13 · اسم الأمر وشرطته
**اللي مكتوب:** `dkpg -r package name`.

**الصح:** الأمر اسمه **`dpkg`** مش `dkpg`، والـ package بيبقى اسم واحد من غير مسافة:

```bash
sudo dpkg -r package_name
```

ولو عايز تمسح معاه ملفات الإعداد كمان: `sudo apt-get purge package_name`.
:::

:::add 6 · قبل التركيب وبعده
**إضافة (مش من ملاحظاتك):**

```bash
sudo apt update            # تحديث قايمة الحزم من الريبو (مش بيركّب حاجة)
sudo apt upgrade           # ترقية المثبت
apt search package_name    # البحث
apt show package_name      # تفاصيل الحزمة
sudo apt install ./file.deb   # تركيب ملف deb محلي مع الـ dependencies
sudo apt autoremove        # مسح الحزم اللي مبقاش ليها لازمة
```

- في عيلة Red Hat: `sudo dnf install package_name` و `sudo dnf remove package_name`.
- الريبو (المصدر اللي منه بتتجاب الحزم) في Debian/Ubuntu في `/etc/apt/sources.list` وفي `/etc/apt/sources.list.d/`، وفي Red Hat في `/etc/yum.repos.d/`.
- فيه أنواع حزم تانية زي `snap` و `flatpak`، بتحتوي البرنامج ومعاه كل مكتباته في حزمة واحدة مستقلة عن النظام.
:::

## Topic 6 · System Configuration

**Installing a new drive**

- select type
- select file system
- physical install
- partition
- mount the drive

**أنواع الهاردات (Disk drives)**

| النوع | الاسم |
| --- | --- |
| ATA/IDE (النوع القديم) | primary master: `/dev/hda` · primary slave: `/dev/hdb` |
| SCSI or SATA (النوع الجديد) | `/dev/sda` أول هارد · `/dev/sdb` تاني هارد |

:::fix 14 · أسماء هاردات IDE
**اللي مكتوب:** ATA/IDE → `/dev/hda`, `/dev/hdb`.

**الصح:** الأسماء `/dev/hd*` كانت للنوع القديم، بس الأنوية الحديثة (اللي بتستخدم libata) بتعامل كل الهاردات، حتى الـ PATA/IDE، على إنها SCSI، فبتظهر بـ **`/dev/sda`, `/dev/sdb`** كمان. يعني على أي نظام حديث هتلاقي `/dev/sda` مهما كان نوع الهارد، والـ `/dev/hd*` بقت نادرة جداً.
:::

**File system**

| Type | Journalling | Max | Notes |
| --- | --- | --- | --- |
| ext2 | No | 32TB | swap/flash drive |
| ext3 | Yes | 32TB | Default formatting [تصحيح 15] |
| ext4 | Yes | 1EB | New, not common [تصحيح 15] |
| JFS | Yes | 32PB | · |
| XFS | Yes | 8EB | High Performance |
| VFat | No | 2TB | flash drives |

:::fix 15 · ext3 و ext4 في الجدول
**اللي مكتوب:** ext3 = «Default formatting»، و ext4 = «New, not common».

**الصح:** الوضع انقلب: **ext4** هو الافتراضي على معظم التوزيعات الحالية (Debian, Ubuntu, Fedora)، و **ext3** بقى نظام قديم ومش بيتستخدم في التثبيتات الجديدة. الأرقام في الجدول صح (32TB و 1EB)، الغلط في وصف «الافتراضي» و«مش شائع».
:::

**Some commands**

| الأمر | الوظيفة |
| --- | --- |
| `fsck` | لعمل check للـ file sys |
| `e2fsck` | لعمل check و repair للملفات التالفة |
| `fdisk` | التقسيم والـ partitions |

Note: `/etc/fstab` · الملف ده فيه معلومات عن الهارد ديسك.

:::add 7 · من التقسيم للـ mount وللـ quotas
**إضافة (مش من ملاحظاتك):**

الخطوات بالأوامر بالترتيب:

```bash
lsblk                                  # تشوف الهارد الجديد اسمه إيه
sudo fdisk /dev/sdb                    # التقسيم (n جديد، w حفظ)
sudo mkfs.ext4 /dev/sdb1               # عمل file system
sudo mkdir /data                       # نقطة التحميل
sudo mount /dev/sdb1 /data             # تحميل
blkid /dev/sdb1                        # الـ UUID اللي هتحتاجه في fstab
df -h                                  # التأكد
```

سطر `/etc/fstab` بيبقى بالشكل ده (عشان التحميل يتم تلقائي بعد الـ reboot):

```text
UUID=xxxx-xxxx  /data  ext4  defaults  0  2
```

أوامر الـ quotas اللي بتكمل خطوات الـ 7 اللي في الصفحة الجاية:

```bash
quotacheck -cugm /data     # إنشاء ملفات الـ quota
quotaon /data              # تشغيل الـ quotas
edquota -u username        # تحديد soft و hard limit ليوزر
repquota -a                # تقرير بالاستهلاك
```

**Quotas**

هي إنك تحدد الـ quotas للـ users والـ groups عشان محدش يقدر يعدي الـ disk space اللي متحدد.

- Limit use of disk space
- user, group or both
- Soft limit
- Hard limit

**Enabling quotas**

1. log in as root
2. install quota package
3. create quota user file
4. edit `/etc/fstab`
5. run quota check
6. restart
7. run edquota

## Unit 7 · Processes

البرامج بتتحول لـ processes لما بتشتغل في الـ RAM، وبيبقى ليها وقت محدد.

- **Processes** · خاصة باليوزر
- **Daemons** · خاصة بالنظام

**Process IDs**

- **PID** · بيبقى ليه ID
- **PPID** → Parent process ID
- **The Init daemon (1)** · ده أول process بيتشغل في النظام

Note: في حاجة اسمها الـ kill بوقف الـ parent والـ child. [تصحيح 16]

:::fix 16 · قتل العملية الأب
**اللي مكتوب:** الـ kill بوقف الـ parent والـ child.

**الصح:** قتل العملية الأب **مش** بيوقف الـ child تلقائياً. الـ child بيبقى **orphan** وبيتبنى تاني على `init` (PID 1) وبيكمل شغل عادي. عشان تقتل العيلة كلها لازم تقتل الـ **process group**:

```bash
kill -- -PGID        # قتل كل العمليات في نفس الـ process group
pkill -P PID         # قتل الأبناء اللي أبوهم PID
```

والـ `kill` في الأصل بيبعت **signal** (الافتراضي `TERM` = 15)، والقتل الفوري بـ `kill -9` (SIGKILL).
:::

- **Foreground process** · لازم تخلص العملية عشان تقدر تشتغل
- **Background process** · بيشتغل في الخلفية

**Commands**

| الأمر | الوظيفة |
| --- | --- |
| `ps` | بيعرض الـ processes |
| `kill` | بيوقف عملية |
| `jobs` | بيعرض العمليات |
| `nice` | تحسين الـ PID [تصحيح 17] |
| `top` | واجهة تفاعلية لمعرفة الـ processes |

:::fix 17 · `nice` مش بيحسّن الـ PID
**اللي مكتوب:** `nice` · تحسين الـ PID.

**الصح:** `nice` مالوش علاقة بالـ PID خالص. هو بيغيّر **أولوية العملية (niceness)**، من -20 (أعلى أولوية) لحد +19 (أقل أولوية). الافتراضي 0، والقيمة الأعلى معناها العملية بقت أطيب على النظام وبتمشي أبطأ:

```bash
nice -n 10 command      # تشغيل بأولوية أقل
renice -n 5 -p PID      # تغيير أولوية عملية شغالة
```
:::

:::add 8 · إدارة العمليات بالكامل
**إضافة (مش من ملاحظاتك):**

```bash
ps aux                 # كل العمليات لكل المستخدمين
ps -ef --forest        # شجرة العمليات
top -u username        # عمليات يوزر معين
htop                   # نسخة أسهل من top
command &              # تشغيل في الخلفية
bg / fg                # تحويل شغال في الخلفية / إرجاعه للأمام
nohup command &        # يفضل شغال بعد خروجك من الترمنال
pstree -p              # شجرة العمليات بالـ PIDs
```

- الـ init في التوزيعات الحديثة بقى **systemd**، وبيبقى PID 1 برضه، وأوامره: `systemctl status service` و `systemctl restart service`.
- معلومات كل عملية موجودة في `/proc/<PID>/` (زي `/proc/1/status`).
:::

## Unit 8 · System Maintenance

**Compression**

هي عملية ضغط الملفات بتقليل حجمها عن طريق خوارزميات معينة.

1. **Lossless** · بيقلل الحجم من غير ما يقلل الجودة
2. **Lossy** · بيقلل الحجم والجودة

**Compression Ratio** · هو نسبة تقليل حجم الملف الأصلي.

**Compressed file type**

| file type | lossless/lossy |
| --- | --- |
| Zip | lossless |
| Gzip | lossless |
| GIF | lossless |
| PNG | lossless |
| JPEG | lossy |
| MP3 | lossy |

أول حاجة ضغط الملفات: `compress`, `gzip`.

**Backup commands**

| الأمر | الوظيفة |
| --- | --- |
| `cpio` | بيعمل باك أب للفولدر |
| `dd` | بيعمل باك أب للهارد |

**Scheduling commands**

| الأمر | الوظيفة |
| --- | --- |
| `at` | once |
| `cron` | repeatedly |

**Monitor commands**

| الأمر | الوظيفة |
| --- | --- |
| `mpstat` | إحصائيات البروسيسور |
| `top` | بيوضح الـ live processes |
| `sar` | تاريخ الأداء على فترات |
| `uptime` | الجهاز شغال من امتى |
| `free` | معلومات عن الرام |
| `vmstat` | إحصائيات الذاكرة والـ swap |

**Log files**

Note: `/etc/rsyslog.conf` · ملف بيقول للـ system يروح فين يحط اللوج.

| الملف | فيه إيه |
| --- | --- |
| `/var/log/messages` | بيعمل سجل لكل حاجة في النظام |
| `/var/log/auth.log` | بيعمل محاولات الدخول |
| `/var/log/boot.log` | بيسجل كل حاجة متعلقة بعملية الـ boot |
| `/var/log/apt/history.log` | بيسجل عمليات التثبيت والتحديث |
| `/var/log/httpd` | ملفات اللوج الخاصة بالـ Apache [تصحيح 18] |

:::fix 18 · مسار لوج Apache
**اللي مكتوب:** `/var/log/httpd` · ملفات اللوج الخاصة بالـ Apache.

**الصح:** المسار ده صح على عيلة Red Hat (RHEL/CentOS/Fedora). على Debian و Ubuntu المسار هو **`/var/log/apache2/`**. الاسم بيتحدد من التوزيعة مش من Apache نفسه.
:::

:::add 9 · tar و cron و journalctl
**إضافة (مش من ملاحظاتك):**

```bash
tar -czf backup.tar.gz /folder     # ضغط فولدر في ملف واحد
tar -xzf backup.tar.gz             # فك الضغط
tar -tzf backup.tar.gz             # عرض المحتوى من غير فك
rsync -av /source/ /dest/          # نسخ احتياطي متزامن
```

**cron** بيتحدد في 5 خانات: دقيقة، ساعة، يوم الشهر، الشهر، يوم الأسبوع:

```text
0 2 * * *  /usr/bin/backup.sh      # كل يوم 2 صباحاً
```

وتتعدل بأمر `crontab -e`، وتتشاهد بـ `crontab -l`. الـ `at` بيتحدد بـ `at 10:00 PM` وبعدها تكتب الأمر وتقفل بـ Ctrl+D.

**اللوج في التوزيعات الحديثة** بقى بيتم عبر systemd journal:

```bash
journalctl -b            # لوج آخر إقلاع
journalctl -u ssh       # لوج خدمة معينة
journalctl --since today
```
:::

## Unit 9 · Networking

في ملاحظاتك الصفحة دي فيها العنوان بس: **unit 9 · Networking**، ومفيش تحته أي محتوى.

:::add 10 · الوحدة 9 كاملة (الشبكة في لينكس)
**إضافة (مش من ملاحظاتك):**

الوحدة دي كانت عنوان من غير محتوى، فالمحتوى كله هنا إضافة، ومكتوب بنفس أسلوب باقي الملاحظات.

**إيه هو الـ Networking؟** هو إن الجهاز بيتكلم مع أجهزة تانية عن طريق كارت الشبكة (Network Interface)، وكل جهاز بياخد عنوان IP عشان يتعرف بيه على الشبكة.

**الأوامر الأساسية**

| الأمر | الوظيفة |
| --- | --- |
| `ip a` | بيعرض كل كروت الشبكة وعناوين الـ IP |
| `ip r` | جدول الـ routing (البوابة الافتراضية) |
| `ping` | بيختبر إن الجهاز التاني واصل |
| `ss -tulpn` | البورتات المفتوحة والخدمات اللي سامعة عليها |
| `nmcli` | إدارة الشبكة من الـ command line |
| `hostname -I` | عنوان الجهاز الحالي |

**ملفات الإعداد المهمة**

| الملف | فيه إيه |
| --- | --- |
| `/etc/hosts` | ربط أسماء الأجهزة بالـ IPs محلياً (زي اللي عملناه في NFS) |
| `/etc/resolv.conf` | سيرفرات الـ DNS |
| `/etc/network/interfaces` | إعداد الشبكة في Debian القديم |
| `/etc/sysconfig/network-scripts/` | إعداد الشبكة في Red Hat |
| `/etc/services` | أسماء الخدمات وأرقام البورتات |

**IP ثابت ولا DHCP؟** الـ DHCP بياخد العنوان تلقائي من الراوتر، والعنوان الثابت (Static) بيتكتب بإيدك. السيرفرات بتاخد static عشان عنوانها ما يتغيرش.

**البورتات اللي لازم تعرفها:** 22 SSH، 80 HTTP، 443 HTTPS، 53 DNS، 445 SMB، 2049 NFS.

**أوامر تشخيص سريعة:**

```bash
ip a                 # فيه IP ولا لأ
ping -c 4 8.8.8.8    # الإنترنت واصل ولا لأ
ip r                 # البوابة صح؟
ss -tulpn            # الخدمة سامعة على البورت؟
```

**SSH** هو أشهر طريقة للدخول على لينكس عن بعد:

```bash
ssh user@192.168.1.58
scp file.txt user@192.168.1.58:/home/user/
```
:::

## Unit 10 · Troubleshooting

**مراحل الـ boot بتاع لينكس**

| المرحلة | الوظيفة |
| --- | --- |
| 1- Post | بيتأكد إن الجهاز سليم |
| 2- MBR | بيحتوي على معلومات عن كيفية بدء التشغيل |
| 3- Boot loader | بيفك ضغط الـ Kernel |
| 4- Daemon loading | بيشغل الـ init |

GRUB: هو الأول في ترتيب مراحل التشغيل لينكس. [تصحيح 19]

:::fix 19 · مكان GRUB من مراحل الإقلاع
**اللي مكتوب:** GRUB هو الأول في ترتيب مراحل التشغيل.

**الصح:** GRUB هو **الـ Boot loader** نفسه، يعني المرحلة **التالتة** في الجدول اللي فوق، مش الأولى. الترتيب: POST بيفحص الهاردوير ← الـ MBR (أو EFI) بيلاقي الـ boot loader ← **GRUB** بيشتغل ويعرض القائمة ويحمّل الـ kernel ← الـ kernel بيشغّل الـ init. اللي بيبدأ العملية فعلاً هو الـ BIOS/UEFI في مرحلة الـ POST.
:::

**Runlevels**

هي مجموعة أوضاع مختلفة بيشتغل بيها النظام أثناء الإقلاع، وبتحدد إيه الخدمات اللي النظام بيشغلها.

| الرقم | الوضع |
| --- | --- |
| 0 | Halt · إيقاف التشغيل |
| 1 | single user Mode · تشغيل النظام بوضع آمن |
| 2 | multi user · تشغيل النظام بوضع multi user |
| 3 | full multi user |
| 4 | unused |
| 5 | graphical mode |
| 6 | Reboot |

:::add 11 · الـ runlevels في systemd
**إضافة (مش من ملاحظاتك):**

الـ runlevels لسه موجودة ومطلوبة في الامتحان، بس النظام الحديث بيشتغل بـ **systemd targets** والـ runlevels بقت مجرد أسماء بديلة ليها:

| Runlevel | systemd target |
| --- | --- |
| 0 | `poweroff.target` |
| 1 | `rescue.target` |
| 3 | `multi-user.target` |
| 5 | `graphical.target` |
| 6 | `reboot.target` |

```bash
systemctl get-default                 # الوضع الافتراضي
systemctl set-default multi-user.target
systemctl isolate rescue.target       # تغيير الوضع الآن
who -r                                # الوضع الحالي
```

وفي التشخيص: `journalctl -b -1` بيقرا لوج الإقلاع اللي فات، و `dmesg` بيعرض رسائل الـ kernel.
:::

**Maintenance · Root Password Recovery**

1. press arrow at GRUB menu
2. press `e` to edit
3. select Kernel line press `e`
4. add "single"
5. press enter
6. press `b` to boot entry
7. remount root file system as rw
8. use `passwd` to change password
9. restart as normal
10. confirm

## Unit 11 · File sharing

في الـ NFS هي خدمة بتخليك تشيرك folders على الشبكة مع الـ Files, Folders اللي على الشبكة.

**Configurations**

على جهاز الـ Debian في الترمنال:

```bash
vi /etc/hosts
192.168.1.58   fedora
```

على جهاز الـ Fedora في الترمنال:

```bash
vi /etc/hosts
192.168.1.57   Debian
```

وعلى النظامين: install NFS package.

**Important files**

| الملف | وظيفته |
| --- | --- |
| `/etc/exports` | الملف ده هو اللي بنحدد فيه الفولدرات اللي هنعملها share |
| `/etc/hosts.allow` | اللي مسموحله يعمل mount للفولدر [تصحيح 20] |
| `/etc/hosts.deny` | اللي ممنوع من الاتصال بالخدمة [تصحيح 20] |

:::fix 20 · مين بيسمح بالـ mount؟
**اللي مكتوب:** `/etc/hosts.allow` هو اللي مسموحله يعمل mount للفولدر.

**الصح:** التحكم في مين يعمل mount لفولدر NFS بيتحدد في **`/etc/exports`** نفسه، بالخيارات اللي جنب الفولدر:

```text
/shared 192.168.1.57(rw,sync,no_root_squash)
```

أما `/etc/hosts.allow` و `/etc/hosts.deny` فدول ملفات **TCP Wrappers**، بتتحكم في مين مسموحله **يتصل بالخدمة** من الأساس (بالـ IP أو اسم الجهاز)، مش في صلاحية الـ mount. يعني hosts.allow بيفتح الباب للاتصال، و exports هو اللي بيقول مين يقرا ومين يكتب.
:::

:::add 12 · أوامر NFS كاملة
**إضافة (مش من ملاحظاتك):**

على السيرفر (اللي بيعمل share):

```bash
sudo apt install nfs-kernel-server      # Debian/Ubuntu
sudo dnf install nfs-utils              # Fedora/RHEL
sudo mkdir -p /shared
sudo vi /etc/exports                    # /shared 192.168.1.57(rw,sync)
sudo exportfs -ra                       # إعادة قراءة الـ exports
sudo systemctl enable --now nfs-server
sudo exportfs -v                        # التأكد من المشاركات
```

على العميل (اللي بيعمل mount):

```bash
sudo apt install nfs-common
sudo mount -t nfs 192.168.1.58:/shared /mnt/nfs
showmount -e 192.168.1.58               # المشاركات المتاحة على السيرفر
```

وعشان يفضل mounted بعد الـ reboot، سطر في `/etc/fstab`:

```text
192.168.1.58:/shared  /mnt/nfs  nfs  defaults  0  0
```

ولو الاتصال مرفوض، أول حاجة تتأكد منها: الـ firewall (`2049` و `111`) والـ `/etc/exports`، وبعدها الـ hosts.allow.
:::

## Unit 12 · Remote desktop connection

في حاجتين للـ Remote desktop في لينكس: GUI عن بعد، و RDesktop.

**Samba**

هي خدمة بتخليك متوفر للويندوز تشيرك الملفات والطابعات اللي على لينكس.

**أهم المميزات**

- توفر الملفات والمجلدات لـ ويندوز.
- ممكن تعمل Domain أو Active Directory.

**الملفات والأوامر المهمة**

```bash
/etc/samba/smb.conf              # ملف الإعدادات الرئيسي
sudo apt install samba           # تثبيت الخدمة
sudo smbpasswd -a user           # إضافة يوزر
sudo systemctl restart smbd      # إعادة التشغيل
```

:::add 13 · الشير نفسه والـ remote desktop
**إضافة (مش من ملاحظاتك):**

الأوامر اللي فوق بتثبت الخدمة، بس الـ share نفسه بيتعرف جوه `/etc/samba/smb.conf`:

```text
[shared]
   path = /srv/shared
   browseable = yes
   read only = no
   valid users = user
```

وبعد التعديل: `sudo testparm` للتأكد من صحة الملف، و `sudo systemctl restart smbd`.

من جهاز ويندوز: `\\192.168.1.58\shared` في الـ File Explorer. ومن لينكس: `sudo mount -t cifs //192.168.1.58/shared /mnt/smb -o username=user`.

**الـ Remote desktop** (الجزء الأول من عنوان الوحدة):

```bash
sudo apt install xrdp          # سيرفر RDP على لينكس
sudo systemctl enable --now xrdp
```

وبعدها بتتصل من ويندوز بـ Remote Desktop Connection على بورت 3389. وبديل تاني هو VNC (`tigervnc-server`)، والعميل على لينكس زي `remmina` بيقدر يتصل بالاتنين.
:::

## Unit 13 · Security

**NIS:** هو نظام بيدير المعلومات المشتركة بين الأجهزة، بيخلي كل جهاز يقرا `/etc/passwd` من جهاز مركزي. الـ NIS Server بيخزن كل المعلومات.

**PAM:** هو إطار عمل (framework) لتوثيق موحد، يعني بيدير طريقة التوثيق لكل البرامج على النظام.

**LDAP:** هو بروتوكول بيتحكم في الوصول للدليل المركزي (central directory)، زي Active Directory في عالم ويندوز.

- إدارة مركزية
- التحكم في الوصول
- الدخول الموحد
- التوثيق في الشبكات

**RADIUS**

هو بروتوكول بيوثق مركزي، بيمشي على مبدأ AAA (Authentication, Authorization, Accounting)، ومبني على الـ network.

1. **Radius client** · الجهاز اللي بيطلب الـ access
2. **Radius server**
3. **database** · قاعدة بيانات مركزية

**Iptable**

هو الـ firewall اللي بيشتغل على الـ kernel، وبيتحكم في الـ packets اللي بتجيله.

1. filter table
2. NAT table
3. MANGLE table
4. [إضافة 14]

:::add 14 · الجدول الرابع وأوامر iptables
**إضافة (مش من ملاحظاتك):**

**الجدول الرابع هو `raw table`**، وده اللي بيتعامل مع الـ packets قبل ما يبدأ الـ connection tracking، وبيستخدم في حالات خاصة زي استثناء عنوان من الـ NAT.

| الجدول | بيشتغل في إيه |
| --- | --- |
| filter | السماح والمنع (INPUT, OUTPUT, FORWARD) |
| NAT | تحويل العناوين والبورتات (PREROUTING, POSTROUTING) |
| MANGLE | تعديل حقول الـ packet (TTL, TOS, MARK) |
| raw | قبل الـ connection tracking (PREROUTING, OUTPUT) |

أوامر عملية:

```bash
sudo iptables -L -n -v                       # عرض القواعد الحالية
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT    # السماح بـ SSH
sudo iptables -A INPUT -j DROP               # منع الباقي
sudo iptables-save > /etc/iptables/rules.v4  # حفظ القواعد
```

وفي التوزيعات الحديثة فيه طبقة أسهل فوق iptables: **ufw** في Ubuntu (`sudo ufw allow 22`) و **firewalld** في Red Hat (`sudo firewall-cmd --add-service=ssh --permanent`).

ومعاهم نظام تحكم في الصلاحيات: **SELinux** في Red Hat و **AppArmor** في Ubuntu/Debian، بيمنعوا البرنامج نفسه من الوصول لحاجة مش مسموح له بيها حتى لو شغال بـ root.
:::

## ملحق أ · التصحيحات

كل تصحيح في الكتاب بترقيمه، وأصله وتصحيحه هنا في مكان واحد.

| # | المكان | الأصل | التصحيح |
| --- | --- | --- | --- |
| 1 | Unit 1 | «File System · أنواع الملفات في لينكس» | دي أنظمة ملفات (File Systems) مش أنواع ملفات |
| 2 | Unit 2 | MetaCity, Nautilis, FileFox | Metacity, Nautilus, Firefox |
| 3 | Unit 2 | Bash هو الـ Default shell في كل التوزيعات | في أغلبها؛ `/bin/sh` في Debian/Ubuntu هو dash |
| 4 | Unit 2 | Tc shell, Z shell | أسماء الأوامر: `tcsh` و `zsh` |
| 5 | Unit 3 | `/sbin` · فيه أوامر اللي بيتم | أوامر إدارة النظام اللي بيستخدمها الـ root |
| 6 | Unit 3 | `tee` → create file to write | بياخد الـ input ويكتبه في الملف والشاشة مع بعض |
| 7 | Unit 4 | files = 777، Directory = 666 | الملفات 666 والدلائل 777 (وبعد umask: 644 و 755) |
| 8 | Unit 4 | `/etc/adduser.conf` فيه الـ default settings | لـ `adduser`؛ أما `useradd` فـ `/etc/default/useradd` و `/etc/login.defs` |
| 9 | Unit 4 | `Whaomi` | `whoami` |
| 10 | Unit 4 | `groupdel` · مسح الـ primary group | مش بيمسح جروب هو primary group ليوزر موجود |
| 11 | Unit 5 | YUM → RHEL/Centos | من RHEL 8 بقى `dnf` (و yum alias) |
| 12 | Unit 5 | `dpkg -l` تحت Installing software | `dpkg -i` للتركيب، و `dpkg -l` للعرض |
| 13 | Unit 5 | `dkpg -r package name` | `dpkg -r package_name` |
| 14 | Topic 6 | ATA/IDE → `/dev/hda`, `/dev/hdb` | الأنوية الحديثة بتعرضها `/dev/sda`, `/dev/sdb` |
| 15 | Topic 6 | ext3 = Default، ext4 = New, not common | ext4 هو الافتراضي، و ext3 قديم |
| 16 | Unit 7 | الـ kill بوقف الـ parent والـ child | الأب مش بيوقف الابن؛ الابن بيتبنى على init |
| 17 | Unit 7 | `nice` · تحسين الـ PID | بيغيّر أولوية العملية (niceness) |
| 18 | Unit 8 | `/var/log/httpd` للـ Apache | على Red Hat؛ وعلى Debian/Ubuntu `/var/log/apache2` |
| 19 | Unit 10 | GRUB هو الأول في مراحل التشغيل | GRUB هو الـ boot loader، المرحلة التالتة |
| 20 | Unit 11 | `/etc/hosts.allow` هو اللي بيسمح بالـ mount | الـ mount بيتحدد في `/etc/exports`؛ hosts.allow للاتصال |

## ملحق ب · الإضافات

كل صندوق مكتوب عليه «إضافة (مش من ملاحظاتك)» في الكتاب، متجمع هنا بالعنوان والمكان.

| # | المكان | الإضافة |
| --- | --- | --- |
| 1 | Unit 1 | عيلتين التوزيعات (Debian و Red Hat) وفرق الحزم |
| 2 | Unit 2 | باقي الـ shell metacharacters وملفات وأوامر الـ shell |
| 3 | Unit 3 | مجلدات النظام الناقصة وأوامر الـ mounting |
| 4 | Unit 3 | `which` و `whereis` |
| 5 | Unit 4 | umask والصلاحيات بالحروف وملفات المستخدمين |
| 6 | Unit 5 | أوامر apt و dnf والريبو و snap/flatpak |
| 7 | Topic 6 | من التقسيم للـ mount وللـ quotas بالأوامر |
| 8 | Unit 7 | إدارة العمليات كاملة و systemd |
| 9 | Unit 8 | tar و cron و journalctl |
| 10 | Unit 9 | **الوحدة كاملة** (الشبكة في لينكس) |
| 11 | Unit 10 | الـ runlevels في systemd |
| 12 | Unit 11 | أوامر NFS كاملة على السيرفر والعميل |
| 13 | Unit 12 | الشير في smb.conf والـ remote desktop (xrdp/VNC) |
| 14 | Unit 13 | الجدول الرابع raw وأوامر iptables و ufw/firewalld و SELinux |
