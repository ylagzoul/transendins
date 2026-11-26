# Frontend Learning Notes — Touchline / FanZone

> مراجعة ما تعلمناه أثناء بناء صفحة **User Profile** باستخدام HTML / JSX وCSS وTailwind CSS وNext.js.
>
> Review of what we learned while building the **User Profile** page with HTML / JSX, CSS, Tailwind CSS, and Next.js.

## 1. HTML, JSX, React, and Next.js

| Concept / Code | الشرح بالعربية | Explanation in English |
|---|---|---|
| `export` | يجعل الدالة أو القيمة متاحة للاستيراد من ملفات أخرى. | Makes a function or value available to import from other files. |
| `default` | يحدد التصدير الرئيسي للملف. | Marks the main export of the file. |
| `function ProfilePage()` | ينشئ دالة اسمها `ProfilePage`، وهي مكوّن React. | Creates a function named `ProfilePage`, which is a React component. |
| `()` | أقواس تحتوي على معاملات الدالة، وهي فارغة هنا. | Parentheses hold function parameters; they are empty here. |
| `{ }` | تحدد بداية ونهاية جسم الدالة أو كتلة التعليمات. | Curly braces mark a function or code block. |
| `return` | يعيد نتيجة من الدالة؛ في React غالبًا يعيد JSX. | Returns a result from a function; in React it often returns JSX. |
| `return ( ... );` | يسمح بكتابة JSX على عدة أسطر؛ الفاصلة المنقوطة تنهي التعليمة. | Lets us write JSX across multiple lines; the semicolon ends the statement. |
| `JSX` | طريقة لكتابة عناصر تشبه HTML داخل JavaScript أو TypeScript. | Syntax for writing HTML-like elements inside JavaScript or TypeScript. |
| `<main> ... </main>` | يحدد المحتوى الرئيسي للصفحة. | Defines the main content of the page. |
| `<div> ... </div>` | حاوية عامة لتجميع العناصر. | A general container for grouping elements. |
| `<h1> ... </h1>` | عنوان رئيسي من المستوى الأول. | A level-one heading. |
| `<p> ... </p>` | فقرة نصية. | A text paragraph. |
| `<button type="button">` | زر عادي لا يرسل نموذجًا تلقائيًا. | A normal button that does not automatically submit a form. |
| `className="..."` | نضيف به أصناف CSS في JSX بدل خاصية `class` في HTML. | Adds CSS classes in JSX instead of HTML's `class` attribute. |
| `<tag />` | صيغة إغلاق ذاتي لعنصر JSX لا يحتوي على عناصر بداخله. | Self-closing JSX syntax for an element with no children. |
| `{/* comment */}` | تعليق داخل JSX لا يظهر للمستخدم. | A JSX comment that is not shown on the page. |
| `import Image from "next/image";` | يستورد مكوّن الصور الخاص بـ Next.js. | Imports the Next.js Image component. |
| `<Image ... />` | يعرض صورة باستخدام مكوّن Next.js. | Displays an image using the Next.js component. |
| `src="/images/cover.png"` | مسار الصورة، ويقابل ملفًا داخل مجلد `public/images`. | Image path, matching a file inside `public/images`. |
| `alt="Profile cover"` | وصف نصي للصورة يفيد في الوصول وعند فشل تحميلها. | Text description for accessibility and when the image fails to load. |
| `fill` on `<Image>` | يجعل الصورة تملأ حاويتها ذات الموضع المحدد، دون ضمان منع القص أو التمدد؛ نستخدم `object-cover` للتحكم في ذلك. | Makes the image fill its positioned parent; `object-cover` controls how it fits without distortion. |
| `page.tsx` | ملف صفحة في Next.js App Router؛ يجب أن يصدّر مكوّنًا افتراضيًا. | A page file in Next.js App Router; it must default-export a component. |
| `src/app/(main)/profile/page.tsx` | مسار ملف صفحة Profile؛ مجلد `(main)` مجموعة تنظيم ولا يظهر في الرابط. | Profile page file; `(main)` is a route group and does not appear in the URL. |
| `/profile` | رابط صفحة البروفايل في المتصفح. | The profile page URL path. |

