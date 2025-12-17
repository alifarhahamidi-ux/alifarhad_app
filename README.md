<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ali Farhad App - آموزش HTML و CSS</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* Reset و متغیرهای CSS */
        :root {
            --primary-color: #4361ee;
            --secondary-color: #3a0ca3;
            --html-color: #ff6b35;
            --css-color: #7209b7;
            --exercise-color: #2ec4b6;
            --success-color: #4cc9f0;
            --light-color: #f8f9fa;
            --dark-color: #212529;
            --gray-color: #6c757d;
            --border-radius: 8px;
            --box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            --transition: all 0.3s ease;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.8;
            color: var(--dark-color);
            background-color: #f5f7ff;
            direction: rtl;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* استایل‌های هدر */
        header {
            background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
            color: white;
            padding: 1.5rem 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--box-shadow);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            font-size: 2rem;
            color: #ffd166;
        }

        .logo h1 {
            font-size: 1.8rem;
            font-weight: 700;
        }

        .logo span {
            color: #ffd166;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 25px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: var(--transition);
            padding: 8px 15px;
            border-radius: var(--border-radius);
        }

        nav a:hover {
            background-color: rgba(255, 255, 255, 0.15);
            transform: translateY(-2px);
        }

        /* بخش معرفی */
        .hero {
            padding: 5rem 0;
            background: linear-gradient(to left, #e0f7ff, #f0f4ff);
            text-align: center;
        }

        .hero h2 {
            font-size: 2.8rem;
            color: var(--secondary-color);
            margin-bottom: 1.5rem;
        }

        .hero p {
            font-size: 1.3rem;
            color: var(--gray-color);
            max-width: 800px;
            margin: 0 auto 2rem;
        }

        .cta-buttons {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 2rem;
        }

        .btn {
            padding: 14px 32px;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            text-decoration: none;
            transition: var(--transition);
            display: inline-flex;
            align-items: center;
            gap: 10px;
            border: none;
            cursor: pointer;
        }

        .btn-primary {
            background-color: var(--html-color);
            color: white;
        }

        .btn-primary:hover {
            background-color: #e55a2b;
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(255, 107, 53, 0.3);
        }

        .btn-secondary {
            background-color: var(--css-color);
            color: white;
        }

        .btn-secondary:hover {
            background-color: #5a08a1;
            transform: translateY(-3px);
            box-shadow: 0 6px 15px rgba(114, 9, 183, 0.3);
        }

        /* بخش درس‌ها */
        .lessons {
            padding: 5rem 0;
            background-color: white;
        }

        .section-title {
            text-align: center;
            margin-bottom: 3.5rem;
        }

        .section-title h2 {
            font-size: 2.5rem;
            color: var(--secondary-color);
            position: relative;
            display: inline-block;
            padding-bottom: 15px;
        }

        .section-title h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            right: 50%;
            transform: translateX(50%);
            width: 80px;
            height: 4px;
            background: linear-gradient(to right, var(--html-color), var(--css-color));
            border-radius: 2px;
        }

        .lesson-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .lesson-card {
            background-color: white;
            border-radius: var(--border-radius);
            overflow: hidden;
            box-shadow: var(--box-shadow);
            transition: var(--transition);
            border-top: 5px solid;
        }

        .lesson-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.15);
        }

        .html-lesson {
            border-top-color: var(--html-color);
        }

        .css-lesson {
            border-top-color: var(--css-color);
        }

        .lesson-header {
            padding: 25px;
            background-color: var(--light-color);
            border-bottom: 1px solid #eee;
        }

        .lesson-header h3 {
            font-size: 1.6rem;
            color: var(--dark-color);
            margin-bottom: 10px;
        }

        .lesson-meta {
            display: flex;
            gap: 15px;
            color: var(--gray-color);
            font-size: 0.95rem;
        }

        .lesson-body {
            padding: 25px;
        }

        .lesson-body p {
            margin-bottom: 20px;
            color: var(--gray-color);
        }

        .code-example {
            background-color: #1e1e1e;
            color: #d4d4d4;
            border-radius: 6px;
            padding: 20px;
            font-family: 'Consolas', 'Monaco', monospace;
            margin: 20px 0;
            overflow-x: auto;
        }

        .code-tag {
            color: #569cd6;
        }

        .code-attr {
            color: #9cdcfe;
        }

        .code-value {
            color: #ce9178;
        }

        .code-comment {
            color: #6a9955;
        }

        .lesson-footer {
            padding: 20px 25px;
            background-color: #f9f9f9;
            border-top: 1px solid #eee;
        }

        .lesson-link {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            color: var(--primary-color);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
        }

        .lesson-link:hover {
            gap: 12px;
            color: var(--secondary-color);
        }

        /* بخش تمرینات */
        .exercises {
            padding: 5rem 0;
            background-color: #f0f8ff;
        }

        .exercise-container {
            max-width: 900px;
            margin: 0 auto;
        }

        .exercise-card {
            background-color: white;
            border-radius: var(--border-radius);
            padding: 30px;
            margin-bottom: 30px;
            box-shadow: var(--box-shadow);
            border-right: 5px solid var(--exercise-color);
        }

        .exercise-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 15px;
            border-bottom: 2px solid #f0f0f0;
        }

        .exercise-header h3 {
            font-size: 1.5rem;
            color: var(--dark-color);
        }

        .difficulty {
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            font-weight: 600;
        }

        .easy {
            background-color: #d4edda;
            color: #155724;
        }

        .medium {
            background-color: #fff3cd;
            color: #856404;
        }

        .hard {
            background-color: #f8d7da;
            color: #721c24;
        }

        .exercise-body {
            margin-bottom: 25px;
        }

        .hint {
            background-color: #e8f4fc;
            padding: 15px;
            border-radius: var(--border-radius);
            margin-top: 20px;
            border-right: 3px solid var(--success-color);
        }

        .hint h4 {
            color: var(--success-color);
            margin-bottom: 8px;
        }

        /* فوتر */
        footer {
            background-color: var(--dark-color);
            color: white;
            padding: 4rem 0 2rem;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 40px;
            margin-bottom: 3rem;
        }

        .footer-column h3 {
            font-size: 1.4rem;
            margin-bottom: 20px;
            color: #ffd166;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 12px;
        }

        .footer-column a {
            color: #ccc;
            text-decoration: none;
            transition: var(--transition);
        }

        .footer-column a:hover {
            color: white;
            padding-right: 5px;
        }

        .copyright {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid #444;
            color: #aaa;
            font-size: 0.95rem;
        }

        /* رسپانسیو */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                gap: 20px;
            }
            
            nav ul {
                gap: 15px;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .hero h2 {
                font-size: 2.2rem;
            }
            
            .hero p {
                font-size: 1.1rem;
            }
            
            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .lesson-container {
                grid-template-columns: 1fr;
            }
            
            .section-title h2 {
                font-size: 2rem;
            }
        }

        @media (max-width: 480px) {
            .hero h2 {
                font-size: 1.8rem;
            }
            
            .btn {
                padding: 12px 24px;
                font-size: 1rem;
            }
            
            .exercise-header {
                flex-direction: column;
                align-items: flex-start;
                gap: 10px;
            }
        }
    </style>
