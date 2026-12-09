# Shopify Agent Guard — حارس وكيل شوبيفاي

**A free agent skill for shopping through Shopify's official catalog — and never placing an order without a fresh, single-use, expiring human approval for that exact purchase.**

AI shopping agents are being shut out of the big marketplaces. Shopify opened its doors instead. Shopify Agent Guard is one small `SKILL.md` — eight hard rules, a shopping workflow and a self-check — that any AI agent can adopt so it shops only where agents are welcome, and never spends a user's money on silence, on a stale approval, or on a success message it didn't verify.

## Why this exists

- **eBay bans agent purchasing without human review.** Its terms prohibit "buy-for-me" agents and any end-to-end flow that places orders without human review before the order — and its agent policy states checkouts are for human users.
- **Amazon blocks outside shopping agents.** It enforced its Conditions of Use against external agents on 20 September 2026, and the block stands.
- **Shopify opened its catalog.** Roughly a billion listings are available to any MCP-compatible agent through Shopify's official catalog surface, with agent-initiated purchase supported.

The direction is clear: agents will shop where they are officially welcome, and the platforms themselves are starting to demand human review before an agent orders. This skill builds on the open surface — and applies the human-review rule everywhere, not only where a platform forces it.

## The 8 hard rules

1. **Official surfaces only** — Shopify's catalog / MCP endpoints. Never eBay or Amazon, never scrape a site whose terms ban agents.
2. **No purchase without an approval for that exact action** — item, variant, quantity, seller and total price (shipping and taxes included) shown to the human before asking.
3. **Approvals are single-use and expire** — default window 15 minutes, configurable. Expired or used means void: ask again.
4. **Human review before the order is placed** — never after.
5. **Spend guardrails with a hard kill switch** — per-order and per-run caps set by the human; the agent stops *before* the request that would cross a cap.
6. **Verify the final result, never the success message** — read the order confirmation back from the platform and compare it against the approved action; any mismatch stops everything.
7. **Approval records outside the agent's write access, and log everything** — every browse, cart and order action, timestamped, with the human's exact approving words.
8. **Draft-and-park fallback** — no answer means park the cart and stop. Never proceed on silence.

## The honest limit