## 2. Size, colors, spacing, and borders — CSS ↔ Tailwind

| Tailwind | Normal CSS | الشرح بالعربية | Explanation in English |
|---|---|---|---|
| `min-h-screen` | `min-height: 100vh;` | أقل ارتفاع يساوي ارتفاع نافذة العرض، ويمكن أن يزيد حسب المحتوى. | Minimum height equals the viewport height; it can grow with content. |
| `h-[220px]` | `height: 220px;` | ارتفاع ثابت قدره 220 بكسل. | Fixed height of 220 pixels. |
| `h-20` | `height: 80px;` | ارتفاع 80 بكسل. | Height of 80 pixels. |
| `h-12` | `height: 48px;` | ارتفاع 48 بكسل. | Height of 48 pixels. |
| `h-24` | `height: 96px;` | ارتفاع 96 بكسل. | Height of 96 pixels. |
| `w-full` | `width: 100%;` | عرض يساوي 100% من عرض المساحة المتاحة في الحاوية. | Width is 100% of the available parent width. |
| `w-24` | `width: 96px;` | عرض 96 بكسل. | Width of 96 pixels. |
| `w-12` | `width: 48px;` | عرض 48 بكسل. | Width of 48 pixels. |
| `bg-white` | `background-color: white;` | خلفية بيضاء. | White background. |
| `bg-[#0055FF]` | `background-color: #0055FF;` | خلفية زرقاء باللون المحدد. | Blue background using the exact color. |
| `bg-[#F3F4F6]` | `background-color: #F3F4F6;` | خلفية رمادية فاتحة. | Light-gray background. |
| `bg-[#ebebeb]` | `background-color: #ebebeb;` | خلفية رمادية مستخدمة في كودك الحالي. | Gray background used in your current code. |
| `text-white` | `color: white;` | يجعل لون النص أبيض. | Makes text white. |
| `text-[#6B7280]` | `color: #6B7280;` | يجعل لون النص رماديًا. | Makes text gray. |
| `text-2xl` | `font-size: 24px;` | يحدد حجم الخط بـ 24 بكسل. | Sets the font size to 24 pixels. |
| `text-xl` | `font-size: 20px;` | يحدد حجم الخط بـ 20 بكسل. | Sets the font size to 20 pixels. |
| `font-normal` | `font-weight: 400;` | خط عادي. | Normal font weight. |
| `font-medium` | `font-weight: 500;` | خط متوسط السماكة. | Medium font weight. |
| `font-semibold` | `font-weight: 600;` | خط شبه عريض. | Semibold font weight. |
| `font-bold` | `font-weight: 700;` | خط عريض. | Bold font weight. |
| `p-4` | `padding: 16px;` | مساحة داخلية 16 بكسل من كل الجهات. | 16px of inner space on every side. |
| `p-6` | `padding: 24px;` | مساحة داخلية 24 بكسل من كل الجهات. | 24px of inner space on every side. |
| `px-4` | `padding-left: 16px; padding-right: 16px;` | مساحة داخلية 16 بكسل يمينًا ويسارًا. | 16px of inner space on left and right. |
| `px-6` | `padding-left: 24px; padding-right: 24px;` | مساحة داخلية 24 بكسل يمينًا ويسارًا. | 24px of inner space on left and right. |
| `py-2` | `padding-top: 8px; padding-bottom: 8px;` | مساحة داخلية 8 بكسل أعلى وأسفل. | 8px of inner space at top and bottom. |
| `py-4` | `padding-top: 16px; padding-bottom: 16px;` | مساحة داخلية 16 بكسل أعلى وأسفل. | 16px of inner space at top and bottom. |
| `pt-2` | `padding-top: 8px;` | مساحة داخلية أعلى العنصر. | Inner space at the top. |
| `pb-6` | `padding-bottom: 24px;` | مساحة داخلية أسفل العنصر. | Inner space at the bottom. |
| `mt-2` | `margin-top: 8px;` | مساحة خارجية أعلى العنصر. | Outer space above the element. |
| `mt-4` | `margin-top: 16px;` | مساحة خارجية أعلى العنصر بمقدار 16 بكسل. | 16px of outer space above the element. |
| `mb-4` | `margin-bottom: 16px;` | مساحة خارجية أسفل العنصر. | Outer space below the element. |
| `ml-auto` | `margin-left: auto;` | يستعمل المساحة المتاحة على اليسار ليدفع العنصر نحو اليمين في صف Flex. | Uses free space on the left to push an item right in a flex row. |
| `rounded-lg` | `border-radius: 8px;` | زوايا مدورة قليلًا. | Slightly rounded corners. |
| `rounded-2xl` | `border-radius: 16px;` | زوايا أكثر استدارة. | More rounded corners. |
| `rounded-t-2xl` | `border-top-left-radius: 16px; border-top-right-radius: 16px;` | تدوير الزاويتين العلويتين فقط. | Rounds only the two top corners. |
| `rounded-full` | `border-radius: 9999px;` | زوايا شديدة الاستدارة؛ يصبح العنصر الدائري متكاملًا عندما يتساوى العرض والارتفاع. | Fully rounded corners; a square element becomes circular. |
| `border-2` | `border-width: 2px;` | سمك الإطار 2 بكسل. | Border thickness of 2 pixels. |
| `border-4` | `border-width: 4px;` | سمك الإطار 4 بكسل. | Border thickness of 4 pixels. |
| `border-white` | `border-color: white;` | لون الإطار أبيض. | White border color. |
| `object-cover` | `object-fit: cover;` | تملأ الصورة المساحة دون تشويه النسب، وقد يتم قص أجزاء منها. | Fills the image box without stretching; some parts may be cropped. |