</head>
<body>
    <!-- هدر -->
    <header>
        <div class="container header-content">
            <div class="logo">
                <i class="fas fa-code"></i>
                <h1>Ali Farhad <span>App</span></h1>
            </div>
            <nav>
                <ul>
                    <li><a href="#home">خانه</a></li>
                    <li><a href="#lessons">درس‌ها</a></li>
                    <li><a href="#exercises">تمرین‌ها</a></li>
                    <li><a href="#about">درباره</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- بخش معرفی -->
    <section id="home" class="hero">
        <div class="container">
            <h2>یادگیری HTML و CSS به زبان ساده و مفهومی</h2>
            <p>در Ali Farhad App، HTML و CSS را از پایه و به صورت کاملاً عملی یاد می‌گیرید. هر درس با مثال‌های کاربردی و تمرین‌های گام‌به‌گام طراحی شده است تا تبدیل به یک توسعه‌دهنده وب شوید.</p>
            <div class="cta-buttons">
                <a href="#lessons" class="btn btn-primary"><i class="fab fa-html5"></i> شروع یادگیری HTML</a>
                <a href="#exercises" class="btn btn-secondary"><i class="fab fa-css3-alt"></i> تمرین‌های CSS</a>
            </div>
        </div>
    </section>

    <!-- بخش درس‌ها -->
    <section id="lessons" class="lessons">
        <div class="container">
            <div class="section-title">
                <h2>درس‌های آموزشی</h2>
                <p>از مفاهیم پایه تا پیشرفته، قدم به قدم با شما هستیم</p>
            </div>
            
            <div class="lesson-container">
                <!-- درس ۱: مقدمه HTML -->
                <div class="lesson-card html-lesson">
                    <div class="lesson-header">
                        <h3>درس ۱: ساختار اولیه HTML</h3>
                        <div class="lesson-meta">
                            <span><i class="far fa-clock"></i> زمان مطالعه: ۲۰ دقیقه</span>
                            <span><i class="fas fa-signal"></i> سطح: مقدماتی</span>
                        </div>
                    </div>
                    <div class="lesson-body">
                        <p>HTML زبان نشانه‌گذاری است که ساختار صفحات وب را تعریف می‌کند. هر سند HTML از تگ‌ها تشکیل شده است.</p>
                        
                        <div class="code-example">
                            <span class="code-tag">&lt;!DOCTYPE html&gt;</span><br>
                            <span class="code-tag">&lt;html&gt;</span><br>
                            &nbsp;&nbsp;<span class="code-tag">&lt;head&gt;</span><br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="code-tag">&lt;title&gt;</span>عنوان صفحه<span class="code-tag">&lt;/title&gt;</span><br>
                            &nbsp;&nbsp;<span class="code-tag">&lt;/head&gt;</span><br>
                            &nbsp;&nbsp;<span class="code-tag">&lt;body&gt;</span><br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="code-comment">&lt;!-- محتوای صفحه اینجا قرار می‌گیرد --&gt;</span><br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="code-tag">&lt;h1&gt;</span>این یک عنوان است<span class="code-tag">&lt;/h1&gt;</span><br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="code-tag">&lt;p&gt;</span>این یک پاراگراف است.<span class="code-tag">&lt;/p&gt;</span><br>
                            &nbsp;&nbsp;<span class="code-tag">&lt;/body&gt;</span><br>
                            <span class="code-tag">&lt;/html&gt;</span>
                        </div>
                        
                        <p>تگ‌ها المان‌های HTML را ایجاد می‌کنند و می‌توانند خصوصیاتی داشته باشند که رفتار آنها را تغییر می‌دهد.</p>
                    </div>
                    <div class="lesson-footer">
                        <a href="#exercise1" class="lesson-link">
                            برو به تمرین‌های این درس
                            <i class="fas fa-arrow-left"></i>
                        </a>
                    </div>
                </div>
                
                <!-- درس ۲: تگ‌های اصلی HTML -->
                <div class="lesson-card html-lesson">
                    <div class="lesson-header">
                        <h3>درس ۲: تگ‌های اصلی و معنایی</h3>
                        <div class="lesson-meta">
                            <span><i class="far fa-clock"></i> زمان مطالعه: ۳۰ دقیقه</span>
                            <span><i class="fas fa-signal"></i> سطح: مقدماتی</span>
                        </div>
                    </div>
                    <div class="lesson-body">
                        <p>تگ‌های معنایی (Semantic) به موتورهای جستجو و خوانندگان صفحه کمک می‌کنند ساختار صفحه را بهتر درک کنند.</p>
                        
                        <div class="code-example">
                            <span class="code-comment">&lt;!-- تگ‌های معنایی --&gt;</span><br>
                            <span class="code-tag">&lt;header&gt;</span><span class="code-comment">...&lt;/header&gt;</span><br>
                            <span class="code-tag">&lt;nav&gt;</span><span class="code-comment">...&lt;/nav&gt;</span><br>
                            <span class="code-tag">&lt;main&gt;</span><span class="code-comment">...&lt;/main&gt;</span><br>
                            <span class="code-tag">&lt;section&gt;</span><span class="code-comment">...&lt;/section&gt;</span><br>
                            <span class="code-tag">&lt;article&gt;</span><span class="code-comment">...&lt;/article&gt;</span><br>
                            <span class="code-tag">&lt;footer&gt;</span><span class="code-comment">...&lt;/footer&gt;</span><br><br>
                            
                            <span class="code-comment">&lt;!-- تگ‌های محتوایی --&gt;</span><br>
                            <span class="code-tag">&lt;h1&gt;</span>تا<span class="code-tag">&lt;h6&gt;</span> <span class="code-comment">&lt;!-- عناوین --&gt;</span><br>
                            <span class="code-tag">&lt;p&gt;</span> <span class="code-comment">&lt;!-- پاراگراف --&gt;</span><br>
                            <span class="code-tag">&lt;a <span class="code-attr">href=</span><span class="code-value">"#"</span>&gt;</span>لینک<span class="code-tag">&lt;/a&gt;</span><br>
                            <span class="code-tag">&lt;img <span class="code-attr">src=</span><span class="code-value">"image.jpg"</span> <span class="code-attr">alt=</span><span class="code-value">"توضیح تصویر"</span>&gt;</span>
                        </div>
                    </div>
                    <div class="lesson-footer">
                        <a href="#exercise2" class="lesson-link">
                            برو به تمرین‌های این درس
                            <i class="fas fa-arrow-left"></i>
                        </a>
                    </div>
                </div>
                
                <!-- درس ۳: مقدمه CSS -->
                <div class="lesson-card css-lesson">
                    <div class="lesson-header">
                        <h3>درس ۳: معرفی CSS و انتخابگرها</h3>
                        <div class="lesson-meta">
                            <span><i class="far fa-clock"></i> زمان مطالعه: ۲۵ دقیقه</span>
                            <span><i class="fas fa-signal"></i> سطح: مقدماتی</span>
                        </div>
                    </div>
                    <div class="lesson-body">
                        <p>CSS برای استایل‌دهی به صفحات وب استفاده می‌شود. با انتخابگرها (Selectors) المان‌های HTML را انتخاب می‌کنیم.</p>
                        
                        <div class="code-example">
                            <span class="code-comment">/* سه روش اتصال CSS به HTML */</span><br>
                            <span class="code-comment">/* 1. External CSS */</span><br>
                            <span class="code-tag">&lt;link <span class="code-attr">rel=</span><span class="code-value">"stylesheet"</span> <span class="code-attr">href=</span><span class="code-value">"style.css"</span>&gt;</span><br><br>
                            
                            <span class="code-comment">/* 2. Internal CSS */</span><br>
                            <span class="code-tag">&lt;style&gt;</span><br>
                            &nbsp;&nbsp;<span class="code-selector">body</span> {<br>
                            &nbsp;&nbsp;&nbsp;&nbsp;<span class="code-property">background-color</span>: <span class="code-value">#f0f0f0</span>;<br>
                            &nbsp;&nbsp;}<br>
                            <span class="code-tag">&lt;/style&gt;</span><br><br>
                            
                            <span class="code-comment">/* 3. Inline CSS */</span><br>
                            <span class="code-tag">&lt;h1 <span class="code-attr">style=</span><span class="code-value">"color: blue;"</span>&gt;</span>عنوان<span class="code-tag">&lt;/h1&gt;</span>
                        </div>
                        
                        <p>انتخابگرها می‌توانند بر اساس نام تگ، کلاس، ID یا ویژگی‌های دیگر باشند.</p>
                    </div>
                    <div class="lesson-footer">
                        <a href="#exercise3" class="lesson-link">
                            برو به تمرین‌های این درس
                            <i class="fas fa-arrow-left"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- بخش تمرینات -->
    <section id="exercises" class="exercises">
        <div class="container">
            <div class="section-title">
                <h2>تمرین‌های عملی</h2>
                <p>تمرین کنید تا مهارت‌های خود را تقویت کنید</p>
            </div>
            
            <div class="exercise-container">
                <!-- تمرین ۱ -->
                <div id="exercise1" class="exercise-card">
                    <div class="exercise-header">
                        <h3>تمرین ۱: ساختار اولیه HTML</h3>
                        <div class="difficulty easy">آسان</div>
                    </div>
                    <div class="exercise-body">
                        <p><strong>تمرین اول:</strong> یک فایل HTML با ساختار پایه ایجاد کنید که شامل موارد زیر باشد:</p>
                        <ul>
                            <li>اعلان DOCTYPE</li>
                            <li>تگ‌های html، head و body</li>
                            <li>یک عنوان برای صفحه در تگ title</li>
                            <li>یک تگ h1 با متن "خوش آمدید"</li>
                            <li>یک تگ p با متن "این اولین صفحه من است"</li>
                        </ul>
                        
                        <div class="hint">
                            <h4><i class="fas fa-lightbulb"></i> راهنما</h4>
                            <p>می‌توانید از کد مثال درس ۱ به عنوان نقطه شروع استفاده کنید.</p>
                        </div>
                        
                        <p><strong>تمرین دوم (سخت‌تر):</strong> صفحه HTML ایجاد کنید که شامل موارد زیر باشد:</p>
                        <ul>
                            <li>یک تگ header با یک عنوان h1</li>
                            <li>یک تگ main با دو تگ section داخل آن</li>
                            <li>هر section باید یک عنوان h2 و یک پاراگراف داشته باشد</li>
                            <li>یک تگ footer با اطلاعات کپی‌رایت</li>
                        </ul>
                    </div>
                </div>
                
                <!-- تمرین ۲ -->
                <div id="exercise2" class="exercise-card">
                    <div class="exercise-header">
                        <h3>تمرین ۲: تگ‌های معنایی و لینک‌ها</h3>
                        <div class="difficulty medium">متوسط</div>
                    </div>
                    <div class="exercise-body">
                        <p><strong>تمرین اول:</strong> یک صفحه درباره‌ی خودتان ایجاد کنید با این ساختار:</p>
                        <ul>
                            <li>استفاده از تگ‌های معنایی header, nav, main, footer</li>
                            <li>در بخش nav سه لینک به قسمت‌های مختلف صفحه</li>
                            <li>در main سه section با idهای منطبق با لینک‌های nav</li>
                            <li>اضافه کردن یک تصویر با تگ img (از یک URL اینترنتی استفاده کنید)</li>
                        </ul>
                        
                        <div class="hint">
                            <h4><i class="fas fa-lightbulb"></i> راهنما</h4>
                            <p>برای لینک‌های داخلی از href="#id" استفاده کنید. برای مثال: <code>&lt;a href="#about"&gt;درباره من&lt;/a&gt;</code></p>
                        </div>
                        
                        <p><strong>تمرین دوم (سخت‌تر):</strong> یک جدول ساده با تگ table ایجاد کنید:</p>
                        <ul>
                            <li>جدول باید ۳ ستون و ۴ ردیف داشته باشد</li>
                            <li>ردیف اول به عنوان هدر جدول با تگ th</li>
                            <li>ستون‌های "نام"، "سن" و "شغل"</li>
                            <li>اطلاعات سه نفر را در جدول وارد کنید</li>
                            <li>به جدول یک border اضافه کنید (می‌توانید از style inline استفاده کنید)</li>
                        </ul>
                    </div>
                </div>
                
                <!-- تمرین ۳ -->
                <div id="exercise3" class="exercise-card">
                    <div class="exercise-header">
                        <h3>تمرین ۳: استایل‌دهی با CSS</h3>
                        <div class="difficulty hard">پیشرفته</div>
                    </div>
                    <div class="exercise-body">
                        <p><strong>تمرین اول:</strong> برای صفحه‌ای که در تمرین ۲ ساخته‌اید، یک فایل CSS جداگانه ایجاد کنید و موارد زیر را اعمال کنید:</p>
                        <ul>
                            <li>تغییر فونت کل صفحه به یک فونت sans-serif</li>
                            <li>رنگ پس‌زمینه body به رنگ روشن (#f9f9f9)</li>
                            <li>رنگ متن تیترها به یک رنگ تیره (#333)</li>
                            <li>اضافه کردن padding به همه sectionها</li>
                            <li>اضافه کردن margin-bottom به پاراگراف‌ها</li>
                        </ul>
                        
                        <div class="hint">
                            <h4><i class="fas fa-lightbulb"></i> راهنما</h4>
                            <p>می‌توانید از انتخابگرهای عمومی مانند <code>body</code>، <code>h1, h2, h3</code> و <code>p</code> استفاده کنید.</p>
                        </div>
                        
                        <p><strong>تمرین دوم (سخت‌تر):</strong> یک صفحه محصول با کارت‌های نمایش ایجاد کنید:</p>
                        <ul>
                            <li>ایجاد ۳ کارت محصول در کنار هم (با display: flex)</li>
                            <li>هر کارت باید تصویر محصول، عنوان، توضیحات و دکمه "خرید" داشته باشد</li>
                            <li>اضافه کردن hover effect به کارت‌ها (مثلاً تغییر سایه یا transform)</li>
                            <li>استفاده از media query برای ریسپانسیو کردن (در موبایل کارت‌ها زیر هم قرار گیرند)</li>
                            <li>استفاده از متغیرهای CSS برای رنگ‌های اصلی</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- فوتر -->
    <footer id="about">
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>Ali Farhad App</h3>
                    <p>پلتفرم آموزشی رایگان برای یادگیری HTML و CSS به زبان فارسی. ما معتقدیم هر کسی می‌تواند کدنویسی را یاد بگیرد!</p>
                </div>
                
                <div class="footer-column">
                    <h3>لینک‌های سریع</h3>
                    <ul>
                        <li><a href="#home">خانه</a></li>
                        <li><a href="#lessons">درس‌ها</a></li>
                        <li><a href="#exercises">تمرین‌ها</a></li>
                        <li><a href="#about">درباره ما</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>منابع آموزشی</h3>
                    <ul>
                        <li><a href="#html">آموزش HTML</a></li>
                        <li><a href="#css">آموزش CSS</a></li>
                        <li><a href="#projects">پروژه‌های عملی</a></li>
                        <li><a href="#quiz">آزمون‌ها</a></li>
                    </ul>
                </div>
                
                <div class="footer-column">
                    <h3>ارتباط با ما</h3>
                    <ul>
                        <li><i class="fas fa-envelope"></i> ایمیل: info@alifarhadapp.ir</li>
                        <li><i class="fas fa-phone"></i> تلفن: ۰۲۱-۱۲۳۴۵۶۷۸</li>
                        <li><i class="fas fa-map-marker-alt"></i> آدرس: تهران، خیابان آزادی</li>
                    </ul>
                </div>
            </div>
            
            <div class="copyright">
                <p>© ۲۰۲۳ Ali Farhad App. تمامی حقوق محفوظ است. | طراحی شده با <i class="fas fa-heart" style="color: #ff6b35;"></i> برای دانش‌آموزان ایرانی</p>
            </div>
        </div>
    </footer>

    <script>
        // اسکریپت ساده برای ناوبری روان
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                if(targetId === '#') return;
                
                const targetElement = document.querySelector(targetId);
                if(targetElement) {
                    window.scrollTo({
                        top: targetElement.offsetTop - 80,
                        behavior: 'smooth'
                    });
                }
            });
        });
        
        // تغییر رنگ هدر هنگام اسکرول
        window.addEventListener('scroll', function() {
            const header = document.querySelector('header');
            if(window.scrollY > 100) {
                header.style.backgroundColor = 'rgba(67, 97, 238, 0.95)';
                header.style.backdropFilter = 'blur(5px)';
            } else {
                header.style.backgroundColor = '';
                header.style.backdropFilter = '';
            }
        });
        
        // نمایش پیام خوش‌آمدگویی
        window.addEventListener('load', function() {
            console.log('به Ali Farhad App خوش آمدید! آماده یادگیری هستید؟');
        });
    </script>
</body>
</html>
