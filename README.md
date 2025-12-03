<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Hashem – Portfolio</title>

<script src="https://cdn.tailwindcss.com"></script>

<style>
/* تعريف ألوان البراند الخاصة بك */
:root {
    --brand: #0ea5e9;       /* أزرق سماوي */
    --brand-light: #38bdf8; /* درجة أفتح */
    --brand-dark: #0284c7;  /* درجة أغمق */
}
/* كلاسات مخصصة لاستخدام الألوان */
.bg-brand { background-color: var(--brand); }
.bg-brand-dark { background-color: var(--brand-dark); }
.text-brand { color: var(--brand); }
.hover\:text-brand-light:hover { color: var(--brand-light); }

/* تأثير تمرير ناعم للصفحة */
html {
    scroll-behavior: smooth;
}
</style>
</head>

<body class="bg-black text-white font-sans">

<nav class="fixed top-0 w-full bg-black/60 backdrop-blur-xl z-50 shadow-lg border-b border-white/10">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between h-20 items-center">

            <div class="hidden md:block w-12"></div>

            <div class="hidden md:block">
                <div class="ml-10 flex items-baseline space-x-4 space-x-reverse">
                    <a href="#home" class="hover:text-brand-light px-3 py-2 rounded-md text-lg font-medium transition-colors">الرئيسية</a>
                    <a href="#services" class="hover:text-brand-light px-3 py-2 rounded-md text-lg font-medium transition-colors">خدماتي</a>
                    <a href="#portfolio" class="hover:text-brand-light px-3 py-2 rounded-md text-lg font-medium transition-colors">أعمالي</a>
                    <a href="#contact" class="bg-brand hover:bg-brand-dark text-white px-5 py-2 rounded-full font-bold transition-all shadow-lg shadow-brand/30 transform hover:scale-105">تواصل معي</a>
                </div>
            </div>

            <div class="md:hidden flex items-center">
                <button id="mobile-menu-button" class="text-white focus:outline-none text-3xl px-2">☰</button>
            </div>

        </div>
    </div>

    <div id="mobile-menu" class="hidden md:hidden bg-black/95 border-t border-white/10 absolute w-full">
        <a href="#home" class="block px-4 py-3 text-lg hover:bg-white/10 border-b border-white/5">الرئيسية</a>
        <a href="#services" class="block px-4 py-3 text-lg hover:bg-white/10 border-b border-white/5">خدماتي</a>
        <a href="#portfolio" class="block px-4 py-3 text-lg hover:bg-white/10 border-b border-white/5">أعمالي</a>
        <a href="#contact" class="block px-4 py-3 text-lg bg-brand hover:bg-brand-dark text-white font-bold">تواصل معي</a>
    </div>
</nav>


<section id="home" class="min-h-screen flex items-center justify-center text-center px-6 pt-20 bg-gradient-to-b from-black via-black to-gray-900">
    <div class="max-w-3xl">
        <h1 class="text-5xl md:text-7xl font-bold mb-6 bg-clip-text text-transparent bg-gradient-to-r from-white via-gray-200 to-gray-500">
            Hashem <br> <span class="text-brand">مصمم جرافيك</span>
        </h1>
        <p class="text-xl md:text-2xl text-gray-400 mb-10 leading-relaxed">
            متخصص في تحويل الأفكار إلى هوية بصرية لا تُنسى. <br> شعارات، هويات تجارية، وتصاميم سوشيال ميديا.
        </p>
        <div class="flex justify-center gap-4">
            <a href="#contact" class="bg-brand hover:bg-brand-dark px-8 py-4 rounded-full text-xl font-bold shadow-lg shadow-brand/40 transition-transform hover:-translate-y-1">
                اطلب خدمتك الآن
            </a>
            <a href="#portfolio" class="border border-white/20 hover:bg-white/10 px-8 py-4 rounded-full text-xl font-medium transition-colors">
                شاهد أعمالي
            </a>
        </div>
    </div>
</section>


<section id="services" class="py-24 max-w-6xl mx-auto px-6">
    <h2 class="text-4xl md:text-5xl font-bold text-center mb-16">بماذا يمكنني خدمتك؟</h2>
    <div class="grid md:grid-cols-3 gap-8">

        <div class="bg-white/5 hover:bg-white/10 p-8 rounded-3xl border border-white/10 transition-all hover:border-brand/50 group">
            <div class="text-4xl mb-4">🎨</div> <h3 class="text-2xl font-bold mb-3 text-brand group-hover:text-white transition-colors">تصميم الشعارات</h3>
            <p class="text-gray-400 leading-relaxed">تصميم شعارات مبتكرة تعكس جوهر علامتك التجارية وتثبت في ذهن العميل.</p>
        </div>

        <div class="bg-white/5 hover:bg-white/10 p-8 rounded-3xl border border-white/10 transition-all hover:border-brand/50 group">
            <div class="text-4xl mb-4">💼</div>
            <h3 class="text-2xl font-bold mb-3 text-brand group-hover:text-white transition-colors">الهويات البصرية</h3>
            <p class="text-gray-400 leading-relaxed">بناء هوية متكاملة (بزنس كارد، أوراق رسمية، أظرف) لتعزيز احترافية نشاطك.</p>
        </div>

        <div class="bg-white/5 hover:bg-white/10 p-8 rounded-3xl border border-white/10 transition-all hover:border-brand/50 group">
            <div class="text-4xl mb-4">📱</div>
            <h3 class="text-2xl font-bold mb-3 text-brand group-hover:text-white transition-colors">السوشيال ميديا</h3>
            <p class="text-gray-400 leading-relaxed">تصاميم إعلانية وبوستات انستقرام وتويتر جذابة تزيد من تفاعل الجمهور.</p>
        </div>

    </div>
