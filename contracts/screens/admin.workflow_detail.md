# عقد الشاشة — `admin.workflow_detail` (تفصيل Workflow ودورة حياته)

```contract
id: screens.admin.workflow_detail
version: 0.2
status: Candidate
owner: Specification Architect (SA-delegated)
since: 2026-08-07 (R3) — بذرةٌ مؤلَّفة بأمر مالك مستقل، مشتقّة من **بطاقة السلوك 25**
delta: 2026-12-30 (R3 — `OD-R3-MIGRATE-1`) — 0.1 ⇒ 0.2: ترحيل إلى `SCREEN_CONTRACT_TEMPLATE.md` 1.4 و`ADR-0039` و`ADR-0040`: ترتيب مرقّم لكل سطح من السبعة وفيه أفعال الرأس الثلاثة بأسمائها (§3-د) + صنف لكل تفاعل (§3-ب) + إعلان مصدر البنية (§3-و) + أهداف عودة التركيز، وفيها `active_tab` للحوارات الأربعة (§3-ز) + مصفوفة قبول الأفعال (§5-أ) + جدول التبعيات بستة أعمدة ضمّ القرارات المفتوحة، وبيان الإغلاق (§7-أ و§7-ب) + الحد الأدنى للإتاحة (§8) + تصحيح ما تقادم. بلا تغيير في هوية الشاشة ولا غرضها ولا مسارها ولا في معرّفات أسطحها وأنواعها وعددها ولا في أفعال §2 وصلاحيتها وأحداثها. والحالة تبقى `Candidate` · 2026-08-07 (R3 — `OD-R3-CONTRACTS-3`) — **التأليف الأول**: §§1–8 وفق `SCREEN_CONTRACT_TEMPLATE.md` v1.1 — §1/§2 مشتقّان نصاً من صفَّي الجرد A/B · §3-أ `surfaces[]` **سبعة** (`PAGE`×1 · `DRAWER`×2 · `DIALOG`×4) بمعرّفاتها المعلَنة في بطاقة السلوك 25 · §3-ب سلوك كل سطح · §3-ج التعامد · §3-د الترتيب المنطقي المعلَن · §3-هـ أنماط `S8` · §4-أ تصريح `S16`–`S20` · §6 نتيجة الفحص القرائي لـ`aql@eab9f99` · §7-أ التبعيات اللاحقة. **الحالة `Candidate`** — لا ترقية إلى `Approved` · **ولم يُنشأ ولا أُعيد تسمية أي `action_id` أو صلاحية أو حدث تدقيق أو مسار أو قيمة تعداد** · **ولا سطح `canvas`** · **ولا مصفوفة اعتماد افتراضية** · **ولا سياسة `instances` عند rollback**.
relates: screens.template · **بطاقة السلوك 25** · **`OD-R3-WF-ALLOC-1`** · جدول الجرد A/B (`admin.workflow_detail`) · الشاشة الشقيقة `screens.admin.workflows` · UI_ADMIN_CONSOLE_MODEL §4-D · enums.dictionary (workflow_*) · OD-P3-1 · OD-P3-2 · OD-P3-3 · FR-3.1 · FR-3.2 · FR-3.10 · ADR-0037 · ADR-0039 · ADR-0040 · OD-R3-MIGRATE-1
```

> **قيد قراءة ملزم للإصدار 0.2:** هذا العقد **يكوّد** ما قرّرته مصادرُه ولا يُنشئ قراراً — **قاعدة الاشتقاق لا التأليف الموازي** (`SCREEN_CONTRACT_TEMPLATE.md` §الغرض). وهذا الإصدار ترحيل إلى قالب عقد الشاشة 1.4. فهو **لا يُنشئ بياناً ولا صلاحيةً ولا فعلاً ولا مساراً ولا قيمة تعداد ولا حدث تدقيق**، **ولا يُنشئ `contracts/fields/`**، **ولا يُعلن أي معيار `R3-A11Y-01`..`07` بحالة `PASS`**، **ولا يحسم `OD-P3-1` ولا `OD-P3-2` ولا `CC-WF-1` ولا `OD-P3-3` ولا `OD-NM-1`**، **ولا يرفع `OD-FP-0001-FREEZE` ولا يفكّ حجب `FP-0001`**. وما لا سند له مسجَّل في §7-أ.

## §1 التعريف والتموضع (جدول A)

تفصيل Workflow ودورة حياته · ‏route: ‏`/admin/workflows/{id}` · ‏phase: ‏3 · ‏audience: **أدمن + معتمِد** · ‏type: ‏admin-config ‏(G8) · ‏end_user: ✖ · ‏priority: ‏High · **archetype: ‏Builder** · الشاشة الشقيقة **`admin.workflows`** (‏`/admin/workflows` — صفٌّ مستقل في الجرد).

**الاسم الدلالي المحكوم** (‏`ui/UI_FIELD_NAMING.md` Δ v1.2): ‏`screen_id` = **`admin.workflow_detail`** · ‏`screen_name` = صفّ الجرد. والنص الظاهر لكل سطح عبر **i18n** حصراً (‏§3-أ) — **ولا يُكتب عنوان سطح في الكود خارج i18n**.
**اللغة والاتجاه:** ‏`ar` بـRTL و`en` بـLTR — بميكانيكا `ui/UI_DESIGN_SYSTEM.md` §10 (خصائص منطقية `start/end` · عزل ثنائي الاتجاه إلزامي للمعرّفات والمسارات وأكواد الأخطاء داخل النص العربي). **والترتيب المنطقي واحد في اللغتين** وإن انعكس بصرياً.
**المالك التنظيمي للعقد:** ‏`Specification Architect (SA-delegated)` — **دورٌ لا شخص** (`contracts/NAMING_AND_CONTRACTS_STANDARD.md` §2).

> **سند وجود هذا العقد — تسجيلٌ لا توسيع:** الصفّ قائم في `ui/UI_SCREEN_INVENTORY.md` منذ v1.4، و**مصدر اشتقاقه الخاص** هو **بطاقة السلوك 25** المُنشأة بـ`OD-R3-WF-ALLOC-1`. وقد نصّ ذلك السجل في §(ط)-1 على أن **بطاقة 25 ترفع مانعَ غياب مصدر الاشتقاق ولا تأذن بالتأليف**، وأن **التأليف يحتاج أمر مالك مستقلاً** — **وهذا العقد يُؤلَّف بموجب ذلك الأمر المستقل** (`OD-R3-CONTRACTS-3`). **ولا يُقرأ هذا التأليف توسيعاً لنطاق `OD-R3-WF-ALLOC-1` ولا سابقةً لاشتقاق عقدٍ بلا أمرٍ خاص.**

## §2 الربط الحوكمي (جدول B)

التعريف التفصيلي · **البيانات:** ‏`states`/`transitions`/`assignees` (بنطاق RLS/FLS خادميّ — ‏ADR-0037) · **الأفعال:** ‏`wf.approve`/`wf.activate`/`wf.rollback` · **الصلاحية:** ‏**`wf.approve` (SoD)** **وحدها** · **التدقيق:** ‏`WORKFLOW_APPROVED`/`WORKFLOW_ACTIVATED`/`WORKFLOW_ROLLED_BACK`.

> **قيد قراءة ملزم على خليّة ملاحظات الجرد — سندُه `OD-R3-WF-ALLOC-1` §(ط)-5:**
> **ملاحظةُ الجرد «canvas مبسّط v1 (`OD-P3-2`)» ليست إذناً بإنشاء سطح `canvas` ولا بإعلانه ولا بتحديد نوعه ولا باعتماده في v1.**
> بالإنجليزية: **Inventory canvas note is not authorization to create, declare, type, or adopt a canvas surface in v1. `OD-P3-2` remains OPEN.**
> و**`CC-WF-1` غير محسوم** ووعاؤه **`contracts/screens/admin.workflows.md` §6** — **لا يُكرَّر هنا ولا يُغلق** (‏§6 أدناه).

> **إسناد الأفعال الثلاثة — مستهلَكٌ لا مُنشأ:** ‏`wf.approve` و`wf.activate` و`wf.rollback` **أُسندت إلى هذه الشاشة بقرار المالك `OD-R3-WF-ALLOC-1` (2026-08-05)** §(ب)، بينما تحتفظ الشاشة الشقيقة `admin.workflows` بـ`wf.define`/`wf.validate`/`wf.submit`. **والمعرّفات تبقى كما هي بصيغة `wf.*` — ولا يُعاد تسميتها إلى `workflow.*`**؛ واختلافُ الاسم الموضوعي بين `wf.*` (صفّ الجرد B) و`workflow.*` (سلسلة الربط القياسية — `ui/UI_FIELD_NAMING.md` §3) **تعارضٌ داخل المرتبة نفسها بلا وسم `Superseded`** ⇒ **لا حسم صامتاً** (`AUTHORITY.md` §2 القاعدة 2). **الفجوة مسجَّلة في §7-أ (`DD-WF-ACTION-CATALOG`) وتُحال إلى `OD-NM-1` — ولا تُحسم هنا.**

> **الصلاحية — واحدةٌ لا تُجمع ولا تُخترع:** المعلَن لهذه الشاشة **`wf.approve` (SoD)** حصراً. **ويُمنع استعارة `admin.workflows.manage`** (صلاحيةُ الشاشة الشقيقة)، **ويُمنع جمع الصلاحيتين**، **ويُمنع اختراع صلاحية عرضٍ أو قراءةٍ أو تفصيلٍ ثالثة** — بنصّ `OD-R3-WF-ALLOC-1` §(ب) والملاحظة المسجَّلة تحته. **والتوتر بين `audience` في صفّ الجرد A (أدمن + معتمِد) وبين كون المعلَن صلاحيةَ فعلٍ لا صلاحيةَ عرض مسجَّلٌ تبعيةً مفتوحة في §7-أ (`DD-WF-DETAIL-VIEW-PERM`) — `RECORDED — NOT RESOLVED`.**

> **أحداث التدقيق — مغلقةٌ على المسجَّل:** الثلاثة أعلاه هي المعلَنة في صفّ الجرد B وفي `ui/UI_COMPONENT_STATES.md` §10 `S15`. **ولا يُخترع حدثٌ جديد**، ولا يُعلَن حدثٌ لفعلٍ لا يملك حدثاً مسجَّلاً.

## §3 السلوك الملزم (بطاقة 25)

**افتراضياً:** رأس التعريف (هوية · نسخة · حالة) + **شريط دورة الحياة التسعينية** (‏Draft ⇐ Validation ⇐ Permission-check ⇐ Risk-check ⇐ Approval ⇐ Activation ⇐ Versioning ⇐ Rollback ⇐ Audit — ‏`FR-3.2`) + **جدول مهيكل للحالات والانتقالات والمكلَّفين** + **تبويب واحد نشط**. **مطويّ:** التبويبات غير النشطة — ومنها تبويب «مصفوفة الاعتماد» **محتوىً بلا قيم افتراضية** (‏`OD-P3-1` مفتوح — **لا تُثبَّت مصفوفة هنا**: `DD-WF-APPROVAL-MATRIX`). وسائر التبويبات غير معدَّدة: `DD-WF-TABS`. **حسب الصلاحية:** الشاشة لـ`wf.approve` (SoD) — **المعرِّف لا يعتمد**؛ وضوابط غير المخوَّل **`S7 HIDDEN-SERVER`**. **إلى Renderer:** ‏N/A مباشرةً — الـ workflow يعمل على سجلات الـ Renderer.

> **حدّ العرض في v1 — قاعدة قراءة ملزمة:** التعريف يُعرض **جدولاً مهيكلاً للحالات والانتقالات والمكلَّفين** — **بلا canvas**. **ولا يُعلَن سطحُ canvas ولا نوعُ سطحٍ له، ولا يُعتمد سلوك `aql` التجريبي** (‏`OD-P3-2` مفتوح · `CC-WF-1` غير محسوم — §6 · `DD-WF-CANVAS`).

> **الشاشة الشقيقة والرجوع الملاحي:** ‏**الرجوع إلى `admin.workflows` تنقّلٌ ملاحيّ — لا سطحٌ من أسطح هذه الشاشة**، ولا يُدرَج في `surfaces[]` ولا يُحتسب في عددها. وبالمقابل: **فتحُ workflow من القائمة تنقّلٌ ملاحيّ إلى هذه الشاشة** — منصوصٌ عليه في `contracts/screens/admin.workflows.md` §3.

### §3-أ ‏`surfaces[]` — الإعلان المهيكل

> **سند البنية:** `SCREEN_CONTRACT_TEMPLATE.md` §3.1–§3.3 (تعدادٌ **مغلق** على `PAGE` · `DIALOG` · `DRAWER` · `INLINE_PANEL` · `TRANSIENT`). **والمعرّفات السبعة أدناه مُعلَنةٌ حرفياً في بطاقة السلوك 25** — **لا تُخترع ولا تُعاد تسميتها ولا يُزاد عليها سطحٌ ثامن.**

```yaml
surfaces:
  - id:                     page_workflow_detail
    type:                   PAGE
    presentation_label_key: admin.workflow_detail.page
    accessible_name_source: VISIBLE_TEXT

  - id:                     drawer_version_diff
    type:                   DRAWER
    presentation_label_key: admin.workflow_detail.version_diff
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    AUTO_TRIGGER

  - id:                     drawer_workflow_detail_audit_chain
    type:                   DRAWER
    presentation_label_key: admin.workflow_detail.audit_chain
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    AUTO_TRIGGER

  - id:                     dialog_workflow_approval
    type:                   DIALOG
    presentation_label_key: admin.workflow_detail.approval
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab

  - id:                     dialog_workflow_activation
    type:                   DIALOG
    presentation_label_key: admin.workflow_detail.activation
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab

  - id:                     dialog_workflow_rollback
    type:                   DIALOG
    presentation_label_key: admin.workflow_detail.rollback
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab

  - id:                     dialog_workflow_detail_version_conflict
    type:                   DIALOG
    presentation_label_key: admin.workflow_detail.version_conflict
    accessible_name_source: ARIA_LABELLEDBY
    focus_return_target:    active_tab
```

**سند اشتقاق كل سطح — لا تأليف موازٍ:**

