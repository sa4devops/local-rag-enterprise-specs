# عقد الشاشة — `admin.record_types` (Screen/Record-Type Builder)

```contract
id: screens.admin.record_types
version: 0.3
status: Candidate
owner: Specification Architect (SA-delegated)
since: 2026-07-19 (G1) — بذرة مشتقة؛ هدف FP-0001 (Retrofit)
delta: 2026-12-30 (R3 — `OD-R3-MIGRATE-1`) — ‏0.2 ⇒ 0.3: ترحيل إلى `SCREEN_CONTRACT_TEMPLATE.md` 1.4: ترتيب معلَن لكل سطح (§3-د) + إعلان مصدر البنية (§3-و) + أهداف عودة التركيز، ومنها المرجع المحلي `active_tab` للحوارين (§3-ز) + صنف لكل تفاعل (§3-ب) + مصفوفة قبول الأفعال (§5-أ) + §7-أ بمسؤول وموعد لكل تبعية، و§7-ب للمحسوم منها + الحد الأدنى للإتاحة (§8) + توحيد اسم الوضع الثالث على «مدمج» (`OD-BLD-1`) — ومخرج الحفظ والاعتماد بقاء على السطح، وأُسقطت `S9` من حالات الباني إذ لا تبويب مشروطاً بصلاحية، و`S18` منه إذ لا فعل جماعياً في v1، و`S13` و`S14` من لوحة المحاكاة إذ هي قراءة بلا أثر، فلا نتيجة كتابة ولا تفعيل فيها — بلا تغيير في هوية الشاشة ولا مسارها ولا §2 ولا عدد الأسطح وأنواعها. الحالة تبقى `Candidate` · 2026-08-05 (R3 — BATCH_A) — مواءمة مع `SCREEN_CONTRACT_TEMPLATE.md` v1.1: §3 `surfaces[]` مهيكل + سلوك كل سطح + قاعدة التعامد + الترتيب المنطقي المعلَن + أنماط `S8` + تصريح `S16`–`S20` + تبعيات لاحقة معلَنة. **الحالة تبقى `Candidate`** — لا ترقية إلى `Approved`.
relates: screens.template · identity.record · enums.dictionary · بطاقة السلوك 11 · جدول الجرد A/B (admin.record_types) · OD-BLD-1 · ADR-0032 · ADR-0039 · ADR-0040
```

> **قيد قراءة ملزم للإصدار `0.3`:** هذا الإصدار ترحيل للعقد إلى صيغة القالب 1.4 بقرار `OD-R3-MIGRATE-1`. لا يغيّر هوية الشاشة ولا غرضها ولا مسارها ولا §2. ولا ينشئ بياناً ولا صلاحية ولا فعلاً ولا حدث تدقيق ولا مساراً ولا قيمة تعداد ولا نوع سطح ولا حقلاً في `surfaces[]`، ولا ينشئ `contracts/fields/` ولا عقداً لشاشة أخرى. ولا يُعلَن فيه أي معيار إتاحة بحالة `PASS`. وما لم يحسمه مصدر حاكم مسجَّل تبعيةً في §7-أ. والعقد بحالة `Candidate` ليس مرجعاً معتمداً (`ADR-0039` §4.6).

## §1 التعريف والتموضع (جدول A)
‏Screen/Record-Type Builder · ‏route: ‏`/admin/metadata/screens` · ‏phase: ‏1→2 · ‏audience: أدمن · ‏type: ‏admin-config ‏(G7) · ‏end_user: ✖ · ‏priority: ‏High · **archetype: ‏Builder** — الشاشة التي أنتجت نسختها التجريبية في `aql` وهي **هدف FP-0001** (‏Retrofit عقدي — قرار DR-2).

**الاسم الدلالي المحكوم** (‏`ui/UI_FIELD_NAMING.md` Δ v1.2): ‏`screen_id` = **`admin.record_types`** · ‏`screen_name` = صفّ الجرد. والنص الظاهر لكل سطح عبر **i18n** حصراً (‏§3-أ) — ولا يُكتب عنوان سطح في الكود خارج i18n.
**اللغة والاتجاه:** ‏`ar` بـRTL و`en` بـLTR — بميكانيكا `ui/UI_DESIGN_SYSTEM.md` §10 (خصائص منطقية `start/end` · عزل ثنائي الاتجاه إلزامي لأسماء الكيانات ASCII والمسارات وأكواد الأخطاء داخل النص العربي). **والترتيب المنطقي واحد في اللغتين** وإن انعكس بصرياً.
**المالك التنظيمي للعقد:** ‏`Specification Architect (SA-delegated)` — **دورٌ لا شخص** (`contracts/NAMING_AND_CONTRACTS_STANDARD.md` §2).

## §2 الربط الحوكمي (جدول B)
بناء الأنواع والشاشات · **البيانات:** ‏screen_definitions + versions · **الأفعال:** ‏`screen.define`/`screen.version` · ‏`policy.set` ‏(RLS/FLS) · **الصلاحية:** ‏`admin.metadata.manage` · **التدقيق:** ‏`SCREEN_DEFINED`/`SCREEN_VERSIONED` · ‏`SCREEN_POLICY_CHANGED` · **مصدر schema للسطحين معاً** (Renderer + ws).

> **ملاحظة تسمية — لا حسم صامتاً:** الأفعال **`define`** و**`version`** و**`set`** **ليست من كتالوج الأفعال المغلق** في `ui/UI_FIELD_NAMING.md` §5 (وفيه `create` و`update` و`activate` و`rollback`…). والتعارض **بين نصّين في المرتبة نفسها** (صفّ الجرد B ⇄ كتالوج §5)، **ولم يوسَم أحدهما `Superseded` بدفعة موثقة** ⇒ **لا حسم صامتاً** بنصّ `AUTHORITY.md` §2 القاعدة 2. **فتبقى المعرّفات `screen.define` و`screen.version` و`policy.set` كما هي**، **ولا يُثبَّت في هذا العقد بديلٌ مخترَع ولا يُعاد تسمية معرّف**. **الفجوة مسجَّلة في §7-أ (‏`DD-RT-ACTION-CATALOG`).**

**الإدارة المنطاقة (ADR-0037) — إحالة لا إنشاء:** الترشيح والإنفاذ **في الخادم حصراً** والواجهة عرض لا مصدر أمان؛ والصلاحية الإدارية **لا تمنح قراءة بيانات الإدارة** (‏RLS/FLS مستقلة). **ولا يُنشئ هذا العقد حقلاً ولا تعداداً ولا قاعدة نطاق.**

## §3 السلوك الملزم (بطاقة 11)
**افتراضياً:** قائمة الأنواع (اسم · حالة دورة الحياة · النسخة) + زر «تعريف جديد». **مطويّ:** الـ Builder سطحٌ مستقل يُفتح عند فتح تعريف (السطح `page_definition_builder`). **حسب الصلاحية:** الشاشة لـ`admin.metadata.manage`؛ ومحاكاة «مَن سيرى؟» لمخوّلي `admin.policies`. **إلى Renderer:** ‏N/A مباشرة — التعريف **يولّد** شاشات الـ Renderer. **أوضاع الباني الثلاثة (‏`OD-BLD-1` — مقفل):** تقليدي · محادثي · مدمج، وهي أساليب تأليف للمسودة داخل **سطح أدمن** في الـ Console — الـ LLM يكتب **metadata فقط** فوق خط الإنتاج المحكوم غير المتغير (`draft → migration proposal → checks → approval (SoD) → apply`)، **ولا يكتب DDL ولا يلمس قاعدة البيانات**.

### §3-أ ‏`surfaces[]` — الإعلان المهيكل
> **سند البنية:** `SCREEN_CONTRACT_TEMPLATE.md` §3.1–§3.3 (تعدادٌ **مغلق** على `PAGE` · `DIALOG` · `DRAWER` · `INLINE_PANEL` · `TRANSIENT`). **حلّت هذه القائمة محلّ النثر الوصفي السابق للأسطح (`drawer:` · `modal:` · `page:`).**

```yaml
surfaces:
  - id:                     page_definitions_list
    type:                   PAGE
    presentation_label_key: admin.record_types.definitions_page_title
    accessible_name_source: VISIBLE_TEXT

  - id:                     page_definition_builder
    type:                   PAGE
    presentation_label_key: admin.record_types.builder_page_title
    accessible_name_source: VISIBLE_TEXT

  - id:                     drawer_version_diff
    type:                   DRAWER
    presentation_label_key: admin.record_types.version_diff_drawer_title
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    AUTO_TRIGGER

  - id:                     drawer_visibility_simulation
    type:                   DRAWER
    presentation_label_key: admin.record_types.visibility_simulation_drawer_title
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    AUTO_TRIGGER

  - id:                     drawer_definition_audit_chain
    type:                   DRAWER
    presentation_label_key: admin.record_types.definition_audit_drawer_title
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    AUTO_TRIGGER

  - id:                     dialog_version_approval
    type:                   DIALOG
    presentation_label_key: admin.record_types.version_approval_dialog_title
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab

  - id:                     dialog_version_conflict
    type:                   DIALOG
    presentation_label_key: admin.record_types.version_conflict_dialog_title
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab
```

**سند اشتقاق كل سطح — لا تأليف موازٍ:**