</section>


<section id="portfolio" class="py-24 max-w-6xl mx-auto px-6 bg-white/5 rounded-[3rem]">
    <h2 class="text-4xl md:text-5xl font-bold text-center mb-16">أحدث أعمالي</h2>

    <div class="grid md:grid-cols-3 gap-6">
        <div class="group relative overflow-hidden rounded-2xl border border-white/10 h-64 bg-gray-800">
            <img src="https://via.placeholder.com/600x400/111/0ea5e9?text=Logo+Design" alt="عمل 1" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110 opacity-70 group-hover:opacity-100">
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent flex items-end p-6 translate-y-4 group-hover:translate-y-0 transition-transform">
                <h3 class="text-xl font-bold text-white">تصميم شعار مطعم</h3>
            </div>
        </div>

        <div class="group relative overflow-hidden rounded-2xl border border-white/10 h-64 bg-gray-800">
            <img src="https://via.placeholder.com/600x400/111/0ea5e9?text=Social+Media" alt="عمل 2" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110 opacity-70 group-hover:opacity-100">
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent flex items-end p-6 translate-y-4 group-hover:translate-y-0 transition-transform">
                <h3 class="text-xl font-bold text-white">حملة إعلانية</h3>
            </div>
        </div>

        <div class="group relative overflow-hidden rounded-2xl border border-white/10 h-64 bg-gray-800">
            <img src="https://via.placeholder.com/600x400/111/0ea5e9?text=Identity" alt="عمل 3" class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110 opacity-70 group-hover:opacity-100">
            <div class="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent flex items-end p-6 translate-y-4 group-hover:translate-y-0 transition-transform">
                <h3 class="text-xl font-bold text-white">هوية بصرية لشركة</h3>
            </div>
        </div>
    </div>
    
    <div class="text-center mt-10">
        <a href="#" class="text-brand hover:text-white underline underline-offset-4 transition-colors">شاهد المزيد من الأعمال</a>
    </div>
</section>


<section id="contact" class="py-24 max-w-4xl mx-auto px-6 text-center">
    <h2 class="text-4xl md:text-5xl font-bold mb-8">هل لديك مشروع؟</h2>
    <p class="text-xl text-gray-300 mb-10 max-w-2xl mx-auto">
        أنا جاهز لتحويل فكرتك إلى واقع إبداعي. تواصل معي الآن لمناقشة التفاصيل والبدء في العمل.
    </p>
    
    <a href="https://wa.me/966500000000" target="_blank" class="inline-flex items-center bg-[#25D366] hover:bg-[#20bd5a] text-white px-8 py-4 rounded-full text-xl font-bold transition-transform hover:-translate-y-1 shadow-lg shadow-green-900/50">
        <span class="ml-2">تواصل عبر واتساب</span>
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="currentColor" viewBox="0 0 16 16">
            <path d="M13.601 2.326A7.854 7.854 0 0 0 7.994 0C3.627 0 .068 3.558.064 7.926c0 1.399.366 2.76 1.057 3.965L0 16l4.204-1.102a7.933 7.933 0 0 0 3.79.965h.004c4.368 0 7.926-3.558 7.93-7.93A7.898 7.898 0 0 0 13.6 2.326zM7.994 14.521a6.573 6.573 0 0 1-3.356-.92l-.24-.144-2.494.654.666-2.433-.156-.251a6.56 6.56 0 0 1-1.007-3.505c0-3.626 2.957-6.584 6.591-6.584a6.56 6.56 0 0 1 4.66 1.931 6.557 6.557 0 0 1 1.928 4.66c-.004 3.639-2.961 6.592-6.592 6.592z"/>
        </svg>
    </a>
</section>


<footer class="bg-black text-center py-8 border-t border-white/10">
    <p class="text-gray-500 text-sm">© 2025 Hashem. جميع الحقوق محفوظة.</p>
</footer>


<script>
// كود الجافاسكربت لتشغيل القائمة في الجوال
const btn = document.getElementById("mobile-menu-button");
const menu = document.getElementById("mobile-menu");

btn.addEventListener("click", () => {
    menu.classList.toggle("hidden");
});

// إغلاق القائمة عند الضغط على أي رابط
menu.querySelectorAll('a').forEach(link => {
    link.addEventListener('click', () => {
        menu.classList.add("hidden");
    });
});
</script>

</body>
</html>