| `id` | السند المشتقّ منه | النوع |
|---|---|---|
| `page_workflow_detail` | **بطاقة 25** — نقطة `page` («`/admin/workflows/{id}` بـDeep-Link عام») + حقل «افتراضياً يظهر» (الرأس + شريط دورة الحياة + الجدول المهيكل + تبويب نشط) + صفّ الجرد A (`route` · `archetype`) | **`PAGE`** |
| `drawer_version_diff` | **بطاقة 25** — نقطة `drawer` («**منقول** — مرتبط بنسخة تعريف محدَّدة ⇒ drawer end») + `OD-R3-WF-ALLOC-1` §(د) (**المالك بعد القرار: `admin.workflow_detail`**) + `ui/UI_INTERACTION_MODEL.md` §4 («diff بين نسختين ⇒ **drawer end** جانب التعريف») | **`DRAWER`** |
| `drawer_workflow_detail_audit_chain` | **بطاقة 25** — نقطة `drawer` («**جديد — استيفاء مستقل لـ`S15`** بأحداث `WORKFLOW_APPROVED/ACTIVATED/ROLLED_BACK` ⇒ drawer end للمخوّل») + `ui/UI_COMPONENT_STATES.md` §10 `S15` + `OD-R3-WF-ALLOC-1` §(ج) (**استيفاءُ حالةٍ مستقلٌّ عبر شاشتَي `Builder`**). و`S15` يعدّ خمسة أحداث للمكوّن: لهذه اللوحة `WORKFLOW_APPROVED` و`WORKFLOW_ACTIVATED` و`WORKFLOW_ROLLED_BACK`، وللوحة `drawer_definition_audit_chain` في الشاشة الشقيقة `WORKFLOW_DEFINED` و`WORKFLOW_VALIDATED`. والخمسة مغطّاة بين الشاشتين بلا تكرار ولا نقص | **`DRAWER`** |
| `dialog_workflow_approval` | **بطاقة 25** — نقطة `modal` («**منقول** ⇒ modal `typed` بفصل مهام (SoD)») + `ui/UI_COMPONENT_STATES.md` §10 `S11` + `OD-R3-WF-ALLOC-1` §(هـ) | **`DIALOG`** |
| `dialog_workflow_activation` | **بطاقة 25** — نقطة `modal` («**منقول** ⇒ modal `typed` يعرض خيار grandfathering للـinstances الجارية نصاً») + `OD-R3-WF-ALLOC-1` §(هـ) و§(ز) | **`DIALOG`** |
| `dialog_workflow_rollback` | **بطاقة 25** — نقطة `modal` («**جديد** ⇒ **تأكيد صريح** للرجوع إلى نسخة سابقة معتمدة محدَّدة بالاسم») + `OD-R3-WF-ALLOC-1` §(و) (المراسي: `FR-3.10` · حدث `ROLLED_BACK` · الفعل `wf.rollback`) | **`DIALOG`** |
| `dialog_workflow_detail_version_conflict` | **بطاقة 25** — نقطة `modal` («**جديد — استيفاء مستقل** عند فشل `version-check`») + `ui/UI_COMPONENT_STATES.md` `S20` + `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §ز (‏`pessimistic-lite`) | **`DIALOG`** |

> **خريطة التحويل مطبَّقة:** نقاطُ بطاقة السلوك النثرية (`page` · `drawer` · `modal`) **حُوِّلت إلى القيم المغلقة** وفق §3.1 (‏`page` ⇒ `PAGE` · `drawer` ⇒ `DRAWER` · `modal` ⇒ `DIALOG`)؛ **ولم يبقَ اسمٌ نثريّ منها وسماً لسطحٍ في هذا العقد** — لا في الإعلان ولا في السند ولا في بقية الأقسام.

**ما ليس سطحاً في هذا العقد — تصريحٌ صريح:**

1. **التبويبات ليست أسطحاً** — «تبويب واحد نشط» وتبويب «مصفوفة الاعتماد» في بطاقة 25 و`ui/UI_ADMIN_CONSOLE_MODEL.md` §4-D **بنيةُ محتوى داخل `page_workflow_detail`**؛ و**`tab` ليس من التعداد المغلق** في §3.1 ⇒ **لا يُعلَن سطحاً ولا يُخترع له نوع**. **ومصفوفةُ الاعتماد الافتراضية نفسها قرارٌ مفتوح (`OD-P3-1`) لا يُحسم هنا، والتبويب `محتوىً بلا قيم افتراضية`.**
2. **الـ`canvas` ليس سطحاً معلَناً في v1** — بطاقة 25 تنصّ في «يجب ألا يراه Stitch» على أن الـcanvas المرئي المعقّد بـnodes وwires **مؤجَّل (`OD-P3-2`)**، والتجربة التي بنته **استكشافٌ غير معتمد** (‏`CC-WF-1` — §6). **ولم يُعلَن له سطح ولا نوع سطح، ولم يُعتمد سلوك `aql`**؛ **وخليّةُ ملاحظات الجرد ليست إذناً** (‏§2 · `OD-R3-WF-ALLOC-1` §(ط)-5).
3. **الشاشة الشقيقة `admin.workflows` ليست سطحاً** — الرجوع إليها **تنقّلٌ ملاحيّ** بنصّ §3 أعلاه، وهي **صفُّ جردٍ مستقل بمسارٍ مستقل وعقدٍ مستقل**.
4. **`WIZARD_STEP` و`COMMAND_SURFACE` و`AGENT_CONVERSATION_SURFACE` مؤجَّلة** بنصّ §3.1 — **فلا تُستعمل هنا**. و**`INLINE_PANEL` و`TRANSIENT` غير مستعمَلين** في هذا العقد.

**قاعدة الحقول:** ‏`focus_return_target` **مُعلَن حيث يوجبه القالب** — لكل `DIALOG` و`DRAWER` قابل للإغلاق (**الستة كلها**). وحيث **لا يوجبه** القالب (`PAGE`) **يُترك الحقل غير معلَن، ولا تُكتب قيمة `null`** (‏§3.3 القاعدة 4). **و`LIVE_REGION` غير مستعمَل** — فهو مسموحٌ فقط عند `type = TRANSIENT` (‏§3.3 القاعدة 1)، **ولا `TRANSIENT` في هذا العقد**.

### §3-ب سلوك كل سطح — الغرض والدخول والخروج والتركيز والحجب والعرض الضيّق

> بعد كل تفاعل صنفه بحسب القالب §3.5: `[فعل أعمال]` أو `[تنقّل محض]` أو `[محلي محض]`.

| `id` | الغرض | الدخول | الخروج | التركيز | حاجب؟ | العرض الضيّق | أفعال/صلاحيات مرتبطة | حالات مرتبطة |
|---|---|---|---|---|---|---|---|---|
| **`page_workflow_detail`** | رأس التعريف (هوية · نسخة · حالة) + **شريط دورة الحياة التسعينية** (‏`FR-3.2`) + **جدول الحالات والانتقالات والمكلَّفين** + تبويب واحد نشط | فتح `/admin/workflows/{id}` [تنقّل محض] (Deep-Link عام — `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(ج)-3) · أو تنقّلٌ من `admin.workflows` [تنقّل محض] | **رجوع ملاحيّ إلى `admin.workflows`** [تنقّل محض] — **خروجٌ من الشاشة لا سطحٌ داخلها**. ويقع من إطار الـ Console (Breadcrumbs، `ui/UI_DESIGN_SYSTEM.md` §3) ومن رجوع المتصفح (`ui/UI_INTERACTION_MODEL.md` §7-1)، فلا ضابط له في ترتيب السطح | **`h1` واحد** (§3.1 القاعدة 3) · **آلية تخطٍّ** إلى المحتوى الرئيس | ✖ | الجدول يتحوّل إلى بطاقات **مع حفظ اقتران «الاسم ⇄ القيمة» وعدم إسقاط الرؤوس**؛ وشريط دورة الحياة **يبقى معلَناً نصاً** | `wf.approve` (SoD) صلاحيةً · زر الاعتماد ضابط `wf.approve` [فعل أعمال] · زر التفعيل ضابط `wf.activate` [فعل أعمال] · زر الرجوع إلى نسخة سابقة ضابط `wf.rollback` [فعل أعمال] · الضوابط غير المخوَّلة `S7 HIDDEN-SERVER` | ‏S1 · S2 · S3 · S4 · S6 · S7 · S8 · S12 · S16 · S18 |
| **`drawer_version_diff`** | **مقارنة نسختين** من التعريف — **مرتبطةٌ بنسخة تعريفٍ محدَّدة** | تشغيل ضابط مقارنة النسختين على نسخةٍ محدَّدة [فعل أعمال]: قراءة محمية بلا `action_id` معلَن، `DD-WF-READ-BINDING` | `Esc` [محلي محض] · زر الإغلاق [محلي محض] · نقر خارج السطح [محلي محض] | حصر تركيز · عودة إلى `AUTO_TRIGGER` (§3-ز) | ✔ (قابل للإغلاق) | سطح منزلق لا يحجب التفصيل كلياً | قراءة — ضمن `wf.approve` (SoD) | ‏S3 · S4 · S6 |
| **`drawer_workflow_detail_audit_chain`** | «سلسلة التعريف» لهذه الشاشة — أحداث `WORKFLOW_APPROVED`/`WORKFLOW_ACTIVATED`/`WORKFLOW_ROLLED_BACK` للمخوّل — **مغلقةٌ على المسجَّل، ولا يُخترع حدث** | تشغيل ضابط سلسلة التدقيق، للمخوّل وحده [فعل أعمال]: قراءة محمية بلا `action_id` معلَن، `DD-WF-READ-BINDING` | `Esc` [محلي محض] · زر الإغلاق [محلي محض] · نقر خارج السطح [محلي محض] | حصر تركيز · عودة إلى `AUTO_TRIGGER` (§3-ز) | ✔ (قابل للإغلاق) | سطح منزلق لا يحجب التفصيل كلياً | قراءة للمخوّل: وسم `audit-visible`، أي `audit.view` ضمن نطاقه (`ui/UI_VISIBILITY_RULES.md` §3). وهو شرط ظهور السلسلة لا صلاحية شاشة | ‏S15 |
| **`dialog_workflow_approval`** | **اعتماد التعريف** بتأكيد **`typed`** مع **فصل مهام (SoD) ظاهر ومفروض — المعرِّف لا يعتمد** | تشغيل زر الاعتماد (`wf.approve`) [فعل أعمال] | زر التأكيد بعد كتابة نص التأكيد `typed` [فعل أعمال] · زر الإلغاء [محلي محض] · `Esc` [محلي محض] | حصر تركيز · لا تركيز ابتدائياً على زر التأكيد · عودة إلى `active_tab` (§3-ز) | ✔ حاجب (`DIALOG`) | نافذة حاجبة كما في العرض العريض (`ui/UI_INTERACTION_MODEL.md` §1)، وحدّها الأقصى 640px (§9-6) | `wf.approve` (SoD) ⇒ `WORKFLOW_APPROVED` | S8 · S11 · S12 · S19 · S13 · S14 |
| **`dialog_workflow_activation`** | **تفعيل نسخة معتمدة** بتأكيد **`typed`**، **ويعرض خيار الـ grandfathering للـ instances الجارية نصاً** | تشغيل زر التفعيل (`wf.activate`) [فعل أعمال] — **بعد الاعتماد** | زر التأكيد بعد كتابة نص التأكيد `typed` [فعل أعمال] · زر الإلغاء [محلي محض] · `Esc` [محلي محض] | حصر تركيز · لا تركيز ابتدائياً على زر التأكيد · عودة إلى `active_tab` (§3-ز) | ✔ حاجب (`DIALOG`) | نافذة حاجبة كما في العرض العريض (`ui/UI_INTERACTION_MODEL.md` §1)، وحدّها الأقصى 640px (§9-6) | `wf.activate` ⇒ `WORKFLOW_ACTIVATED` | S8 · S11 · S19 · S13 · S14. وتعطيل زر التفعيل قبل الاعتماد (`S8`) على `page_workflow_detail` |
| **`dialog_workflow_rollback`** | **الرجوع إلى نسخة سابقة معتمدة محدَّدة بالاسم** — **تأكيدٌ صريح مطلوب** | تشغيل زر الرجوع إلى نسخة سابقة (`wf.rollback`) [فعل أعمال] — **بفعل مستخدم صريح**. وتعيين النسخة قبل الفتح: `DD-WF-ROLLBACK-TARGET` | زر التأكيد الصريح [فعل أعمال] · زر الإلغاء [محلي محض] · `Esc` [محلي محض] | حصر تركيز · لا تركيز ابتدائياً على زر التأكيد الصريح · عودة إلى `active_tab` (§3-ز) | ✔ حاجب (`DIALOG`) | نافذة حاجبة كما في العرض العريض (`ui/UI_INTERACTION_MODEL.md` §1)، وحدّها الأقصى 640px (§9-6) | `wf.rollback` ⇒ `WORKFLOW_ROLLED_BACK` | S8 · S11 · S19 · S13 · S14 |
| **`dialog_workflow_detail_version_conflict`** | ‏`S20` نزاع الإصدار على هذه الشاشة: عرض النسختين (نسختي/نسخة الخادم بطابعيهما) وقرار المستخدم | فشل `version-check` عند تنفيذ `wf.approve` أو `wf.activate` أو `wf.rollback` على نسخة تغيّرت في الخادم [فعل أعمال]. ولا تحرير في هذه الشاشة. ويُغلق حوار الفعل أولاً: لا `DIALOG` فوق `DIALOG` (القاعدة 1) | زر «استبدال بعد اطلاع» [فعل أعمال]: مرتبط بالفعل الذي وقع عنده النزاع، ولا تنفيذ بلا تأكيد جديد (`OD-RAR-06`). ومعناه في شاشة بلا تحرير: `DD-WF-OVERRIDE-MEANING` · زر «إلغاء وتحديث» [فعل أعمال]: تحميل نسخة الخادم، `DD-WF-READ-BINDING` · زر الإغلاق [محلي محض] و`Esc` [محلي محض]: بلا تنفيذ وبلا تحديث | حصر تركيز · التركيز الابتدائي على العنوان · **لا حفظ أعمى فوق نسخة أحدث** · عودة إلى `active_tab` (§3-ز) | ✔ حاجب (`DIALOG`) | نافذة حاجبة كما في العرض العريض (`ui/UI_INTERACTION_MODEL.md` §1)، وحدّها الأقصى 640px (§9-6) | `wf.approve` · `wf.activate` · `wf.rollback` بصلاحية `wf.approve` (SoD) | S8 · S19 · S20 |

وموضع التركيز الابتدائي في الحوارات الأربعة بحكم `ui/UI_DESIGN_SYSTEM.md` §9.6 (أ): لا يقع على فعل مدمِّر أو لا رجعة فيه.

**تفاعلات أخرى يذكرها العقد:**

| التفاعل | موضعه | الصنف | الربط أو التبعية |
|---|---|---|---|
| آلية التخطّي إلى المحتوى الرئيس | `page_workflow_detail`، §3-د (1) | [محلي محض] | لا ربط: تنقل التركيز داخل الصفحة وحده |
| التبديل بين التبويبات | `page_workflow_detail`، §3-د (8) | [محلي محض] | تبديل عرض لنفس البيانات (`ui/UI_INTERACTION_MODEL.md` §2-5). ولا يعلن العقد قراءة مستقلة عند التبديل. وتعداد التبويبات: `DD-WF-TABS` |
| تحميل التفصيل عند فتح الصفحة | `page_workflow_detail` | [فعل أعمال] | قراءة محمية بلا `action_id` معلَن: `DD-WF-READ-BINDING` |
| الفرز | `page_workflow_detail`، من رأس كل عمود قابل للفرز، §3-د (9) | [فعل أعمال] | أهو ترتيب محلي أم طلب إلى الخادم غير منصوص، فيُعامل فعل أعمال حتى يُحسم (القالب §3.5-3): `DD-WF-READ-BINDING`. وأيّ الأعمدة قابل للفرز: `DD-WF-SORTABLE` |
| الصفحات إن وُجدت | `page_workflow_detail`، §4 | [فعل أعمال] | تحميل صفحة من بيانات محمية: `DD-WF-READ-BINDING`. ولا ضابط لها في §3-د ولا في بطاقة 25 |
| كتابة نص التأكيد `typed` | `dialog_workflow_approval` §3-د (3) · `dialog_workflow_activation` §3-د (4) | [محلي محض] | لا أثر قبل زر التأكيد |
| خيار الـ grandfathering للـ instances الجارية | `dialog_workflow_activation`، §3-د (3) | [فعل أعمال] | أهو مدخل في `wf.activate` أم نص إعلامي غير منصوص، فيُعامل فعل أعمال حتى يُحسم: `DD-WF-GRANDFATHERING-OPTION` |
| إعادة المحاولة في `S6` | `page_workflow_detail` · `drawer_version_diff` | [فعل أعمال] | تعيد تحميل التفصيل أو الفرق: `DD-WF-READ-BINDING` |
| إعادة المحاولة في `S16` | مستوى الشاشة، §4-أ | [فعل أعمال] | تعيد تحميل التفصيل بعد عودة الاتصال: `DD-WF-READ-BINDING` |
| إعادة الفاشل وحده في `S18` | مستوى الشاشة، §4-أ | [فعل أعمال] | تعيد تحميل ما لم يكتمل من الجدول: `DD-WF-READ-BINDING` |
| نسخ `error_code` و`request_id` | حيث يظهر خطأ النموذج العام، §4 | [محلي محض] | لا ربط |

**ولا ضابط بحث ولا تصفية ولا تحرير في هذه الشاشة:** لا تذكره بطاقة 25 ولا §2، ولا يخترع العقد سلوكاً لم تقرره البطاقة (القالب «قاعدة الاستكمال عند سكوت البطاقة»). و«فرز/فلترة معلنة» في `ui/UI_DESIGN_SYSTEM.md` §4 يوجب إعلان ما يوجد منهما لا وجوده. والفرز معلَن لأن ترتيب الصفوف به (§3-د (10)).

**قواعد سطحية ملزمة على هذه الشاشة:**