| `id` | السند المشتقّ منه |
|---|---|
| `page_definitions_list` | **بطاقة السلوك 11** — حقل «افتراضياً يظهر» (قائمة الأنواع + زر «تعريف جديد») + صفّ الجرد A (`route` · `archetype`) ⇒ **`PAGE`** |
| `page_definition_builder` | **بطاقة السلوك 11** — حقل السطح الكامل («فتح Builder» ⇒ صفحة بشريط دورة حياة + تبويبات) ⇒ **`PAGE`** + `ui/UI_INTERACTION_MODEL.md` §4 (تعريف/تعديل نوع أو فعل أو workflow ⇒ سطح builder كامل، لا سطح حاجب) |
| `drawer_version_diff` | **بطاقة السلوك 11** — حقل الأسطح الجانبية («diff بين نسختين» ⇒ drawer end) ⇒ **`DRAWER`** + `ui/UI_ADMIN_CONSOLE_MODEL.md` §3-2 (نمط التعريف المُدار بالإصدارات: شريط حالة + مَن اعتمد + **diff للنسخ**) |
| `drawer_visibility_simulation` | **بطاقة السلوك 11** — حقل الأسطح الجانبية (محاكاة «مَن سيرى؟» ⇒ drawer end، لمخوّلي `admin.policies`) ⇒ **`DRAWER`** + `ui/UI_ADMIN_CONSOLE_MODEL.md` §3-3 (لوحات المحاكاة — صلاحية خاصة ومدقَّقة) |
| `drawer_definition_audit_chain` | `ui/UI_COMPONENT_STATES.md` §10 (**Admin Definition Card** — وعاؤها «نوع/فعل/workflow/سياسة») `S15`: أحداث `DEFINED/VALIDATED/APPROVED/ACTIVATED/ROLLED_BACK` تظهر للمخوّل في **drawer end «سلسلة التعريف»** ⇒ **`DRAWER`** + §4 من هذا العقد (`audit-visible`). والقائمة هنا اقتباس من الكتالوج؛ والمعروض في هذه اللوحة أحداث صف الجرد B الثلاثة (§3-ب)، وما زاد عليها في الكتالوج بلا مقابل في الجرد: `DD-RT-LIFECYCLE-ACTIONS` |
| `dialog_version_approval` | **بطاقة السلوك 11** — حقل السطح الحاجب («اعتماد النسخة» ⇒ تأكيد `typed` **بشخص مختلف — SoD ظاهر**) ⇒ **`DIALOG`** + `ui/UI_COMPONENT_STATES.md` §10 `S11` |
| `dialog_version_conflict` | §4 من هذا العقد (انطباق `S20`) + `ui/UI_COMPONENT_STATES.md` `S20` (حوار مقارنة النسختين عند فشل `version-check`) + `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §ز (‏`pessimistic-lite`) ⇒ **`DIALOG`** |

> **خريطة التحويل مطبَّقة:** كل سطح أعلاه مشتقٌّ من وصفٍ نثريّ سابق **حُوِّل إلى القيمة المغلقة** وفق §3.1 (‏`drawer` ⇒ `DRAWER` · `modal` ⇒ `DIALOG` · `page` ⇒ `PAGE`)؛ **ولا يرد اسم نثري قديم قيمةً للنوع في هذا العقد**. وما ورد منها في جدول السند أو في §7-أ فاقتباس من نص مصدره.

**التبويبات ليست سطحاً:** تبويبات الـ Builder (الحقول · السياسات · التنقّل · التوثيق) **بنيةُ محتوى داخل `page_definition_builder`** — و**`tab` ليس من التعداد المغلق** في §3.1 فلا يُعلَن سطحاً ولا يُخترع له نوع. **وتبويب «الحقول» هو صفّ الجرد `admin.fields` بنص الجرد. وعلاقةُ تبويب «التنقّل» بصفّ الجرد `admin.navigation`، وتبويب «التوثيق» بصفّ `admin.generation_docs`، غيرُ محسومتين هنا** — مسجَّلتان في §7-أ (‏`DD-RT-SIBLING-SCREENS`).

**قاعدة الحقول:** ‏`focus_return_target` **مُعلَن حيث يوجبه القالب** — لكل `DIALOG` و`DRAWER` قابل للإغلاق. وحيث **لا يوجبه** القالب (`PAGE`) **يُترك الحقل غير معلَن، ولا تُكتب قيمة `null`** (‏§3.3 القاعدة 4).

### §3-ب سلوك كل سطح — الغرض والدخول والخروج والتركيز والحجب والعرض الضيّق

بعد كل تفاعل صنفه بين معقوفين، بقاعدة القالب §3.5: `[فعل أعمال]` أو `[تنقّل محض]` أو `[محلي محض]`.

| `id` | الغرض | الدخول | الخروج | التركيز | حاجب؟ | العرض الضيّق | أفعال/صلاحيات مرتبطة | حالات مرتبطة |
|---|---|---|---|---|---|---|---|---|
| **`page_definitions_list`** | قائمة الأنواع/الشاشات المعرَّفة: اسم · حالة دورة الحياة · النسخة + زر «تعريف جديد» | فتح `‏/admin/metadata/screens` [تنقّل محض] (‏Deep-Link عام — `UI_SCREEN_GOVERNANCE_STANDARD.md` §ج-3) | ضابط «فتح Builder» [تنقّل محض] · زر «تعريف جديد» [فعل أعمال]. وكلاهما إلى `page_definition_builder` | **`h1` واحد** (‏§3.1 القاعدة 3) · **آلية تخطٍّ** إلى المحتوى الرئيس | ✖ | تحوّل الجدول إلى بطاقات **مع حفظ اقتران «الاسم ⇄ القيمة» وعدم إسقاط الرؤوس** | `admin.metadata.manage` · زر «تعريف جديد» [فعل أعمال] ضابط `screen.define`: يفتح نموذجه، والحفظ ينفّذه | ‏S1 · S4 · S5 · S6 · S7 · S8 · S16 · S18 |
| **`page_definition_builder`** | تأليف التعريف: شريط دورة الحياة + تبويبات (الحقول · السياسات · التنقّل · التوثيق) — **metadata حصراً، لا DDL ولا لمس قاعدة بيانات** (‏`OD-BLD-1`) | ضابط «فتح Builder» من القائمة [تنقّل محض] · زر «تعريف جديد» [فعل أعمال]: يفتح نموذجاً فارغاً (`S5`) | زر الإلغاء [تنقّل محض]: يعود إلى `page_definitions_list` · التنقّل إلى شاشة أخرى [تنقّل محض]. أما زر الحفظ [فعل أعمال] فيبقى على السطح: مؤشر حفظ ثم نتيجته على النموذج نفسه (`S19` في `ui/UI_COMPONENT_STATES.md`). وزر الاعتماد [فعل أعمال] وزر «تفعيل» [فعل أعمال] لا يغادران السطح: ينقل تأكيد الاعتماد البطاقة نفسها إلى Approved، وينقلها التفعيل إلى Active (§10 `S1` و`S13` منه). وحالة «بانتظار اعتماد شخص مختلف» (`S12`) تسبق الاعتماد، وما ينقل البطاقة إليها: `DD-RT-LIFECYCLE-ACTIONS` | **`h1` واحد** لهذا السطح · **شريط دورة الحياة ظاهر دائماً** (‏`UI_SCREEN_GOVERNANCE_STANDARD.md` §هـ — Builder) | ✖ | التبويبات تبقى قابلة للبلوغ بلوحة المفاتيح؛ لا اعتماد على تخطيط عريض | زر الحفظ [فعل أعمال]: `screen.define` لتعريف جديد، و`screen.version` لنسخة من تعريف قائم، و`policy.set` لحفظ تبويب «السياسات». وحفظ تبويب «التنقّل»: `DD-RT-SIBLING-SCREENS`. ونطاق الزر حين تتغيّر الخصائص والسياسات معاً: `DD-RT-SAVE-SCOPE` · زر الاعتماد [فعل أعمال] وزر «تفعيل» [فعل أعمال]: بلا `action_id` معلَن، `DD-RT-LIFECYCLE-ACTIONS` · `admin.metadata.manage` | ‏S1 · S3 · S4 · S5 · S6 · S8 · S12 · S13 · S14 · S16 · S19 · S20 |
| **`drawer_version_diff`** | مقارنة نسختين من التعريف بعرض مهيكل للفرق، قبل أي اعتماد. وأجزاء العرض: `DD-RT-DIFF-VIEW` | نقر ضابط مقارنة النسختين في شريط دورة الحياة داخل `page_definition_builder` [فعل أعمال]: قراءة بلا `action_id` معلَن، `DD-RT-READ-BINDING` | ‏`Esc` [محلي محض] · زر الإغلاق [محلي محض] · نقر خارج السطح [محلي محض] | حصر تركيز · عودة إلى `AUTO_TRIGGER` (‏§3-ز) | ✔ (قابل للإغلاق) | سطح منزلق لا يحجب الـ Builder كلياً | قراءة — لا أثر كتابيّ · ضابطها بصلاحية الصفحة `admin.metadata.manage`. وصلاحية القراءة نفسها: `DD-RT-READ-BINDING` | ‏S3 · S4 · S6 |
| **`drawer_visibility_simulation`** | «مَن سيرى؟» — **نتيجة الخادم لا منطق عميل**، بوسم «محاكاة — لا أثر» | نقر ضابط المحاكاة داخل `page_definition_builder` [فعل أعمال] (للمخوّل بـ`admin.policies` وحده): قراءة بلا `action_id` معلَن، `DD-RT-READ-BINDING` | ‏`Esc` [محلي محض] · زر الإغلاق [محلي محض] · نقر خارج السطح [محلي محض] | حصر تركيز · عودة إلى `AUTO_TRIGGER` (‏§3-ز) | ✔ (قابل للإغلاق) | كما أعلاه | قراءة — محاكاة مدقَّقة · `admin.policies` | S3 · S6 · S7 |
| **`drawer_definition_audit_chain`** | «سلسلة التعريف» — أحداث `SCREEN_DEFINED`/`SCREEN_VERSIONED`/`SCREEN_POLICY_CHANGED` للمخوّل | نقر ضابط سلسلة التعريف داخل `page_definition_builder` [فعل أعمال] (للمخوّل وحده): قراءة بلا `action_id` معلَن، `DD-RT-READ-BINDING` | ‏`Esc` [محلي محض] · زر الإغلاق [محلي محض] · نقر خارج السطح [محلي محض] | حصر تركيز · عودة إلى `AUTO_TRIGGER` (‏§3-ز) | ✔ (قابل للإغلاق) | كما أعلاه | قراءة — وسم الظهور `audit-visible`: للمخوّل بـ`audit.view` ضمن نطاقه (`ui/UI_VISIBILITY_RULES.md` §3) | ‏S15 |
| **`dialog_version_approval`** | «اعتماد النسخة» بتأكيد **`typed`** — و**SoD ظاهر ومفروض**: المعرِّف لا يعتمد نسخته | نقر زر الاعتماد (البند (11) في ترتيب `page_definition_builder`) [فعل أعمال]: `DD-RT-LIFECYCLE-ACTIONS` | ‏`Esc` [محلي محض] · زر الإلغاء [محلي محض] · زر التأكيد [فعل أعمال]: يُتمّ القرار | حصر تركيز · **التركيز الابتدائي ليس على فعلٍ لا رجعة فيه** · **ملخّص الأثر المعلَن يُقرأ قبل الأزرار** · عودة إلى `active_tab` (‏§3-ز) | ✔ حاجب (`DIALOG`) | نافذة حاجبة كما في العرض العريض (`ui/UI_INTERACTION_MODEL.md` §1)، وحدّها الأقصى 640px (§9-6) | اعتماد النسخة [فعل أعمال]: بلا `action_id` معلَن، `DD-RT-LIFECYCLE-ACTIONS` · `admin.metadata.manage` (‏SoD مفروض) | S8 · S11 · S12 · S13 · S14 · S19 |
| **`dialog_version_conflict`** | ‏`S20` نزاع الإصدار: عرض النسختين (نسختي/نسخة الخادم بطابعيهما) وقرار المستخدم | فشل `version-check` بعد نقر زر الحفظ [فعل أعمال] (تحرير نسخة متزامن) | زر «استبدال بعد اطلاع» [فعل أعمال]: يعيد فعل الحفظ الذي فشل · زر «إلغاء وتحديث» [فعل أعمال]: يحمّل نسخة الخادم، `DD-RT-READ-BINDING` · زر الإغلاق [محلي محض] و`Esc` [محلي محض]: بلا حفظ وبلا تحديث، ونسختي باقية في النموذج | حصر تركيز · **التركيز الابتدائي على العنوان**، لأن الزر الأول يستبدل نسخة أحدث (`ui/UI_DESIGN_SYSTEM.md` §9.6 (أ)) · **لا حفظ أعمى فوق نسخة أحدث** · عودة إلى `active_tab` (‏§3-ز) | ✔ حاجب (`DIALOG`) | كما أعلاه | زر «استبدال بعد اطلاع» [فعل أعمال]: `screen.version` أو `policy.set`، بحسب الحفظ الذي فشل · `admin.metadata.manage` | S8 · S19 · S20 |

**تفاعلات أخرى يذكرها العقد:**

| التفاعل | موضعه | الصنف | الربط أو التبعية |
|---|---|---|---|
| تحميل القائمة عند فتح الصفحة، وتحميل التعريف القائم عند فتح الباني | سطحا `PAGE` | [فعل أعمال] | قراءة محمية بلا `action_id` معلَن: `DD-RT-READ-BINDING`. والانتقال إلى السطح نفسه [تنقّل محض] |
| فرز القائمة | `page_definitions_list`، من رأس كل عمود قابل للفرز، §3-د (4) | [فعل أعمال] | أهو ترتيب محلي أم طلب إلى الخادم غير منصوص، فيُعامل فعل أعمال حتى يُحسم (القالب §3.5-3): `DD-RT-READ-BINDING`. وأيّ الأعمدة قابل للفرز: `DD-RT-SORTABLE` |
| الصفحات والتصفية، إن وُجدت | `page_definitions_list` (§4 «قائمة الأنواع») | [فعل أعمال] | كالفرز: `DD-RT-READ-BINDING`. ولا ضابط صفحات ولا تصفية في بطاقة 11، فإن أُضيف أحدهما لزمه بند في §3-د |
| التبديل إلى تبويب «الحقول» أو «السياسات» | `page_definition_builder` البند (8) | [محلي محض] | يبدّل القسم المعروض من نموذج الباني |
| فتح تبويب «التنقّل» أو «التوثيق» | `page_definition_builder` البند (8) | [فعل أعمال] | مشكوك فيه: قد يقرأ الأول عناصر `navigation_items`، والثاني تاريخ التوليد، من الخادم. فيُعاملان فعل أعمال حتى يُحسم (القالب §3.5-3): `DD-RT-SIBLING-SCREENS` |
| التنقّل بين أوضاع الباني الثلاثة | `page_definition_builder` | [محلي محض] | يغيّر طريقة العرض وحدها. وضابطه بلا بند: `DD-RT-AUTHORING-MODES` |
| التأليف بالحوار: طلب اقتراح وإدخاله في المسودة، ومنه المزامنة الفورية في الوضع المدمج | `page_definition_builder` البند (10) | [فعل أعمال] | إدخال مخرج النموذج تعديل يثبته الخادم على المسودة (`ADR-0040` §6-1 و§6-3). بلا `action_id` معلَن: `DD-RT-LIFECYCLE-ACTIONS`. ومنه إدخال اقتراح في تعريف جديد لم يُحفظ |
| تحرير حقول نموذج الباني، وكتابة التأكيد `typed` | `page_definition_builder` البند (9) · `dialog_version_approval` البند (3) | [محلي محض] | لا أثر في الخادم قبل زر الحفظ أو زر التأكيد. وما تحمله المزامنة الفورية في الوضع المدمج إلى المسودة يتبع الصف السابق |
| رابط ملخّص الأخطاء إلى الحقل | `page_definition_builder` البند (7) | [محلي محض] | ينقل التركيز داخل السطح |
| آلية التخطّي | سطحا `PAGE`، البند (1) | [محلي محض] | تنقل التركيز إلى المحتوى الرئيس |
| إعادة المحاولة في `S6` | `page_definitions_list` · `page_definition_builder` · لوحتا مقارنة النسختين والمحاكاة | [فعل أعمال] | تعيد القراءة التي تعذّرت: `DD-RT-READ-BINDING`. وفشل الحفظ `S14` لا `S6`، ويُعاد بزر الحفظ نفسه |
| إعادة المحاولة في `S16` | سطحا `PAGE` | [فعل أعمال] | تعيد القراءة من الخادم بعد عودة الاتصال: `DD-RT-READ-BINDING` |
| إعادة المحاولة للفاشل وحده في `S18` | `page_definitions_list` (§4-أ صف `S18`) | [فعل أعمال] | صفحات القائمة: `DD-RT-READ-BINDING` |
| نسخ `error_code` و`request_id` | حيث يظهر خطأ عام (§4 «الـ Builder») | [محلي محض] | نسخ نص معروض، بلا API |

**قواعد سطحية ملزمة على هذه الشاشة:**
1. **سطح `DRAWER` واحد في كل مرة** — فتح سطح `DRAWER` يغلق سابقه؛ وفتح أي `DIALOG` **يجمّد كل الأسطح خلفه** (`UI_INTERACTION_MODEL.md` §1 قاعدة الإقصاء).
2. **لا سطح `DIALOG` فوق `DIALOG`** — والتعشيش المسموح **مستوىً واحداً**، وإغلاق الداخلي يعيد التركيز إلى الخارجي.
3. **لا يُفتح سطح حاجب تلقائياً بلا فعل مستخدم صريح** (`UI_INTERACTION_MODEL.md` §7-3) — **ولا يفتحه مخرَجُ نموذج لغوي**؛ وكل مخرَج محادثي، في الوضعين المحادثي والمدمج، يحمل شارة «مُولَّد» ويظهر **diff مُهيكلاً** قبل أي اعتماد (`OD-BLD-1`).
4. **عنوان كل سطح حاجب عنوانُ فعلٍ لا اسمُ شاشة**، ومصدرُه مفتاح i18n المعلَن في §3-أ.
5. **`WIZARD_STEP` و`COMMAND_SURFACE` و`AGENT_CONVERSATION_SURFACE` مؤجَّلة** بنصّ §3.1 — فلا تُستعمل هنا؛ و**أوضاع الباني الثلاثة (`OD-BLD-1`) أساليبُ تأليفٍ داخل `page_definition_builder` لا أنواعُ أسطح**، فلا يُعلَن لها سطح ولا يُخترع لها نوع.
6. **عودة التركيز:** قيمة كل سطح قابل للإغلاق ودليلها وضابطها في §3-ز وحده.
7. **لا يُنشأ سطح لا تُعلنه بطاقة السلوك 11 أو مصدرٌ حاكم مسمّى في جدول السند** — وقاعدة «غير المذكور لا يُصمَّم» (`UI_COMPONENT_STATES.md` §قواعد القراءة) سارية.

### §3-ج قاعدة التعامد — `archetype` مقابل `surfaces[].type`
| المحور | القيمة في هذه الشاشة | ما يقرّره |
|---|---|---|
| **`archetype`** | **`Builder`** | **شكل المحتوى ومهمته** — تأليف تعريفات بدورة اعتماد؛ ومنه تُشتق حزمة معايير القبول (‏§5) |
| **`surfaces[].type`** | ‏`PAGE`×2 · `DRAWER`×3 · `DIALOG`×2 — **مجموعها سبعة** | **الحاوية التي يظهر داخلها المحتوى** |

**المحوران مستقلان** (‏§3.1 القاعدة 1) — و**وجود سطحَي `PAGE` لا يجعل الشاشة شاشتين**: الهوية `screen_id = admin.record_types` واحدة، والمسار المسجَّل في الجرد واحد. ومنه أن `page_definition_builder` بلا مسار مسجَّل: `DD-RT-BUILDER-ROUTE`.

**ولا يُضاف محور ثالث إلى `surfaces[]`.** المفاهيم الثلاثة مقنَّنة في `ADR-0039`، ومواضع إنفاذها في `ADR-0040`: `rendering_topology` يُعلَن لكل سطح وجزء في §3-و من هذا العقد، بصيغة القالب §3.4 لا حقلاً في المخطط. و`authoring_origin` يسجّله الخادم على إصدار التعريف، ولا يُثبَّت في عقد شاشة. و`provenance_ref` مرجع تسمّي §3-و ما يحدّده وقاعدة الوصول إليه.

وأوضاع الباني الثلاثة (`OD-BLD-1`) ليست محوراً ثالثاً: هي أساليب تأليف للمسودة فوق الخط المحكوم نفسه بلا تغيير.

### §3-د الترتيب المنطقي المعلَن للمحتوى
> **الغرض:** أن يكفي المُعلَن في هذا العقد لاشتقاق **ترتيبٍ وحيد** لكل سطح — لأن `ui/UI_DESIGN_SYSTEM.md` §9.3 (أ) يشتقّ الترتيب المتوقَّع من عقد الشاشة وبطاقة سلوكها وترتيب تعريف الحقول، **ولا يُنشئ حقلاً جديداً لإعلانه**؛ ونقصُ المُعلَن **عيبُ عقدٍ يُصحَّح فيه**.

**ترتيب `page_definitions_list`:** (1) آلية التخطّي · (2) العنوان (`h1`) · (3) زر «تعريف جديد» · (4) رؤوس أعمدة القائمة: الاسم ثم حالة دورة الحياة ثم النسخة · (5) الصفوف بترتيب الفرز النافذ، وداخل الصف: خلية الاسم ثم خلية حالة دورة الحياة ثم خلية النسخة ثم ضابط «فتح Builder»

**ترتيب `page_definition_builder`:** (1) آلية التخطّي · (2) العنوان (`h1`) · (3) شريط دورة الحياة (ظاهر دائماً): Draft ثم Validated ثم Approved ثم Active ثم RolledBack ثم بيان مَن اعتمد (بعد الاعتماد) ثم ضابط مقارنة النسختين · (4) رأس التعريف: اسم الكيان ASCII (معزولاً LTR) ثم الـ label ثم النسخة · (5) ضابط المحاكاة لمخوّلي `admin.policies` · (6) ضابط سلسلة التعريف للمخوّل · (7) ملخّص الأخطاء عند وجودها · (8) التبويبات، واحد منها نشط دائماً: الحقول ثم السياسات ثم التنقّل ثم التوثيق · (9) داخل كل تبويب: حقول نموذج الباني · (10) جزء الحوار في الوضعين المحادثي والمدمج · (11) الأزرار: زر الحفظ ثم زر الاعتماد ثم زر «تفعيل» ثم زر الإلغاء

**ترتيب `drawer_version_diff`:** (1) العنوان · (2) عرض الفرق بين النسختين · (3) زر الإغلاق (قابل للبلوغ في كل وقت)

**ترتيب `drawer_visibility_simulation`:** (1) العنوان · (2) وسم «محاكاة — لا أثر» · (3) نتيجة المحاكاة · (4) زر الإغلاق (قابل للبلوغ في كل وقت)

**ترتيب `drawer_definition_audit_chain`:** (1) العنوان · (2) المحتوى · (3) زر الإغلاق (قابل للبلوغ في كل وقت)

**ترتيب `dialog_version_approval`:** (1) العنوان · (2) ملخّص الأثر المعلَن، ومنها بيان فصل المهام · (3) حقل التأكيد `typed` · (4) الأزرار: زر الإلغاء ثم زر التأكيد

**ترتيب `dialog_version_conflict`:** (1) العنوان · (2) ملخّص الأثر المعلَن: نسختي بطابعها ثم نسخة الخادم بطابعها · (3) الأزرار: زر «استبدال بعد اطلاع» ثم زر «إلغاء وتحديث» · (4) زر الإغلاق (قابل للبلوغ في كل وقت)

**داخل الأجزاء المتكررة:** في `page_definitions_list` تحمل كل خلية معدودة باسمها قيمة عمودها وحدها نصاً: خلية الاسم اسمَ النوع، وخلية حالة دورة الحياة حالةَ التعريف، وخلية النسخة نسختَه. وضابط «فتح Builder» يحمل تسميته وحدها بما يميّز صفّه. وموضعه آخر الصف بسند `ui/UI_DESIGN_SYSTEM.md` §4 («أفعال الصف في end-المنطقي»). ولا ضابط صفّياً غيره: بطاقة 11 لا تذكر سواه.

**محتوى ملخّص الأخطاء** (البند (7) من `page_definition_builder`): رابط إلى كل حقل غير صالح بنص خطئه، وللخطأ العام `error_code` و`request_id` ظاهرين قابلين للنسخ (`ui/UI_DESIGN_SYSTEM.md` §9.5 (د) و(ز)). وموضعه قبل التبويبات بسند `ui/UI_PROGRESSIVE_DISCLOSURE.md` §6: «ملخص الأخطاء أعلى الصفحة بروابط قافزة».

**بيان فصل المهام** (البند (2) من `dialog_version_approval`): نص يقول إن معرِّف النسخة لا يعتمدها (بطاقة 11: «SoD ظاهر»).

**ملخّص الأثر المعلَن في حوار النزاع** هو النسختان بطابعيهما: يُقرأ قبل الأزرار (`ui/UI_DESIGN_SYSTEM.md` §4)، وجزآه من `ui/UI_COMPONENT_STATES.md` `S20`. أما بنية محتوى كلٍّ منهما فـ`DD-RT-CONFLICT-VIEW`.

**زر الإغلاق في حوار النزاع:** زراه الآخران يستبدلان نسخة الخادم أو يحمّلانها، فزر الإغلاق هو المخرج الظاهر بلا أثر، ومعه `Esc` (`ui/UI_INTERACTION_MODEL.md` §7-2 · `ui/UI_DESIGN_SYSTEM.md` §9.6 (د)). وفي سائر الحوارات يقوم زر الإلغاء بذلك.

**مراحل شريط دورة الحياة** (البند (3)) من `ui/UI_COMPONENT_STATES.md` §10 `S1` و`ui/UI_DESIGN_SYSTEM.md` §5. وهي تسميات عرض لا قيم تعداد، ومواءمتها مع `status_value` في `CC-RT-2`. وظهور بيان مَن اعتمد بسند `ui/UI_ADMIN_CONSOLE_MODEL.md` §3-2: «شريط حالة + مَن اعتمد + diff للنسخ». وظهور النسخة أعلى التعريف بسند `ui/UI_DESIGN_SYSTEM.md` §7: «شريط النسخة/الحالة أعلى كل تعريف».

**حقول نموذج الباني** (البند (9)): مدخلات تحرّر خصائص التعريف. والتعريف الجاري تأليفه مسودة، ومحتواه قيم في هذه الحقول، فلا تُردّ إليه بنيتها (`ADR-0039` §2.3 و§2.5). والتعريف الناتج يحكم، بعد اعتماده وتفعيله، عرضاً آخر: شاشات `run.*` وبطاقات الـ Workspace المبنية منه (§2)، لا هذا الباني. وظهور هذه الحقول في الوضعين التقليدي والمدمج بنص `OD-BLD-1`، وفي المحادثي: `DD-RT-AUTHORING-MODES`. وأسماء الحقول وترتيبها داخل كل تبويب: `DD-RT-BUILDER-FORM`.

**جزء الحوار** (البند (10)): يظهر في الوضعين المحادثي والمدمج وحدهما، بسند `OD-BLD-1`: «محادثي (وصف بالحوار يولّد اقتراح تعريف)» و«مدمج (حوار + نموذج جنباً إلى جنب مع مزامنة فورية)». وليس سطحاً، ولا يُعلَن له نوع. ومحتواه، وضابط التنقّل بين الأوضاع الثلاثة، وموضع شارة «مُولَّد» والـ diff المهيكل: `DD-RT-AUTHORING-MODES`.

**أسماء موحّدة:** «بطاقة التعريف» اسم المكوّن الذي يضم شريط دورة الحياة ورأس التعريف والتبويبات (`ui/UI_COMPONENT_STATES.md` §10)، وليست جزءاً مستقلاً له بند. وزر الاعتماد له موضع واحد: البند (11). واللوحات الثلاث للقراءة، فلا بند فيها للأفعال.

**ما رتّبه هذا العقد بنفسه:** موضع بيان مَن اعتمد وضابط مقارنة النسختين في الشريط، والنسخة في رأس التعريف، وضابط المحاكاة، وضابط سلسلة التعريف، وجزء الحوار، وزر «تفعيل»، ووسم المحاكاة، وترتيب الأزرار في `page_definition_builder` و`dialog_version_approval`، وزر الإغلاق في `dialog_version_conflict`: إعلان من هذا العقد (القالب §3-د القاعدة 8). سطحها ثابت، ولم تحدد البطاقة ترتيباً لها.

**قاعدة الحقول المولَّدة:** كل حقل أو عمود يُضاف من تعريف يأخذ موضعه بترتيب تعريفه لا بترتيب حقنه. وهي قاعدة عامة، لا يثبت بها لعنصر بعينه في هذه الشاشة مصدر (القالب §3-د القاعدة 6).

**الاتجاه:** الترتيب المنطقي **واحد** في `ar` و`en` وإن انعكس بصرياً — والقواعد المنطقية `start/end` لا `left/right`.

### §3-هـ أنماط `S8` — لا تعطيل بلا نمط
**قاعدة قاطعة:** ‏`S8` **لا يُقبل بلا نمط** (‏`SCREEN_CONTRACT_TEMPLATE.md` §3.3 القاعدة 6 · `ui/UI_COMPONENT_STATES.md` Δ v1.2 §2).

| موضع التعطيل في هذه الشاشة | النمط المعلَن | السند |
|---|---|---|
| **زر «تفعيل» قبل الاعتماد** — «كل تفعيل قبل اعتماد ⇒ ‏disabled بتفسير» (‏§5 البند (د)) | **`S8:ARIA_FOCUSABLE`** — يستقبل التركيز ولا ينفّذ الفعل، **والسبب معلَن في الاسم أو الوصف المتاح** | `ui/UI_COMPONENT_STATES.md` §10 `S8` + Δ v1.2 §2 «تطبيق ملزم» (حيث يفرض `UI_ACTION_BUTTON_MODEL.md` §1 `disabled_when` سبباً i18n) |
| **أي ضابط آخر يحمل `disabled_when` بسبب i18n** داخل الـ Builder أو القائمة | **`S8:ARIA_FOCUSABLE`** — كما أعلاه | كما أعلاه |
| **زر الاعتماد بالنسبة إلى المعرِّف نفسه** (‏SoD: المعرِّف لا يعتمد نسخته) | **`S8:LOCKED`** — **متطلب سابق غير مستوفٍ** (معتمِدٌ مختلف)، **يبقى بالغاً بلوحة المفاتيح ويعلن المتطلب** | `ui/UI_COMPONENT_STATES.md` Δ v1.2 §2 (`S8:LOCKED`) + بطاقة 11 («‏typed بشخص مختلف — SoD ظاهر») + §5 البند (ب) من هذا العقد |
| **ضوابط الكتابة أثناء `S16`** (زر «تعريف جديد» · زر الحفظ · زر الاعتماد · زر «تفعيل» · زر التأكيد · زر «استبدال بعد اطلاع» · إدخال مخرج الحوار)، **والزر المُطلِق أثناء `S19`** | **`S8:ARIA_FOCUSABLE`** — يعلن انقطاع الاتصال أو الحفظ الجاري سبباً، ولا يفقد التركيز. وزر الاعتماد المقفل أمام المعرِّف يبقى `S8:LOCKED` ويعلن السببين | `ui/UI_COMPONENT_STATES.md` `S16` و`S19` وΔ v1.2 §2 + `ui/UI_DESIGN_SYSTEM.md` §9.3 «السلوك المحظور» |

**و`tooltip` خيارُ عرضٍ بصريّ لا بديلٌ عن الإعلان المتاح**، **ولا يعتمد سبب التعطيل على `hover` وحده** (‏§3.3 القاعدة 7). والمعرِّف يملك صلاحية الشاشة، ومنعه من اعتماد نسخته بفصل المهام يُعرض `S8:LOCKED` لا إخفاءً: «SoD مرئي ومفروض» (`ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(هـ)). أما من لا يملك الصلاحية نفسها فضوابطه **`S7 HIDDEN-SERVER`** — لا تصل المتصفح ولا شجرة الإتاحة، فلا تستقبل تركيزاً أصلاً. **ولم يُنشأ نمط `S8` جديد ولا حالة `S` جديدة، ولم تُمسّ دلالة أيٍّ منها في `ui/UI_COMPONENT_STATES.md`.**