A text rule alone cannot physically stop an AI that ignores its instructions. Real safety needs two layers: this rule, plus an external gate — the checkout tool itself must confirm with a human before it runs. If a program has no gate, treat every purchase as dangerous and place the order yourself. This is the same two-layer honesty as [Permission Guard](https://github.com/dagdog16-beep/permission-guard).

## Install

```sh
npx skills add dagdog16-beep/shopify-agent-guard
```

*(The repository name activates on publish; until then, copy `SKILL.md` into your agent's skills folder.)*

## Relation to Permission Guard

[Permission Guard](https://github.com/dagdog16-beep/permission-guard) is the general rule: no AI executes any irreversible action — sending, publishing, paying, deleting — without explicit permission for that exact action. Shopify Agent Guard is its shopping specialist: the same discipline, applied to catalogs, carts, caps and order verification. Use Permission Guard everywhere; add this skill wherever an agent can spend money in a store.

## License

Free and open source under the **MIT License** — free forever. By Dagdog Tools.

---

# حارس وكيل شوبيفاي

**مهارة وكيل مجانية للتسوق عبر كتالوج Shopify الرسمي — دون إتمام أي طلب أبداً دون موافقة بشرية جديدة، تُستعمل مرة واحدة وتنتهي، على ذلك الشراء بالضبط.**

وكلاء التسوق بالذكاء الاصطناعي يُغلَق في وجوههم باب الأسواق الكبيرة. أما Shopify ففتح بابه بدل ذلك. حارس وكيل شوبيفاي هو ملف `SKILL.md` صغير واحد — ثماني قواعد صارمة وسير عمل تسوق وفحص ذاتي — يستطيع أي وكيل ذكاء اصطناعي اعتماده ليتسوق فقط حيث يُرحَّب بالوكلاء، ولا ينفق مال مستعمل أبداً على صمت، ولا على موافقة قديمة، ولا على رسالة نجاح لم يتحقق منها.

## لماذا وُجدت هذه المهارة

- **eBay يمنع شراء الوكلاء دون مراجعة بشرية.** شروطه تحظر وكلاء «الشراء نيابةً» وأي تدفق متكامل يرسل طلبات دون مراجعة بشرية قبل الطلب — وسياسة الوكلاء عنده تنص أن إتمام الشراء للمستعملين البشر.
- **Amazon يحظر وكلاء التسوق الخارجيين.** طبّق شروط استعماله ضد الوكلاء الخارجيين في 20 سبتمبر 2026، والحظر قائم.
- **Shopify فتح كتالوجه.** نحو مليار إعلان متاح لأي وكيل متوافق مع MCP عبر سطح كتالوج Shopify الرسمي، مع دعم الشراء بمبادرة الوكيل.

الاتجاه واضح: الوكلاء سيتسوقون حيث يُرحَّب بهم رسمياً، والمنصات نفسها بدأت تطلب مراجعة بشرية قبل أن يطلب وكيل. هذه المهارة تبني على السطح المفتوح — وتطبّق قاعدة المراجعة البشرية في كل مكان، لا فقط حيث تفرضها منصة.

## القواعد الصارمة الثماني

1. **الأسطح الرسمية فقط** — كتالوج Shopify / نقاط MCP. لا eBay ولا Amazon أبداً، ولا كشط لموقع تمنع شروطه الوكلاء.
2. **لا شراء دون موافقة على ذلك الفعل بالضبط** — المنتج والصنف والكمية والبائع والسعر الإجمالي (شامل الشحن والضرائب) تُعرض على الإنسان قبل السؤال.
3. **الموافقات تُستعمل مرة واحدة وتنتهي** — النافذة الافتراضية 15 دقيقة، قابلة للضبط. المنتهية أو المستعملة باطلة: اسأل من جديد.
4. **مراجعة بشرية قبل إتمام الطلب** — لا بعده أبداً.
5. **حدود إنفاق بمفتاح إيقاف صلب** — حدّ لكل طلب وحدّ لكل جولة يضبطهما الإنسان؛ الوكيل يتوقف *قبل* الطلب الذي سيتجاوز حداً.
6. **تحقّق من النتيجة النهائية، لا من رسالة النجاح** — اقرأ تأكيد الطلب من المنصة وقارنه بالفعل المعتمَد؛ أي اختلاف يوقف كل شيء.
7. **سجلات الموافقات خارج متناول الوكيل الكتابي، وتسجيل كل شيء** — كل فعل تصفح وسلة وطلب، مع الطابع الزمني وكلمات الإنسان المعتمِدة حرفياً.
8. **بديل المسودة والانتظار** — غياب الجواب يعني إيقاف السلة والوقف التام. لا تتقدم أبداً على الصمت.

## الحدّ الصادق

قاعدة مكتوبة وحدها لا تستطيع أن توقف فعلياً ذكاءً اصطناعياً يتجاهل تعليماته. الأمان الحقيقي يحتاج طبقتين: هذه القاعدة، زائد بوابة خارجية — أداة إتمام الشراء نفسها يجب أن تؤكّد مع إنسان قبل أن تعمل. إذا لم يكن لبرنامج بوابة، عامل كل عملية شراء كخطر وأتمم الطلب بنفسك. هذه هي الصدق ذو الطبقتين نفسه كما في [حارس الإذن Permission Guard](https://github.com/dagdog16-beep/permission-guard).

## التثبيت

```sh
npx skills add dagdog16-beep/shopify-agent-guard
```

*(اسم المستودع يُفعَّل عند النشر؛ حتى ذلك الحين، انسخ `SKILL.md` إلى مجلد مهارات وكيلك.)*

## العلاقة بحارس الإذن

[حارس الإذن Permission Guard](https://github.com/dagdog16-beep/permission-guard) هو القاعدة العامة: لا ذكاء اصطناعي ينفّذ أي فعل لا يمكن التراجع عنه — إرسالاً أو نشراً أو دفعاً أو حذفاً — دون إذن صريح على ذلك الفعل بالضبط. حارس وكيل شوبيفاي هو مختصّه في التسوق: الانضباط نفسه مطبَّقاً على الكتالوجات والسلال والحدود والتحقق من الطلبات. استعمل حارس الإذن في كل مكان؛ وأضف هذه المهارة حيثما يستطيع وكيل إنفاق مال في متجر.

## الرخصة

مجانية ومفتوحة المصدر تحت **رخصة MIT** — مجانية للأبد. من Dagdog Tools.