1. **سطح `DRAWER` واحد في كل مرة** — فتح سطح `DRAWER` يغلق سابقه؛ وفتح أي `DIALOG` **يجمّد كل الأسطح خلفه** (`ui/UI_INTERACTION_MODEL.md` §1 قاعدة الإقصاء). **ولا `DIALOG` فوق `DIALOG`.**
2. **لا يُفتح سطح حاجب تلقائياً بلا فعل مستخدم صريح** (`ui/UI_INTERACTION_MODEL.md` §7-3) — **ولا يفتحه مخرَجُ نموذج لغوي**. **والاستثناء الوحيد المنصوص عليه هناك خاصٌّ بـ`queue.approval_detail` ولا يُقاس عليه هنا** — **فلا يُفتح `dialog_workflow_rollback` ولا أيُّ حوارٍ آخر تلقائياً.**
3. **عنوان كل سطح حاجب عنوانُ فعلٍ لا اسمُ شاشة**، ومصدرُه **مفتاح i18n المعلَن في §3-أ** — **ولا نصّ مباشر في الكود** (‏`ui/UI_FIELD_NAMING.md` Δ v1.2 القاعدة 3).
4. **نمط التأكيد — مُستهلَكٌ لا مُشتقّ بالقياس:**
   - **`dialog_workflow_approval` = `typed`** و**`dialog_workflow_activation` = `typed`** — **بنصّ بطاقة السلوك 25** (نقطة `modal`) و`OD-R3-WF-ALLOC-1` §(هـ)، ومرساةُ الأول `S11` في `ui/UI_COMPONENT_STATES.md` §10.
   - **`dialog_workflow_rollback` = تأكيدٌ صريح مطلوب، بلا وسم نمط** — **لا `typed` ولا `dual` ولا `simple`** — بنصّ بطاقة 25 و`OD-R3-WF-ALLOC-1` §(و). **وحكمُ `typed` على الاعتماد والتفعيل لا يُمدّ إلى rollback**، **ولا يُشتقّ نمطٌ بالقياس على استثناء `queue.approval_detail` في `ui/UI_INTERACTION_MODEL.md`**، **ولا على الأفخاخ النصّية الثلاثة المسمّاة في `OD-R3-WF-ALLOC-1` §(و)**. **وإن كُشف نصٌّ حاكم صريح يَسِم rollback بنمط، يُنقل نصّه ومرساتُه حرفياً ويُعرض قبل أي استعمال.**
5. **هدف عودة التركيز:** قيمته في `surfaces[]` (§3-أ)، وحلّها إلى ضابطها ودليل زوال المطلِق وصلاحية الهدف في §3-ز وحده.
6. **لا يُنشأ سطح لا تُعلنه بطاقة السلوك 25 أو مصدرٌ حاكم مسمّى في جدول السند** — **والأسطحُ سبعةٌ قطعاً، ولا سطح ثامن.**

### §3-ج قاعدة التعامد — `archetype` مقابل `surfaces[].type`

| المحور | القيمة في هذه الشاشة | ما يقرّره |
|---|---|---|
| **`archetype`** | **`Builder`** | **شكل المحتوى ومهمته** — تأليف تعريفٍ بدورة اعتماد؛ ومنه تُشتق حزمة معايير القبول (‏§5) |
| **`surfaces[].type`** | ‏`PAGE`×1 · `DRAWER`×2 · `DIALOG`×4 — **مجموعها سبعة** | **الحاوية التي يظهر داخلها المحتوى** |

**المحوران مستقلان** (‏§3.1 القاعدة 1) — و**وجود سطح `PAGE` واحد لا يُنقص من كون الشاشة `Builder`**: النمط **شكلُ المحتوى** لا عددُ الحاويات. **و`admin.workflows` شاشةٌ أخرى بهويتها ومسارها وعقدها** — **لا سطحٌ ولا محورٌ في هذا العقد**.

> **ولا يُضاف محور ثالث إلى `surfaces[]`.** المفاهيم الثلاثة مقنَّنة في `ADR-0039`، ومواضع إنفاذها في `ADR-0040`: `rendering_topology` يُعلَن لكل سطح وجزء في §3-و من هذا العقد، بصيغة القالب §3.4 لا حقلاً في المخطط. و`authoring_origin` يسجّله الخادم على إصدار التعريف، ولا يُثبَّت في عقد شاشة. و`provenance_ref` مرجع تسمّي §3-و ما يحدّده وقاعدة الوصول إليه.
> **وحدّه هنا:** أحكام المنشأ ودورة النشر في `ADR-0040` لتعريفات خط `OD-BLD-1`. ودورة تعريف الـ workflow هي `FR-3.2`، فلا يُنسب إليها في هذا العقد شيء من تلك الأحكام (`ADR-0040` §4-8).

### §3-د الترتيب المنطقي المعلَن للمحتوى

> **الغرض:** أن يكفي المُعلَن في هذا العقد لاشتقاق **ترتيبٍ وحيد** لكل سطح — لأن `ui/UI_DESIGN_SYSTEM.md` §9.3 (أ) يشتقّ الترتيب المتوقَّع من عقد الشاشة وبطاقة سلوكها وترتيب تعريف الحقول، **ولا يُنشئ حقلاً جديداً لإعلانه**؛ ونقصُ المُعلَن **عيبُ عقدٍ يُصحَّح فيه**.

**ترتيب `page_workflow_detail`:** (1) آلية التخطّي · (2) العنوان (`h1`) · (3) رأس التعريف: الهوية ثم النسخة ثم الحالة · (4) شريط دورة الحياة: Draft ثم Validation ثم Permission-check ثم Risk-check ثم Approval ثم Activation ثم Versioning ثم Rollback ثم Audit ثم بيان مَن اعتمد (بعد الاعتماد) · (5) أفعال الرأس المخوَّلة: زر الاعتماد ثم زر التفعيل ثم زر الرجوع إلى نسخة سابقة · (6) ضابط مقارنة النسختين · (7) ضابط سلسلة التدقيق للمخوّل · (8) شريط التبويبات بتبويب واحد نشط دائماً، ومنها تبويب «مصفوفة الاعتماد» · (9) رؤوس جدول الحالات والانتقالات والمكلَّفين: الحالات ثم الانتقالات ثم المكلَّفون · (10) الصفوف بترتيب الفرز النافذ، وداخل الصف: خلية الحالة ثم خلية الانتقالات ثم خلية المكلَّفين
**ترتيب `drawer_version_diff`:** (1) العنوان · (2) تسمية النسختين المقارَنتين نصاً · (3) الفروق بترتيبها في تعريف الـ workflow · (4) زر الإغلاق (قابل للبلوغ في كل وقت)
**ترتيب `drawer_workflow_detail_audit_chain`:** (1) العنوان · (2) المحتوى · (3) زر الإغلاق (قابل للبلوغ في كل وقت)
**ترتيب `dialog_workflow_approval`:** (1) العنوان · (2) ملخّص الأثر المعلَن، ومنها بيان فصل المهام · (3) حقل التأكيد `typed` · (4) الأزرار: زر الإلغاء ثم زر التأكيد
**ترتيب `dialog_workflow_activation`:** (1) العنوان · (2) ملخّص الأثر المعلَن · (3) خيار الـ grandfathering للـ instances الجارية · (4) حقل التأكيد `typed` · (5) الأزرار: زر الإلغاء ثم زر التأكيد
**ترتيب `dialog_workflow_rollback`:** (1) العنوان · (2) ملخّص الأثر المعلَن، ومنها اسم النسخة السابقة المعتمدة المقصودة · (3) الأزرار: زر الإلغاء ثم زر التأكيد الصريح
**ترتيب `dialog_workflow_detail_version_conflict`:** (1) العنوان · (2) ملخّص الأثر المعلَن: نسختي بطابعها ثم نسخة الخادم بطابعها · (3) الأزرار: زر «استبدال بعد اطلاع» ثم زر «إلغاء وتحديث» · (4) زر الإغلاق (قابل للبلوغ في كل وقت)

**داخل الأجزاء المتكررة:** كل خلية معدودة باسمها تحمل قيمة عمودها وحدها نصاً. و«خلية الحالة» في البند (10) حالة من حالات الـ workflow، لا حالة التعريف في البند (3). ولا ضابط في صفوف هذا الجدول.

**سند الترتيب:** رأس التعريف بترتيب بطاقة 25، ومراحل الشريط بترتيب `FR-3.2`، ورؤوس الجدول بترتيب صف الجرد B. والمراحل التسع تسميات عرض لا قيم تعداد (`DD-WF-STATUS-LIFECYCLE`). وبيان مَن اعتمد بسند `ui/UI_ADMIN_CONSOLE_MODEL.md` §3-2، وإليه يحيل §4-D منه «بنمط §3.2».
**ملخّص الأثر المعلَن في حوار النزاع** هو النسختان بطابعيهما: يُقرأ قبل الأزرار (`ui/UI_DESIGN_SYSTEM.md` §4)، وجزآه من `ui/UI_COMPONENT_STATES.md` `S20`. أما بنية محتوى كلٍّ منهما فـ`DD-WF-CONFLICT-VIEW`.

**زر الإغلاق في حوار النزاع:** زراه الآخران كلاهما فعل أعمال، فزر الإغلاق هو المخرج الظاهر بلا أثر، ومعه `Esc` (`ui/UI_INTERACTION_MODEL.md` §7-2 · `ui/UI_DESIGN_SYSTEM.md` §9.6 (د)). وفي سائر الحوارات يقوم زر الإلغاء بذلك.

**ما رتّبه هذا العقد بنفسه:** موضع بيان مَن اعتمد في آخر الشريط، وليس مرحلة من مراحله التسع، وموضع أفعال الرأس وضابط مقارنة النسختين وضابط سلسلة التدقيق وشريط التبويبات بين شريط دورة الحياة والجدول، وترتيب الأجزاء والأزرار في اللوحتين والحوارات الأربعة، إعلان من هذا العقد (القالب §3-د القاعدة 8): سطحها ثابت، ولم تحدد البطاقة ترتيباً. وأفعال الرأس المخوَّلة هي أفعال §2 الثلاثة. ولا فعل على صف حالة في §2 ولا في بطاقة 25.

**قاعدة الحقول المولَّدة:** كل حقل أو عمود يُضاف من تعريف يأخذ موضعه **بترتيب تعريفه** لا بترتيب حقنه.
**الاتجاه:** الترتيب المنطقي **واحد** في `ar` و`en` وإن انعكس بصرياً — والقواعد المنطقية `start/end` لا `left/right`.

### §3-هـ أنماط `S8` — لا تعطيل بلا نمط

**قاعدة قاطعة:** ‏`S8` **لا يُقبل بلا نمط** (‏`SCREEN_CONTRACT_TEMPLATE.md` §3.3 القاعدة 6 · `ui/UI_COMPONENT_STATES.md` Δ v1.2 §2).

| موضع التعطيل في هذه الشاشة | النمط المعلَن | السند |
|---|---|---|
| **زر التفعيل (`wf.activate`) قبل الاعتماد** — بطاقة 25 تعلن الحالة «`disabled` (تفعيل قبل اعتماد)»، و`ui/UI_COMPONENT_STATES.md` §10 `S8`: «أزرار «تفعيل» معطَّلة قبل Approval — **سبب صريح**»، و`UI_SCREEN_GOVERNANCE_STANDARD.md` §هـ (‏Builder): «كل تفعيل قبل اعتماد = `disabled` **بتفسير**» | **`S8:LOCKED`** — **متطلب سابق غير مستوفٍ**، **يبقى بالغاً بلوحة المفاتيح ويعلن المتطلب** | `ui/UI_COMPONENT_STATES.md` Δ v1.2 §2 (`S8:LOCKED`) + §10 `S8` + بطاقة 25 |
| **كل تعطيل آخر بـ`disabled_when` بسبب i18n** داخل الصفحة أو الأسطح، ومنه زر التفعيل حين تمنعه حالة التعريف لسبب غير نقص الاعتماد، وضوابط الكتابة في الوضع الآمن (`ui/UI_VISIBILITY_RULES.md` §5.4 و§5.5) | **`S8:ARIA_FOCUSABLE`** — **يعلن سبب التعطيل في الاسم أو الوصف المتاح، لا عبر `hover-only tooltip`** | `ui/UI_COMPONENT_STATES.md` Δ v1.2 §2 (**تطبيق ملزم**) + `ui/UI_ACTION_BUTTON_MODEL.md` §1 صف `disabled_when` |
| **ضوابط الكتابة أثناء `S16`** (زر الاعتماد · زر التفعيل · زر الرجوع إلى نسخة سابقة · زر التأكيد في حوارَي الاعتماد والتفعيل · زر التأكيد الصريح في حوار الرجوع · زر «استبدال بعد اطلاع»)، **والزر المُطلِق أثناء `S19`** | **`S8:ARIA_FOCUSABLE`** — يعلن انقطاع الاتصال أو الحفظ الجاري سبباً، ولا يفقد التركيز. وزر التفعيل قبل الاعتماد يبقى `S8:LOCKED` أثناء `S16` أيضاً، ويعلن السببين | `ui/UI_COMPONENT_STATES.md` `S16` و`S19` وΔ v1.2 §2 + `ui/UI_DESIGN_SYSTEM.md` §9.3 «السلوك المحظور» |

وعرض زر الاعتماد أمام معرِّف التعريف، وزر التفعيل أمام معرِّفه أو معتمِده، غير محسوم بين الإخفاء ونمط معلَن: `DD-WF-S12-STATE`. ولا يُعلَن له نمط قبل الحسم.

**و`tooltip` خيارُ عرضٍ بصريّ لا بديلٌ عن الإعلان المتاح**، **ولا يعتمد سبب التعطيل على `hover` وحده** (‏§3.3 القاعدة 7). وضوابطُ غير المخوَّل **`S7 HIDDEN-SERVER`** — لا تصل المتصفح ولا شجرة الإتاحة، فلا تستقبل تركيزاً أصلاً. **ولم يُنشأ نمط `S8` جديد ولا حالة `S` جديدة، ولم تُمسّ دلالة أيٍّ منها في `ui/UI_COMPONENT_STATES.md`.**

### §3-و مصدر البنية ومرجعها

> القيم من `contracts/enums/ENUMS_DICTIONARY.md` (`rendering_topology`)، والقاعدة في `ADR-0039` §2.3، والصيغة في القالب §3.4. ولا افتراض عام للشاشة: لا نص يشمل أسطحها كلها بمصدر واحد.
> بنية أسطح هذه الشاشة بنص عقدها (`ADR-0039` §2.5)، والحالات والانتقالات والمكلَّفون المعروضة في الجدول قيم فيها لا مصدر لبنيتها. وجزء واحد مردود إلى تعريف: محتوى «الفروق» في `drawer_version_diff`.

| الإشارة | الوجه | `rendering_topology` | الصيغة والنص المثبِت | المرجع والتبعيات |
|---|---|---|---|---|
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (1)–(2)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1)–(2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (3) / الهوية · النسخة · الحالة` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند. `DD-WF-STATUS-LIFECYCLE` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (4)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (4) / Draft · Validation · Permission-check · Risk-check · Approval · Activation · Versioning · Rollback · Audit · بيان مَن اعتمد` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند. `DD-WF-STATUS-LIFECYCLE` · `DD-WF-CHECK-STAGES` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (5)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند. `DD-WF-S12-STATE` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (5) / زر الاعتماد · زر التفعيل · زر الرجوع إلى نسخة سابقة` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` · `DD-WF-ACTION-CATALOG` · `DD-WF-ROLLBACK-TARGET` · `DD-WF-SOD-SCOPE` · `DD-WF-S12-STATE` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (6)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (6) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` · `DD-WF-READ-BINDING` · `DD-WF-DIFF-VIEW` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (7)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (7) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` · `DD-WF-READ-BINDING` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (8) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | المحتوى | `DD-WF-TABS` | — | — |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8) / تبويب «مصفوفة الاعتماد»` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (8) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8) / تبويب «مصفوفة الاعتماد»` | المحتوى | `DD-WF-APPROVAL-MATRIX` | — | — |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (9)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (9) | هذا العقد بإصداره والسطح والبند. `DD-WF-TABS` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (9) / الحالات · الانتقالات · المكلَّفون` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (9) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` · `DD-WF-SORTABLE` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (10)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (10) | هذا العقد بإصداره والسطح والبند. `DD-WF-TABS` |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (10) / خلية الحالة · خلية الانتقالات · خلية المكلَّفين` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (10) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (10) / خلية الحالة · خلية الانتقالات · خلية المكلَّفين` | المحتوى | `static` | تعيين — يعيّنه هذا العقد في §3-د «داخل الأجزاء المتكررة» | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (2)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند. `DD-WF-DIFF-VIEW` |
| `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (3)` | المحتوى | `metadata_rendered` | ردّ إلى تعريف — يُشتق من تعريف الـ workflow، بنص §3-د (3) «بترتيبها في تعريف الـ workflow»، وقاعدة الوصول إلى مرجعه في العمود التالي | تعريف الـ workflow (`workflow_definitions`). مصدره الحاكم `phases/designs/phase-3-workflows-approvals-actions.md` `FR-3.1` و`FR-3.2` و`FR-3.10`، وصف الجرد B لـ`admin.workflows`. قاعدة الوصول: المعرّف `{id}` من المسار `/admin/workflows/{id}`، والإصداران هما المسمّيان في البند (2) من السطح نفسه. وحال الاستخدام: استخدام جديد (القالب §3.4 (ج))، لأن اللوحة تعرض تعريفين لا سجلاً يعمل على أحدهما. وما يحكم السياق عند الحلّ لا يعيّن هنا إصداراً واحداً من الاثنين: `DD-WF-DIFF-VIEW`. ومعه `DD-WF-DEFINITION-PIPELINE` · `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (4)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain / §3-د (2)` | المحتوى | `DD-WF-AUDIT-VIEW` | — | — |
| `screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain / §3-د (3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (2) / بيان فصل المهام` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (2)` | المحتوى | `DD-WF-IMPACT-SUMMARY` | — | — |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (3)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (4)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (4) / زر الإلغاء · زر التأكيد` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (2)` | المحتوى | `DD-WF-IMPACT-SUMMARY` | — | — |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (3)` | المحتوى | `DD-WF-GRANDFATHERING-OPTION` | — | — |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (4)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (5)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (5) / زر الإلغاء · زر التأكيد` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (5) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (2) / اسم النسخة السابقة المعتمدة المقصودة` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند. `DD-WF-ROLLBACK-TARGET` · `DD-WF-ROLLBACK-ELIGIBILITY` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (2)` | المحتوى | `DD-WF-IMPACT-SUMMARY` | — | `DD-WF-ROLLBACK-INSTANCES` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (3) / زر الإلغاء · زر التأكيد الصريح` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (1)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (1) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (2)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (2) / نسختي بطابعها · نسخة الخادم بطابعها` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (2) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (2) / نسختي بطابعها` | المحتوى | `DD-WF-CONFLICT-VIEW` | — | — |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (2) / نسخة الخادم بطابعها` | المحتوى | `DD-WF-CONFLICT-VIEW` | — | — |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (3)` | الموضع | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (3) / زر «استبدال بعد اطلاع» · زر «إلغاء وتحديث»` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (3) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` · `DD-WF-READ-BINDING` · `DD-WF-OVERRIDE-MEANING` |
| `screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (4)` | — | `static` | تعيين — يعيّنه هذا العقد في §3-د (4) | هذا العقد بإصداره والسطح والبند. `DD-WF-FIELDS` |

