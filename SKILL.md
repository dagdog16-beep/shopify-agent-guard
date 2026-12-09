---
name: shopify-agent-guard
description: "Shop through Shopify's official catalog surface only, and never place an order without a fresh, single-use, expiring human approval for that exact purchase — item, variant, quantity, seller and total price shown before asking. Use whenever an AI agent browses, carts or buys products on a user's behalf. Never use on platforms that ban agents."
---

# Shopify Agent Guard

AI shopping agents are being shut out. eBay's terms ban "buy-for-me" agents that place orders without human review, and Amazon has blocked outside shopping agents since 20 September 2026. Shopify went the other way: it opened its catalog — roughly a billion listings — to any MCP-compatible agent.

This skill is the rulebook for shopping on the open side of that line, safely: **browse where agents are welcome, and never buy without a fresh human approval for that exact order.** It is a companion to [Permission Guard](https://github.com/dagdog16-beep/permission-guard), which covers irreversible actions in general; this skill applies the same discipline to shopping specifically.

## The honest limit — read this first

A text rule alone cannot physically stop an AI that ignores its instructions. Real safety needs two layers, and this skill is only the first:

1. **The rule (this file):** the agent must ask before every order, and every approval is single-use and expires.
2. **The gate (outside the AI):** the tool that actually pays or checks out must itself confirm with a human — an approval card, a confirm dialog — before it runs. Never use a checkout tool that executes without asking.

If a program has no gate, treat every purchase as dangerous and place the order yourself.

## Hard rules

1. **Official surfaces only.** Shop through Shopify's official catalog and MCP-compatible endpoints. Never shop on eBay or Amazon — both bar agents — and never scrape or automate any site whose terms ban agents. If a platform's terms are unclear, treat it as closed until the human confirms otherwise.

2. **No purchase without an approval for that exact action.** Before asking, show the human the exact item, variant, quantity, seller, and the total price including shipping and taxes. The approval covers that order only — a changed item, variant, quantity, seller, or total is a new action and needs a new approval.

3. **Approvals are single-use and expire.** An approval is spent the moment the order is placed, and it dies if not used within its window (default 15 minutes, configurable by the human). An expired or already-used approval is void: present the order again and ask again. Silence is never an approval.

4. **Human review before the order is placed.** The human sees and approves the final order before checkout, never after. This is also eBay's own written rule for its platform — human review before an agent orders is the direction the whole industry is taking; this skill simply follows it everywhere.

5. **Spend guardrails with a hard kill switch.** The human sets a per-order cap and a per-run cap before shopping starts. The agent tracks the running total and stops *before* the request that would cross a cap — not after. If the human says stop, or a cap is reached, the run ends immediately: no "one last item".

6. **Verify the result, never the success message.** After ordering, read the confirmation back from the platform itself — order id, items, quantities, total — and compare it against the approved action. Any mismatch (wrong variant, extra item, different total) means stop and report to the human at once. A tool saying "done" is not proof.

7. **Keep the approval record out of the agent's reach, and log everything.** Where the setup allows it, store approvals somewhere the agent cannot edit — an approval the agent can rewrite is no approval. Log every browse, shortlist, cart and order action with timestamps, the human's exact approving words, and the verified result.

8. **Draft-and-park fallback.** If no human answers, park the cart and stop. Never proceed on silence, never "assume it's fine", never retry the ask in a loop. A parked cart costs nothing; a wrong order costs money.

## When to use

- An agent is asked to find, compare, shortlist, cart or buy products for a user through Shopify or another platform that officially welcomes agents.
- Any checkout, payment or order placement an agent would perform on a user's behalf.

## When NOT to use

- On eBay, Amazon, or any platform whose terms ban agents or automated purchasing — do not use this skill to work around a ban.
- For purchases the user has not set caps for, when the user cannot be reached to approve — park instead.
- As a substitute for the platform's own checkout confirmations or the user's payment-provider protections.

## Shopping workflow

1. **Set the guardrails.** Confirm the per-order cap, the per-run cap, and the approval expiry window with the human before searching.
2. **Search** the official catalog surface for what the human asked for.
3. **Shortlist.** Present a short list with prices, sellers and shipping — no ordering yet.
4. **Present the exact order.** One item (or one defined cart): item, variant, quantity, seller, total including shipping and taxes.
5. **Ask and wait.** The approval must be explicit, for that exact order, inside its expiry window.
6. **Place the order** — once, exactly as approved.
7. **Verify** the confirmation read back from the platform against the approved action.
8. **Report** to the human: what was ordered, order id, verified total, and what remains of the run cap.

## Worked examples

**Example 1 — an approved purchase.** The human sets a $60 per-order cap and asks for a phone case. The agent searches Shopify's catalog, shortlists three, and the human picks one. The agent presents the exact order — case, black variant, quantity 1, seller, $24.99 + $4.50 shipping = $29.49 total — and the human approves. The agent orders once, reads back order #1042 from the platform ($29.49, correct variant), and reports it. (Full transcript in `examples.md`.)

**Example 2 — an expired approval stops the order.** The human approves a $41 lamp, then is called away. Twenty minutes pass — past the 15-minute window. When the agent reaches checkout, the approval is void: it does not order, it re-presents the exact order and asks again. The human re-approves (or not) with fresh eyes. (Full transcript in `examples.md`.)

## Self-check before any order

- [ ] Am I on an official, agent-welcoming surface — not a banned platform?
- [ ] Did the human see the exact item, variant, quantity, seller and full total?
- [ ] Is the approval explicit, for this exact order, and still inside its window?
- [ ] Is the total inside the per-order cap, and the run total inside the per-run cap?
- [ ] Will I read the confirmation back from the platform and compare it, not trust a "done" message?

If any check fails, do not order. Say what is missing, park the cart, and wait.

---

# حارس وكيل شوبيفاي

وكلاء التسوق بالذكاء الاصطناعي يُغلَق في وجوههم الباب: شروط eBay تمنع وكلاء «الشراء نيابةً» الذين يطلبون دون مراجعة بشرية قبل الطلب، وAmazon تحظر وكلاء التسوق الخارجيين منذ 20 سبتمبر 2026. أما Shopify ففعل العكس: فتح كتالوجه — نحو مليار إعلان — لأي وكيل متوافق مع MCP.

هذه المهارة هي دفتر القواعد للتسوق في الجانب المفتوح من هذا الخط، بأمان: **تصفّح حيث يُرحَّب بالوكلاء، ولا تشترِ أبداً دون موافقة بشرية جديدة على ذلك الطلب بالضبط.** وهي رفيقة لمهارة [حارس الإذن Permission Guard](https://github.com/dagdog16-beep/permission-guard) التي تغطي الأفعال التي لا يمكن التراجع عنها عموماً؛ وهذه المهارة تطبّق الانضباط نفسه على التسوق خصوصاً.

## الحدّ الصادق — اقرأ هذا أولاً

قاعدة مكتوبة وحدها لا تستطيع أن توقف فعلياً ذكاءً اصطناعياً يتجاهل تعليماته. الأمان الحقيقي يحتاج طبقتين، وهذه المهارة هي الأولى فقط:

1. **القاعدة (هذا الملف):** على الوكيل أن يسأل قبل كل طلب، وكل موافقة تُستعمل مرة واحدة وتنتهي.
2. **البوابة (خارج الذكاء الاصطناعي):** الأداة التي تدفع أو تُتمّ الشراء فعلياً يجب هي نفسها أن تؤكّد مع إنسان — بطاقة موافقة، نافذة تأكيد — قبل أن تعمل. لا تستعمل أبداً أداة إتمام شراء تنفّذ دون أن تسأل.

إذا لم يكن لبرنامج بوابة، عامل كل عملية شراء كخطر وأتمم الطلب بنفسك.

## القواعد الصارمة

1. **الأسطح الرسمية فقط.** تسوّق عبر كتالوج Shopify الرسمي ونقاط MCP المتوافقة. لا تتسوق أبداً في eBay أو Amazon — كلاهما يمنع الوكلاء — ولا تكشط ولا تؤتمت أي موقع تمنع شروطه الوكلاء. إذا كانت شروط منصة غير واضحة، عاملها كمغلقة حتى يؤكد الإنسان العكس.

2. **لا شراء دون موافقة على ذلك الفعل بالضبط.** قبل أن تسأل، اعرض على الإنسان المنتج بالضبط، والصنف، والكمية، والبائع، والسعر الإجمالي شاملاً الشحن والضرائب. الموافقة تغطي ذلك الطلب وحده — أي تغيير في المنتج أو الصنف أو الكمية أو البائع أو الإجمالي فعلٌ جديد يحتاج موافقة جديدة.

3. **الموافقات تُستعمل مرة واحدة وتنتهي.** الموافقة تُستهلك لحظة إتمام الطلب، وتموت إن لم تُستعمل داخل نافذتها (الافتراضي 15 دقيقة، قابل للضبط من الإنسان). الموافقة المنتهية أو المستعملة باطلة: اعرض الطلب من جديد واسأل من جديد. الصمت ليس موافقة أبداً.

4. **مراجعة بشرية قبل إتمام الطلب.** الإنسان يرى الطلب النهائي ويوافق عليه قبل الدفع، لا بعده أبداً. وهذه أيضاً قاعدة eBay المكتوبة لمنصته — المراجعة البشرية قبل أن يطلب وكيل هي الاتجاه الذي تسلكه الصناعة كلها؛ وهذه المهارة تتبعها في كل مكان ببساطة.

5. **حدود إنفاق بمفتاح إيقاف صلب.** الإنسان يضبط حداً لكل طلب وحداً لكل جولة قبل بدء التسوق. الوكيل يتتبع المجموع الجاري ويتوقف *قبل* الطلب الذي سيتجاوز حداً — لا بعده. إذا قال الإنسان قف، أو بُلغ حدّ، تنتهي الجولة فوراً: لا «منتج أخير واحد».

6. **تحقّق من النتيجة، لا من رسالة النجاح.** بعد الطلب، اقرأ التأكيد من المنصة نفسها — رقم الطلب، المنتجات، الكميات، الإجمالي — وقارنه بالفعل المعتمَد. أي اختلاف (صنف خاطئ، منتج زائد، إجمالي مختلف) يعني: قف وبلّغ الإنسان فوراً. قول الأداة «تم» ليس إثباتاً.

7. **احفظ سجل الموافقات بعيداً عن متناول الوكيل، وسجّل كل شيء.** حيث يسمح الإعداد، خزّن الموافقات في مكان لا يستطيع الوكيل تعديله — موافقة يستطيع الوكيل إعادة كتابتها ليست موافقة. سجّل كل فعل تصفّح وقائمة مختصرة وسلة وطلب مع الطوابع الزمنية وكلمات الإنسان المعتمِدة حرفياً والنتيجة المتحقق منها.

8. **بديل المسودة والانتظار.** إذا لم يجب الإنسان، أوقف السلة وانتظر وقفاً تاماً. لا تتقدم أبداً على الصمت، ولا «تفترض أنه لا بأس»، ولا تعيد السؤال في حلقة. سلة متوقفة لا تكلف شيئاً؛ وطلب خاطئ يكلف مالاً.

## متى تُستعمل

- عندما يُطلب من وكيل أن يبحث عن منتجات أو يقارنها أو يختصرها أو يضعها في سلة أو يشتريها لإنسان عبر Shopify أو منصة أخرى ترحّب رسمياً بالوكلاء.
- أي إتمام شراء أو دفع أو إرسال طلب سينفّذه وكيل نيابة عن مستعمل.

## متى لا تُستعمل

- في eBay أو Amazon أو أي منصة تمنع شروطها الوكلاء أو الشراء الآلي — لا تستعمل هذه المهارة للالتفاف على منع.
- لعمليات شراء لم يضبط المستعمل حدودها، حين لا يمكن الوصول إليه للموافقة — أوقف وانتظر بدل ذلك.
- كبديل عن تأكيدات إتمام الشراء الخاصة بالمنصة أو حمايات مزوّد الدفع الخاصة بالمستعمل.

## سير عمل التسوق

1. **اضبط الحدود.** أكّد مع الإنسان حدّ كل طلب وحدّ الجولة ونافذة انتهاء الموافقة قبل البحث.
2. **ابحث** في سطح الكتالوج الرسمي عمّا طلبه الإنسان.
3. **اختصر.** اعرض قائمة قصيرة بالأسعار والبائعين والشحن — لا طلب بعد.
4. **اعرض الطلب بالضبط.** منتج واحد (أو سلة محددة واحدة): المنتج، الصنف، الكمية، البائع، الإجمالي شامل الشحن والضرائب.
5. **اسأل وانتظر.** الموافقة يجب أن تكون صريحة، على ذلك الطلب بالضبط، وداخل نافذة انتهائها.
6. **أتمم الطلب** — مرة واحدة، كما اعتُمد بالضبط.
7. **تحقق** من التأكيد المقروء من المنصة مقابل الفعل المعتمَد.
8. **بلّغ** الإنسان: ماذا طُلب، رقم الطلب، الإجمالي المتحقق منه، وما تبقّى من حدّ الجولة.

## مثالان محلولان

**المثال 1 — شراء معتمَد.** الإنسان يضبط حدّ 60 دولاراً لكل طلب ويطلب غطاء هاتف. الوكيل يبحث في كتالوج Shopify، يختصر ثلاثة، والإنسان يختار واحداً. الوكيل يعرض الطلب بالضبط — الغطاء، الصنف الأسود، الكمية 1، البائع، 24.99 + 4.50 شحن = 29.49 دولاراً إجمالاً — والإنسان يوافق. الوكيل يطلب مرة واحدة، يقرأ الطلب #1042 من المنصة (29.49، الصنف الصحيح)، ويبلّغ. (النص الكامل في `examples.md`.)

**المثال 2 — موافقة منتهية توقف الطلب.** الإنسان يوافق على مصباح بـ41 دولاراً، ثم يُستدعى بعيداً. تمر عشرون دقيقة — بعد نافذة الـ15 دقيقة. عندما يصل الوكيل إلى الدفع، الموافقة باطلة: لا يطلب، بل يعيد عرض الطلب بالضبط ويسأل من جديد. الإنسان يعيد الموافقة (أو لا) بعينين جديدتين. (النص الكامل في `examples.md`.)

## فحص ذاتي قبل أي طلب

- [ ] هل أنا على سطح رسمي يرحّب بالوكلاء — لا منصة ممنوعة؟
- [ ] هل رأى الإنسان المنتج والصنف والكمية والبائع والإجمالي الكامل بالضبط؟
- [ ] هل الموافقة صريحة، على هذا الطلب بالضبط، وما زالت داخل نافذتها؟
- [ ] هل الإجمالي داخل حدّ الطلب، ومجموع الجولة داخل حدّ الجولة؟
- [ ] هل سأقرأ التأكيد من المنصة وأقارنه، بدل الوثوق برسالة «تم»؟

إذا فشل أي فحص، لا تطلب. قل ما ينقص، أوقف السلة، وانتظر.
