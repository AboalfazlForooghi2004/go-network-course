# برنامه شخصی Skill-up — Go & Network Engineering

**وضعیت:** نسخه اولیه بر اساس چهار بخش مصاحبه فنی، 2026-12-26. امتیازها صرفاً تخمینی‌اند و معادل آزمون عملی نیستند.

## هدف

توسعه مهارت **Network Automation & Infrastructure Engineering** بر پایه تجربه Linux/OVS/Firewall، با Go به‌عنوان زبان اصلی. در مراحل بعد، اتصال ایمن ابزارهای شبکه به AI و Agentic Workflows.

## یافته‌های مصاحبه

| حوزه | امتیاز تخمینی | نکته کلیدی |
|---|---:|---|
| Network Fundamentals | 64% | در VLAN/Route بهتر؛ نیاز به تمرین TCP troubleshooting |
| Linux & Kernel Networking | 70% | تجربه عملی Namespace/OVS/GENEVE؛ نیاز به Kernel Packet Flow |
| Firewall, Routing & SDN | 50% | مرور Conntrack/NAT/ECMP، BGP و EVPN |
| Programming & Automation | 54% | ایده عملی خوب، اما مبانی Map/Slice، HTTP، Git و تست باید تقویت شود |
| Kubernetes, AI, System Design, English | ارزیابی نشده | پس از آزمون اختصاصی بازتنظیم شود |

**نکته:** این اعداد تقریبی‌اند و نباید به‌عنوان معیار مهارت مستقل یا سطح شغلی قطعی تفسیر شوند.

## روش منعطف

- روز شلوغ: 20–30 دقیقه مرور یا یک تمرین کوچک.
- روز معمولی: 60–120 دقیقه آموزش و تمرین.
- روز پربازده: زمان بیشتر، با استراحت؛ هیچ نیازی به جبران اجباری نیست.
- معیار عبور: **توضیح مفهوم، کدنویسی مستقل، تست، مدیریت خطا و Commit**.
- پروژه‌های آماده‌شده توسط AI بدون توانایی توضیح/اصلاح مستقل، به‌عنوان یادگیری کامل محسوب نمی‌شوند.
- زمان‌بندی «هفته» در Roadmap اصلی صرفاً پیشنهاد ترتیب است؛ هر مرحله می‌تواند کوتاه‌تر یا بلندتر شود.

## فازهای مهارتی (ترتیب، نه مهلت)

| فاز | تمرکز | خروجی قابل سنجش |
|---|---|---|
| A. Go Basics | variables, types, for, if, functions, slice, map, struct | Network Target CLI با ورودی و خطای معتبر |
| B. Go Engineering | errors, testing, files, JSON, HTTP, Git, idempotency | IP/CIDR validator با unit tests |
| C. Linux Networking | ARP, TCP, routing, conntrack, NAT, namespace, packet tracing | گزارش Packet Flow و Lab مستند |
| D. Concurrent Networking | TCP/UDP, timeout, context, worker pool | Connectivity checker با حد هم‌زمانی و cancellation |
| E. Routing & SDN | BGP/OSPF, ECMP, FRR, VRF, OVS, GENEVE, EVPN | توپولوژی آزمایشگاهی و عیب‌یابی مبتنی بر شواهد |
| F. Production Tools | Netlink, DNS, HTTP API, CI, metrics, logging | Network Diagnostics CLI/Agent صرفاً خواندنی |
| G. Cloud Native & AI | بعد از ارزیابی تکمیلی | مسیر جداگانه با آزمایشگاه امن |

برای جلوگیری از پراکندگی، در شروع **Go و مرور شبکه مرتبط با همان تمرین** را با هم پیش می‌بریم. نیازی به مطالعه عمیق همه مباحث در یک روز نیست.

## الگوی یک جلسه

1. تعریف مسئله عملی و معیار قبولی.
2. توضیح مفهوم و مثال کوچک (بدون تحویل جواب نهایی تمرین).
3. تلاش مستقل و ثبت پرسش‌ها.
4. اجرای کد/آزمایش در محیط ایزوله.
5. مرور اشکالات، تست و بازآرایی کد.
6. Commit کوچک و یک پاراگراف توضیح آموخته‌ها.

## معیار عبور از هر فاز

- بتوانی **چرا و چگونه** کد را با زبان خودت توضیح بدهی.
- حالت عادی و دست‌کم دو حالت خطا تست شده باشد.
- کد با `gofmt` قالب‌بندی شود و `go test ./...` برای بسته‌های مربوطه موفق باشد.
- بدون کپی جواب، تغییر کوچک جدید را مستقل انجام دهی.
- خروجی و محدودیت‌ها در Markdown ثبت شوند.

## ایمنی آزمایشگاه

- عملیات مشاهده و مانیتورینگ در حد دسترسی لازم و با Timeout اجرا شوند.
- تغییر Route، Rule، NAT، OVS یا Interface **فقط در Network Namespace یا Lab اختصاصی**.
- قبل از تغییرات، وضعیت اولیه، دستور بازگشت و روش تأیید را مشخص کن.
- هر تغییر واقعی محیط تولیدی نیازمند مجوز جداگانه است.

## تمرین اول

به [LESSON-001.md](lessons/LESSON-001.md) برو. هدف، ساخت یک برنامه کوچک و کاملاً مستقل برای مدل‌سازی Host، Port و Protocol است. این نقطه شروع آگاهانه ساده انتخاب شده تا حلقه یادگیری/تست/Commit ایجاد شود.

## منابع رایگان

- [A Tour of Go](https://go.dev/tour/)
- [Go by Example](https://gobyexample.com/)
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/)
- [Go Documentation](https://go.dev/doc/)
- [Linux Kernel Networking Docs](https://docs.kernel.org/networking/)
- [FRRouting Documentation](https://docs.frrouting.org/)

## ثبت پیشرفت

در انتهای هر جلسه، با این قالب یک یادداشت یا Issue Comment ثبت کن:

```text
Lesson:
What I implemented:
What I understood without AI:
Tests / evidence:
Where I got stuck:
Next independent step:
```

**اصل:** سرعت متغیر است، اما شواهد یادگیری باید واقعی باشند.