**مذكور بلا تعيين أو غير مرسوّ:**
- شريط حالة الاتصال وآخر تحديث ناجح وزر إعادة المحاولة: `screens.admin.workflow_detail@0.2` ثم «§4-أ صف `S16`» — `DD-WF-STATE-ORDER`.
- لوحة «لم يكتمل: n بند» وزر إعادة الفاشل: `screens.admin.workflow_detail@0.2` ثم «§4-أ صف `S18`» — `DD-WF-STATE-ORDER`.
- مؤشر الحفظ على مستوى الحوار: `screens.admin.workflow_detail@0.2` ثم «§4-أ صف `S19`» — `DD-WF-STATE-ORDER`.
- خطأ النموذج العام بـ`error_code` و`request_id`: `screens.admin.workflow_detail@0.2` ثم «§4 «الحوارات»» — `DD-WF-STATE-ORDER`.
- زر إعادة المحاولة في `S6`: `screens.admin.workflow_detail@0.2 / page_workflow_detail` و`screens.admin.workflow_detail@0.2 / drawer_version_diff` ثم «§3-ب جدول «تفاعلات أخرى يذكرها العقد» صف «إعادة المحاولة في `S6`»» — `DD-WF-STATE-ORDER`.
- إشعار نجاح التفعيل، والرسالة التفصيلية والإجراء التصحيحي المقترح عند الفشل: `screens.admin.workflow_detail@0.2` ثم «§5-أ صف `wf.activate` العمود (6)» — `DD-WF-STATE-ORDER`.
- صفوف التحميل: `screens.admin.workflow_detail@0.2` ثم «§4 «جدول الحالات والانتقالات والمكلَّفين»» — `DD-WF-STATE-ORDER`.
- هيكل التحميل في لوحة الفرق: `screens.admin.workflow_detail@0.2 / drawer_version_diff` ثم «§3-ب عمود «حالات مرتبطة»» — `DD-WF-STATE-ORDER`.
- وما يقتضيه السلوك ولا يسمّيه مصدر، فلا اسم له ولا إشارة: وسيلة اختيار النسخة السابقة قبل فتح `dialog_workflow_rollback` — `DD-WF-ROLLBACK-TARGET`. ووسيلة تعيين النسختين المقارَنتين — `DD-WF-DIFF-VIEW`.

### §3-ز أهداف عودة التركيز ومراجعها المحلية

`surfaces[]` هو مصدر الحقيقة لقيمة الهدف، وهذا الجدول يحلّها إلى ضابطها ويثبت صلاحيتها. ومغادرة الصفحة نفسها خروج ملاحي تحكم وجهةَ التركيز فيه الشاشةُ الهدف، لا حالة عودة تركيز.

**دليل تغيّر الأزرار:** تغيّر الحالة من الخادم يعيد تقييم كل الأزرار فوراً (`ui/UI_VISIBILITY_RULES.md` §5.4)، و`visible_when` قد يخفي الزر بحالة (`ui/UI_ACTION_BUTTON_MODEL.md` §1). فالضابط الذي يغيّر السطحُ حالةَ تعريفه قد يزول ولو بقيت البطاقة. ولوحتا القراءة لا تغيّران حالة، فضابطهما باقٍ بإغلاقهما.

| السطح | القيمة المعلَنة في `surfaces[]` | هل قد يزول الضابط المطلق، بدليله | الضابط الذي تُحلّ إليه القيمة، بإشارته | صلاحيته لكل من يستطيع فتح السطح |
|---|---|---|---|---|
| `drawer_version_diff` | `AUTO_TRIGGER` | لا. المطلِق ضابط ثابت في الصفحة، واللوحة قراءة لا تغيّر حالة | ضابط مقارنة النسختين: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (6)` | صالح: من فتح اللوحة فتحها به، وهو ضمن صلاحية الشاشة |
| `drawer_workflow_detail_audit_chain` | `AUTO_TRIGGER` | لا بفعل اللوحة: المطلِق ضابط ثابت في الصفحة، واللوحة قراءة لا تغيّر حالة. وزواله بتغيّر `audit.view` أو النطاق أثناء الفتح: `DD-WF-SCOPE-CHANGE` | ضابط سلسلة التدقيق: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (7)` | صالح: من فتح اللوحة فتحها به، وهو ظاهر له بـ`audit.view` ضمن نطاقه |
| `dialog_workflow_approval` | `active_tab` | نعم. الاعتماد يغيّر حالة التعريف: البطاقة باقية، وزر الاعتماد قد يزول أو يتغيّر | التبويب النشط: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | صالح: الحوار لا يُفتح إلا من `page_workflow_detail`، والتبويب النشط ظاهر لكل من يبلغها بلا شرط صلاحية غير صلاحية الشاشة. ويصح أياً كان حسم `DD-WF-S12-STATE` |
| `dialog_workflow_activation` | `active_tab` | نعم. التفعيل يغيّر حالة التعريف (`S13`): البطاقة باقية، وزر التفعيل قد يزول أو يتغيّر | التبويب النشط: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | صالح: الحوار لا يُفتح إلا من `page_workflow_detail`، والتبويب النشط ظاهر لكل من يبلغها بلا شرط صلاحية غير صلاحية الشاشة |
| `dialog_workflow_rollback` | `active_tab` | نعم. الرجوع يغيّر النسخة الحاكمة وحالتها: البطاقة باقية، وزر الرجوع إلى نسخة سابقة قد يزول أو يتغيّر | التبويب النشط: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | صالح: الحوار لا يُفتح إلا من `page_workflow_detail`، والتبويب النشط ظاهر لكل من يبلغها بلا شرط صلاحية غير صلاحية الشاشة |
| `dialog_workflow_detail_version_conflict` | `active_tab` | نعم. المطلِق زر تأكيد في حوار أُغلق، و«إلغاء وتحديث» يحمّل نسخة الخادم وقد تغيّرت حالتها، فتُقيَّم أفعال الرأس من جديد | التبويب النشط: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` | صالح: الحوار لا يُفتح إلا من `page_workflow_detail`، والتبويب النشط ظاهر لكل من يبلغها بلا شرط صلاحية غير صلاحية الشاشة |

**`active_tab`:** المرجع المحلي للتبويب النشط من البند (8) في `page_workflow_detail`. ظاهر دائماً وواحد (بطاقة 25 «تبويب واحد نشط»، و`ui/UI_COMPONENT_STATES.md` §10 `S1`)، وقابل للتركيز، وبلا شرط صلاحية غير صلاحية الشاشة. والحوارات لا تُفتح إلا من هذه الصفحة. والعودة تضع التركيز عليه ولا تنفّذ فعلاً.
وتغيّر النطاق أو الصلاحية أثناء الفتح مسجَّل في `DD-WF-SCOPE-CHANGE`.

## §4 الحالات

من بطاقة 25: ‏default · loading · error · **disabled** (تفعيل قبل اعتماد — §3-هـ) · **confirmation** (اعتماد `typed` · تفعيل `typed` · **الرجوع إلى نسخة سابقة تأكيدٌ صريح غير موسوم النمط**) · **approval** (بانتظار معتمِد مختلف — SoD) · success · failed · **audit-visible** (السطح `drawer_workflow_detail_audit_chain`).

> **حدّ مسجَّل:** بطاقة 25 **لا تعلن `empty`** لهذه الشاشة — وبقاعدة «غير المذكور لا يُصمَّم» (`ui/UI_COMPONENT_STATES.md` قواعد القراءة) **لا تُخترع حالةٌ غير معلَنة**، ولا يُقاس على قائمة حالات شاشةٍ أخرى.

### §4-أ تصريح `S16`–`S20` — إعلانٌ صريح لكلٍّ منها

> **السند:** `ui/UI_COMPONENT_STATES.md` v1.1 §S16–S20 ومصفوفةُ الانطباق حسب الـ archetype · و`ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §د: **كل شاشة تصرّح في عقدها بانطباق كلٍّ من `S16`–`S20` عليها أو استثنائها المعلَّل**. **والمصفوفة لم تُمسّ؛ هذا تصريحُ عقدٍ لا تعديلُ مصفوفة.**

| الحالة | التصريح لهذه الشاشة (‏archetype = `Builder`) | التعليل والوعاء |
|---|---|---|
| **`S16` `offline`** | **تنطبق** | مصفوفة `Builder` = ✔. شريط حالة اتصال + آخر تحديث ناجح + إعادة محاولة؛ **وكل أفعال الكتابة تُعطَّل** (‏`wf.approve` · `wf.activate` · `wf.rollback`) — **لا offline-write في v1** (`UI_SCREEN_GOVERNANCE_STANDARD.md` §ز). **والتعطيل الناتج يحمل نمطه** من §3-هـ. والعناصر الثلاثة بلا بند ترتيب: `DD-WF-STATE-ORDER` |
| **`S17` `stale`** | **لا تنطبق — استثناء معلَّل** | مصفوفة `Builder` = **—** (غير منطبقة افتراضاً). والشاشةُ **سطحُ حوكمةِ تعريفٍ بدورة اعتماد**، لا سطحَ متابعةٍ حيّة للـinstances الجارية (‏تلك وجهتُها الشاشات التشغيلية لا هذه)؛ **ولا عتبة تقادم معلَنة لها** في أي مصدر حاكم، وإعلانُ عتبةٍ هنا **تأليفٌ خارج المصدر**. **ولا يُقرأ هذا الاستثناء تعديلاً للمصفوفة ولا سابقةً لغير هذه الشاشة** |
| **`S18` `partial`** | **تنطبق** | مصفوفة `Builder` = ✔. الاستجابات الدفعية/الصفحية بنتائج مختلطة (جدول الحالات والانتقالات والمكلَّفين · تحميل صفحات الجدول) تُعرض بما نجح + لوحة «لم يكتمل: n بند» بأسبابها وإعادةٍ للفاشل فقط — **بلا إيهام اكتمال ولا `success` عام** |
| **`S19` `saving`** | **تنطبق** | مصفوفة `Builder` = ✔. مؤشر حفظ على مستوى الحوار المعني، و**تعطيل مزدوج-الإرسال** للزر المُطلِق ومكافئاته **حتى إقرار الخادم** — ثم `S13`/`S14`. **وينطبق على الحوارات الثلاثة** (`dialog_workflow_approval` · `dialog_workflow_activation` · `dialog_workflow_rollback`)، وعلى زر «استبدال بعد اطلاع» في `dialog_workflow_detail_version_conflict` إن نفّذ كتابة (`DD-WF-OVERRIDE-MEANING`) |
| **`S20` `conflict`** | **تنطبق** | مصفوفة `Builder` = ✔. **ولها وعاءٌ سطحيّ معلَن** في §3-أ هو **`dialog_workflow_detail_version_conflict`** — عرض النسختين وقرار المستخدم، **بلا حفظ أعمى فوق نسخة أحدث**. **وهو استيفاءٌ مستقل لهذه الشاشة** ولا يُقرأ تكراراً لـ`dialog_version_conflict` في الشاشة الشقيقة (‏`OD-R3-WF-ALLOC-1` §(ج)) |

**تصريح إعلان الحالة نصاً (استهلاكٌ لقواعد §9 المنشورة — بلا ادّعاء `PASS`):**

- **شريط دورة الحياة:** **المرحلةُ النافذة والمراحلُ المنقضية والقادمة تُعلَن نصاً** — لا لوناً ولا بصرياً وحده؛ **والمرحلةُ الحالية مقترنةٌ برمجياً برأس التعريف**.
- **جدول الحالات والانتقالات والمكلَّفين:** تُعلَن نصاً حالاتُ **الفرز** لكل عمود قابل للفرز، و**الصفحات** إن وُجدت، و**`loading`** (صفوف الـskeleton تُعلَن تحميلاً لا بيانات) و**`error`**. ولا ضابط تصفية ولا حالة `empty` ولا ضابط صف في هذا الجدول.
- **الحوارات:** **أثرُ كل حوارٍ معلَنٌ نصاً قبل التأكيد** — ومنه **خيار الـgrandfathering للـinstances الجارية في `dialog_workflow_activation` نصاً**، و**اسمُ النسخة السابقة المعتمدة المقصودة في `dialog_workflow_rollback` صريحاً**. و**خطأ النموذج العام** يحمل `error_code` و`request_id` **ظاهرين قابلين للنسخ ومعلَنين نصاً**.
- **`S12` `approval`:** **حالةُ «بانتظار معتمِد مختلف» تُعلَن نصاً** (وعرض أفعال الرأس عندها وبعد الاعتماد: `DD-WF-S12-STATE`) — و**فصلُ المهام مرئيٌّ ومفروض** (`UI_SCREEN_GOVERNANCE_STANDARD.md` §هـ — Builder).
- **تقليل الحركة:** **الحركة خاصية نظام تصميم لا ميتاداتا شاشة** — **لا يُدخل تعريفُ workflow ولا مخرَجُ نموذج لغوي حركةً خاصة به**، ونبضُ التحميل وحركةُ الـskeleton **غير ضرورية** فتُلغى أو تُختزل عند التفضيل **مع بديل ساكن يحمل المعنى نفسه** وبـ**صفر فقدان معلومة أو وظيفة**.

## §5 معايير القبول