> **Spacing rule / قاعدة المسافات:** In the default Tailwind spacing scale, `1 = 4px` when `1rem = 16px`. مثال: `gap-4 = 16px`، `p-6 = 24px`، `w-24 = 96px`.
>
> **Note / ملاحظة:** `p-6` includes bottom padding already, so `pb-6` is not needed for the same value. `rounded-full` in Tailwind is a very large radius (not literally `50%`), but it has the same circular effect on a square avatar.

## 3. Positioning and images

| Tailwind / Feature | Normal CSS | الشرح بالعربية | Explanation in English |
|---|---|---|---|
| `relative` | `position: relative;` | يبقي العنصر في التدفق العادي، ويمكن أن يصبح مرجعًا لتحديد موضع العناصر المطلقة بداخله. | Keeps the element in normal flow and can serve as a reference for absolute children. |
| `absolute` | `position: absolute;` | يخرج العنصر من التدفق العادي ويتيح وضعه بالإحداثيات. | Removes the element from normal flow so it can be positioned with offsets. |
| `left-6` | `left: 24px;` | يحدد موضع الحافة اليسرى على بعد 24 بكسل من مرجع التموضع. | Positions the left edge 24px from its positioning reference. |
| `top-[172px]` | `top: 172px;` | يحدد موضع الحافة العليا على بعد 172 بكسل. | Positions the top edge 172px from its reference. |
| `top-[220px]` | `top: 220px;` | يبدأ العنصر بعد 220 بكسل من الأعلى. | Starts the element 220px from the top. |
| Parent `relative` + child `absolute` | `position: relative` + `position: absolute` | العنصر المطلق يعتمد على أقرب عنصر أب له موضع غير `static`. | Absolute child uses its nearest positioned ancestor as its reference. |
| Avatar overlap | `top: 172px` with cover `220px` and avatar `96px` | لتوسيط الصورة على الحافة السفلية: `220 - 96 / 2 = 172`. | To center the avatar over the cover bottom edge: `220 - 96 / 2 = 172`. |
| Spacer `h-12` | `height: 48px;` | فراغ تحت الغلاف؛ لأن الـ avatar المطلق لا يحجز مساحة في التدفق العادي. | Space below the cover because the absolute avatar does not reserve normal-flow space. |
| `<Image fill />` + positioned parent | Similar to `position: absolute; inset: 0;` | الصورة تتمدد لتملأ حاويتها؛ لذلك تحتاج حاوية ذات أبعاد وموضع مناسب. | Image fills the parent; the parent needs dimensions and a positioning context. |

