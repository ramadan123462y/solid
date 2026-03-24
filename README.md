# solid
تم التعديل والإضافة بناءً على النص الأصلي، مع الحفاظ على الصياغة المطلوبة بدون تنسيق Markdown:

---

📜 نص المبدأ (OCP)

"Software entities (classes, modules, functions) should be open for extension, but closed for modification."

✅ لو التغيير "متوقع ومتكرر"
زي:
- payment methods
- notifications
- rules
- discounts
- reports

👉 هنا:
خلي التغيير = إضافة (extension)
✔️ OCP يشتغل

❌ لو التغيير "جذري"
زي:
- اللوجيك نفسه اتغير
- algorithm اتغير
- الـ business rule الأساسية اختلفت
- الـ database schema تغير

👉 هنا:
لازم تعديل (modification)
❌ OCP مش هيساعدك

🎯 الخلاصة:
OCP يحميك من التعديل المستمر على القديم → addition مش modification

---

🔧 خطوات تطبيق OCP:

1️⃣ حدد الجزء اللي بيتغير عادة
اسأل نفسك:
"إيه اللي غالبًا هيتغير في المستقبل؟"

مثال:
- طرق دفع (Visa, Paypal, Stripe, Crypto)
- أنواع إشعارات (Email, SMS, Push, WhatsApp)
- قواعد خصم مختلفة (percentage, fixed amount, buy-one-get-one)
- طرق تصدير البيانات (PDF, Excel, CSV)

المبدأ بيتركز على المتغير، مش الثابت.

2️⃣ اعزل التغيير في class أو module مستقل
بدل ما تعدل كود موجود، حط كل نوع أو feature في class جديد.
مثال:
interface PaymentMethod {
    public function pay($amount);
    public function validate();
}

class VisaPayment implements PaymentMethod {
    public function pay($amount) { ... }
    public function validate() { ... }
}

class PaypalPayment implements PaymentMethod {
    public function pay($amount) { ... }
    public function validate() { ... }
}

class StripePayment implements PaymentMethod {
    public function pay($amount) { ... }
    public function validate() { ... }
}

3️⃣ اعتمد على abstraction
خلي الكود القديم يعتمد على interface أو abstract class، مش على class محدد.
مثال:
class PaymentProcessor {
    public function process(PaymentMethod $method, $amount) {
        if ($method->validate()) {
            $method->pay($amount);
        }
    }
}

لو عايز تضيف StripePayment → class جديد فقط، الكود القديم (PaymentProcessor) مش محتاج أي تعديل.

---

💡 نصيحة إضافية:
- استخدم Factory Pattern مع OCP عشان تدير إنشاء الـ objects بمرونة
- لو لقيت نفسك بتعدل في نفس class كتير، دي علامة إنك محتاج تعزل التغييرات
- OCP مرتبط بـ Single Responsibility Principle (SRP) - لو كل class عنده مسؤولية واحدة، هيكون سهل تمدده بدون ما تعدل حاجة

---

ياريت يكون التعديل واضح، لو حاجة تانية عايز تغيرها أو تضيفها قولي 👌