حزمة **Builder** من `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(هـ) **+** خاص بهذه الشاشة:

(أ) **شريط دورة الحياة ظاهر دائماً** و**`SoD` مرئي ومفروض — المعرِّف لا يعتمد**؛
(ب) **كل تفعيل قبل اعتماد `disabled` بتفسير** — **وضابطُه يحمل نمطه المعلَن `S8:LOCKED`** في §3-هـ؛
(ج) **`diff` بين النسخ متاح** عبر السطح المعلَن `drawer_version_diff`؛
(د) **كل سطح معلَن في §3-أ يحمل حقولَه المطلوبة بالقالب بلا قيمة `null`**، و**كل `DRAWER`/`DIALOG` قابل للإغلاق يعلن `focus_return_target`**؛
(هـ) **لا إعلان `S8` بلا نمط** من الأربعة؛
(و) **`S16`–`S20` كلها مصرَّحٌ بها في §4-أ** انطباقاً أو استثناءً معلَّلاً؛
(ز) **الرجوع إلى `admin.workflows` تنقّلٌ ملاحيّ** — **ولا تُعرض القائمة سطحاً داخل هذه الشاشة**؛
(ح) **`dialog_workflow_rollback` يطلب تأكيداً صريحاً** — **ولا يُعلَن له وسم نمط** ولا يُفتح تلقائياً؛
(ط) **تبويب «مصفوفة الاعتماد» بلا قيم افتراضية** — **ولا تُثبَّت مصفوفة في هذا العقد** (‏`OD-P3-1`)؛
(ي) **لا سطح `canvas` ولا نوع سطحٍ له** (‏`OD-P3-2` · `CC-WF-1`)؛
(ك) **لكل سطح ترتيب في §3-د وإعلان مصدر في §3-و، ولكل `DRAWER`/`DIALOG` صف في §3-ز**.

وبند الحزمة «Validation قبل التقديم» يُستوفى في عقد الشاشة الشقيقة `admin.workflows`: `wf.validate` و`wf.submit` من أفعالها (`OD-R3-WF-ALLOC-1` §(ب)).

> **حدّ صريح:** هذه بنودُ **قبولٍ للعقد**، **وليست نتيجةَ قياس**. **ولا يُعلَن في هذا العقد أيُّ معيار من `R3-A11Y-01`..`07` بحالة `PASS`** — حالتها ووعاؤها في `ui/UI_DESIGN_SYSTEM.md` §9 و`decisions/open-decisions.md`، و`FP-0001` يبقى **`BLOCKED`** والتجميد **`ACTIVE`**.

### §5-أ قبول الأفعال — مصفوفة فعل × حالة

> تصميم قبول (القالب §5-أ). لا يُبنى هنا اختبار ولا يُنفَّذ، ولا يُعلَن نجاح.

**ألفاظ الدليل:** **«فرق البيانات»** حالة الخادم قبل الطلب وبعده · **«سجل التدقيق»** الحدث بحقوله الإلزامية (actor · target · old · new · ts — `methodology/testing-strategy.md` صف Audit)، والرفض بحقوله في الكتالوج · **«استجابة الخادم»** نصها ورمزها · **«حالة الواجهة»** ما تعلنه نصاً بعد إقرار الخادم.
**ترتيب التقييم** ترتيب `ui/UI_ACTION_BUTTON_MODEL.md` §3: الصلاحية قبل التحقق من المدخلات. وأسماء أحداث الأفعال كما في صف الجرد B، وحقولها كما في `phases/designs/phase-3-workflows-approvals-actions.md` §15 (actor · target · old · new · ts). و`permission_denied` كما في `catalogs/Feature_Technical_Architecture_Catalog.md` §11، ولا يُحسم هنا اختلاف صيغة الاسمين.
**فصل المهام:** مُعرِّف ≠ مُعتمِد ≠ مُفعِّل (`FR-3.2`)، ورفضه من تقييم الصلاحية (م2 من `constitution.md`). ونطاقه على الأفعال الثلاثة، ومن يُمنع من الرجوع: `DD-WF-SOD-SCOPE`. ولا يُساوى `wf.approve`، وهو اعتماد التعريف، بـ`workflow.approve`، وهو قرار بند بصلاحية `approvals.decide` (`AQLORA-R3-NOTES-20261227` §(ج) `N10`).

| الفعل | (1) النجاح | (2) الرفض الخادمي الفعلي | (3) إبطال المعاينة | (4) منع ازدواج الأثر | (5) مطابقة أثر البيانات وسلسلة التدقيق | (6) تطابق الواجهة والخادم والبيانات | (7) اختبار الترتيب |
|---|---|---|---|---|---|---|---|
| **`wf.approve`** (`wf.approve` (SoD)) | معتمِد غير المعرِّف يعتمد نسخة التعريف المعروضة بتأكيد `typed`. الدليل: فرق البيانات في حالة تلك النسخة، وتمثيلها `DD-WF-STATUS-LIFECYCLE`، وسجل التدقيق بحدث `WORKFLOW_APPROVED` | المعرِّف يعتمد تعريفه، أو ناظر بلا الصلاحية ولو حمل `approvals.decide` أو `admin.workflows.manage`: صفر صف متغيّر، واستجابة بـ`error_code` و`request_id` بلا نص سياسة. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts)، ولا حدث `WORKFLOW_APPROVED`. واعتماد تعريف لم يبلغ مرحلته في دورة `FR-3.2` مرفوض في الخادم كذلك (`phases/designs/phase-3-workflows-approvals-actions.md` §19)، وهو رفض حالة لا صلاحية: لا يُنسب إليه `permission_denied` | إن تغيّرت نسخة التعريف فشل `version-check`: يُغلق حوار الفعل ويُفتح `dialog_workflow_detail_version_conflict` (§3-ب)، ولا تنفيذ بلا تأكيد جديد. وإن تغيّرت الصلاحية أو السياسة بعد عرض ملخّص الأثر: يبطل الملخّص، ثم إعادة التحقق، ثم ملخّص جديد، ثم عرض الفرق، ثم تأكيد `typed` جديد (`OD-RAR-06`). الدليل: استجابة الخادم برفض التأكيد السابق، وفرق بيانات صفر | إرسالان متتاليان لتأكيد الاعتماد نفسه: اعتماد واحد وحدث `WORKFLOW_APPROVED` واحد. الدليل: فرق البيانات وعدّ الحدث. والمانع الخادم، والواجهة تعطّل الإرسال المزدوج (`S19`) | النسخة التي تغيّرت حالتها هي المسمّاة في حدث `WORKFLOW_APPROVED`، وفاعله غير معرِّفها. الدليل: مطابقة فرق البيانات بسجل التدقيق، وفيه حدث `WORKFLOW_DEFINED` للتعريف نفسه | رأس التعريف وشريط دورة الحياة يعلنان الاعتماد نصاً بعد إقرار الخادم لا قبله. الدليل: حالة الواجهة مقابل استجابة الخادم. وما يبقى من أفعال الرأس أمام المعتمِد: `DD-WF-S12-STATE` | طلب اعتماد غير مخوَّل بلا نص تأكيد: يقع الرفض عند الصلاحية، ولا تذكر الاستجابة نقص حقل التأكيد ولا نوعه، ولا تكشف وجود التعريف. الدليل: استجابة الخادم مطابقة لاستجابة الطلب نفسه مكتملاً عدا `request_id` |
| **`wf.activate`** (`wf.approve` (SoD)) | مُفعِّل غير المعرِّف وغير المعتمِد (`FR-3.2`، قابل للضبط وافتراضه صارم) يفعّل نسخة معتمدة بتأكيد `typed`. الدليل: فرق البيانات في النسخة الحاكمة، وسجل التدقيق بحدث `WORKFLOW_ACTIVATED` | المعرِّف أو المعتمِد نفسه، أو ناظر بلا الصلاحية: صفر صف متغيّر، واستجابة بـ`error_code` و`request_id` بلا نص سياسة. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts). وتفعيل نسخة لم تُعتمد مرفوض في الخادم ولو طُلب مباشرة، وزره `S8:LOCKED`، وهو رفض حالة لا صلاحية: لا يُنسب إليه `permission_denied` | إن تغيّرت نسخة التعريف فشل `version-check`: يُغلق حوار الفعل ويُفتح `dialog_workflow_detail_version_conflict` (§3-ب)، ولا تنفيذ بلا تأكيد جديد. وإن تغيّرت الصلاحية أو السياسة بعد عرض ملخّص الأثر وخيار الـ grandfathering: يبطلان معاً، ثم إعادة التحقق، ثم ملخّص جديد، ثم عرض الفرق، ثم تأكيد `typed` جديد (`OD-RAR-06`). الدليل: استجابة الخادم برفض التأكيد السابق، والنسخة الحاكمة كما كانت | إرسالان متتاليان لتأكيد التفعيل نفسه: تفعيل واحد وحدث `WORKFLOW_ACTIVATED` واحد. الدليل: فرق البيانات وعدّ الحدث | النسخة الحاكمة بعد التفعيل هي المسمّاة في حدث `WORKFLOW_ACTIVATED`، ويسبقه حدث `WORKFLOW_APPROVED` لها بفاعل آخر. الدليل: مطابقة فرق البيانات بترتيب السلسلة. والـ instances الجارية تبقى على نسختها، ولا تُنقل إلا بترحيل صريح ومحكوم (`OD-RAR-07`). الدليل: نسخها قبل التفعيل وبعده بلا تغيّر. وشكل الخيار المعروض وقيمه: `DD-WF-GRANDFATHERING-OPTION` | رأس التعريف يعلن الحالة Active بعد إقرار الخادم، ومعه إشعار نجاح التفعيل (`S13`)، والشريط يعلن مرحلة Activation نصاً. ومقابلة الاسمين: `DD-WF-STATUS-LIFECYCLE`. وعند الفشل تبقى الحالة السابقة مع رسالة تفصيلية وإجراء تصحيحي مقترح (`S14`). الدليل: حالة الواجهة مقابل استجابة الخادم في الحالين | طلب تفعيل غير مخوَّل لنسخة لم تُعتمد: يقع الرفض عند الصلاحية، ولا تذكر الاستجابة نقص الاعتماد ولا حقل التأكيد. الدليل: استجابة الخادم مطابقة لاستجابة تفعيل غير مخوَّل لنسخة معتمدة عدا `request_id` |
| **`wf.rollback`** (`wf.approve` (SoD)) | الرجوع إلى نسخة سابقة معتمدة محدَّدة بالاسم (`FR-3.10`) بتأكيد صريح. الدليل: فرق البيانات في النسخة الحاكمة، وسجل التدقيق بحدث `WORKFLOW_ROLLED_BACK` | ناظر بلا الصلاحية: صفر صف متغيّر، واستجابة بـ`error_code` و`request_id` بلا نص سياسة. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts). والرجوع إلى نسخة لم تُعتمد مرفوض (`FR-3.10`) ولو طُلب مباشرة، وهو رفض حالة لا صلاحية: لا يُنسب إليه `permission_denied`. ومَن يُمنع منه بفصل المهام: `DD-WF-SOD-SCOPE` | إن تغيّرت النسخة الحاكمة أو المقصودة فشل `version-check`: يُغلق حوار الفعل ويُفتح `dialog_workflow_detail_version_conflict` (§3-ب)، ولا تنفيذ بلا تأكيد جديد. وإن تغيّرت الصلاحية أو السياسة بعد عرض ملخّص الأثر واسم النسخة: يبطل الملخّص، ثم إعادة التحقق، ثم ملخّص جديد، ثم عرض الفرق، ثم تأكيد صريح جديد (`OD-RAR-06`). الدليل: استجابة الخادم برفض التأكيد السابق، والنسخة الحاكمة كما كانت | إرسالان متتاليان لتأكيد الرجوع نفسه: رجوع واحد وحدث `WORKFLOW_ROLLED_BACK` واحد، ولا رجوع ثانٍ إلى نسخة أقدم. الدليل: فرق البيانات وعدّ الحدث | النسخة الحاكمة بعد الرجوع هي المسمّاة في الحوار وفي حدث `WORKFLOW_ROLLED_BACK`، ولها حدث `WORKFLOW_APPROVED` سابق. واشتراط أن تكون حكمت من قبل: `DD-WF-ROLLBACK-ELIGIBILITY`. الدليل: مطابقة الثلاثة. وأثر التراجع على الـ instances الجارية: `DD-WF-ROLLBACK-INSTANCES` | رأس التعريف يعرض النسخة الحاكمة بعد الرجوع وحالتها بعد إقرار الخادم لا قبله. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب رجوع غير مخوَّل بلا نسخة مسمّاة: يقع الرفض عند الصلاحية، ولا تذكر الاستجابة نقص اسم النسخة، ولا تعدّد النسخ المعتمدة. الدليل: استجابة الخادم مطابقة لاستجابة طلب غير مخوَّل يسمّي نسخة عدا `request_id` |
| **«استبدال بعد اطلاع»** في `dialog_workflow_detail_version_conflict`: `DD-WF-OVERRIDE-MEANING` | `DD-WF-OVERRIDE-MEANING`: الأثر المتوقع غير محدد. والمعلوم أن لا تنفيذ بلا تأكيد جديد | ناظر بلا الصلاحية، أو ممنوع من الفعل الأصلي بفصل المهام: صفر صف متغيّر، واستجابة بـ`error_code` و`request_id` بلا نص سياسة. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts) | تغيّرت نسخة الخادم ثانيةً، أو تغيّرت الصلاحية أو السياسة، والحوار مفتوح: يبطل عرض النسختين، ثم إعادة التحقق وعرض جديد وتأكيد جديد (`OD-RAR-06`). الدليل: فرق بيانات صفر، وحالة الواجهة | طلبان متطابقان: أثر واحد على الأكثر. الدليل: فرق البيانات. ونوع الأثر: `DD-WF-OVERRIDE-MEANING` | `DD-WF-OVERRIDE-MEANING`: لا أثر محدداً تُقابَل به السلسلة | نسخة الخادم في الحوار هي الفعلية بطابعها. الدليل: حالة الواجهة مقابل استجابة الخادم | طلب غير مخوَّل بلا نسخة مسمّاة: الرفض عند الصلاحية، بلا ذكر النقص ولا وجود التعريف. الدليل: مقابلتها باستجابة طلب غير مخوَّل مكتمل المدخلات لهدف قائم، عدا `request_id` |
| **قراءة الفرق بين نسختين** (بلا `action_id`: `DD-WF-READ-BINDING`) | تعود فروق النسختين المسمّاتين في البند (2) من اللوحة وحدهما. الدليل: استجابة الخادم مقابل محتوى النسختين في `workflow_definitions` | ناظر بلا صلاحية الشاشة، أو لتعريف خارج نطاقه: لا فرق ولا اسم نسخة. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts) | لا ينطبق: قراءة بلا معاينة ولا تأكيد | لا ينطبق: قراءة لا تُحدث أثر أعمال يتكرر | فرق بيانات صفر بعد القراءة، ولا حدث من أحداث §2. الدليل: فرق البيانات وسجل التدقيق. وتدقيق القراءة نفسها يتبع ربطها: `DD-WF-READ-BINDING` | تسمية النسختين في اللوحة هي نسختا استجابة الخادم. الدليل: حالة الواجهة مقابل الاستجابة. وأيّ النسختين يحكم ترتيب الفروق وشكل عرضها: `DD-WF-DIFF-VIEW` | طلب فرق غير مخوَّل بنسخة واحدة مسمّاة أو بلا نسخة: يقع الرفض عند الصلاحية، ولا تذكر الاستجابة النسخة الناقصة ولا تعدّد النسخ. الدليل: مقارنة الاستجابتين عدا `request_id` |
| **قراءة سلسلة التدقيق** (بلا `action_id`: `DD-WF-READ-BINDING`) | تُعرض للمخوّل أحداث `WORKFLOW_APPROVED` و`WORKFLOW_ACTIVATED` و`WORKFLOW_ROLLED_BACK` للتعريف المفتوح وحده. الدليل: استجابة الخادم مقابل سجل التدقيق لذلك التعريف | ناظر بلا `audit.view` ضمن نطاقه: لا يصله الضابط (`S7 HIDDEN-SERVER`)، وطلبه المباشر مرفوض بلا حدث معروض ولا عدد أحداث. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts) | لا ينطبق: قراءة بلا معاينة ولا تأكيد | لا ينطبق: قراءة لا تُحدث أثر أعمال يتكرر | فرق بيانات صفر بعد القراءة، والأحداث المعروضة هي المسجَّلة بلا زيادة ولا نقص. الدليل: مطابقة الاستجابة بسجل التدقيق. وتدقيق القراءة نفسها يتبع ربطها: `DD-WF-READ-BINDING` | ما تعرضه اللوحة من أحداث يطابق استجابة الخادم. الدليل: حالة الواجهة مقابل الاستجابة. وأجزاء الحدث المعروضة: `DD-WF-AUDIT-VIEW` | طلب سلسلة غير مخوَّل بمعرّف تعريف ناقص أو خارج النطاق: الرفض نفسه، ولا تكشف الاستجابة وجود التعريف ولا أن له أحداثاً. الدليل: مقارنة الاستجابتين عدا `request_id` |
| **قراءة التفصيل**، عند فتح الصفحة وبعده: التحميل الأول · الفرز · الصفحات · إعادة المحاولة وإعادة الفاشل · «إلغاء وتحديث» (بلا `action_id`: `DD-WF-READ-BINDING`) | تعود حالات التعريف وانتقالاته ومكلَّفوه ضمن نطاق الناظر، ويعيد «إلغاء وتحديث» نسخة الخادم. الدليل: استجابة الخادم مقابل التعريف المحفوظ | ناظر بلا صلاحية الشاشة، أو لتعريف خارج نطاقه: لا يُفتح التفصيل ولا يُعرض منه جزء. الدليل: سجل التدقيق بحدث `permission_denied` بحقوله (user · resource · policy · ts). وصلاحية عرض مستقلة غير معلَنة: `DD-WF-DETAIL-VIEW-PERM` | لا ينطبق: قراءة بلا معاينة ولا تأكيد | لا ينطبق: قراءة لا تُحدث أثر أعمال يتكرر | فرق بيانات صفر بعد القراءة، ولا حدث من أحداث §2. الدليل: فرق البيانات. وتدقيق القراءة نفسها يتبع ربطها: `DD-WF-READ-BINDING` | رأس التعريف وصفوف الجدول كما في استجابة الخادم، والفرز المعلَن نصاً هو النافذ فيها. الدليل: حالة الواجهة مقابل الاستجابة | طلب تفصيل غير مخوَّل بمعرّف ناقص أو غير موجود: الرفض نفسه في الحالين، ولا دلالة على وجود التعريف. الدليل: مقارنة الاستجابتين عدا `request_id` |

وخيار الـ grandfathering لا صف مستقلاً له: لا أثر له إلا ضمن `wf.activate`، فيخضع لخلاياه، ومنها إبطاله في (3) وبقاء الجارية على نسختها في (5). فإن حُسم `DD-WF-GRANDFATHERING-OPTION` فعلاً مستقلاً أُضيف له صف.

وتعريف الـ workflow والتحقق منه وتقديمه تُنفَّذ من أسطح `admin.workflows`، وصفوفها في عقدها (القالب §5-أ القاعدة 1).

## الإدارة المنطاقة (Scoped Administration) — ADR-0037

- **نموذج التقاطع الرباعي:** الصلاحية الفعلية = الدور × النطاق التنظيمي × الشاشة/المورد × القدرة داخل الشاشة؛ غياب أي بُعد = لا صلاحية. الوحدة المالكة للتعريف = `owning_org_unit_id`.
- **الترشيح والإنفاذ في الخادم حصراً — الواجهة عرض لا مصدر أمان.**
- **وراثة النطاق:** إحالة إلى `scope_inheritance` بالافتراضي `SELF_ONLY`؛ ويُسجَّل اختيار النطاق وأي تغيير عليه في سجل التدقيق.
- **الصلاحية الإدارية لا تمنح قراءة بيانات الإدارة (RLS/FLS مستقلة).**

> **أثر النطاق على هذه الشاشة — إحالة لا إنشاء:** تعريفٌ خارج نطاق الناظر **لا يُفتح تفصيلُه** والضوابطُ المرتبطة **`S7 HIDDEN-SERVER`**. **ولا يُنشئ هذا العقد حقلاً ولا تعداداً ولا قاعدة نطاق**، ولا يقرّر أثر **تغيير النطاق** على ضابطٍ مفتوحٍ سطحُه — ذلك مسجَّلٌ في `DD-WF-SCOPE-CHANGE` (§7-أ).

## §6 الانحرافات وCorrection candidates `[حقيقة — فحصٌ قرائيٌّ لـ`aql@eab9f99569464cd65cbbac6141d783205ead5da8` مقابل بطاقة 25]`

> **حدود هذا القسم:** المستودع `sa4devops/aql` **قُرئ قراءةً فقط عند ذلك الـcommit تحديداً — لا عند `HEAD` متغيّر**، **ولم يدخل في ملفات دفعة التأليف**، والفحص من الإصدار 0.1 ولم يُعَد في 0.2. وهو **المرتبة 11** في `AUTHORITY.md` — **كودُه ووثائقُه لا تحكم المواصفات مطلقاً**.

**نتيجة الفحص — تسجيلُ واقعةٍ لا حكمُ مطابقة:**

**لم يُعثر عند `aql@eab9f99…` على تنفيذٍ مستقل لشاشة `admin.workflow_detail`.** والمُثبَت بالقراءة: **لا مسار `/admin/workflows`** و**لا مسار `/admin/workflows/{id}`** في شجرة المسارات؛ و**`src/features/workflow/**` موجود** بمكوّنَين (‏`ReactFlowCanvas.tsx` · `WorkflowPage.tsx`) يخدمان **مسار `workflow-canvas-builder` التجريبي**؛ و**`approve` لا يرد فعلاً منفَّذاً** بل قيمةَ حالةٍ ونصَّ تدقيقٍ في بيانات وهمية؛ و**`activate` و`rollback` و`version diff` بصفر ورودٍ** في شجرة المصدر.

> **قاعدة قراءة ملزمة على هذه النتيجة:**
> **غيابُ تنفيذٍ مستقل ليس إعلانَ مطابقة.** ‏**No separate `admin.workflow_detail` implementation was found at `aql@eab9f99…`** — و**لا يُقرأ ذلك حكماً بأن الشاشة «مطابقة» ولا بأنها «بلا انحراف»**، ولا **يُقرأ عدمُ الفحص عدمَ انحراف**. **ولم يُسجَّل في هذا العقد انحرافٌ خاصٌّ جديد لهذه الشاشة** — لأن **الواقعة المُثبَتة هي غيابُ التنفيذ لا اختلافُه**.

**`CC-WF-1` — إحالةٌ إلى وعائه القائم، بلا تكرارٍ وبلا حسم:** الـ`canvas` التجريبي (`workflow-canvas-builder` بعُقدٍ ووصلات) **استكشافٌ غير معتمد**، و**`CC-WF-1` هو مرشَّح التصحيح القائم المرتبط به**. **ووعاؤه `contracts/screens/admin.workflows.md` §6 وبوابتُه `OD-P3-2`** — **لا يُكرَّر نصُّه هنا، ولا يُنشأ مرشَّحٌ جديد له، ولا يُحسم، ولا يُغلق**. **و`OD-P3-2` يبقى `OPEN`** بصياغته وبوابته ومصدره المعياري كما هي.

**`CC-WF-2` و`CC-WF-3`** لا يُحسمان في هذا العقد — **وجهتُهما المسجَّلة `R5`** (`methodology/RECONCILIATION_ROADMAP.md` صف `R5`)؛ و`CC-WF-2` مسجَّلٌ تبعيةً لاحقة في §7-أ (‏`DD-WF-STATUS-LIFECYCLE`). **ولم يُعدَّل تعدادٌ ولا مسار.**

## §7 التبعيات

‏`enums.dictionary` (‏`workflow_status` · `workflow_node_type` — **حالتهما `Candidate`** · و`rendering_topology` في §3-و) · **تعريف الـ workflow** (`workflow_definitions`، قاعدة الوصول إليه في §3-و) · **الشاشة الشقيقة `admin.workflows`** (‏عقدٌ `Candidate` قائم — `contracts/screens/admin.workflows.md`) · عقد `admin.actions` (عُقد `action` تستهلك أفعالاً معرَّفة) · ‏`identity.record` (السجلات المعالَجة) · تصميم P3 عند تفعيله (‏`FR-3.2` · `FR-3.10` · `FR-3.11`/`3.12`) · `ui/UI_SCREEN_BEHAVIOR_CARDS.md` **بطاقة 25** · `ui/UI_ADMIN_CONSOLE_MODEL.md` §4-D.

### §7-أ ‏`DOWNSTREAM DEPENDENCY` — تُسجَّل ولا تُحسم هنا

> **قاعدة قاطعة:** تسجيل تبعية ليس إضافة شرط رفع لـ`OD-FP-0001-FREEZE`، ولا نتيجة `PASS` أو `FAIL`. وكل تبعية مفتوحة هنا تُعرض عند `Phase Exit Review` لـ`R3`: محسومة، أو منقولة نقلاً حاكماً إلى مالك مسمّى (`OD-R3-SCOPE-2` §(ط)-7).

| `ID` | التبعية | سبب عدم الحسم | الوعاء أو الوجهة | المسؤول | موعد الحسم |
|---|---|---|---|---|---|
| **`DD-WF-DETAIL-VIEW-PERM`** | **`audience` في صفّ الجرد A = «أدمن + معتمِد»**، بينما **الصلاحية المعلَنة في صفّ الجرد B = `wf.approve` (SoD)** — وهي **صلاحيةُ فعلٍ لا صلاحيةُ عرض**؛ فلا صلاحية عرضٍ معلَنةٌ لهذه الشاشة | **`RECORDED — NOT RESOLVED — NON-BLOCKING FOR CANDIDATE AUTHORING`.** **يُمنع اختراع صلاحية عرض/قراءة/تفصيل، ويُمنع استعارة `admin.workflows.manage`، ويُمنع جمع الصلاحيتين** — بنصّ `OD-R3-WF-ALLOC-1` §(ب) والملاحظة المسجَّلة تحته: **الفجوة قائمة في الأساس قبل ذلك القرار**، و**الاضطرار إليها شرطُ توقفٍ يرفع Blocker لا موضعُ اجتهاد** | `decisions/open-decisions.md` → **`OD-R3-WF-ALLOC-1`** §(ب) · `ui/UI_SCREEN_INVENTORY.md` صفّا A/B — **بأمر مستقل** | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-WF-ACTION-CATALOG`** | اختلاف الاسم الموضوعي: `wf.*` في صف الجرد B مقابل `workflow.*` في سلسلة الربط القياسية (`ui/UI_FIELD_NAMING.md` §3). وهو تعارض داخل المرتبة نفسها بلا وسم `Superseded`. ومعه أن `define` و`validate`، في `wf.define` و`wf.validate` من أفعال `admin.workflows`، ليسا في كتالوج الأفعال المغلق (`ui/UI_FIELD_NAMING.md` §5) | توسيع الكتالوج أو توحيد الاسم الموضوعي قرار في الـ Registry لا في عقد شاشة. ولم يُعَد تسمية أي معرّف | `ui/UI_FIELD_NAMING.md` §5 و§8 → `OD-NM-1` · `AUTHORITY.md` §2 القاعدة 2 | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-STATUS-LIFECYCLE`** | `workflow_status` بقيمتيه `draft` و`published` (`contracts/enums/ENUMS_DICTIONARY.md`، حالتها `Candidate`) لا يكفي لتمثيل دورة الحياة: Draft ثم Validated ثم Approved ثم Active ثم RolledBack (`ui/UI_COMPONENT_STATES.md` §10 `S1`)، ومعها التقديم وانتظار معتمِد مختلف. وهو `CC-WF-2` نفسه. ويمسّ هنا: الحالة في رأس التعريف ومراحل الشريط: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (3) / الحالة` و`screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (4)`. ومراحل الشريط تسع بنص `FR-3.2`، ولا تقابلها قيم التعداد ولا حالات `S1` الخمس واحدة بواحدة | تعديل التعداد يقع في القاموس لا في عقد شاشة. ولم تُضَف هنا قيمة ولا حُذفت ولا أُعيد تعريف تعداد | `contracts/enums/ENUMS_DICTIONARY.md` · `methodology/RECONCILIATION_ROADMAP.md` صف `R5` | Specification Architect يصوغ · SA يقرر | عند تفعيل `R5`، بأمر مالك، بلا تاريخ. والقاموس يعلن `FP-0001` بوابة عامة لاعتماد بذوره، ولا يُحسم هنا ترتيب البوابتين |
| **`DD-WF-APPROVAL-MATRIX`** | مصفوفة الاعتماد الافتراضية غير مثبَّتة: `OD-P3-1` مفتوح. وتبويبها في `page_workflow_detail` من `admin.workflow_detail` محتوى بلا قيم افتراضية (بطاقة 25). ويمسّ هنا: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8) / تبويب «مصفوفة الاعتماد»` · المحتوى | قرار مفتوح لا يُحسم من داخل عقد شاشة. ولم تُثبَّت مصفوفة، ولم يُعلَن التبويب سطحاً | `phases/designs/phase-3-workflows-approvals-actions.md` §22 → `OD-P3-1` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-CANVAS`** | مصير الـ canvas غير محسوم: `OD-P3-2` مفتوح، و`CC-WF-1` بوابته §6 من عقد `admin.workflows`. والتجربة `workflow-canvas-builder` استكشاف غير معتمد. ولا سطح canvas ولا نوع سطح له في هذا العقد | الحسم بقرار مالك عبر بوابة `OD-P3-2`. وهذا العقد لا يفتح البوابة، ولا يعتمد سلوك `aql` | `decisions/open-decisions.md` → `OD-P3-2` · `phases/designs/phase-3-workflows-approvals-actions.md` §22 · §6 من عقد `admin.workflows` | Specification Architect يصوغ · SA يقرر | قبل أول كود واجهة للـ canvas |
| **`DD-WF-FIELDS`** | لا عقد حقل في المستودع: `contracts/fields/` غير موجود. فمصدر الاسم المتاح على مستوى العنصر (`ui/UI_DESIGN_SYSTEM.md` §9.4 (ب)) بلا وعاء، ومعه حبيبة `accessible_name_source` التي تقف عند السطح. ويمسّ هنا: أسماء عناصر الأسطح السبعة، ومنها رؤوس الجدول والتبويبات وحقلا التأكيد والأزرار، وأسماء ما يُشتق في «الفروق». ورؤوس الجدول الثلاثة وأجزاء رأس التعريف معيَّنة في §3-د، فليست مولَّدة | إنشاؤه يمسّ المرتبة 5، ولا ينشئه عقد شاشة | `decisions/open-decisions.md` → `OD-R3-CODIFY-1` §(د) الفجوتان 1 و9 | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-WF-A11Y-ENFORCEMENT`** | `methodology/testing-strategy.md` لا يعرّف نوع اختبار إتاحة، فلا تعريف لنوع الدليل الآلي الذي تطلبه بنود §8 | المنهجية مرتبة أعلى، ولا يعدّلها عقد شاشة | `OD-R3-CODIFY-1` §(د) الفجوة 3 ← `methodology/testing-strategy.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-WF-A11Y-GATE`** | `ui/UI_GATE_REVIEW_CHECKLIST.md` بلا بند إتاحة، فلا نقطة إنفاذ لـ§9 من `ui/UI_DESIGN_SYSTEM.md` عند تسليم هذه الشاشة | تعديل القائمة خارج عقد الشاشة | `OD-R3-CODIFY-1` §(د) الفجوة 2 ← `ui/UI_GATE_REVIEW_CHECKLIST.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-WF-A11Y-STATES`** | `ui/UI_COMPONENT_STATES.md` بلا بُعد إتاحة لحالات `S1`–`S20`: لا نص فيه يبيّن إعلان كل حالة ولا سلوك التركيز عند دخولها والخروج منها. وما يعلنه العقد نصاً من حالات (§4) لا يغني عنه | الكتالوج خارج عقد الشاشة | `OD-R3-CODIFY-1` §(د) الفجوة 5 ← `ui/UI_COMPONENT_STATES.md` | Specification Architect يصوغ · SA يقرر | أصلها بلا موعد: بأمر مالك مستقل. ووصف النقص هنا مستكمل بهذا الإصدار |
| **`DD-WF-SCOPE-CHANGE`** | مآل السطح المفتوح وصفحته حين يتغيّر نطاق الناظر أو صلاحيته قبل الإغلاق: لا نص يقرر أتبقى الصفحة فتقع العودة إلى الهدف المعلَن في §3-ز، أم تُسحب فيصير خروجاً. وأقرب نص `ui/UI_VISIBILITY_RULES.md` §5.1، ويخص انتهاء علاقة ReBAC وحدها («يختفي في التنقّل التالي»). ويمسّ هنا: اللوحتان والحوارات الأربعة، وخاصة `drawer_workflow_detail_audit_chain` لأن ضابطها يظهر بـ`audit.view` لا بصلاحية الصفحة | توقيت إعادة الحساب من سياسة الصلاحيات، لا من عقد شاشة | عقد الصلاحيات التفصيلي — `methodology/RECONCILIATION_ROADMAP.md` صف `R4`، ومعه `ADR-0037` | Specification Architect يصوغ · SA يقرر | عند تفعيل `R4`، بأمر مالك، بلا تاريخ |
| **`DD-WF-READ-BINDING`** | تفاعلات تقرأ بيانات محمية، فصنفها فعل أعمال (القالب §3.5)، ولا `action_id` معلناً لها في §2: تحميل التفصيل عند فتح الصفحة · فتح `drawer_version_diff` · فتح `drawer_workflow_detail_audit_chain` · «إلغاء وتحديث» في `dialog_workflow_detail_version_conflict` · الفرز والصفحات إن وُجدت · إعادة التحميل في `S6` و`S16` و`S18`. وأقرب معرّف لقراءة الفرق `version.compare` في `ui/UI_ACTION_BUTTON_MODEL.md` §6.c، ولم يُعلَن لهذه الشاشة، فلا يُتبنّى هنا | تسجيل فعل أو ربطه قرار في الـ Registry، ولا يخترع العقد معرّفاً | سجل الأفعال و`ui/UI_FIELD_NAMING.md` §5 و§8 → `OD-NM-1` · صف الجرد B | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-CONFLICT-VIEW`** | بنية عرض محتوى كل نسخة في `dialog_workflow_detail_version_conflict` (`screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (2) / نسختي بطابعها · نسخة الخادم بطابعها` · المحتوى): `S20` يقرر النسختين وطابعيهما والخيارين، ولا يبيّن أجزاء المحتوى المعروض. والدمج الحقلي غير معلَن في هذا العقد، فلا يُتاح | تفصيل يتجاوز الكتالوج | `ui/UI_COMPONENT_STATES.md` `S20`، وما أجّله `OD-RAR-06` من شكل الفرق وسلوك التعارض، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-OVERRIDE-MEANING`** | معنى «استبدال بعد اطلاع» وأثره في `dialog_workflow_detail_version_conflict` (`screens.admin.workflow_detail@0.2 / dialog_workflow_detail_version_conflict / §3-د (3) / زر «استبدال بعد اطلاع»`): `S20` يعلن الخيار لمحرّر يحمل نسخة معدَّلة، ولا تحرير في هذه الشاشة. فلا نص يبيّن أهو إعادة الفعل على نسخة الخادم الأحدث، أم إتمامه على النسخة التي عُرضت أولاً، أم أنه لا محل له هنا | تفصيل يتجاوز الكتالوج والبطاقة. والقائم منه وحده أن لا تنفيذ بلا تأكيد جديد (`OD-RAR-06`) | `ui/UI_COMPONENT_STATES.md` `S20` و`ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-AUDIT-VIEW`** | بنية عرض الأحداث داخل `drawer_workflow_detail_audit_chain` (`screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain / §3-د (2)` · المحتوى): أجزاء الحدث المعروضة وترتيبها. النص يسمّي الأحداث ولا يعيّن أجزاءها. وأقرب مصدر للحقول `phases/designs/phase-3-workflows-approvals-actions.md` §15 (actor · target · old · new · ts)، وهي حقول السجل لا أجزاء العرض | تفصيل يتجاوز الكتالوج | `ui/UI_COMPONENT_STATES.md` §10 `S15`، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-S12-STATE`** | عرض أفعال الرأس (`screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (5)`) في ثلاث أحوال: زر الاعتماد أمام معرِّف التعريف، وزر التفعيل أمام معرِّفه أو معتمِده، والأفعال حين تنتظر البطاقة معتمِداً مختلفاً (`S12`) وبعد الاعتماد. المحسوم: زر خارج الصلاحية يُخفى، وزر ضمن الصلاحية معروض والحالة لا تسمح به يُعطَّل بسببه (`ui/UI_VISIBILITY_RULES.md` §5.1 و§5.4 و§6). والباقي: هل يخفي `visible_when` أيّاً من الأزرار الثلاثة بحالة التعريف (`ui/UI_ACTION_BUTTON_MODEL.md` §1). وهل الممنوع بفصل المهام «خارج الصلاحية» فيُخفى، كما في بطاقة 25 «ضوابط غير المخوَّل `HIDDEN-SERVER`»، أم يظهر بنمط معلَن، كما في معيار حوكمة الشاشات §(هـ) «SoD مرئي ومفروض». وقيم `visible_when` و`disabled_when` للأفعال الثلاثة غير مسجَّلة. ولا نظير لنص بطاقة 25 في بطاقتي 11 و12. وقد أعلن عقدا `admin.record_types` و`admin.actions` زر الاعتماد أمام المعرِّف `S8:LOCKED`: الأول بسند بطاقة 11 «SoD ظاهر» والمعيار §(هـ)، والثاني بسند المعيار و`ui/UI_COMPONENT_STATES.md` §10 `S11`. فالفرق من نصوص البطاقات لا من اختلاف الحالة. ولا يتوقف على ذلك هدف العودة `active_tab` (§3-ز) | نصّان لا يوسم أيٌّ منهما `Superseded`، ولا يُحسم تعارضهما من عقد شاشة (`AUTHORITY.md` §2 القاعدة 2) | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25 · `ui/UI_SCREEN_GOVERNANCE_STANDARD.md` §(هـ) · عقد الفعل في `ui/UI_ACTION_BUTTON_MODEL.md` §1 | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-TABS`** | تبويبات الصفحة غير معدَّدة عدا «مصفوفة الاعتماد»: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (8)` · المحتوى. ومنه أيّ تبويب يضم جدول الحالات والانتقالات والمكلَّفين، أو أنه مستقل عنها. وأقرب نص `ui/UI_COMPONENT_STATES.md` §10 `S3` و`S9`، وهو للمكوّن عامة ولا يخص هذه الشاشة، فلا يُتبنّى هنا | بطاقة 25 تقرر تبويباً واحداً نشطاً ولا تعدّد التبويبات، ولا يخترع العقد تبويباً | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-IMPACT-SUMMARY`** | أجزاء «ملخّص الأثر المعلَن» في `screens.admin.workflow_detail@0.2 / dialog_workflow_approval / §3-د (2)` و`screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (2)` و`screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (2)` بوجه المحتوى، عدا ما سمّاه الترتيب: بيان فصل المهام، واسم النسخة السابقة المعتمدة المقصودة. `ui/UI_DESIGN_SYSTEM.md` §4 يوجب الملخّص قبل الأزرار ولا يعيّن أجزاءه. وأقرب نص لأثر التفعيل `phases/designs/phase-3-workflows-approvals-actions.md` §9 «أي شاشات/أدوار يمس»، بلا تعيين أجزاء. ومنها موضع عرض الفرق بعد إبطال المعاينة (§5-أ العمود (3)) في الحوارات الثلاثة، وشكل ذلك الفرق مما أجّله `OD-RAR-06` | تفصيل يتجاوز المصدر | `ui/UI_ACTION_BUTTON_MODEL.md` §2 و`ui/UI_DESIGN_SYSTEM.md` §4، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-DIFF-VIEW`** | نقص في قاعدة الوصول إلى مرجع محتوى «الفروق»: `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (3)` · المحتوى. ما الذي يعيّن النسختين المقارَنتين، وأيّهما يحكم الترتيب حين يختلف ترتيبهما، وما حكمه إن كانت إحداهما غير معتمدة. وحال الاستخدام استخدام جديد، ولا قاعدة تعيّن له إصداراً واحداً من إصدارين معروضين. ولفظ الكتالوج في الوعاء (`ui/UI_COMPONENT_STATES.md` §10 `S3` «tab») نقص آخر مسجَّل في `DD-RT-DIFF-SURFACE` في عقد `admin.record_types`، والوعاء هنا محسوم `DRAWER` ببطاقة 25. ومعه شكل عرض الفرق: `ui/UI_DESIGN_SYSTEM.md` §7 يقرر مضافاً ومحذوفاً ولا يعيّن أجزاء | لا مصدر يعيّن الإصدار الحاكم لعرض يجمع إصدارين من تعريف workflow، ولا يُخمَّن إصدار | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25 و`ui/UI_DESIGN_SYSTEM.md` §7، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-DEFINITION-PIPELINE`** | مواضع فحص المرجع وأدلته لتعريف الـ workflow بصفته مصدر محتوى «الفروق» (`screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (3)` · المحتوى). هذا التعريف تحكمه دورة `FR-3.2` لا خط `OD-BLD-1`، و`ADR-0040` §4-8 يجعل مواضع فحصه خارج ذلك القرار ويوجب تسجيلها تبعية حتى تُحدَّد. ومعها موضع تسجيل دخول مخرج نموذج في تأليف إصداره وإثباته، وهو ما يتوقف عليه دليل المسار (3) في §8 صف `R3-A11Y-01`: أحكام المنشأ في `ADR-0040` §6–§8 لا تسري عليه | مواضع الفحص من دورة التعريف نفسها، لا من عقد شاشة | تصميم تفعيل `P3`، ابتداءً من `phases/designs/phase-3-workflows-approvals-actions.md` `FR-3.2` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-GRANDFATHERING-OPTION`** | خيار الـ grandfathering في `screens.admin.workflow_detail@0.2 / dialog_workflow_activation / §3-د (3)` · المحتوى: بطاقة 25 تقرر عرضه نصاً عند التفعيل، ولا تبيّن أهو نص إعلامي أم ضابط اختيار، ولا قيمه. وهو محصور في التفعيل. والمحسوم منه: الجاري يبقى على نسخته حتى ترحيل صريح ومحكوم (`OD-RAR-07` · `ADR-0039` §4.3)، فلا يقرر الخيار خلافه | تفصيل يتجاوز البطاقة | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25 وتصميم تفعيل `P3` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-ROLLBACK-TARGET`** | أين وكيف تُختار النسخة السابقة المعتمدة قبل فتح `dialog_workflow_rollback`: يقتضيه السلوك ولا يسمّيه مصدر. وهو «ما يلزم العقد إعلانه ولا وعاء له»، وموضع النص الذي يقتضيه: `screens.admin.workflow_detail@0.2` ثم «§3-ب صف `dialog_workflow_rollback` عمود «الغرض»» | عنصر لا يسمّيه مصدر لا يُخترع له اسم ولا بند ترتيب | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-ROLLBACK-INSTANCES`** | سياسة الـ instances الجارية عند التراجع: `OD-P3-3` مفتوح. ونص `FR-3.10` «تكمل على نسختها» توصية لا إذن (`OD-R3-WF-ALLOC-1` §(و)، الفخ 3). فلا يعلن `dialog_workflow_rollback` سياسة لها في ملخّص الأثر | فراغه لا يُملأ من هذا العقد، ولا يُشتق من قيد الـ grandfathering المحصور في التفعيل (`OD-R3-WF-ALLOC-1` §(ز)) | `phases/designs/phase-3-workflows-approvals-actions.md` §22 → `OD-P3-3` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-ROLLBACK-ELIGIBILITY`** | أهلية النسخة للرجوع إليها، `screens.admin.workflow_detail@0.2 / dialog_workflow_rollback / §3-د (2) / اسم النسخة السابقة المعتمدة المقصودة`: `FR-3.10` وبطاقة 25 يشترطان نسخة سابقة معتمدة، ولا نص يبيّن أيكفي أنها اعتُمدت أم يلزم أنها حكمت من قبل. فإن كفى الاعتماد صار الرجوع إلى ما لم يُفعَّل قط تفعيلاً أول بلا تأكيد `typed` ولا خيار grandfathering. والتفريق في `ADR-0040` §7-3 لا يسري على تعريف الـ workflow (§4-8 منه) | لا مصدر يحكم هذا التعريف يفرّق بين الحالين | تصميم تفعيل `P3`، ابتداءً من `phases/designs/phase-3-workflows-approvals-actions.md` `FR-3.10` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-SOD-SCOPE`** | نطاق فصل المهام على الأفعال الثلاثة، `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (5) / زر الاعتماد · زر التفعيل · زر الرجوع إلى نسخة سابقة`: `FR-3.2` يقرر مُعرِّف ≠ مُعتمِد ≠ مُفعِّل، وصف الجرد B و`OD-R3-WF-ALLOC-1` §(ب) يجعلان صلاحيتها واحدة `wf.approve` (SoD). فلا نص يبيّن أيُفصل المُفعِّل بصلاحية أم بقاعدة فصل، ولا مَن يُمنع من `wf.rollback`، و`FR-3.10` يعرّفه تفعيل نسخة سابقة معتمدة | السؤال مسجَّل بلا حسم، وسياسة الفصل من تصميم التفعيل وعقد الصلاحيات | `decisions/open-decisions.md` → `AQLORA-R3-NOTES-20261227` §(ح)-8 و`N10` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3`، ومعه `R4` لعقد الصلاحيات |
| **`DD-WF-CHECK-STAGES`** | مرحلتا Permission-check وRisk-check في دورة `FR-3.2`، بين Validation وApproval: لا نص يبيّن أيجريهما الخادم ضمن `wf.validate` أم `wf.submit`، ولا أين تظهر نتيجتهما، ولا أثر فشلهما. ولا فعل من أفعال الشاشتين يسمّيهما. ويمسّ هنا: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (4) / Permission-check · Risk-check` | المتطلب يسمّي المرحلتين ولا يسند إجراءهما | تصميم تفعيل `P3`، ابتداءً من `phases/designs/phase-3-workflows-approvals-actions.md` `FR-3.2` | Specification Architect يصوغ · SA يقرر | `Clarify` تفعيل `P3` |
| **`DD-WF-SORTABLE`** | أيّ أعمدة الجدول قابل للفرز: `screens.admin.workflow_detail@0.2 / page_workflow_detail / §3-د (9) / الحالات · الانتقالات · المكلَّفون`. والفرز معلَن في §3-د (10)، وبطاقة 25 لا تعيّن أعمدته، ومنه: هل يقبله أي عمود. و`ui/UI_DESIGN_SYSTEM.md` §4 «فرز/فلترة معلنة» يوجب إعلان ما يوجد منهما لا وجوده، ولا ضابط تصفية في البطاقة، فلا يعلنه العقد. ويتغيّر به ما يستقبل التركيز من الرؤوس | لا نص يعيّنه | `ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25، ثم هذا العقد | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-STATE-ORDER`** | موضع عناصر الحالات من ترتيب أسطحها: صفوف التحميل في الجدول وهيكله في لوحة الفرق (`S4`) · خطأ النموذج العام وزر إعادة المحاولة (`S6`) · مؤشر «بانتظار اعتماد شخص مختلف» (`S12`) · إشعار نجاح التفعيل (`S13`)، ولا سطح معلَن يحمله · رسالة الفشل التفصيلية وإجراؤها التصحيحي المقترح (`S14`) · شريط حالة الاتصال وآخر تحديث وزر إعادة المحاولة (`S16`) · لوحة «لم يكتمل» وزر إعادة الفاشل (`S18`) · مؤشر الحفظ على مستوى الحوار (`S19`). ومواضع ذكرها في «مذكور بلا تعيين أو غير مرسوّ» من §3-و، ومؤشر `S12` في «§4 «`S12` `approval`»». ومعه: زر إعادة المحاولة في `S6` لا يذكره §10 من الكتالوج، وأقرب نص §6 منه وهو لـ`run.list`. | المصادر تسمّي العناصر ولا تقرر موضعها بين بنود السطح، وإدراجها قرار في الترتيب كله | هذا العقد §3-د، ومعه `ui/UI_COMPONENT_STATES.md` §10 وقسم `S16`–`S20` | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |
| **`DD-WF-DRAWER-STATES`** | حالتا التحميل والخطأ (`S4` و`S6`) لـ`screens.admin.workflow_detail@0.2 / drawer_workflow_detail_audit_chain`: قراءة محمية قد تتأخر أو تتعذّر، ولا نص يعلنهما لها. وأقرب نص `ui/UI_DESIGN_SYSTEM.md` §8 «الحالات العامة»، وهو يقرر شكل الحالتين عامةً | ما لم يُذكر لمكوّن لا يُصمَّم (`ui/UI_COMPONENT_STATES.md` «قواعد قراءة»)، ولا يعلن العقد حالة من عنده | `ui/UI_COMPONENT_STATES.md` §10 و`ui/UI_SCREEN_BEHAVIOR_CARDS.md` بطاقة 25 | Specification Architect يصوغ · SA يقرر | قبل ترقية هذا العقد إلى `Approved` (`OD-R3-SCOPE-2` §(و)-3) |

### §7-ب التبعيات المحسومة — بيان إغلاق

| `ID` | ما كان ناقصاً | سند الحسم | ما بقي بعده |
|---|---|---|---|
| **`DD-WF-CONTROL-ID`** | `<control_id>` قيمة في القالب §3.2 بلا نمط ولا نطاق تفرّد، وليس من الأنواع الثمانية في `ui/UI_FIELD_NAMING.md` §1 | `OD-R3-MIGRATE-1` القرار الأول: مرجع محلي للعقد، مقنَّن في القالب §3.2-أ (`RV23-04`) | لا شيء |
| **`DD-WF-APPROVAL-PATH`** | تعارض نصّي بين معيار العقود §2 ودورة الاعتماد في القالب | `OD-R3-SCOPE-2` §(و)-1: المسار `SA SIGNATURE OR APPROVED FP GATE`، والوعاءان متطابقان عليه | لا شيء. والحالة تبقى `Candidate` |
| **`DD-WF-FOCUS-RETURN`** | مقسوم: لا هدف بديلاً لعودة التركيز يمكن تسميته: أفعال §2 الثلاثة أفعال كتابة، و`<control_id>` غير مقنَّن. ومعه توتر `S12` | `OD-R3-MIGRATE-1` القرار الأول والقالب §3.2-أ: صارت التسمية ممكنة. وأُعلن `active_tab` هدفاً للحوارات الأربعة في §3-أ، وحُلّ في §3-ز | `DD-WF-S12-STATE` · `DD-WF-SCOPE-CHANGE` |
| **`DD-WF-A11Y-ENFORCEMENT`** | شق منه: القالب §8 بلا حد أدنى للإتاحة (`OD-R3-CODIFY-1` §(د) الفجوة 4) | `OD-R3-UI-5` القرار الرابع: الحد الأدنى في القالب §8، ومطبَّق في §8 من هذا العقد | الفجوة 3 في `DD-WF-A11Y-ENFORCEMENT`، والفجوة 2 في `DD-WF-A11Y-GATE`، والفجوة 5 في `DD-WF-A11Y-STATES` |

و`OD-GOV-2` محسوم بـ`OD-R3-SCOPE-2` §(و)-6: لا عقد `Approved` مطلوب لمجرد إغلاق `R3`، والمرتبة 5 يجوز بقاؤها خالية عمداً خلالها.

## §8 الاختبارات

فتحُ `/admin/workflows/{id}` مباشرةً (Deep-Link) يعرض التفصيل كاملاً بلا سياق سابق · **شريط دورة الحياة التسعينية معلَنٌ نصاً بترتيبه** · **جدول الحالات والانتقالات والمكلَّفين معلَنُ الرؤوس** · **تفعيلٌ قبل اعتماد ⇒ زر التفعيل `S8:LOCKED` يعلن متطلبه ويبقى بالغاً بلوحة المفاتيح** · **اعتمادُ المعرِّف نفسِه مرفوضٌ خادمياً (SoD) والحالة `S12` معلَنةٌ نصاً** · **`dialog_workflow_approval` و`dialog_workflow_activation` يطلبان تأكيداً `typed`** · **`dialog_workflow_rollback` يطلب تأكيداً صريحاً يسمّي النسخة السابقة المعتمدة — بلا وسم نمط ولا فتحٍ تلقائي** · **`drawer_version_diff` يقارن نسختين مسمّيتين** · **`drawer_workflow_detail_audit_chain` يعرض الأحداث الثلاثة للمخوّل وحده** · **فشلُ `version-check` عند تنفيذ فعل من أفعال §2 يفتح `dialog_workflow_detail_version_conflict` بلا حفظٍ أعمى** · **الرجوعُ إلى `admin.workflows` يقع تنقّلاً ملاحياً** · **إعلانُ كل سطح من §3-أ بحقوله المطلوبة بلا `null`** · **استعادةُ التركيز إلى `focus_return_target` المعلَن بعد إغلاق كل `DRAWER`/`DIALOG`** · **إعلانُ نمط `S8` لكل ضابط معطَّل** · **تصريحُ `S16`–`S20` مطابقٌ لـ§4-أ** · **صفرُ سطحٍ ثامن وصفرُ سطح `canvas`** · لقطتا RTL ‏Light/Dark.

### اختبار الأفعال

بند لكل صف في §5-أ، يثبت خلاياه السبع كما هي مكتوبة هناك:
- **`wf.approve`:** صفه في §5-أ، ومنه اعتماد المعرِّف تعريفه، واعتماد من يحمل `approvals.decide` وحدها.
- **`wf.activate`:** صفه في §5-أ، ومنه تفعيل المعتمِد نفسه، وتفعيل مباشر لنسخة لم تُعتمد.
- **`wf.rollback`:** صفه في §5-أ، ومنه رجوع مباشر إلى نسخة لم تُعتمد. ورجوع يطلبه معرِّف النسخة أو معتمِدها لا يُقاس حكمه قبل حسم `DD-WF-SOD-SCOPE`. ولا يُختبر أثره على الـ instances الجارية قبل حسم `DD-WF-ROLLBACK-INSTANCES`.
- **«استبدال بعد اطلاع»:** صفه في §5-أ. وأثره لا يُقاس قبل حسم `DD-WF-OVERRIDE-MEANING`.
- **قراءة الفرق بين نسختين:** صفها في §5-أ. وترتيب الفروق لا يُقاس قبل حسم `DD-WF-DIFF-VIEW`.
- **قراءة سلسلة التدقيق:** صفها في §5-أ، بناظر يملك `audit.view` ضمن نطاقه وآخر لا يملكها.
- **قراءة التفصيل:** صفها في §5-أ، ومنه تعريف خارج نطاق الناظر.

### الإتاحة — الحد الأدنى

| القاعدة | الأسطح المنطبقة أو سبب عدم الانطباق | نتائج القبول المطلوبة | الدليل المطلوب | الاستثناء |
|---|---|---|---|---|
| `R3-A11Y-01` (§9.2) | الأسطح السبعة. والبند (أ) لـ`page_workflow_detail` وحده، والبند (ب) للإطار العام لا لسطح من أسطح هذه الشاشة | (أ) · (ج) · (د) · (هـ) لأفعال الرأس والتبويبات مجموعاتٍ مسمّاة · (و) · (ز) · (ح) · (ط) | حقل «الدليل المطلوب» في §9.2، بحسب مسار كل جزء في §3-و. **المسار (1) الثابت:** كل جزء قيمته `static`، بمخرجين بنيويين لتشغيلين مستقلين. **المسار (2) المولَّد:** `screens.admin.workflow_detail@0.2 / drawer_version_diff / §3-د (3)` · المحتوى، بتعريف workflow مسمّى بنوعه ومعرّفه وإصداريه. **المسار (3) المُعان:** دليله مطلوب لكل إصدار من تعريف الـ workflow ثبت دخول مخرج نموذج في تأليفه (القالب §8 البند 3 · `ADR-0039` §2.6)، ولا يثبّت هذا العقد إصداراً. وموضع إثبات ذلك وفحصه ليس من `ADR-0040` (§4-8): `DD-WF-DEFINITION-PIPELINE`. والجزء الذي قيمته تبعية لا دليل له قبل حسم مصدره | لا استثناء. واستثناء أسطح Canvas لا يخص هذه الشاشة: لا سطح canvas فيها |
| `R3-A11Y-02` (§9.3) | الأسطح السبعة | (أ) مقابل ترتيب كل سطح في §3-د · (ب) · (ج) · (د) بأنماط §3-هـ · (ح) · (ط) لـ`page_workflow_detail` · (ي) لمحتوى «الفروق». و(هـ) يُقاس ضمن `R3-A11Y-05`. و(و) بلا محل: لا `INLINE_PANEL` ولا `TRANSIENT`. و(ز) للتبويبات: لا يبقى عنصر من تبويب غير نشط في التسلسل | حقل «الدليل المطلوب» في §9.3: سجل تسلسل لكل سطح، ومنه رأس الصفحة لمعتمِد ولناظر بلا ضابط سلسلة التدقيق، وإعلان نمط زر التفعيل قبل الاعتماد. وعناصر الحالات بلا بند ترتيب (`DD-WF-STATE-ORDER`): لا يُدّعى لها استيفاء البند (أ) حتى يُعلَن ترتيبها | لا استثناء |
| `R3-A11Y-03` (§9.4) | الأسطح السبعة | (أ) · (ب) · (ج) و(هـ) لحقلَي التأكيد `typed` · (د) لسبب تعطيل زر التفعيل · (و) لحالة التعريف ومراحل الشريط · (ح) لما يُشتق في «الفروق» · (ط). و(ز) و(ي) بلا محل في الأسطح السبعة: لا حقل مقنَّع (`ui/UI_COMPONENT_STATES.md` §10 `S10`: N/A)، ولا نص مقترَح من نموذج | حقل «الدليل المطلوب» في §9.4: جرد أسماء العناصر، والحالة السلبية المذكورة أدناه. ووعاء مصدر الاسم على مستوى العنصر: `DD-WF-FIELDS` | لا استثناء |
| `R3-A11Y-04` (§9.5) | `dialog_workflow_approval` و`dialog_workflow_activation` لحقل التأكيد `typed`، و`dialog_workflow_rollback` لفشل التنفيذ، و`page_workflow_detail` و`drawer_version_diff` لفشل التحميل. ولا ينطبق على `dialog_workflow_detail_version_conflict`: لا حقل فيه، ونزاع الإصدار ليس خطأ حقل. وفشل تنفيذ «استبدال بعد اطلاع» يتبع حسم `DD-WF-OVERRIDE-MEANING`. وانطباقه على `drawer_workflow_detail_audit_chain` عند تعذّر القراءة يتبع حسم `DD-WF-DRAWER-STATES` | (أ) و(ب) و(د) لحقل التأكيد · (ج) · (هـ) · (و) · (ز) · (ح) · (ط) · (ي) | حقل «الدليل المطلوب» في §9.5: حالة سلبية بنص تأكيد غير مطابق في كل من حوارَي الاعتماد والتفعيل، وفشل تفعيل يعرض `error_code` و`request_id` | لا استثناء |
| `R3-A11Y-05` (§9.6) | اللوحتان والحوارات الأربعة. ولا ينطبق على `page_workflow_detail`: سطح غير حاجب | (أ) ومنه ألّا يقع التركيز الابتدائي على زر التأكيد ولا على «استبدال بعد اطلاع» · (ب) · (ج) · (د) · (هـ) إلى الهدف المعلَن في §3-ز · (و) · (ز) · (ح) لحقل `typed` وقراءة ملخّص الأثر قبل الأزرار · (ي). و(ط) بلا محل: لا تعشيش | حقل «الدليل المطلوب» في §9.6: دورة كاملة لكل سطح من الستة، والاستعادة بعد نجاح الفعل وبعد الإلغاء كلٌّ على حدة | لا استثناء. والاستثناء المنصوص في القاعدة يخص `queue.approval_detail` وحده |
| `R3-A11Y-06` (§9.7) | الأسطح السبعة حيث توجد حركة: انزلاق اللوحتين، وظهور الحوارات، وskeleton الصفحة ولوحة الفرق، وانتقال شريط دورة الحياة، ومؤشر الحفظ في الحوار | (أ) · (ب) · (ج) · (د) · (هـ) · (و) · (ز) في التحميل والتحوّلات · (ح) | حقل «الدليل المطلوب» في §9.7: جرد كل حركة من المذكورة مع بديلها الساكن | لا استثناء: لا مؤشر تقدّم بقيمة متغيّرة معلَناً هنا |
| `R3-A11Y-07` (§9.8) | `page_workflow_detail`: جدول الحالات والانتقالات والمكلَّفين. وانطباقه على `drawer_version_diff` و`drawer_workflow_detail_audit_chain` و`dialog_workflow_detail_version_conflict` وتبويب «مصفوفة الاعتماد» يتبع بنية محتواها (`DD-WF-DIFF-VIEW` · `DD-WF-AUDIT-VIEW` · `DD-WF-CONFLICT-VIEW` · `DD-WF-APPROVAL-MATRIX`). ولا ينطبق على حوارات الاعتماد والتفعيل والرجوع: لا جدول بيانات معلَناً فيها | (أ) · (ب) · (ج) · (د) · (ز) إن وُجدت صفحات · (ح) لـ`loading` و`error` · (ي) · (ك) · (ل) · (ن) · (س) · (م) لما يُشتق في «الفروق». و(هـ) و(و) و(ط) بلا محل: لا تصفية ولا تحديد ولا ضابط صف | حقل «الدليل المطلوب» في §9.8: خريطة خلية ⇄ رأس للأعمدة الثلاثة، وقراءة صف كامل، وسلوك العرض الضيّق | استثناء (ب) المنصوص للجداول ذات الرأس الواحد: رأسه واحد ولا رأس صف معلَناً له، فيكفيه الاقتران الضمني. والنطاق: جدول `page_workflow_detail` وحده. ولا استثناء غيره |

الأقسام §9.2–§9.8 من `ui/UI_DESIGN_SYSTEM.md`، والحروف حروف بنود كل قاعدة فيه. ونصها هناك وحده.

**بنود لازمة:**
- **ترتيب التركيز:** التسلسل الفعلي لكلٍّ من `page_workflow_detail` و`drawer_version_diff` و`drawer_workflow_detail_audit_chain` و`dialog_workflow_approval` و`dialog_workflow_activation` و`dialog_workflow_rollback` و`dialog_workflow_detail_version_conflict` مقابل ترتيبه في §3-د.
- **احتجاز التركيز وعودته:** `drawer_version_diff` و`drawer_workflow_detail_audit_chain` إلى الضابط المطلِق. و`dialog_workflow_approval` و`dialog_workflow_activation` و`dialog_workflow_rollback` و`dialog_workflow_detail_version_conflict` إلى `active_tab`، ومنه حالة يتغيّر فيها زر الفعل بعد نجاحه.
- **حالة سلبية:** حقل التأكيد `typed` في `dialog_workflow_approval` بلا اسم متاح صالح: يُمنع نشره (§9.4 (ط)).
- **آلية التخطّي وعنوان رئيس واحد:** `page_workflow_detail`.

**أبعاد الفحص:** `ar` بـRTL و`en` بـLTR، للأسطح السبعة. والعرض العريض والضيّق، ومنه تحوّل جدول الحالات والانتقالات والمكلَّفين إلى بطاقات، وبقاء شريط دورة الحياة معلَناً نصاً.
**الوضعان الفاتح والداكن:** التزام لقطتَي RTL ‏Light/Dark قائم بنصه. والوضع الداكن يُفحص حيث يُفعَّل: تأجيله في `OD-UX-3`، والتعارض مسجَّل في `OD-R3-CODIFY-1` §(د) الفجوة 6. ولا يُفترض هنا تفعيل ولا نجاح.
**المسار المولَّد وعقد الحقل:** محتوى «الفروق» في `drawer_version_diff` مردود إلى تعريف الـ workflow (§3-و). فيفشل `R3-A11Y-03` و`R3-A11Y-07` (م) مغلقاً على هذا الجزء حتى وجود عقد الحقل: `DD-WF-FIELDS`.
**حدّ الإنفاذ:** لا نوع اختبار إتاحة معرَّفاً في المنهجية (`DD-WF-A11Y-ENFORCEMENT`)، ولا بند إتاحة في قائمة بوابة الواجهة (`DD-WF-A11Y-GATE`)، ولا بُعد إتاحة في كتالوج الحالات (`DD-WF-A11Y-STATES`).

> لقطات الشاشة وحدها لا تكفي دليلاً على أيٍّ مما سبق. ولا يُبنى هنا اختبار ولا يُنفَّذ، ولا يُعلَن معيار من `R3-A11Y-01`..`07` بحالة `PASS`.

**Related:** `SCREEN_CONTRACT_TEMPLATE.md` · `admin.workflows.md` (**الشاشة الشقيقة**) · `../NAMING_AND_CONTRACTS_STANDARD.md` · `../enums/ENUMS_DICTIONARY.md` · `../identity/RECORD_IDENTITY.md` · `../../ui/UI_SCREEN_GOVERNANCE_STANDARD.md` · `../../ui/UI_SCREEN_INVENTORY.md` · `../../ui/UI_SCREEN_BEHAVIOR_CARDS.md` (**بطاقة 25** · بطاقة 13) · `../../ui/UI_COMPONENT_STATES.md` · `../../ui/UI_FIELD_NAMING.md` · `../../ui/UI_INTERACTION_MODEL.md` · `../../ui/UI_VISIBILITY_RULES.md` · `../../ui/UI_ACTION_BUTTON_MODEL.md` · `../../ui/UI_ADMIN_CONSOLE_MODEL.md` §4-D · `../../ui/UI_DESIGN_SYSTEM.md` §9 · `../../decisions/adr/ADR-0037-scoped-administration-model.md` · `../../decisions/adr/ADR-0039-ui-rendering-and-authoring.md` · `../../decisions/adr/ADR-0040-ui-rendering-enforcement-and-evidence.md` · **`../../decisions/open-decisions.md` → `OD-R3-WF-ALLOC-1` · `OD-R3-CONTRACTS-3`** · `../../phases/designs/phase-3-workflows-approvals-actions.md` (`FR-3.1` · `FR-3.2` · `FR-3.10` · `OD-P3-1` · `OD-P3-2` · `OD-P3-3`) · `admin.actions.md` · `admin.record_types.md` · `run.list.md`