### §3-و مصدر البنية ومرجعها
> **السند:** القالب §3.4. القيم من `contracts/enums/ENUMS_DICTIONARY.md`، وقاعدة الإثبات في `ADR-0039` §2.3. ولا افتراض عام للشاشة: لكل بند وجزء صفّه.
> **مرجع المصدر:** كل جزء ثابت مرجعه هذا العقد بإصداره والسطح والبند. ولا جزء في هذه الشاشة مردود إلى تعريف: «تعريف النوع» الذي ينتجه الباني يحكم بنية العرض المولَّد في السطحين، شاشات `run.*` والـ Workspace، لا بنية الباني. ولا يسمّي هذا العقد عقد مكوّن مصدراً للبنية.

| الإشارة | الوجه | `rendering_topology` | الصيغة والنص المثبِت | المرجع والتبعيات |
|---|---|---|---|---|
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (1)–(3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1)–(3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (4)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (4) / الاسم · حالة دورة الحياة · النسخة` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند · `DD-RT-FIELDS`: مصدر الاسم المتاح للعنصر · `DD-RT-SORTABLE`: ما يقبل الفرز منها |
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (5)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (5) / خلية الاسم · خلية حالة دورة الحياة · خلية النسخة · ضابط «فتح Builder»` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definitions_list / §3-د (5) / خلية الاسم · خلية حالة دورة الحياة · خلية النسخة · ضابط «فتح Builder»` | المحتوى | `static` | تعيين — يعيّنه هذا العقد في §3-د «داخل الأجزاء المتكررة» | هذا العقد بإصداره والسطح والبند · `DD-RT-VERSION-TRIGGER`: أيّ حالة ونسخة تُعرضان حين توجد مسودة فوق نسخة حاكمة |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (1)–(2)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1)–(2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (3) / Draft · Validated · Approved · Active · RolledBack · بيان مَن اعتمد · ضابط مقارنة النسختين` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند · `DD-RT-READ-BINDING`: ربط قراءة ضابط مقارنة النسختين |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (4)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (4) / اسم الكيان ASCII · الـ label · النسخة` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (5)–(6)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (5)–(6) | هذا العقد بإصداره والسطح والبند · `DD-RT-READ-BINDING`: ربط القراءتين |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (7)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (7) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (7)` | المحتوى | `static` | تعيين — يعيّنه هذا العقد في §3-د «محتوى ملخّص الأخطاء» | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (8)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (8) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (8) / الحقول · السياسات · التنقّل · التوثيق` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (8) | هذا العقد بإصداره والسطح والبند · `DD-RT-SIBLING-SCREENS`: تبويبات «الحقول» و«التنقّل» و«التوثيق». ومحتوى التبويبات في البند (9) |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (9)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (9) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (9)` | المحتوى | `DD-RT-BUILDER-FORM` | — | `DD-RT-FIELDS`: مصدر الاسم المتاح للعنصر |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (10)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (10) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (10)` | المحتوى | `DD-RT-AUTHORING-MODES` | — | — |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (11)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (11) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / page_definition_builder / §3-د (11) / زر الحفظ · زر الاعتماد · زر «تفعيل» · زر الإلغاء` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (11) | هذا العقد بإصداره والسطح والبند · `DD-RT-LIFECYCLE-ACTIONS`: زر الاعتماد وزر «تفعيل» · `DD-RT-SAVE-SCOPE`: زر الحفظ |
| `screens.admin.record_types@0.3 / drawer_version_diff / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_version_diff / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_version_diff / §3-د (2)` | المحتوى | `DD-RT-DIFF-VIEW` | — | `DD-RT-DIFF-SURFACE`: لفظ الكتالوج في الوعاء، والوعاء محسوم |
| `screens.admin.record_types@0.3 / drawer_version_diff / §3-د (3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_visibility_simulation / §3-د (1)–(2)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1)–(2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_visibility_simulation / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_visibility_simulation / §3-د (3)` | المحتوى | `DD-RT-SIMULATION-VIEW` | — | `DD-RT-DIFF-SURFACE`: لفظ الكتالوج في الوعاء، والوعاء محسوم |
| `screens.admin.record_types@0.3 / drawer_visibility_simulation / §3-د (4)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_definition_audit_chain / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_definition_audit_chain / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / drawer_definition_audit_chain / §3-د (2)` | المحتوى | `DD-RT-AUDIT-VIEW` | — | `DD-RT-LIFECYCLE-ACTIONS`: أحداث دورة الحياة بلا مقابل في الجرد |
| `screens.admin.record_types@0.3 / drawer_definition_audit_chain / §3-د (3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (2) / بيان فصل المهام` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (2)` | المحتوى | `DD-RT-IMPACT-SUMMARY` | — | لما عدا بيان فصل المهام |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند · `DD-RT-FIELDS`: مصدر الاسم المتاح للعنصر |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (4)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (4) / زر الإلغاء · زر التأكيد` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند · `DD-RT-LIFECYCLE-ACTIONS`: زر التأكيد |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (2) / نسختي بطابعها · نسخة الخادم بطابعها` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (2) / نسختي بطابعها` | المحتوى | `DD-RT-CONFLICT-VIEW` | — | — |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (2) / نسخة الخادم بطابعها` | المحتوى | `DD-RT-CONFLICT-VIEW` | — | — |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (3) / زر «استبدال بعد اطلاع» · زر «إلغاء وتحديث»` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند · `DD-RT-READ-BINDING`: زر «إلغاء وتحديث» |
| `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (4)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |

**مذكور بلا تعيين أو غير مرسوّ:**
- ضابط التنقّل بين أوضاع الباني الثلاثة: يقتضيه `OD-BLD-1` («يتنقّل بينها الأدمن») ولا يسمّيه مصدر. موضع النص الذي يقتضيه: `screens.admin.record_types@0.3 / page_definition_builder` ثم «§3-ب القاعدة 5». التبعية: `DD-RT-AUTHORING-MODES`.
- شارة «مُولَّد»، والـ diff المهيكل لكل مخرَج محادثي: `screens.admin.record_types@0.3` ثم «§3-ب القاعدة 3». التبعية: `DD-RT-AUTHORING-MODES`.
- صفوف التحميل وحالة الفراغ في القائمة، وهيكل التحميل في الباني ولوحة الفرق: `screens.admin.record_types@0.3 / page_definitions_list` و`screens.admin.record_types@0.3 / page_definition_builder` و`screens.admin.record_types@0.3 / drawer_version_diff` ثم «§3-ب عمود «حالات مرتبطة»» — `DD-RT-STATE-ORDER`.
- رسالة خطأ التحميل بـ`error_code` و`request_id` وزر إعادة المحاولة (`S6`): `screens.admin.record_types@0.3 / page_definitions_list` و`screens.admin.record_types@0.3 / page_definition_builder` و`screens.admin.record_types@0.3 / drawer_version_diff` و`screens.admin.record_types@0.3 / drawer_visibility_simulation` ثم «§3-ب جدول «تفاعلات أخرى يذكرها العقد» صف «إعادة المحاولة في `S6`»» — `DD-RT-STATE-ORDER`.
- لوحة أخطاء الـ Validation البيانية: `screens.admin.record_types@0.3 / page_definition_builder` ثم «§4-أ «الـ Builder»» — `DD-RT-STATE-ORDER`.
- مؤشر «بانتظار اعتماد شخص مختلف» (`S12`): `screens.admin.record_types@0.3 / page_definition_builder` ثم «§3-ب صف `page_definition_builder` عمود «الخروج»» — `DD-RT-STATE-ORDER`.
- إشعار نجاح التفعيل ورسالة فشله وإجراؤها التصحيحي المقترح (`S13` و`S14`): `screens.admin.record_types@0.3 / page_definition_builder` ثم «§5-أ صف «تفعيل النسخة»» — `DD-RT-STATE-ORDER`.
- نتيجة الحفظ على النموذج، نجاحاً وفشلاً (`S13` و`S14`)، عدا ما يحمله ملخّص الأخطاء: `screens.admin.record_types@0.3 / page_definition_builder` ثم «§3-ب صف `page_definition_builder` عمود «الخروج»» — `DD-RT-STATE-ORDER`.
- شريط حالة الاتصال وآخر تحديث وزر إعادة المحاولة (`S16`)، ولوحة «لم يكتمل» وزر إعادة الفاشل (`S18`)، ومؤشر الحفظ (`S19`): `screens.admin.record_types@0.3` ثم «§4-أ» — `DD-RT-STATE-ORDER`.

### §3-ز أهداف عودة التركيز ومراجعها المحلية
`surfaces[]` هو مصدر الحقيقة لقيمة الهدف، وهذا الجدول يحلّها إلى ضابطها ويثبت صلاحيتها. ومغادرة الصفحة نفسها خروج ملاحي تحكم وجهةَ التركيز فيه الشاشةُ الهدف، لا حالة عودة تركيز.

**دليل تغيّر الأزرار:** تغيّر الحالة من الخادم يعيد تقييم كل الأزرار فوراً (`ui/UI_VISIBILITY_RULES.md` §5.4)، و`visible_when` قد يخفي الزر بحالة (`ui/UI_ACTION_BUTTON_MODEL.md` §1). فالضابط الذي يغيّر السطحُ حالةَ تعريفه قد يزول ولو بقيت البطاقة. ولوحات القراءة لا تغيّر حالة، فضابطها باقٍ بإغلاقها.

| السطح | القيمة المعلَنة في `surfaces[]` | هل قد يزول الضابط المطلق، بدليله | الضابط الذي تُحلّ إليه القيمة | صلاحيته لكل من يستطيع فتح السطح |
|---|---|---|---|---|
| `drawer_version_diff` | `AUTO_TRIGGER` | لا يزول بإغلاقها: اللوحة قراءة لا تغيّر حالة التعريف | ضابط مقارنة النسختين: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (3) / ضابط مقارنة النسختين` | نعم: الضابط بصلاحية الصفحة نفسها `admin.metadata.manage`، واللوحة لا تُفتح إلا به |
| `drawer_visibility_simulation` | `AUTO_TRIGGER` | لا يزول بإغلاقها: المحاكاة قراءة بلا أثر | ضابط المحاكاة: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (5)` | نعم: من فتح اللوحة ظهر له ضابطها. وسحب تخويل `admin.policies` واللوحة مفتوحة: `DD-RT-SCOPE-CHANGE` |
| `drawer_definition_audit_chain` | `AUTO_TRIGGER` | لا يزول بإغلاقها: السلسلة قراءة لا تغيّر حالة التعريف | ضابط سلسلة التعريف: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (6)` | نعم: من فتح اللوحة ظهر له ضابطها. وسحب تخويله واللوحة مفتوحة: `DD-RT-SCOPE-CHANGE` |
| `dialog_version_approval` | `active_tab` | نعم: الاعتماد يغيّر حالة النسخة، فالبطاقة باقية (`ui/UI_COMPONENT_STATES.md` §10 `S1`: شريط دورة الحياة فيها يحمل Approved) وزر الاعتماد قد يزول أو يتغيّر | التبويب النشط: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (8)` | نعم: التبويبات بصلاحية الصفحة نفسها، والحوار لا يُفتح إلا من هذه الصفحة |
| `dialog_version_conflict` | `active_tab` | نعم: زر «إلغاء وتحديث» يحمّل نسخة الخادم، وقد تكون حالتها تغيّرت فيُعاد تقييم زر الحفظ | التبويب النشط: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (8)` | نعم: كما في الصف السابق |

**إعلان المرجع المحلي `active_tab`:** التبويب النشط من البند (8) في ترتيب `page_definition_builder`. وهو ضابط واحد في كل وقت، ظاهر دائماً (`ui/UI_COMPONENT_STATES.md` §10 `S1`، و`ui/UI_INTERACTION_MODEL.md` §3) وقابل للتركيز. وبند التبويبات في §3-د بلا شرط وضع ولا شرط صلاحية، فالتبويب النشط قائم في أوضاع الباني الثلاثة (بطاقة 11 و`ui/UI_COMPONENT_STATES.md` §10 `S1`)، ولا يتوقف على سؤال ظهور الحقول في الوضع المحادثي (`DD-RT-AUTHORING-MODES`)، سواء انتقلت البطاقة إلى انتظار الاعتماد أو إلى ما بعده. و`S9` في §10 من الكتالوج يخص تبويباً بصلاحية superadmin، ولا تبويب كهذا في بطاقة 11 ولا في هذا العقد.

**حالات ليست زوالاً:**
- **`delete`:** لا فعل حذف معلَناً لهذه الشاشة. §2 يعلن `screen.define`/`screen.version`/`policy.set` حصراً، فلا زوال ناشئاً عن حذف.
- **غياب الصلاحية قبل الفتح:** ضابط المحاكاة وضابط سلسلة التعريف لغير المخوّل `S7 HIDDEN-SERVER`: لا يصلان المتصفح ولا شجرة الإتاحة، فلا تُفتح لوحتاهما أصلاً.
- **تغيّر النطاق أو الصلاحية أثناء الفتح:** مآل السطح وصفحته غير محسوم للأسطح الخمسة: `DD-RT-SCOPE-CHANGE`.

## §4 الحالات
من البطاقة: ‏default · loading · empty · error (‏Validation فاشل بدورات) · disabled (تفعيل قبل اعتماد — **بنمطه المعلَن في §3-هـ**) · confirmation (اعتماد) · approval (بانتظار المعتمِد) · success · failed · audit-visible (السطح `drawer_definition_audit_chain`).

### §4-أ تصريح `S16`–`S20` — إعلانٌ صريح لكلٍّ منها
> **السند:** `ui/UI_COMPONENT_STATES.md` v1.1 §S16–S20 ومصفوفةُ الانطباق حسب الـ archetype · و`ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §د: **كل شاشة تصرّح في عقدها بانطباق كلٍّ من `S16`–`S20` عليها أو استثنائها المعلَّل**. **والمصفوفة لم تُمسّ؛ هذا تصريحُ عقدٍ لا تعديلُ مصفوفة.**

| الحالة | التصريح لهذه الشاشة (‏archetype = `Builder`) | التعليل والوعاء |
|---|---|---|
| **`S16` `offline`** | **تنطبق** | مصفوفة `Builder` = ✔. شريط حالة اتصال + آخر تحديث ناجح + إعادة محاولة؛ **وكل أفعال الكتابة تُعطَّل** (‏`screen.define` · `screen.version` · `policy.set`، ومعها اعتماد النسخة وتفعيلها، والتأليف بالحوار) — **لا offline-write في v1** (`UI_SCREEN_GOVERNANCE_STANDARD.md` §ز). **والتعطيل الناتج يحمل نمطه** من الصف الأخير في §3-هـ |
| **`S17` `stale`** | **لا تنطبق — استثناء معلَّل** | مصفوفة `Builder` = **—** (غير منطبقة افتراضاً). والشاشةُ **سطحُ تأليفٍ لتعريفات محكومة بدورة اعتماد**، لا سطحَ متابعةٍ حيّة؛ **ولا عتبة تقادم معلَنة لها** في أي مصدر حاكم، وإعلانُ عتبةٍ هنا **تأليفٌ خارج المصدر**. **ولا يُقرأ هذا الاستثناء تعديلاً للمصفوفة ولا سابقةً لغير هذه الشاشة** |
| **`S18` `partial`** | **تنطبق** | مصفوفة `Builder` = ✔. الاستجابات الدفعية/الصفحية بنتائج مختلطة (تحميل قائمة الأنواع) تُعرض بما نجح + لوحة «لم يكتمل: n بند» بأسبابها وإعادةٍ للفاشل فقط — **بلا إيهام اكتمال ولا `success` عام**. والتحقق يعمل على تعريف واحد: لا فعل جماعياً في v1 (`ui/UI_ACTION_BUTTON_MODEL.md` §8) |
| **`S19` `saving`** | **تنطبق** | مصفوفة `Builder` = ✔. مؤشر حفظ على مستوى النموذج المعني داخل `page_definition_builder` وفي `dialog_version_approval`، ولزر «استبدال بعد اطلاع» في `dialog_version_conflict`، و**تعطيل مزدوج-الإرسال** للزر المُطلِق ومكافئاته **حتى إقرار الخادم** — ثم `S13`/`S14` |
| **`S20` `conflict`** | **تنطبق** | مصفوفة `Builder` = ✔. **ولها وعاءٌ سطحيّ معلَن** في §3-أ هو **`dialog_version_conflict`** — عرض النسختين وقرار المستخدم، **بلا حفظ أعمى فوق نسخة أحدث** |

**ملاحظة اكتمال — تسجيلٌ لا تصويبَ صامتاً:** بذرةُ هذا العقد (‏`v0.1`) صرّحت بـ`S18`/`S19`/`S20` **ولم تصرّح بـ`S16` ولا `S17`**. والإصدار `0.2` **أكمل التصريح من المصفوفة الحاكمة نفسها** (مصدرُ الاشتقاق)، بلا تعديل للمصفوفة ولا إنشاء حالة ولا تغيير لدلالة أيٍّ منها، وهو باقٍ هنا كما هو.

**تصريح إعلان الحالة نصاً (استهلاكٌ لقواعد §9 المنشورة — بلا ادّعاء `PASS`):**
- **قائمة الأنواع:** تُعلَن نصاً — لا لوناً ولا بصرياً وحده — حالاتُ **الفرز** لكل عمود قابل للفرز، و**الصفحات** إن وُجدت، و**`loading`** (صفوف الـskeleton تُعلَن تحميلاً لا بيانات) و**`empty`** و**`error`**. ولا ضابط تصفية معلَناً هنا، فلا حالة «فارغ بفلتر مطبَّق»؛ وإن أُضيفت تصفية أُعلنت حالتها وتميّز «فارغ» عن «فارغ بفلتر مطبَّق». و**ضابط «فتح Builder» مسمّى بما يميّز صفّه**.
- **الـ Builder:** كل رسالة خطأ حقلٍ **مقترنة برمجياً بحقلها** والحقل **معلَن غير صالح**؛ وأخطاء الـ`Validation` الخادمية المرجع (**الدورات والحالات الميتة**) تُعرض **مفسَّرةً** وتُقترن بمواضعها؛ وعند فشل الإرسال **ينتقل التركيز إلى أول حقل غير صالح أو إلى ملخّص أخطاء مرتبط بحقوله**؛ و**خطأ النموذج العام** يحمل `error_code` و`request_id` **ظاهرين قابلين للنسخ ومعلَنين نصاً**؛ و**الحقل الإلزامي معلَن إلزامياً برمجياً** لا بالنجمة البصرية وحدها؛ و**شريط دورة الحياة يعلن الحالة النشطة نصاً** لا موضعاً بصرياً وحده.
- **تقليل الحركة:** **الحركة خاصية نظام تصميم لا ميتاداتا شاشة** — **لا يُدخل تعريفُ نوعٍ ولا مخرَجُ نموذج لغوي حركةً خاصة به**، ونبضُ التحميل وحركةُ الـskeleton **غير ضرورية** فتُلغى أو تُختزل عند التفضيل **مع بديل ساكن يحمل المعنى نفسه** وبـ**صفر فقدان معلومة أو وظيفة**.

## §5 معايير القبول
حزمة **Builder** في `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(هـ) **+** خاص: (أ) شريط دورة الحياة يعرض حالة التعريف من `enums.dictionary` بعد مواءمة FP-0001؛ (ب) الاعتماد يفرض SoD فعلياً (المعرِّف لا يعتمد نسخته) **وزر الاعتماد يحمل نمطه المعلَن في §3-هـ**؛ (ج) لا WYSIWYG بأسلوب low-code استهلاكي (بطاقة 11 — «يجب ألا يُرى»)؛ (د) كل تفعيل قبل اعتماد ⇒ ‏disabled بتفسير؛ (هـ) **كل سطح معلَن في §3-أ يحمل حقولَه المطلوبة بالقالب بلا قيمة `null`**، و**كل `DRAWER`/`DIALOG` قابل للإغلاق يعلن `focus_return_target`** بحكمه ودليله في §3-ز؛ (و) **لا إعلان `S8` بلا نمط** من الأربعة؛ (ز) **`S16`–`S20` كلها مصرَّحٌ بها في §4-أ** انطباقاً أو استثناءً معلَّلاً؛ (ح) لكل بند وجزء مسمّى في §3-د صفّه في §3-و، بقيمة أو بمعرّف تبعية؛ (ط) لكل فعل أعمال تنفّذه الأسطح صفّه في §5-أ.

> **حدّ صريح:** هذه بنودُ **قبولٍ للعقد**، **وليست نتيجةَ قياس**. **ولا يُعلَن في هذا العقد أيُّ معيار من `R3-A11Y-01`..`07` بحالة `PASS`** — حالتها ووعاؤها في `ui/UI_DESIGN_SYSTEM.md` §9 و`decisions/open-decisions.md`، و`FP-0001` يبقى **`BLOCKED`** والتجميد **`ACTIVE`**.

### §5-أ قبول الأفعال — مصفوفة فعل × حالة
> **السند:** القالب §5-أ. وترتيب التقييم ترتيب `ui/UI_ACTION_BUTTON_MODEL.md` §3 بلا تغيير، والصلاحية فيه قبل التحقق من المدخلات.
> **حدّها:** تصميم قبول. لا يُبنى هنا اختبار ولا يُنفَّذ ولا يُعلَن نجاح، ولا تنشئ المصفوفة فعلاً ولا صلاحية ولا حدثاً.

**ألفاظ الدليل:** **«فرق البيانات»** حالة الخادم قبل الطلب وبعده · **«سجل التدقيق»** الحدث بحقوله الإلزامية (actor · target · old · new · ts — `methodology/testing-strategy.md` صف Audit)، والرفض بحقوله في الكتالوج · **«استجابة الخادم»** نصها ورمزها · **«حالة الواجهة»** ما تعلنه نصاً بعد إقرار الخادم.

**الرفض والنزاع:** رفض الصلاحية حدثه `permission_denied` بحقوله (user · resource · policy · ts) في `catalogs/Feature_Technical_Architecture_Catalog.md` §11. ورفض التحقق ونزاع الإصدار (`S20`) ليسا رفض صلاحية: لا يُنسب إليهما هذا الحدث، ولا يُخترع لهما حدث. واختلاف صيغة اسم الحدث بين الكتالوج و`ui/UI_FIELD_NAMING.md` §1 قائم، ولا يُحسم هنا.

| الفعل | (1) النجاح | (2) الرفض الخادمي | (3) إبطال المعاينة | (4) منع ازدواج الأثر | (5) مطابقة البيانات والتدقيق | (6) تطابق الواجهة والخادم والبيانات | (7) الترتيب: غير مخوَّل بمدخلات ناقصة |
|---|---|---|---|---|---|---|---|
| **`screen.define`** — زر الحفظ لتعريف جديد | تُحفظ مسودة تعريف واحد، بلا DDL ولا ترحيل مطبَّق (`OD-BLD-1`). الدليل: فرق البيانات في `screen_definitions`، وسجل التدقيق `SCREEN_DEFINED` | طالب بلا `admin.metadata.manage`: لا تعريف يُنشأ. الدليل: فرق البيانات صفر صف، واستجابة الخادم بـ`error_code` و`request_id` بلا نص سياسة، و`permission_denied` بحقوله | لا ينطبق: لا معاينة قبل حفظ تعريف جديد، ولا نسخة سابقة له تتغيّر | نقرتان على زر الحفظ: تعريف واحد وحدث `SCREEN_DEFINED` واحد. الواجهة تعطّل الإرسال المزدوج (`S19`)، والخادم هو المانع. الدليل: فرق البيانات، وسجل التدقيق | المحفوظ هو ما أُرسل من حقول النموذج، و`SCREEN_DEFINED` يشير إلى التعريف نفسه. الدليل: مقابلة فرق البيانات بسجل التدقيق | رأس التعريف والشريط يعرضان ما أقرّه الخادم، ولا نجاح يُعلَن قبل إقراره. وفشل الحفظ `S14` والقيم المُدخلة باقية. الدليل: حالة الواجهة مقابل فرق البيانات | طلب بلا اسم كيان: الرفض عند الصلاحية قبل التحقق. لا يُسمّى الحقل الناقص ولا نوعه، ولا يُكشف أن اسماً مستعمل. الدليل: استجابة الخادم مطابقة لاستجابته لطلب كامل المدخلات عدا `request_id` |
| **`screen.version`** — زر الحفظ لنسخة من تعريف قائم، وزر «استبدال بعد اطلاع» | تُحفظ نسخة التعريف القائم في سلسلته، والنسخة الحاكمة لا تتغيّر بالحفظ (`OD-RAR-07`، ومحفّز إنشاء النسخة مؤجَّل فيه). الدليل: فرق البيانات في سلسلة النسخ، وسجل التدقيق `SCREEN_VERSIONED` | طالب بلا `admin.metadata.manage` على هذا التعريف: سلسلة النسخ كما هي. الدليل: فرق البيانات صفر صف، واستجابة الخادم بـ`error_code` و`request_id`، و`permission_denied` بحقوله | تغيّرت نسخة الخادم بعد فتح النموذج: يفشل `version-check`، ولا يُحفظ شيء، ويفتح `dialog_version_conflict` (`S20`). وإن تغيّرت ثانيةً والحوار مفتوح بطل عرض النسختين: إعادة تحقق، ثم عرض جديد، ثم قرار جديد (`OD-RAR-06`). الدليل: فرق البيانات صفر صف، وحالة الواجهة | نقرتان على زر الحفظ أو على زر «استبدال بعد اطلاع»: حفظ واحد وحدث `SCREEN_VERSIONED` واحد. الدليل: فرق البيانات، وسجل التدقيق | النسخ السابقة المعتمدة باقية في السلسلة بلا تعديل، و`SCREEN_VERSIONED` يشير إلى ما حُفظ. وهل ينشئ كل حفظ نسخة أم يحدّث المسودة الجارية: `DD-RT-VERSION-TRIGGER`. الدليل: سلسلة النسخ مقابل سجل التدقيق | نسخة الخادم في الحوار هي الفعلية بطابعها، وما يعرضه الباني بعد الحفظ هو المحفوظ. الدليل: حالة الواجهة مقابل سلسلة النسخ | طلبان بحقول ناقصة، لتعريف موجود ولتعريف غير موجود: استجابة واحدة لا تكشف وجود التعريف ولا رقم نسخته ولا بنية حقوله. الدليل: مقابلة الاستجابتين عدا `request_id` |
| **`policy.set`** — زر الحفظ حين تتغيّر السياسات في تبويب «السياسات»، وزر «استبدال بعد اطلاع» حين يفشل هذا الحفظ | تُحفظ سياسات RLS/FLS لهذا التعريف وحده في نسخته قيد التأليف، ولا تتغيّر السياسة النافذة بالحفظ: تسري بعد الاعتماد والتفعيل في الخط المحكوم (`FR-2.10` في تصميم `P2`). الدليل: فرق البيانات في سياسات التعريف، والسياسة النافذة بلا تغيّر، وسجل التدقيق `SCREEN_POLICY_CHANGED` | طالب بلا `admin.metadata.manage`: السياسة كما هي. الدليل: فرق البيانات صفر صف، واستجابة الخادم بلا نص السياسة القائمة، و`permission_denied` بحقوله. وطلب مخوَّل يعطّل RLS يُرفض بقاعدة `FR-2.5` (تصميم `P2`)، لا بصلاحية الطالب، فلا يُنسب إليه `permission_denied` | تغيّرت نسخة التعريف أو سياسته بعد فتح التبويب: يفشل `version-check` ويفتح `dialog_version_conflict` (`S20`)، ثم التسلسل نفسه في `OD-RAR-06`. الدليل: فرق البيانات صفر صف، وحالة الواجهة | نقرتان على زر الحفظ أو على زر «استبدال بعد اطلاع»: تغيير واحد وحدث `SCREEN_POLICY_CHANGED` واحد. الدليل: فرق البيانات، وسجل التدقيق | السياسة المحفوظة هي المرسلة، و`SCREEN_POLICY_CHANGED` يشير إلى التعريف نفسه، ولا سياسة لتعريف آخر تتغيّر. الدليل: فرق البيانات مقابل سجل التدقيق | تبويب «السياسات» يعرض المحفوظ، ومحاكاة «مَن سيرى؟» بعد الحفظ تعكسه بنتيجة الخادم. الدليل: حالة الواجهة مقابل استجابة الخادم للمحاكاة | طلب بمصفوفة أدوار ناقصة: الرفض عند الصلاحية. لا تُسمّى أدوار المصفوفة ولا حقولها. الدليل: استجابة الخادم خالية من أسماء الحقول والأدوار |
| **اعتماد النسخة** — زر التأكيد في `dialog_version_approval`. بلا `action_id`: `DD-RT-LIFECYCLE-ACTIONS` | تُعتمد النسخة المعروضة في الحوار بشخص غير معرِّفها، وقد اجتازت `checks` (`ADR-0040` §2). الدليل: فرق البيانات في حالة النسخة ومعتمِدها. واسم الحدث: `DD-RT-LIFECYCLE-ACTIONS` | معرِّف النسخة يطلب اعتمادها، أو طالب بلا الصلاحية: رفض من تقييم الصلاحية، وفصل المهام منه (`constitution.md` م2). و`S8:LOCKED` عرض لا حماية، فالطلب المباشر يُرفض كذلك. الدليل: فرق البيانات صفر صف، و`permission_denied` بحقوله | تغيّرت النسخة أو السياسة أو صلاحية المعتمِد والحوار مفتوح: يبطل ملخّص الأثر وما كُتب في حقل التأكيد، ثم إعادة تحقق وملخّص جديد وعرض الفرق وتأكيد جديد (`OD-RAR-06`). الدليل: استجابة الخادم، وفرق البيانات صفر صف | تأكيدان متطابقان: اعتماد واحد وسجل اعتماد واحد. الدليل: فرق البيانات | المعتمَد هو النسخة المعروضة نفسها، ومعتمِدها غير معرِّفها. الدليل: فرق البيانات. وحلقة الاعتماد في سلسلة التدقيق: `DD-RT-LIFECYCLE-ACTIONS` | الشريط يعلن المرحلة التي أقرّها الخادم بعد التأكيد، ويُعاد تقييم زر الاعتماد وزر «تفعيل» فوراً (`ui/UI_VISIBILITY_RULES.md` §5.4). الدليل: حالة الواجهة مقابل حالة النسخة | طلب بلا نص التأكيد `typed`: الرفض عند الصلاحية. لا يُذكر نقص التأكيد، ولا أن النسخة تنتظر اعتماداً، ولا مَن معرِّفها. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **تفعيل النسخة** — زر «تفعيل». بلا `action_id`: `DD-RT-LIFECYCLE-ACTIONS` | تصير النسخة المعتمدة هي الحاكمة، ويعلن الشريط Active (`S13`). الدليل: فرق البيانات في النسخة الحاكمة. واسم الحدث: `DD-RT-LIFECYCLE-ACTIONS` | طالب بلا الصلاحية: النسخة الحاكمة كما هي. الدليل: فرق البيانات صفر صف، و`permission_denied` بحقوله. وطلب مخوَّل لنسخة غير معتمدة يُرفض بحالتها، بلا `permission_denied` | `DD-RT-LIFECYCLE-ACTIONS`: لا سطح تأكيد قبل التفعيل في بطاقة 11، ومستوى تأكيده من عقد فعل غير معلَن | طلبا تفعيل متطابقان: تغيّر واحد في النسخة الحاكمة. الدليل: فرق البيانات | النسخة الحاكمة هي المعتمدة بهويتها وإصدارها، ولا تطبيق خارج الخط المحكوم (`ADR-0040` §2 صف `apply`). الدليل: فرق البيانات. وسلسلة التدقيق: `DD-RT-LIFECYCLE-ACTIONS` | فشل التفعيل بتعارض ترحيل: `S14` برسالته، والنسخة الحاكمة السابقة باقية ومعروضة حاكمةً. الدليل: حالة الواجهة مقابل النسخة الحاكمة | طلبان من غير مخوَّل، أحدهما بلا معرّف نسخة والآخر لنسخة غير معتمدة: الرفض عند الصلاحية باستجابة واحدة، بلا كشف المدخل الناقص ولا حالة النسخة ولا سبب امتناع تفعيلها. الدليل: مقابلة الاستجابتين عدا `request_id` |
| **التحقق** من التعريف المفتوح. بلا `action_id` ولا ضابط معلَن: `DD-RT-LIFECYCLE-ACTIONS` | يعيد الخادم نتيجة التعريف ومشكلاته مفسَّرة بمواضعها. الدليل: استجابة الخادم. واسم الحدث: `DD-RT-LIFECYCLE-ACTIONS` | طالب بلا `admin.metadata.manage`: لا نتيجة ولا تغيّر في حالة التعريف. الدليل: استجابة الخادم، وفرق البيانات صفر صف، و`permission_denied` بحقوله | لا ينطبق: لا معاينة قبل التحقق، ونتيجته ليست معاينة | طلبان متطابقان لتعريف لم يتغيّر: انتقال واحد في حالته على الأكثر. الدليل: فرق البيانات | `DD-RT-LIFECYCLE-ACTIONS`: لا حدث تحقق معلَناً يقابل النتيجة | النجاح أو الفشل والمشكلات كما في استجابة الخادم. الدليل: حالة الواجهة مقابل الاستجابة | طلب بلا معرّف تعريف: الرفض عند الصلاحية، بلا كشف وجود تعريف ولا مشكلاته. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **التأليف بالحوار** — طلب اقتراح وإدخاله في المسودة. بلا `action_id`: `DD-RT-LIFECYCLE-ACTIONS` | يدخل الاقتراح المسودة تعديلاً يثبته الخادم، ومعه واقعة الدخول في عملية واحدة (`ADR-0040` §6-1 و§6-2). metadata فقط. وفي تعريف جديد لم يُحفظ: `DD-RT-LIFECYCLE-ACTIONS`. الدليل: فرق البيانات في المسودة وسجل وقائع تأليفها | طالب بلا `admin.metadata.manage`: لا اقتراح يُولَّد ولا مسودة تتغيّر. الدليل: فرق البيانات صفر صف، و`permission_denied` بحقوله | `DD-RT-AUTHORING-MODES`: لا نص يبيّن عرض اقتراح بُني على مسودة تغيّرت بعده | إدخالان متطابقان للاقتراح نفسه: تعديل واحد في المسودة. الدليل: فرق البيانات | تعذّر تسجيل الواقعة يرفض العملية كلها بلا أثر جزئي (`ADR-0040` §6-2). الدليل: فرق البيانات صفر صف. وحدثه: `DD-RT-LIFECYCLE-ACTIONS` | ما يعرضه نموذج الباني بعد الإدخال هو المسودة في الخادم. واقتراح عُرض ولم يُدخل لا يظهر فيها. الدليل: حالة الواجهة مقابل المسودة | طلب اقتراح بوصف ناقص: الرفض قبل أي قراءة أو استدعاء نموذج (`constitution.md` م2). لا تُكشف حقول التعريف. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة الفرق** — ضابط مقارنة النسختين. `DD-RT-READ-BINDING` | تعرض `drawer_version_diff` الفرق بين النسختين المطلوبتين كما أعاده الخادم. الدليل: استجابة الخادم، وفرق البيانات صفر صف | طالب لا يملك صلاحية الصفحة ولا صلاحية قراءة النسخ: لا نسخة ولا فرق يُعاد. والصلاحية اللازمة للقراءة نفسها: `DD-RT-READ-BINDING`. الدليل: استجابة الخادم، و`permission_denied` بحقوله | لا ينطبق: لا تأكيد يلي عرض الفرق في هذه اللوحة | لا ينطبق: القراءة بلا أثر أعمال | لا صف يتغيّر. الدليل: فرق البيانات. وتدقيق هذه القراءة: `DD-RT-READ-BINDING` | المعروض هو نسختا الخادم المطلوبتان. وتعذّر التحميل `S6` لا فرق فارغ. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب بمرجع نسخة واحد: الرفض عند الصلاحية، بلا كشف وجود النسخة ولا عدد النسخ. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة المحاكاة** — ضابط المحاكاة. `DD-RT-READ-BINDING` | تعرض `drawer_visibility_simulation` نتيجة الخادم بوسم «محاكاة — لا أثر». الدليل: استجابة الخادم، وفرق البيانات صفر صف في التعريف وسياساته | طالب غير مخوَّل بـ`admin.policies`: لا يصله الضابط (`S7`)، وطلبه المباشر يُرفض. الدليل: استجابة الخادم بلا نتيجة، و`permission_denied` بحقوله | لا ينطبق: لا تأكيد ولا تنفيذ يلي المحاكاة | لا ينطبق: المحاكاة بلا أثر أعمال | لا سياسة تتغيّر. الدليل: فرق البيانات. والمحاكاة مدقَّقة (`ui/UI_ADMIN_CONSOLE_MODEL.md` §3-3)، وحدثها لهذه الشاشة: `DD-RT-READ-BINDING` | النتيجة المعروضة هي نتيجة الخادم، ولا تحسبها الواجهة. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب بلا نسخة تعريف محددة: الرفض عند الصلاحية، بلا كشف أسماء مستخدمين ولا أدوار ممّن سيرون. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة سلسلة التعريف** — ضابط سلسلة التعريف. `DD-RT-READ-BINDING` | تعرض `drawer_definition_audit_chain` أحداث `SCREEN_DEFINED` و`SCREEN_VERSIONED` و`SCREEN_POLICY_CHANGED` لهذا التعريف وحده، ضمن نطاق الناظر. الدليل: استجابة الخادم مقابل سجل التدقيق | طالب غير مخوَّل بـ`audit.view`: لا يصله الضابط (`S7`)، وطلبه المباشر يُرفض. الدليل: استجابة الخادم بلا أحداث، و`permission_denied` بحقوله | لا ينطبق: قراءة سجل لا تأكيد بعدها | لا ينطبق: قراءة بلا أثر أعمال | سجل التدقيق للإلحاق فقط (`constitution.md` م3): لا حدث يُعدَّل ولا يُحذف بالعرض. الدليل: فرق البيانات في السجل. وتدقيق هذه القراءة: `DD-RT-READ-BINDING` | عدد الأحداث المعروضة وترتيبها كما في استجابة الخادم. الدليل: حالة الواجهة مقابل الاستجابة | طلب بلا معرّف تعريف: الرفض عند الصلاحية، بلا كشف وجود أحداث. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة التعريف في الباني** — عند فتحه لتعريف قائم، وإعادة المحاولة في `S6` و`S16`، وزر «إلغاء وتحديث»، وفتح تبويب «التنقّل» أو «التوثيق» إن كان قراءة (`DD-RT-SIBLING-SCREENS`). `DD-RT-READ-BINDING` | يحمّل الباني التعريف كما هو في الخادم. وبزر «إلغاء وتحديث» لا تُحفظ نسختي. الدليل: فرق البيانات صفر صف، وحالة الواجهة | طالب بلا `admin.metadata.manage`، أو سُحبت صلاحيته قبل النقر: لا تعريف ولا نسخة تُعاد. وصلاحية قراءة التبويبين الأخيرين: `DD-RT-SIBLING-SCREENS`. الدليل: استجابة الخادم، و`permission_denied` بحقوله | لا ينطبق: قراءة بلا تأكيد بعدها | لا ينطبق: القراءة بلا أثر أعمال | سلسلة النسخ بلا تغيّر. الدليل: فرق البيانات. وتدقيق هذه القراءة: `DD-RT-READ-BINDING` | الشريط والرأس والحقول من نسخة الخادم نفسها، ويُعاد تقييم الأزرار بحالتها. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب بلا معرّف تعريف: الرفض عند الصلاحية، بلا كشف وجوده. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة القائمة** — عند فتح الصفحة، والفرز، والصفحات والتصفية إن وُجدت، وإعادة المحاولة وإعادة الفاشل. `DD-RT-READ-BINDING` | تعرض `page_definitions_list` الصفوف المسموحة بالترتيب المطلوب. الدليل: استجابة الخادم، وفرق البيانات صفر صف | طالب بلا `admin.metadata.manage`: لا صف ولا عدد يُعاد. الدليل: استجابة الخادم، و`permission_denied` بحقوله | لا ينطبق: لا معاينة ولا تأكيد | لا ينطبق: القراءة بلا أثر أعمال | لا تعريف يتغيّر. الدليل: فرق البيانات. وتدقيق هذه القراءة: `DD-RT-READ-BINDING` | حالة الفرز المعلَنة نصاً هي ترتيب الاستجابة. و`S18` يعلن ما لم يكتمل بعدده وأسبابه. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب فرز باسم عمود ناقص: الرفض عند الصلاحية، بلا تعداد الأعمدة القابلة للفرز. الدليل: مقابلتها باستجابة طلب غير مخوَّل بعمود فرز صحيح، عدا `request_id` |

وحين تتغيّر خصائص التعريف وسياساته قبل نقرة حفظ واحدة، فعدد الأفعال والأحداث المتوقعة في الخليتين (4) و(5) من صفوف `screen.define` و`screen.version` و`policy.set`: `DD-RT-SAVE-SCOPE`. وحفظ تبويب «التنقّل» بلا صف حتى يُحسم فعله: `DD-RT-SIBLING-SCREENS`. وإعادة المحاولة التي لا يذكرها عنوان صف، ومنها إعادة قراءة الفرق والمحاكاة في `S6`، تعيد فعلاً له صفه هنا، وتخضع لخلاياه.

## §6 الانحرافات وCorrection candidates `[حقيقة — aql@eab9f99]`
التجربة (‏screen-builder) بأنماطها الثلاثة مطابقة اتجاهاً لـ`OD-BLD-1`؛ الفروق المسجلة: **CC-RT-1** مسار التجربة ≠ ‏`/admin/metadata/screens`؛ **CC-RT-2** حالات `status_value` التجريبية تحتاج مواءمة شريط دورة الحياة (انظر قاموس التعدادات)؛ **CC-RT-3** حقول `RecordInstance` ‏camelCase. **حسم الثلاثة = نطاق FP-0001 نفسه** — مسجَّلٌ هنا لمنع الحسم الصامت، **ولم يُحسم أيٌّ منها في هذا الإصدار**، و**`FP-0001` يبقى `BLOCKED`**.

## §7 التبعيات
‏`identity.record` · ‏`enums.dictionary` (‏status_value/field_type) · عقد `admin.actions` (الأفعال المعروضة أزراراً) · مسار م10 للترحيلات المولَّدة (‏ADR-0032 §5). وذكر عقد هنا لا يجعله مصدراً لبنية سطح في هذه الشاشة (`ADR-0039` §2.1).

### §7-أ ‏`DOWNSTREAM DEPENDENCY` — تُسجَّل ولا تُحسم هنا
> **قاعدة قاطعة:** تسجيل تبعية ليس إضافة شرط رفع لـ`OD-FP-0001-FREEZE`، ولا نتيجة `PASS` أو `FAIL`. وكل تبعية مفتوحة هنا تُعرض عند `Phase Exit Review` لـ`R3`: محسومة، أو منقولة نقلاً حاكماً إلى مالك مسمّى (`OD-R3-SCOPE-2` §(ط)-7).

| `ID` | التبعية | سبب عدم الحسم | الوعاء أو الوجهة | المسؤول | موعد الحسم |
|---|---|---|---|---|---|
| **`DD-RT-ACTION-CATALOG`** | `define` و`version` و`set` ليست من كتالوج الأفعال المغلق (`ui/UI_FIELD_NAMING.md` §5)، وصف الجرد B يكتب `screen.define`/`screen.version`/`policy.set`. تعارض داخل المرتبة نفسها بلا وسم `Superseded`، فلا حسم صامتاً (`AUTHORITY.md` §2 القاعدة 2). ولم تُعَد تسمية أي معرّف | توسيع الكتالوج أو تصويب الصف قرار في الـ Registry، لا في عقد شاشة | `ui/UI_FIELD_NAMING.md` §5/§8 → `OD-NM-1` · `AUTHORITY.md` §2 القاعدة 2 | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3`. والشاشة من مرحلتَي 1 و2 في الجرد، فيُعرض الحسم أبكر من ذلك قبل ترقية هذا العقد |
| **`DD-RT-FIELDS`** | لا عقد حقل في المستودع: `contracts/fields/` غير موجود. فمصدر الاسم المتاح على مستوى العنصر (`ui/UI_DESIGN_SYSTEM.md` §9.4 (ب)) بلا وعاء، ومعه حبيبة `accessible_name_source` التي تقف عند السطح. ويمسّ هنا كل ضابط في الأسطح السبعة من جهة مصدر اسمه، وعلى الأخص: `screens.admin.record_types@0.3 / page_definitions_list / §3-د (4) / الاسم · حالة دورة الحياة · النسخة`، و`screens.admin.record_types@0.3 / page_definition_builder / §3-د (9)` بوجه المحتوى، و`screens.admin.record_types@0.3 / dialog_version_approval / §3-د (3)` | إنشاؤه يمسّ المرتبة 5، ولا ينشئه عقد شاشة | `decisions/open-decisions.md` → `OD-R3-CODIFY-1` §(د) الفجوتان 1 و9 | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-SIBLING-SCREENS`** | علاقة الشاشات الشقيقة بتبويبات الباني غير محسومة في ثلاثة شقوق. **(1) `admin.fields`:** تبويب في الباني بنص الجرد وبطاقة 11 و`ui/UI_ADMIN_CONSOLE_MODEL.md` §4-C، وهذا محسوم. وغير المحسوم: هل يحمل صفّه عقداً مستقلاً أم يغطيه هذا العقد، وصلة فعليه `field.add/edit` بزر الحفظ. **(2) `admin.navigation`:** صف مستقل بمسار `/admin/metadata/navigation` وفعلين `nav.add/reorder` وحدث `NAV_CHANGED`، وبطاقة 11 تجعل «التنقّل» تبويباً. فلا يُعرف أيحفظ التبويب عناصر التنقّل بفعلَيها أم خصائص في تعريف الشاشة، ولا هل يقرأ `navigation_items` من الخادم عند فتحه، وبأي فعل وصلاحية: فعلاه في الجرد B للكتابة، ولا فعل قراءة معلَناً. **(3) `admin.generation_docs`:** صف مستقل بمسار `/admin/metadata/screens/{id}/docs`، وفعله في الجرد B `docs.view` بصلاحية `admin.metadata.view`، بلا حدث معلَن. وبطاقة 11 تجعل «التوثيق» تبويباً، و`ui/UI_PROGRESSIVE_DISCLOSURE.md` §5.5 يعدّد تبويبات الباني ثلاثة بلا «التوثيق». ومنه: هل يقرأ التبويب تاريخ التوليد، وأبذلك الفعل وصلاحيته أم بصلاحية هذه الصفحة | حدود الشاشة والتبويب والعقد من الجرد وبطاقته، بقرار Specification Architect (`ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(ج)-2)، لا من عقد شاشة. ولم يُنشأ عقد لأيٍّ منها ولم يُخترع مسار | `ui/UI_SCREEN_INVENTORY.md` · بطاقة 11 | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-DIFF-SURFACE`** | لفظ الكتالوج في وعاء الفرق والمحاكاة: `ui/UI_COMPONENT_STATES.md` §10 `S3` يصف «tab آخر مفتوح (diff/محاكاة/تبعيات)»، بلا وسم `Superseded`. والوعاء نفسه محسوم `DRAWER` بمعيار حوكمة الشاشات §(ج)-1، الذي يحصر الحسم في `ui/UI_INTERACTION_MODEL.md` §1–§4: «diff بين نسختين» و«محاكاة» لوحة جانبية، وتوافقه بطاقة 11 و`ui/UI_PROGRESSIVE_DISCLOSURE.md` §5.5. فالباقي مواءمة ذلك اللفظ | تصويب اللفظ تعديل لملف في `ui/**`، لا في عقد شاشة | `ui/UI_COMPONENT_STATES.md` §10 | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-A11Y-ENFORCEMENT`** | `methodology/testing-strategy.md` لا يعرّف نوع اختبار إتاحة، فلا تعريف لنوع الدليل الآلي الذي تطلبه بنود §8 | المنهجية مرتبة أعلى، ولا يعدّلها عقد شاشة | `OD-R3-CODIFY-1` §(د) الفجوة 3 ← `methodology/testing-strategy.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-A11Y-GATE`** | `ui/UI_GATE_REVIEW_CHECKLIST.md` بلا بند إتاحة، فلا نقطة إنفاذ لـ§9 من نظام التصميم عند تسليم هذه الشاشة | تعديل القائمة خارج عقد الشاشة | `OD-R3-CODIFY-1` §(د) الفجوة 2 ← `ui/UI_GATE_REVIEW_CHECKLIST.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-A11Y-STATES`** | `ui/UI_COMPONENT_STATES.md` بلا بُعد إتاحة لحالات `S1`–`S20`: لا نص فيه يبيّن إعلان كل حالة ولا سلوك التركيز عند دخولها والخروج منها. وما يعلنه العقد نصاً من حالات (§4) لا يغني عنه | الكتالوج خارج عقد الشاشة | `OD-R3-CODIFY-1` §(د) الفجوة 5 ← `ui/UI_COMPONENT_STATES.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-SCOPE-CHANGE`** | مآل السطح المفتوح وصفحته حين يتغيّر نطاق الناظر أو صلاحيته قبل الإغلاق: لا نص يقرر أتبقى الصفحة فتقع العودة إلى الهدف المعلَن في §3-ز، أم تُسحب فيصير خروجاً. وأقرب نص `ui/UI_VISIBILITY_RULES.md` §5.1، ويخص انتهاء علاقة ReBAC وحدها («يختفي في التنقّل التالي»). ويمسّ هنا: الأسطح الخمسة القابلة للإغلاق، وخاصة `drawer_visibility_simulation` (ضابطه لمخوّلي `admin.policies`) و`drawer_definition_audit_chain` (ضابطه للمخوّل) | توقيت إعادة الحساب من سياسة الصلاحيات، لا من عقد شاشة | عقد الصلاحيات التفصيلي — `methodology/RECONCILIATION_ROADMAP.md` صف `R4`، ومعه `ADR-0037` | Specification Architect يصوغ · SA يقرر | عند تفعيل `R4`، بأمر مالك، بلا تاريخ |
| **`DD-RT-READ-BINDING`** | تفاعلات تقرأ بيانات محمية، فصنفها فعل أعمال (القالب §3.5)، ولا `action_id` معلناً لها في §2: تحميل القائمة وتحميل التعريف عند فتح السطح، وفتح `drawer_version_diff`، وفتح `drawer_visibility_simulation`، وفتح `drawer_definition_audit_chain`، وزر «إلغاء وتحديث»، وفرز القائمة، وصفحاتها وتصفيتها إن وُجدت، وإعادة المحاولة حيث تعيد قراءة. أما فتح تبويبَي «التنقّل» و«التوثيق» إن كان قراءة ففي `DD-RT-SIBLING-SCREENS`. ومعها: هل تُسجَّل كل قراءة منها حدثاً وبأي اسم، ومنه حدث المحاكاة لهذه الشاشة. وصلاحية كل قراءة: الفرق يظهر ضابطه بصلاحية الصفحة، والأقرب لقراءته `*.view` للهدف (`version.compare`) و`admin.metadata.view` في صف `admin.generation_docs` من الجرد B. وقريب منها بلا تبنٍّ: `version.compare` في `ui/UI_ACTION_BUTTON_MODEL.md` §6.c بصلاحية «runs.read أو *.view للهدف»، والمحاكاة في صف الجرد B لـ`admin.policies` (`policy.create/edit/simulate`، والحدث `PERMISSION_SIMULATED`)، واسمها `permissions.simulate` في `ui/UI_ADMIN_CONSOLE_MODEL.md` §4-B. وبطاقة 11 تسمّي المخوَّلين «مخوّلي admin.policies»، وهو معرّف شاشة صلاحيتها في الجرد B `admin.policies.manage`، ولا نص يربطها بضابط المحاكاة هنا | تسجيل فعل أو ربطه قرار في الـ Registry، ولا يخترع العقد معرّفاً | سجل الأفعال و`ui/UI_FIELD_NAMING.md` §5/§8 → `OD-NM-1`، وصف الجرد B | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3`. والشاشة من مرحلتَي 1 و2 في الجرد، فيُعرض الحسم أبكر من ذلك قبل ترقية هذا العقد |
| **`DD-RT-LIFECYCLE-ACTIONS`** | أفعال اعتماد النسخة وتفعيلها بلا `action_id` ولا حدث تدقيق في صف الجرد B، ولا صلاحية معلَنة لهما غير `admin.metadata.manage` بقيد فصل المهام. ومعها مستوى تأكيد التفعيل: لا سطح له في بطاقة 11. وكذلك التحقق، والتأليف بالحوار، ومنه إدخال اقتراح في تعريف جديد لم يُحفظ: هل ينشئ مسودته في الخادم، وبأي فعل وحدث. و`ui/UI_COMPONENT_STATES.md` §10 `S15` يعدّد خمسة أحداث (DEFINED/VALIDATED/APPROVED/ACTIVATED/ROLLED_BACK)، ولا يقابلها في صف الجرد B لهذه الشاشة حدثٌ للتحقق ولا للاعتماد ولا للتفعيل ولا للتراجع. ومرحلتا Validated وRolledBack في شريط دورة الحياة، وحالة «بانتظار اعتماد شخص مختلف» (`S12`)، بلا فعل ولا ضابط معلَن ينقل إليها. ولا ضابط تراجع في بطاقة 11 ولا في هذا العقد. وقريب منها بلا تبنٍّ: `migration.approve` وحدثاه في `ui/UI_ACTION_BUTTON_MODEL.md` §6.b، وهو لشاشة `admin.migrations` | تسجيل الأفعال وأحداثها قرار في الجرد والـ Registry، ولا يخترع العقد معرّفاً ولا حدثاً | صف الجرد B وسجل الأفعال → `OD-NM-1` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3`. والشاشة من مرحلتَي 1 و2 في الجرد، فيُعرض الحسم أبكر من ذلك قبل ترقية هذا العقد |
| **`DD-RT-BUILDER-FORM`** | حقول نموذج الباني في كل تبويب: أسماؤها وترتيبها. موضعه: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (9)` بوجه المحتوى. وأقرب مصدر `FR-1.5` في تصميم `P1` و`FR-2.1` في تصميم `P2`، ولا يوزّعان الحقول على التبويبات | بطاقة 11 تسمّي التبويبات ولا تسمّي حقولها، وتعدادها هنا تفصيل يتجاوز المصادر | بطاقة 11، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-AUTHORING-MODES`** | محتوى جزء الحوار: `screens.admin.record_types@0.3 / page_definition_builder / §3-د (10)` بوجه المحتوى. ومعه ضابط التنقّل بين أوضاع الباني الثلاثة، وموضع شارة «مُولَّد» والـ diff المهيكل (`screens.admin.record_types@0.3` ثم «§3-ب القاعدة 3»)، وعرض اقتراح بُني على مسودة تغيّرت بعده. وظهور حقول نموذج الباني، البند (9)، في الوضع المحادثي: للتحرير أم للقراءة أم لا تظهر | `OD-BLD-1` يقرر الأوضاع وحدودها والشارة والـ diff، ولا يبيّن أجزاء الحوار ولا مواضعها | `ui/UI_ADMIN_CONSOLE_MODEL.md` §4-C وبطاقة 11، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-DIFF-VIEW`** | بنية عرض الفرق بين النسختين: `screens.admin.record_types@0.3 / drawer_version_diff / §3-د (2)` بوجه المحتوى. `ui/UI_DESIGN_SYSTEM.md` §7 يقرر عرضاً محايداً (مضاف/محذوف) ولا يعيّن أجزاءه، ولا نص يبيّن كيف تُحدَّد النسختان المقارَنتان. وهي غير `DD-RT-DIFF-SURFACE` التي تخص لفظ الكتالوج في الوعاء | تفصيل يتجاوز المصدر | `ui/UI_DESIGN_SYSTEM.md` §7 و`OD-P1-2` (حبيبة الإصدارات والـ diff)، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-SIMULATION-VIEW`** | بنية نتيجة المحاكاة داخل `drawer_visibility_simulation`: `screens.admin.record_types@0.3 / drawer_visibility_simulation / §3-د (3)` بوجه المحتوى. `ui/UI_DESIGN_SYSTEM.md` §7 يقرر نتيجة مفسَّرة معنونة «محاكاة — لا أثر»، ولا يعيّن أجزاءها | تفصيل يتجاوز المصدر، وأصله `FR-4.6` | `ui/UI_DESIGN_SYSTEM.md` §7، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-AUDIT-VIEW`** | بنية عرض الأحداث داخل `drawer_definition_audit_chain`: أجزاء الحدث المعروضة وترتيبها. موضعه: `screens.admin.record_types@0.3 / drawer_definition_audit_chain / §3-د (2)` بوجه المحتوى. النص يسمّي الأحداث ولا يعيّن أجزاءها | تفصيل يتجاوز الكتالوج | `ui/UI_COMPONENT_STATES.md` §10 `S15`، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-IMPACT-SUMMARY`** | أجزاء «ملخّص الأثر المعلَن» في `dialog_version_approval` عدا بيان فصل المهام: `screens.admin.record_types@0.3 / dialog_version_approval / §3-د (2)` بوجه المحتوى. `ui/UI_DESIGN_SYSTEM.md` §4 يوجبه قبل الأزرار ولا يعيّن أجزاءه. ومنها موضع عرض الفرق بعد إبطال المعاينة (§5-أ)، وشكل ذلك الفرق مما أجّله `OD-RAR-06` | تفصيل يتجاوز المصدر | `ui/UI_ACTION_BUTTON_MODEL.md` §2 و`ui/UI_DESIGN_SYSTEM.md` §4، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-CONFLICT-VIEW`** | بنية عرض محتوى كل نسخة في `dialog_version_conflict`: `screens.admin.record_types@0.3 / dialog_version_conflict / §3-د (2)`، جزآه بوجه المحتوى. `S20` يقرر النسختين وطابعيهما والخيارين، ولا يبيّن أجزاء المحتوى المعروض. والدمج الحقلي غير معلَن في هذا العقد، فلا يُتاح | تفصيل يتجاوز الكتالوج | `ui/UI_COMPONENT_STATES.md` `S20`، وما أجّله `OD-RAR-06` من شكل الفرق وسلوك التعارض، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-BUILDER-ROUTE`** | السطح `page_definition_builder` بلا `route` في الجرد: صف الشاشة يحمل مساراً واحداً `/admin/metadata/screens`. و`ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(ج)-3 يجعل كل سطح `page` قابلاً للفتح بمساره الكنسي مباشرة، فلا مسار يُفتح به الباني مباشرة. ونظيره `DD-AC-3` في عقد `admin.actions` | المسار من صف الجرد بقرار Specification Architect (المعيار نفسه §(ج)-2)، ولا يخترعه عقد شاشة | `ui/UI_SCREEN_INVENTORY.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-RT-STATE-ORDER`** | موضع عناصر الحالات من ترتيب أسطحها: صفوف التحميل في القائمة وهيكله في الباني ولوحة الفرق (`S4`) · حالة الفراغ في القائمة (`S5`) · رسالة خطأ التحميل بـ`error_code` و`request_id` وزر إعادة المحاولة، ولوحة أخطاء الـ Validation البيانية (`S6`)، عدا ما يحمله ملخّص الأخطاء · مؤشر «بانتظار اعتماد شخص مختلف» (`S12`) · إشعار نجاح التفعيل (`S13`) · رسالة فشل التفعيل وإجراؤها التصحيحي المقترح (`S14`) · نتيجة الحفظ على النموذج، نجاحاً (`S13`) وفشلاً (`S14`)، عدا ما يحمله ملخّص الأخطاء · شريط حالة الاتصال وآخر تحديث وزر إعادة المحاولة (`S16`) · لوحة «لم يكتمل» وزر إعادة الفاشل (`S18`) · مؤشر الحفظ (`S19`). ومواضع ذكرها في «مذكور بلا تعيين أو غير مرسوّ» من §3-و. ومعه: زر إعادة المحاولة في `S6` لا يذكره §10 من الكتالوج، وأقرب نص §6 منه وهو لـ`run.list`. | المصادر تسمّي العناصر ولا تقرر موضعها بين بنود السطح، وإدراجها قرار في الترتيب كله | هذا العقد §3-د، ومعه `ui/UI_COMPONENT_STATES.md` §10 وقسم `S16`–`S20` | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-DRAWER-STATES`** | حالة التحميل (`S4`) لـ`screens.admin.record_types@0.3 / drawer_visibility_simulation`، وحالتا التحميل والخطأ (`S4` و`S6`) لـ`screens.admin.record_types@0.3 / drawer_definition_audit_chain`: كلتاهما قراءة محمية قد تتأخر أو تتعذّر، ولا نص يعلنها لهما. وأقرب نص `ui/UI_DESIGN_SYSTEM.md` §8 «الحالات العامة»، وهو يقرر شكل الحالتين عامةً | ما لم يُذكر لمكوّن لا يُصمَّم (`ui/UI_COMPONENT_STATES.md` «قواعد قراءة»)، ولا يعلن العقد حالة من عنده | `ui/UI_COMPONENT_STATES.md` §10 و`ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 11 | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-SORTABLE`** | أيّ أعمدة القائمة قابل للفرز: `screens.admin.record_types@0.3 / page_definitions_list / §3-د (4) / الاسم · حالة دورة الحياة · النسخة`. والفرز معلَن في §3-د (5) و§3-ب، وبطاقة 11 لا تعيّن أعمدته، ومنه: هل يقبله أي عمود. و`ui/UI_DESIGN_SYSTEM.md` §4 «فرز/فلترة معلنة» يوجب إعلان ما يوجد منهما لا وجوده، ولا ضابط تصفية في البطاقة، فلا يعلنه العقد. ويتغيّر به ما يستقبل التركيز من الرؤوس | لا نص يعيّنه | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 11، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-SAVE-SCOPE`** | نطاق زر الحفظ الواحد، `screens.admin.record_types@0.3 / page_definition_builder / §3-د (11) / زر الحفظ`، حين تتغيّر خصائص التعريف وسياساته معاً: أيحفظ التبويب النشط وحده، أم النموذج كله بفعلين وحدثين (`screen.define` أو `screen.version`، ومعه `policy.set`). و`FR-2.5` في تصميم `P2` يعرّف سياسة النطاق «عند التعريف»، فاجتماعهما حالة عادية | المصادر تسمّي الأفعال الثلاثة ولا تبيّن صلتها بزر واحد | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 11، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-RT-VERSION-TRIGGER`** | هل ينشئ كل حفظ لتعريف قائم نسخة في السلسلة، أم يحدّث المسودة الجارية حتى تقديمها. ويمسّ صف `screen.version` في §5-أ، وما يعرضه صف القائمة من حالة ونسخة حين توجد مسودة فوق نسخة حاكمة | `OD-RAR-07` يفرّق بين المسودة والنسخة الحاكمة، وأجّل «محفّز إنشاء النسخة وسياسة المسودات والترحيل» | `OD-RAR-07`: قيوده المؤجَّلة، ومعه `OD-P1-2` لحبيبة الإصدارات | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |

### §7-ب التبعيات المحسومة — بيان إغلاق

| `ID` | ما كان ناقصاً | سند الحسم | ما بقي بعده |
|---|---|---|---|
| **`DD-RT-CONTROL-ID`** | `<control_id>` قيمة في القالب §3.2 بلا نمط ولا نطاق تفرّد، وليس من الأنواع الثمانية في `ui/UI_FIELD_NAMING.md` §1 | `OD-R3-MIGRATE-1` القرار الأول: مرجع محلي للعقد، مقنَّن في القالب §3.2-أ (`RV23-04`) | لا شيء |
| **`DD-RT-APPROVAL-PATH`** | تعارض نصّي بين معيار العقود §2 ودورة الاعتماد في القالب | `OD-R3-SCOPE-2` §(و)-1: المسار `SA SIGNATURE OR APPROVED FP GATE`، والوعاءان متطابقان عليه | لا شيء. والحالة تبقى `Candidate` |
| **`DD-RT-A11Y-ENFORCEMENT`** | شق منها: القالب §8 بلا حد أدنى للإتاحة (`OD-R3-CODIFY-1` §(د) الفجوة 4) | `OD-R3-UI-5` القرار الرابع: الحد الأدنى في القالب §8، ومطبَّق في §8 من هذا العقد | `DD-RT-A11Y-ENFORCEMENT` للفجوة 3 · `DD-RT-A11Y-GATE` للفجوة 2 · `DD-RT-A11Y-STATES` للفجوة 5 |

و`OD-GOV-2` محسوم بـ`OD-R3-SCOPE-2` §(و)-6: لا عقد `Approved` مطلوب لمجرد إغلاق `R3`، والمرتبة 5 يجوز بقاؤها خالية عمداً خلالها.

## §8 الاختبارات
تعريف جديد → نسخة → اعتماد بشخص مختلف (رفض اعتماد الذات) · ‏Validation بدورة فاشلة يظهر error مفسَّراً · محاكاة «مَن سيرى؟» تعكس السياسات (نتيجة خادم لا منطق عميل) · لقطتا RTL ‏Light/Dark · **إعلان كل سطح من §3-أ بحقوله المطلوبة** · **استعادة التركيز إلى `focus_return_target` المعلَن بعد إغلاق كل `DRAWER`/`DIALOG`** · **إعلان نمط `S8` لكل ضابط معطَّل** · **اقتران رسائل الخطأ بحقولها في الـ Builder** · **تصريح `S16`–`S20` مطابقٌ لـ§4-أ** · **سلوك العرض الضيّق مع حفظ اقتران «الاسم ⇄ القيمة»**.

### اختبار الأفعال
بند لكل صف في مصفوفة §5-أ. كل بند يختبر خلايا صفّه السبع، ويحيل إليها ولا ينسخها. والخلية التي قيمتها معرّف تبعية لا تُختبر قبل حسمها.
1. صف `screen.define`.
2. صف `screen.version`، ومنه «استبدال بعد اطلاع» من `dialog_version_conflict`.
3. صف `policy.set`، ومنه «استبدال بعد اطلاع» حين يفشل حفظ السياسات.
4. صف «اعتماد النسخة»، ومنه طلب المعرِّف نفسه مباشرةً من غير الواجهة.
5. صف «تفعيل النسخة»، ومنه طلب تفعيل نسخة غير معتمدة.
6. صف «التحقق».
7. صف «التأليف بالحوار».
8. صف «قراءة الفرق».
9. صف «قراءة المحاكاة».
10. صف «قراءة سلسلة التعريف».
11. صف «قراءة التعريف في الباني».
12. صف «قراءة القائمة».

### الإتاحة — الحد الأدنى
القواعد في `ui/UI_DESIGN_SYSTEM.md` §9.2–§9.8، والإحالة إلى بنودها بحروفها. وعمود الدليل يحيل إلى حقل «الدليل المطلوب» في القاعدة نفسها، ويضيف ما يخص هذه الشاشة.

| القاعدة | الأسطح المنطبقة | نتائج القبول المطلوبة | الدليل المطلوب | الاستثناء المعلَن |
|---|---|---|---|---|
| **`R3-A11Y-01`** البنية الدلالية | الأسطح السبعة. والبند (أ)، وهو العنوان الرئيس الواحد، على `page_definitions_list` و`page_definition_builder` وحدهما. والبند (ب) على مستوى الإطار العام، لا داخل هذه الأسطح | §9.2 (أ) و(ج)–(ط) | §9.2، بمسار الجزء الثابت: مطابقة البنية لهذا العقد بإصداره ولكل سطح وجزء بإشارته في §3-و، ومخرَجان بنيويان لتشغيلين مستقلين. والجزء الذي قيمته في §3-و معرّف تبعية لا يُقبل له دليل قبل حسمها | لا استثناء: استثناء القاعدة لأسطح `Canvas` وحدها |
| **`R3-A11Y-02`** ترتيب التركيز | الأسطح السبعة. والبند (ط) على سطحَي `PAGE`. ولا سطح هنا من نوعَي البند (و) | §9.3 (أ)–(د) و(ز)–(ي). و(هـ) يُقاس ضمن `R3-A11Y-05`: الأسطح الخمسة القابلة للإغلاق كلها حاجبة | §9.3: سجل تسلسل التركيز لكل سطح مقابل ترتيبه في §3-د، ونمط `S8` لزر الاعتماد وزر «تفعيل» من §3-هـ. وعناصر الحالات بلا بند ترتيب (`DD-RT-STATE-ORDER`): لا يُدّعى لها استيفاء البند (أ) حتى يُعلَن ترتيبها | لا استثناء |
| **`R3-A11Y-03`** التسميات والأوصاف | الأسطح السبعة | §9.4 (أ)–(ي)، عدا (ز): لا حقل مقنَّعاً في هذه الشاشة (`ui/UI_COMPONENT_STATES.md` §10 `S10`) | §9.4: جرد العناصر بأسمائها ومفاتيحها لكل سطح. وضابط «فتح Builder» باسم يميّز صفّه. ومصدر الاسم على مستوى العنصر بلا وعاء: `DD-RT-FIELDS` | لا استثناء معلَناً |
| **`R3-A11Y-04`** اقتران الخطأ | `page_definition_builder` (حقول النموذج وملخّص الأخطاء) · `dialog_version_approval` (حقل التأكيد `typed`) · `page_definitions_list` و`drawer_version_diff` و`drawer_visibility_simulation` (خطأ التحميل `S6`). ولا تنطبق على `dialog_version_conflict`: لا حقل فيه، والنزاع ليس خطأ حقل. وانطباقها على `drawer_definition_audit_chain` عند تعذّر القراءة يتبع حسم `DD-RT-DRAWER-STATES` | §9.5 (أ)–(ي). ولأسطح خطأ التحميل البنود (ج) و(هـ)–(ي)، ولا محل فيها لـ(أ) و(ب) و(د): لا حقل إدخال | §9.5: حالة سلبية للنموذج، ومنها Validation بدورة فاشلة، وحالة سلبية لحقل التأكيد. وانتقال التركيز إلى أول حقل غير صالح أو إلى ملخّص الأخطاء | لا استثناء. ووسم «محاكاة — لا أثر» ليس خطأً، ويخضع لـ`R3-A11Y-03` |
| **`R3-A11Y-05`** حصر التركيز | `drawer_version_diff` · `drawer_visibility_simulation` · `drawer_definition_audit_chain` · `dialog_version_approval` · `dialog_version_conflict`. ولا تنطبق على سطحَي `PAGE`: ليسا حاجبين | §9.6 (أ)–(ي) | §9.6: دورة كاملة لكل سطح، تنتهي عند الضابط المعلَن في §3-ز. وموضع التركيز الابتدائي في الحوارين: ليس زر التأكيد، ولا زر «استبدال بعد اطلاع» | لا استثناء: الاستثناء المنصوص يخص `queue.approval_detail` |
| **`R3-A11Y-06`** تقليل الحركة | كل سطح يحمل انتقالاً: انزلاق اللوحات الثلاث، وفتح الحوارين وإغلاقهما، وهيكل التحميل (`S4`) في سطحَي `PAGE` و`drawer_version_diff`، ومؤشر الحفظ (`S19`) في `page_definition_builder` وفي الحوارين، وتغيّر مرحلة شريط دورة الحياة | §9.7 (أ)–(ح) | §9.7: مقارنة قبل التفضيل وبعده، وجرد كل حركة ببديلها الساكن (§4 «تقليل الحركة») | لا استثناء: لا مؤشّر تقدّم بقيمة متغيّرة معلَن في هذه الشاشة |
| **`R3-A11Y-07`** دلالات الجداول | `page_definitions_list` (جدول القائمة). وفي غيره بحسب ما تحسمه التبعية: الفرق (`DD-RT-DIFF-VIEW`)، والمحاكاة (`DD-RT-SIMULATION-VIEW`)، والسلسلة (`DD-RT-AUDIT-VIEW`)، ومصفوفة FLS في تبويب «السياسات» (`DD-RT-BUILDER-FORM`)، وعرض النسختين (`DD-RT-CONFLICT-VIEW`)، وملخّص الأثر (`DD-RT-IMPACT-SUMMARY`) | §9.8 (أ)–(د) و(ح)–(ل) و(ن) و(س)، و(هـ) و(ز) إن أُضيفت تصفية أو صفحات (§3-ب). و(و) بلا محل: لا تحديد صفوف معلَناً. و(م) لا ينطبق على القائمة: أعمدتها معيَّنة في §3-د (4)، لا مولَّدة | §9.8: خريطة خلية ⇄ رأس للأعمدة الثلاثة، وإعلان الفرز و`empty`/`loading`/`error` نصاً، والعرض الضيّق | استثناء §9.8 للجداول ذات الرأس الواحد من التصريح الصريح في (ب). السبب: رأس واحد بلا رأس صف. والنطاق: جدول `page_definitions_list` وحده |

ونوع الدليل الآلي لهذه البنود بلا تعريف في المنهجية: `DD-RT-A11Y-ENFORCEMENT`. ونقطة إنفاذها عند تسليم الواجهة: `DD-RT-A11Y-GATE`. وبُعد الإتاحة لحالات الكتالوج: `DD-RT-A11Y-STATES`. وموضع عناصرها من الترتيب: `DD-RT-STATE-ORDER`.

### بنود لازمة بأسطحها
1. **ترتيب التركيز** مقابل §3-د، لكل سطح: `page_definitions_list` · `page_definition_builder` · `drawer_version_diff` · `drawer_visibility_simulation` · `drawer_definition_audit_chain` · `dialog_version_approval` · `dialog_version_conflict`. و`page_definition_builder` يُفحص في أوضاع الباني الثلاثة (وترتيبه في الوضع المحادثي بعد حسم `DD-RT-AUTHORING-MODES`)، ولمستخدم مخوَّل بالبندين (5) و(6) ولغير مخوَّل بهما.
2. **احتجاز التركيز وعودته** إلى الهدف المعلَن في §3-ز: اللوحات الثلاث إلى ضوابطها، والحواران إلى `active_tab`. ويُفحص الحواران بعد الإلغاء وبعد إتمام القرار، لأن زر الاعتماد قد يزول بعده.
3. **حالة سلبية:** عنصر بلا اسم متاح صالح في أي سطح من السبعة يُمنع نشره (`ui/UI_DESIGN_SYSTEM.md` §9.4 (ط)).
4. **آلية التخطّي وعنوان رئيس واحد** في `page_definitions_list` وفي `page_definition_builder`.

### أبعاد الفحص وحدوده
- **اللغة والعرض:** كل بند أعلاه في `ar` بـRTL و`en` بـLTR، وفي العرضين العريض والضيّق.
- **الوضعان الفاتح والداكن:** التزام لقطتَي RTL ‏Light/Dark قائم بنصه. والوضع الداكن يُفحص حيث يُفعَّل: تأجيله في `OD-UX-3`، والتعارض مسجَّل في `OD-R3-CODIFY-1` §(د) الفجوة 6. ولا يُفترض هنا تفعيل ولا نجاح.
- **المسار المولَّد وعقد الحقل:** لا جزء في §3-و مصدره `metadata_rendered`. فإن حُسم محتوى البند (9) أو البند (10) من `page_definition_builder` ردّاً إلى تعريف، فشل `R3-A11Y-03` و`R3-A11Y-07` (م) مغلقاً عليه حتى يوجد عقد الحقل (`OD-R3-CODIFY-1` §(د) الفجوتان 1 و9): `DD-RT-FIELDS`.
- **المسار المُعان:** لا يسمّي هذا العقد نوع تعريف مصدراً لبنية سطح، فلا يُطلب له دليل هذا المسار. ودليل التأليف المُعان للتعريف الناتج يُنتَج في `checks` و`approval` (`ADR-0040` §9-2).
- لقطات الشاشة وحدها لا تكفي دليلاً على أيٍّ مما سبق. ولا يُبنى هنا اختبار ولا يُنفَّذ، ولا يُعلَن معيار من `R3-A11Y-01`..`07` بحالة `PASS`.

**Related:** `SCREEN_CONTRACT_TEMPLATE.md` · `../NAMING_AND_CONTRACTS_STANDARD.md` · `../identity/RECORD_IDENTITY.md` · `../enums/ENUMS_DICTIONARY.md` · `../../ui/UI_SCREEN_GOVERNANCE_STANDARD.md` · `../../ui/UI_SCREEN_BEHAVIOR_CARDS.md` (بطاقة 11) · `../../ui/UI_COMPONENT_STATES.md` · `../../ui/UI_FIELD_NAMING.md` · `../../ui/UI_INTERACTION_MODEL.md` · `../../ui/UI_ACTION_BUTTON_MODEL.md` · `../../ui/UI_VISIBILITY_RULES.md` · `../../ui/UI_PROGRESSIVE_DISCLOSURE.md` · `../../ui/UI_ADMIN_CONSOLE_MODEL.md` · `../../ui/UI_DESIGN_SYSTEM.md` §9 · `../../decisions/adr/ADR-0039-ui-rendering-and-authoring.md` · `../../decisions/adr/ADR-0040-ui-rendering-enforcement-and-evidence.md` · `../../decisions/open-decisions.md` · `admin.actions.md` · `run.list.md`