## 4. Flexbox and responsive layout

| Tailwind | Normal CSS | الشرح بالعربية | Explanation in English |
|---|---|---|---|
| `flex` | `display: flex;` | يبدأ تخطيط Flexbox؛ العناصر تصطف أفقيًا افتراضيًا. | Starts Flexbox; children form a row by default. |
| `flex-row` | `flex-direction: row;` | يضع العناصر أفقيًا بجانب بعضها. | Places children side by side. |
| `flex-col` | `flex-direction: column;` | يضع العناصر عموديًا فوق بعضها. | Stacks children vertically. |
| `justify-center` | `justify-content: center;` | يجمع العناصر في وسط المحور الرئيسي. | Centers items along the main axis. |
| `justify-between` | `justify-content: space-between;` | يضع العناصر الأولى والأخيرة عند الطرفين ويوزع المساحة المتبقية بين العناصر. | Places first and last items at the ends and distributes extra space between items. |
| `justify-end` | `justify-content: flex-end;` | يدفع العناصر إلى نهاية المحور الرئيسي (اليمين في صف عادي باتجاه LTR). | Pushes items to the end of the main axis (right in a normal LTR row). |
| `items-center` | `align-items: center;` | يحاذي جميع الأبناء في وسط المحور العرضي؛ عموديًا في `flex-row`. | Centers all children on the cross axis; vertically in a flex row. |
| `items-start` | `align-items: flex-start;` | يحاذي جميع الأبناء عند بداية المحور العرضي؛ بالأعلى في `flex-row`. | Aligns all children at the start of the cross axis; at the top in a flex row. |
| `self-end` | `align-self: flex-end;` | يحاذي عنصرًا واحدًا عند نهاية المحور العرضي؛ يكون يمينًا في `flex-col` العادي. | Aligns one child at the cross-axis end; right in a normal flex column. |
| `gap-4` | `gap: 16px;` | يضع 16 بكسل بين الأبناء المتجاورين دون إضافة فراغ خارجي للحاوية. | Adds 16px between neighboring children without adding outside space. |
| `flex-wrap` | `flex-wrap: wrap;` | يسمح بانتقال العناصر إلى صف جديد عند عدم كفاية العرض. | Allows children to move to another row if there is not enough width. |
| `md:flex-row` | `@media (min-width: 768px) { ... flex-direction: row; }` | يجعل العناصر صفًا عندما يكون عرض الشاشة 768 بكسل أو أكثر. | Uses a row layout when viewport width is at least 768px. |
| `md:items-center` | `@media (min-width: 768px) { ... align-items: center; }` | يطبق المحاذاة الوسطية عند 768 بكسل أو أكثر. | Centers items on the cross axis at 768px and wider. |
| `flex flex-col md:flex-row` | Column by default, row in media query | ترتيب عمودي على الهاتف وأفقي على الشاشات المتوسطة والأكبر. | Stacked on mobile and side by side on medium and larger screens. |
| `items-start md:items-center` | Start by default, center in media query | محاذاة للبداية في الهاتف، وللوسط في الشاشات الأكبر. | Start alignment on mobile, center alignment on larger screens. |

