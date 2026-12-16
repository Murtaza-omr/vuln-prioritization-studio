# استوديو أولويات الثغرات — KEV + EPSS + CVSS | Vulnerability Prioritization Studio

**المبرمج مرتضى | Programmer Mortada**

🔗 المعاينة الحية | Live preview: https://murtaza-omr.github.io/vuln-prioritization-studio/
📦 المستودع | Repository: https://github.com/Murtaza-omr/vuln-prioritization-studio

## العربية

مشروع أمن سيبراني دفاعي تحليلي حقيقي: رتّب إصلاح الثغرات بما يُستغَل فعلياً لا برقم الخطورة وحده — فكرة راسخة في أمريكا وأوروبا (CISA KEV + FIRST EPSS) ونادرة بالعربية في الشرق الأوسط.

- **كتالوج CISA KEV الحي**: الثغرات المستغَلّة فعلياً في الواقع، يُجلب من CISA (أو مرآة cisagov على GitHub، أو ملف JSON ترفعه بنفسك)، مع بحث بالمورّد/المنتج/الCVE وفلترة الفدية والأحدث والمتجاوز لاستحقاق CISA.
- **EPSS من FIRST**: احتمال استغلال كل CVE خلال 30 يوماً، يُجلب حياً من `api.first.org`.
- **حاسبة CVSS 3.1 رسمية كاملة**: الدرجة الأساسية من المقاييس الثمانية + توليد وقراءة المتجه + تطبيق على ثغراتك.
- **درجة أولوية شفافة من 100**: KEV ‏35 + فدية 10 + EPSS حتى 30 + CVSS حتى 15 + تعرّض حتى 6 + أهمية أصل حتى 4، وأولويات P1–P4 بمهل SLA ‏(3/14/30/90 يوماً) وتنبيه تأخير.
- **لوحة تحكم حية بارزة**: مؤشرات ورسوم (أولويات، توزيع EPSS، مورّدون، سنوات) محسوبة من بياناتك الفعلية.
- **استيراد** أي نص فيه CVE أو CSV من ماسحك، دمج المكرر، حالات (مفتوحة/مخفَّفة/مُصلَحة/مقبولة)، تصدير خطة الإصلاح CSV/JSON أو نسخها، طباعة.
- **صابونة AI 🔴** داخل المشروع: تجيب محلياً عن ثغراتك الحالية والمشروع، والأسئلة العامة عبر خدمة صابونة — بلا أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR، تصميم زجاجي حديث بأنيميشن وأيقونات متحركة، يعمل على الهاتف، وبيانات أصولك لا تغادر متصفحك (localStorage)؛ يخرج فقط معرفات CVE لجلب EPSS وطلب كتالوج KEV العام.

### طريقة الاستخدام
1. الصق معرفات CVE من ماسحك أو تقريرك في تبويب «فرز الثغرات» (أو ارفع CSV بأعمدة `cve,asset,exposure,criticality,cvss`)، أو أضف ثغرة واحدة مع أصلها وتعرّضها وأهميتها.
2. اضغط **«إثراء حي: KEV + EPSS»** — تُطابَق ثغراتك مع كتالوج CISA وتُجلب احتمالات EPSS.
3. اعمل بترتيب الأولوية: P1 خلال 3 أيام، P2 خلال 14، P3 خلال 30، P4 خلال 90 — وراقب تنبيهات تجاوز SLA في اللوحة.
4. ابحث في تبويب «كتالوج KEV الحي» عن مورّدين ومنتجات تستخدمها وأضف ما يخصك.
5. احسب CVSS 3.1 من تبويبه وطبّقه على ثغراتك، ثم صدّر خطة الإصلاح من تبويب التقرير.

> ملاحظة صدق: غياب CVE عن KEV لا يعني أنها آمنة — KEV قائمة محافظة للاستغلال المؤكد فقط، وEPSS احتمال لا يقين، وتواريخ استحقاق KEV التزام للوكالات الفيدرالية الأمريكية وتُعرض كمرجع.

## English

A real defensive cybersecurity analytics project: patch in the order attackers actually exploit, not by severity alone — the CISA KEV + FIRST EPSS approach established in the US and Europe, rare in Arabic in the Middle East.

- **Live CISA KEV catalog**: known-exploited vulnerabilities fetched from CISA (or the cisagov GitHub mirror, or a JSON file you upload), searchable by vendor/product/CVE with ransomware/recent/past-due filters.
- **EPSS from FIRST**: 30-day exploitation probability per CVE, fetched live from `api.first.org`.
- **Full official CVSS 3.1 calculator**: base score from all eight metrics, vector generation/parsing, apply to your CVEs.
- **Transparent 100-point priority score**: KEV 35 + ransomware 10 + EPSS up to 30 + CVSS up to 15 + exposure up to 6 + asset criticality up to 4; P1–P4 with 3/14/30/90-day SLAs and overdue alerts.
- **Prominent live dashboard**: indicators and charts (priorities, EPSS distribution, vendors, years) computed from your actual data.
- **Import** any text containing CVE IDs or scanner CSV, duplicate merging, statuses (open/mitigated/patched/risk-accepted), export the remediation plan as CSV/JSON or copy it, print.
- **Sabouna AI 🔴** inside the project: answers locally about your current vulnerabilities and the project; general questions go through the Sabouna service — no API key from you, ever.
- Fully bilingual Arabic RTL / English LTR, modern glass design with real animation and animated icons, phone-friendly; your asset data never leaves your browser (localStorage) — only CVE IDs go out for EPSS plus the public KEV catalog request.

### How to use
1. Paste CVE IDs from your scanner or report in the Triage tab (or upload CSV with `cve,asset,exposure,criticality,cvss` columns), or add one vulnerability with its asset, exposure and criticality.
2. Press **“Live enrich: KEV + EPSS”** — your CVEs are matched against the CISA catalog and EPSS probabilities are fetched.
3. Work the priority order: P1 within 3 days, P2 within 14, P3 within 30, P4 within 90 — watch SLA-overdue alerts on the dashboard.
4. Search the Live KEV catalog tab for vendors and products you run and add what affects you.
5. Compute CVSS 3.1 in its tab and apply it to your CVEs, then export the remediation plan from the Report tab.

> Honesty note: absence from KEV does not mean safe — KEV is a conservative confirmed-exploitation list, EPSS is a probability not a certainty, and KEV due dates bind US federal agencies and are shown as a reference.

---
**المبرمج مرتضى | Programmer Mortada** — مشروع من برنامج المشاريع اليومية: 10 مشاريع حقيقية كل يوم.
