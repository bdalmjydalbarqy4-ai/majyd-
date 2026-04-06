<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>السيرة الذاتية - عبدالمجيد الحامد</title>
    <style>
        :root {
            --primary-color: #1a5f7a; /* أزرق داكن مهني */
            --secondary-color: #008891;
            --accent-color: #e7eaf6;
            --text-main: #333;
            --text-muted: #666;
            --white: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f0f2f5;
            color: var(--text-main);
            margin: 0;
            padding: 20px;
            line-height: 1.6;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            background: var(--white);
            border-radius: 12px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            overflow: hidden;
            display: flex;
            flex-direction: column;
        }

        /* رأس الصفحة */
        header {
            background-color: var(--primary-color);
            color: var(--white);
            padding: 40px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 2.5rem;
            letter-spacing: 1px;
        }

        header p {
            margin: 10px 0 0;
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .contact-bar {
            background: var(--secondary-color);
            color: white;
            padding: 10px;
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
            font-size: 0.9rem;
        }

        /* المحتوى الرئيسي */
        .main-content {
            padding: 40px;
        }

        section {
            margin-bottom: 35px;
        }

        h2 {
            color: var(--primary-color);
            border-bottom: 2px solid var(--accent-color);
            padding-bottom: 8px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            font-size: 1.5rem;
        }

        /* الخبرة والتعليم */
        .item {
            margin-bottom: 25px;
        }

        .item-header {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            font-weight: bold;
            color: var(--primary-color);
        }

        .item-sub {
            color: var(--secondary-color);
            font-weight: 500;
            margin-bottom: 8px;
        }

        ul {
            margin: 10px 0;
            padding-right: 20px;
        }

        li {
            margin-bottom: 5px;
            color: var(--text-muted);
        }

        /* المهارات */
        .skills-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
            gap: 12px;
        }

        .skill-card {
            background: var(--accent-color);
            padding: 10px;
            text-align: center;
            border-radius: 6px;
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--primary-color);
        }

        /* تذييل الصفحة */
        footer {
            text-align: center;
            padding: 20px;
            font-size: 0.8rem;
            color: var(--text-muted);
            border-top: 1px solid #eee;
        }

        @media (max-width: 600px) {
            .item-header {
                flex-direction: column;
            }
            header h1 { font-size: 1.8rem; }
            .main-content { padding: 20px; }
        }

        @media print {
            body { background: white; padding: 0; }
            .container { box-shadow: none; border: none; }
            .contact-bar { background: #eee; color: black; }
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>عبدالمجيد حميد البارقي</h1> <p>متخصص تقنية معلومات (IT Professional)</p> </header>

        <div class="contact-bar">
            <span>📧 البريد الإلكتروني: abdu@example.com</span>
            <span>📍 الموقع: المملكة العربية السعودية</span>
            <span>🌐 المشروع: Abdu.net</span> </div>

        <div class="main-content">
            <section>
                <h2>الهدف المهني</h2>
                <p>
                    خبير في تقنية المعلومات مهتم بتطوير الأنظمة الذكية وأتمتة العمليات البرمجية. أسعى لتوظيف مهاراتي في تطوير أدوات الإدارة والشبكات لتقديم حلول تقنية مبتكرة وعالية الكفاءة. </p>
            </section>

            <section>
                <h2>المشاريع التقنية والخبرات</h2>
                
                <div class="item">
                    <div class="item-header">
                        <span>مشروع Abdu.net</span> <span>2025 - مستمر</span>
                    </div>
                    <div class="item-sub">تطوير منصة إدارة شبكات Wi-Fi</div>
                    <ul>
                        <li>تطوير واجهة إدارة متكاملة لمزودي خدمة الإنترنت (ISP). </li>
                        <li>برمجة نظام لإدارة القسائم (Vouchers) وقواعد بيانات المستخدمين. </li>
                        <li>التوسع البرمجي للمنصة لتصل إلى آلاف الأسطر البرمجية لضمان استقرار الخدمة. </li>
                    </ul>
                </div>

                <div class="item">
                    <div class="item-header">
                        <span>مشروع AbduAI</span> <span>2025</span>
                    </div>
                    <div class="item-sub">أتمتة المهام باستخدام الذكاء الاصطناعي</div>
                    <ul>
                        <li>تطوير وكيل ذكاء اصطناعي ذاتي التنفيذ لإدارة المهام التقنية المعقدة. </li>
                        <li>الربط بين أدوات الأتمتة مثل n8n ومنصات التواصل مثل Slack. </li>
                    </ul>
                </div>
            </section>

            <section>
                <h2>المهارات التقنية</h2>
                <div class="skills-grid">
                    <div class="skill-card">Python / Go / Java</div> <div class="skill-card">أتمتة الذكاء الاصطناعي</div> <div class="skill-card">إدارة الشبكات</div> <div class="skill-card">تطوير الويب</div> <div class="skill-card">إنتاج المحتوى الرقمي</div> <div class="skill-card">نظم المنطق الرقمي</div> </div>
            </section>

            <section>
                <h2>التعليم والتدريب</h2>
                <div class="item">
                    <div class="item-header">
                        <span>تقنية المعلومات (IT)</span> </div>
                    <p>تركيز خاص على هندسة الأتمتة، إدارة الشبكات، وتطبيقات الذكاء الاصطناعي الحديثة.</p>
                </div>
            </section>
        </div>

        <footer>
            تم إنشاء هذه السيرة الذاتية لتعكس المهارات التقنية المتقدمة لعام 2026
        </footer>
    </div>

</body>
</html># majyd-
تعلم التجارة الإلكترونية