**Important / مهم:** `justify-*` acts on the **main axis** and `items-*` / `self-*` act on the **cross axis**. When you change `flex-row` to `flex-col`, the axes change too. لذلك لا تعني `items-center` دائمًا «عموديًا»؛ ذلك صحيح فقط في صف Flex عادي.

## 5. Common differences / فروق مهمة

| Compare | الشرح بالعربية | Explanation in English |
|---|---|---|
| `padding` vs `margin` | `padding` داخل العنصر؛ `margin` خارج العنصر. | Padding is inside the element; margin is outside. |
| `mt-2` vs `pt-2` | الأول فراغ خارجي فوق العنصر؛ الثاني فراغ داخلي في الأعلى. | First is outer space above; second is inner space at the top. |
| `gap-4` vs `p-4` | `gap` بين الأبناء؛ `padding` بين الحواف الداخلية والمحتوى. | Gap is between children; padding is inside the parent's edges. |
| `rounded-full` vs `object-cover` | الأول يغير شكل حدود الصورة؛ الثاني يحدد كيف تملأ الصورة المساحة. | First rounds the image box; second controls image fitting. |
| `bg-[#0055FF]` vs `text-[#0055FF]` | الأول لون الخلفية؛ الثاني لون النص. | First sets background color; second sets text color. |
| `text-2xl` vs `font-bold` | الأول حجم الخط؛ الثاني سماكة الخط. | First changes font size; second changes font weight. |
| `height: 100vh` vs `min-height: 100vh` | الأول يحدد ارتفاعًا؛ الثاني يحدد حدًا أدنى ويمكن أن يتمدد. | First sets height; second sets minimum height and can grow. |
| `relative` vs `absolute` | الأول يبقى في التدفق الطبيعي؛ الثاني يخرج منه. | Relative stays in normal flow; absolute is removed from it. |
| `items-center` vs `self-end` | الأول لجميع الأبناء؛ الثاني لعنصر واحد. | First aligns all children; second aligns one child. |
| `justify-between` vs `gap-4` | الأول يوزع المساحة الإضافية؛ الثاني يحدد مسافة ثابتة بين العناصر. | First distributes extra space; second sets a fixed gap between items. |
| `rounded-2xl` vs `rounded-t-2xl` | الأول يدور الزوايا الأربع؛ الثاني الزاويتين العلويتين فقط. | First rounds all corners; second rounds only the top corners. |

## 6. Our Profile page — example code so far

> This is the **User Profile** layout we built for practice, not the finished design. The button is not connected to the Edit Profile page yet.

```tsx
import Image from "next/image";

export default function ProfilePage() {
  return (
    <main className="min-h-screen bg-[#ebebeb] p-4">
      <div className="relative rounded-2xl bg-white">
        {/* Cover */}
        <div className="relative h-[220px] w-full">
          <Image
            src="/images/cover.png"
            alt="Profile cover"
            fill
            className="rounded-t-2xl object-cover"
          />
        </div>

        {/* Avatar */}
        <div className="absolute left-6 top-[172px] h-24 w-24">
          <Image
            src="/images/mradouan7.jpg"
            alt="Profile avatar"
            fill
            className="rounded-full border-2 border-white object-cover"
          />
        </div>

        {/* Space under the avatar */}
        <div className="h-12" />

        {/* Information and actions */}
        <div className="flex flex-col items-start justify-between gap-4 p-6 md:flex-row md:items-center">
          <div>
            <h1 className="text-2xl font-bold">YoussefLagzouli</h1>
            <p className="text-xl font-medium text-[#6B7280]">@ylagzoul</p>
            <p className="mt-2">Football fan who loves watching matches.</p>
          </div>
          <div className="ml-auto self-end">
            <button
              type="button"
              className="rounded-lg bg-[#0055FF] px-4 py-2 text-white"
            >
              Edit Profile
            </button>
          </div>
        </div>
      </div>
    </main>
  );
}
```

**Next lesson / الدرس القادم:** Understand `items-center` versus `self-end`, then improve the position of the profile buttons to match the screenshots.
