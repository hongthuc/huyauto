<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>HUY AUTO - Nội Thất, Phụ Kiện & Đồ Chơi Ô Tô Đà Nẵng | huyauto.com</title>
    <meta name="description" content="HUY AUTO Đà Nẵng - 141 Phạm Hùng, Hòa Xuân, Đà Nẵng. Chuyên lắp đặt màn hình Android ô tô, camera 360, độ loa, bọc ghế da, dán phim cách nhiệt, độ đèn bi Laser chính hãng. Hotline: 0933.823.435.">

    <!-- Ảnh Thumbnail (Logo HUY AUTO) khi chia sẻ đường link website -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://huyauto.com/">
    <meta property="og:title" content="HUY AUTO - Nội Thất, Phụ Kiện & Đồ Chơi Ô Tô Đà Nẵng">
    <meta property="og:description" content="Chuyên Màn hình Android, Camera 360, Độ Loa, Bọc Ghế Da, Phim Cách Nhiệt, Độ Đèn Ô Tô Chính Hãng tại 141 Phạm Hùng, Hòa Xuân, Đà Nẵng. Hotline: 0933.823.435.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w1000">
    <meta property="og:image:alt" content="Logo HUY AUTO Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w1000">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w200">

    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            red: '#C8102E',
                            redDark: '#9E0B22',
                            dark: '#14161A',
                            charcoal: '#1F2329',
                            gold: '#D4A037',
                            light: '#F6F7F9'
                        }
                    }
                }
            }
        }
    </script>

    <!-- Hàm dự phòng tải ảnh Google Drive đảm bảo ảnh luôn hiển thị -->
    <script>
        function gdriveUrl(id, size) {
            return 'https://lh3.googleusercontent.com/d/' + id + '=w' + (size || 800);
        }
        function handleDriveImgError(img, id, fallbackLabel) {
            var step = parseInt(img.getAttribute('data-err-step') || '0', 10);
            if (step === 0 && id) {
                img.setAttribute('data-err-step', '1');
                img.src = 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
            } else if (step === 1 && id) {
                img.setAttribute('data-err-step', '2');
                img.src = 'https://drive.google.com/uc?export=view&id=' + id;
            } else {
                img.onerror = null;
                var txt = encodeURIComponent(fallbackLabel || 'HUY AUTO');
                img.src = 'https://placehold.co/600x450/1F2329/FFFFFF?text=' + txt;
            }
        }
    </script>

    <style>
        /* Chống tràn viền tuyệt đối và không lệch sang phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            background-color: #FFFFFF;
            color: #222222;
            scroll-behavior: smooth;
        }

        /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, điện thoại căn giữa chuẩn */
        .huy-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .huy-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Thanh danh mục trên máy tính: gọn, chữ nhỏ, nằm liền 1 hàng (hoặc xuống hàng 2 nguyên cụm, không bao giờ ngắt dòng tên danh mục) */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px 6px;
            list-style: none;
            margin: 0;
            padding: 0;
        }
        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }
        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 11.5px;
            font-weight: 600;
            letter-spacing: 0.01em;
            padding: 10px 7px;
            color: #FFFFFF;
            text-decoration: none;
            transition: color 0.2s ease, background-color 0.2s ease;
        }
        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12px;
                padding: 11px 9px;
            }
        }
        @media (min-width: 1440px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 11px 11px;
            }
        }
        .desktop-nav-item:hover > .desktop-nav-link,
        .desktop-nav-link.active-nav {
            color: #FFD166;
        }
        .desktop-dropdown {
            display: none;
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-top: 2px solid #C8102E;
            border-radius: 0 0 6px 6px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.12);
            z-index: 60;
            padding: 6px 0;
        }
        .desktop-nav-item:hover > .desktop-dropdown {
            display: block;
        }
        .desktop-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 12.5px;
            color: #333333;
            text-decoration: none;
            white-space: normal;
            transition: background-color 0.15s ease, color 0.15s ease;
        }
        .desktop-dropdown a:hover {
            background-color: #FEF2F2;
            color: #C8102E;
        }

        /* Banner chuẩn tỷ lệ: Điện thoại 300x250 px, Máy tính 1920x1000 px */
        .hero-banner-shell {
            width: 100%;
            max-width: 100%;
            position: relative;
            overflow: hidden;
            border-radius: 8px;
            background-color: #14161A;
            aspect-ratio: 300 / 250;
        }
        @media (min-width: 768px) {
            .hero-banner-shell {
                aspect-ratio: 1920 / 1000;
            }
        }
        .banner-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
        }
        .banner-slide {
            width: 50%;
            height: 100%;
            position: relative;
            flex-shrink: 0;
            overflow: hidden;
        }

        /* Kiểu dáng chuẩn Flatsome UX Builder */
        .flatsome-section-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
            padding-bottom: 8px;
            position: relative;
        }
        .flatsome-section-title {
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: #14161A;
            position: relative;
            padding-bottom: 10px;
            margin-bottom: -10px;
            border-bottom: 2px solid #C8102E;
            line-height: 1.3;
        }
        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 17px;
            }
        }

        /* Thẻ sản phẩm Flatsome: chữ nhỏ chuẩn, không tràn chữ, không cắt chữ, % giảm giá góc trái trên */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #EAECEF;
            border-radius: 6px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            transition: box-shadow 0.22s ease, border-color 0.22s ease, transform 0.22s ease;
            height: 100%;
        }
        .flatsome-card:hover {
            border-color: #D1D5DB;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            transform: translateY(-2px);
        }
        .flatsome-img-box {
            position: relative;
            width: 100%;
            aspect-ratio: 1 / 1;
            background-color: #F9FAFB;
            overflow: hidden;
        }
        .flatsome-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }
        .flatsome-card:hover .flatsome-img-box img {
            transform: scale(1.04);
        }
        /* Badge % giảm giá chuẩn Flatsome ở góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: #C8102E;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(200, 16, 46, 0.35);
            pointer-events: none;
        }
        @media (min-width: 768px) {
            .flatsome-sale-badge {
                width: 42px;
                height: 42px;
                font-size: 12px;
            }
        }
        .flatsome-product-title {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #222222;
            word-break: break-word;
            overflow-wrap: anywhere;
            margin: 0;
        }
        @media (min-width: 768px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        /* Thanh cuộn ngang danh mục trên mobile mượt mà */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng rung nhẹ cho cụm nút liên hệ nổi */
        @keyframes softPulse {
            0% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0.45); }
            70% { box-shadow: 0 0 0 10px rgba(200, 16, 46, 0); }
            100% { box-shadow: 0 0 0 0 rgba(200, 16, 46, 0); }
        }
        .pulse-hotline {
            animation: softPulse 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-gray-800 antialiased">

    <!-- ==================== HEADER CHUẨN FLATSOME 2 HÀNG (KHÔNG CÓ NÚT GỌI NGAY, KHÔNG CÓ THANH UXBUILDER) ==================== -->
    <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-gray-200 w-full max-w-full">
        <!-- HÀNG TRÊN: Logo (gọn nhỏ) + Tìm kiếm + Giỏ hàng -->
        <div class="bg-white">
            <div class="huy-container py-2 md:py-2.5 flex items-center justify-between gap-2 md:gap-5">
                <!-- Nút menu mobile + Logo -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" id="mobileMenuOpenBtn" aria-label="Mở danh mục" class="lg:hidden flex items-center justify-center w-9 h-9 rounded-md border border-gray-200 text-brand-dark hover:bg-gray-100 transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>
                    <a href="#trang-chu" onclick="resetFilterAndHome(event)" class="flex items-center gap-2 shrink-0">
                        <img
                            src="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w400"
                            alt="Logo HUY AUTO"
                            onerror="handleDriveImgError(this, '1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc', 'HUY AUTO')"
                            class="h-9 sm:h-10 md:h-11 w-auto max-w-[120px] md:max-w-[155px] object-contain rounded"
                        >
                        <div class="hidden sm:flex flex-col leading-tight">
                            <span class="text-sm md:text-base font-extrabold tracking-tight text-brand-dark">HUY <span class="text-brand-red">AUTO</span></span>
                            <span class="text-[10px] text-gray-500 font-medium">huyauto.com</span>
                        </div>
                    </a>
                </div>

                <!-- Ô Tìm kiếm sản phẩm -->
                <form id="headerSearchForm" onsubmit="handleSearchSubmit(event)" class="flex-1 max-w-xl">
                    <div class="relative flex items-center w-full">
                        <input
                            type="text"
                            id="headerSearchInput"
                            placeholder="Tìm màn hình, camera, loa, phim cách nhiệt..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs md:text-sm bg-gray-50 border border-gray-300 rounded-md focus:outline-none focus:border-brand-red focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-0 top-0 h-9 md:h-10 w-9 md:w-10 flex items-center justify-center bg-brand-red hover:bg-brand-redDark text-white rounded-r-md transition">
                            <i class="fa-solid fa-magnifying-glass text-xs md:text-sm"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng -->
                <div class="flex items-center shrink-0">
                    <button type="button" onclick="openCartDrawer()" class="relative inline-flex items-center gap-2 h-9 md:h-10 px-2.5 md:px-3.5 rounded-md border border-gray-200 bg-gray-50 hover:border-brand-red hover:text-brand-red text-brand-dark transition">
                        <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
                        <span class="hidden md:inline text-xs font-semibold">Giỏ hàng</span>
                        <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 text-[11px] font-bold bg-brand-red text-white rounded-full">0</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- HÀNG DƯỚI (MÁY TÍNH): Danh mục trang web nằm gọn trên 1 hàng, không xuống dòng tên danh mục -->
        <nav class="hidden lg:block bg-brand-dark border-t border-gray-800 w-full">
            <div class="huy-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" onclick="resetFilterAndHome(event)" class="desktop-nav-link active-nav">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tat-ca-san-pham" onclick="filterByCategory('all')" class="desktop-nav-link">
                            SẢN PHẨM <i class="fa-solid fa-angle-down text-[10px] opacity-75"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-man-hinh-am-thanh" onclick="jumpToSection('cat-man-hinh-am-thanh')">Màn hình &amp; Âm thanh</a>
                            <a href="#cat-camera-an-toan" onclick="jumpToSection('cat-camera-an-toan')">Camera &amp; Thiết bị an toàn</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="jumpToSection('cat-noi-that-tien-nghi')">Nội thất &amp; Tiện nghi trong xe</a>
                            <a href="#cat-do-den-ngoai-that" onclick="jumpToSection('cat-do-den-ngoai-that')">Độ đèn &amp; Ngoại thất</a>
                            <a href="#dich-vu-lap-dat" onclick="jumpToSection('dich-vu-lap-dat')">Dịch vụ lắp đặt &amp; Độ xe</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-man-hinh-am-thanh" onclick="jumpToSection('cat-man-hinh-am-thanh')" class="desktop-nav-link">
                            Màn hình &amp; Âm thanh <i class="fa-solid fa-angle-down text-[10px] opacity-75"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('cat-man-hinh-am-thanh', 'Màn hình Android ô tô')">Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('cat-man-hinh-am-thanh', 'Android Box ô tô')">Android Box ô tô</a>
                            <a href="#cat-man-hinh-am-thanh" onclick="filterSubCategory('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh')">Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-camera-an-toan" onclick="jumpToSection('cat-camera-an-toan')" class="desktop-nav-link">
                            Camera &amp; Thiết bị an toàn <i class="fa-solid fa-angle-down text-[10px] opacity-75"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('cat-camera-an-toan', 'Camera hành trình')">Camera hành trình (Vietmap, 70mai...)</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('cat-camera-an-toan', 'Camera 360 độ ô tô')">Camera 360 độ ô tô</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('cat-camera-an-toan', 'Cảm biến áp suất lốp')">Cảm biến áp suất lốp (TPMS)</a>
                            <a href="#cat-camera-an-toan" onclick="filterSubCategory('cat-camera-an-toan', 'Cảm biến va chạm')">Cảm biến va chạm / Cảnh báo điểm mù</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-noi-that-tien-nghi" onclick="jumpToSection('cat-noi-that-tien-nghi')" class="desktop-nav-link">
                            Nội thất &amp; Tiện nghi trong xe <i class="fa-solid fa-angle-down text-[10px] opacity-75"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô')">Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('cat-noi-that-tien-nghi', 'Thảm lót sàn')">Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('cat-noi-that-tien-nghi', 'Độ trần sao')">Độ trần sao / Bọc trần da lộn</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('cat-noi-that-tien-nghi', 'Cửa hít tự động')">Cửa hít tự động / Cốp điện tự động</a>
                            <a href="#cat-noi-that-tien-nghi" onclick="filterSubCategory('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')">Đề nổ từ xa Smartkey</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#cat-do-den-ngoai-that" onclick="jumpToSection('cat-do-den-ngoai-that')" class="desktop-nav-link">
                            Độ đèn &amp; Ngoại thất <i class="fa-solid fa-angle-down text-[10px] opacity-75"></i>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('cat-do-den-ngoai-that', 'Độ đèn tăng sáng')">Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('cat-do-den-ngoai-that', 'Đèn LED nội thất')">Đèn LED nội thất (Ambient Light)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('cat-do-den-ngoai-that', 'Dán phim cách nhiệt')">Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                            <a href="#cat-do-den-ngoai-that" onclick="filterSubCategory('cat-do-den-ngoai-that', 'Phụ kiện trang trí')">Phụ kiện trang trí (Vè che mưa, bệ bước chân, ốp...)</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu-lap-dat" class="desktop-nav-link">Dịch vụ lắp đặt &amp; Độ xe</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (Lướt ngang mượt, gọn, dễ bấm) -->
        <div class="lg:hidden bg-brand-dark border-t border-gray-800 w-full overflow-hidden">
            <div class="flex items-center gap-1.5 px-2.5 py-2 overflow-x-auto no-scrollbar">
                <a href="#trang-chu" onclick="resetFilterAndHome(event)" class="shrink-0 whitespace-nowrap text-[11px] font-semibold px-2.5 py-1.5 rounded bg-brand-red text-white">Trang chủ</a>
                <a href="#cat-man-hinh-am-thanh" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Màn hình &amp; Âm thanh</a>
                <a href="#cat-camera-an-toan" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Camera &amp; An toàn</a>
                <a href="#cat-noi-that-tien-nghi" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Nội thất &amp; Tiện nghi</a>
                <a href="#cat-do-den-ngoai-that" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Độ đèn &amp; Ngoại thất</a>
                <a href="#dich-vu-lap-dat" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Dịch vụ độ xe</a>
                <a href="#tin-tuc" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Tin tức</a>
                <a href="#lien-he" class="shrink-0 whitespace-nowrap text-[11px] font-medium px-2.5 py-1.5 rounded bg-brand-charcoal text-gray-100">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER) ==================== -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/60 z-[70] hidden" onclick="closeMobileMenu()"></div>
    <aside id="mobileMenuDrawer" class="fixed top-0 left-0 h-full w-[84%] max-w-[320px] bg-white z-[80] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="flex items-center justify-between px-4 py-3 bg-brand-dark text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w240" alt="HUY AUTO" onerror="handleDriveImgError(this, '1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc', 'HUY AUTO')" class="h-8 w-auto object-contain rounded">
                <span class="font-bold text-sm">DANH MỤC HUY AUTO</span>
            </div>
            <button type="button" onclick="closeMobileMenu()" class="w-8 h-8 flex items-center justify-center rounded bg-white/10 text-white">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
            <a href="#trang-chu" onclick="closeMobileMenu(); resetFilterAndHome(event)" class="block px-3 py-2.5 font-semibold rounded hover:bg-red-50 hover:text-brand-red">TRANG CHỦ</a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-semibold rounded hover:bg-red-50 hover:text-brand-red">GIỚI THIỆU</a>

            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-1')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-left rounded hover:bg-gray-50">
                    <span>Màn hình &amp; Âm thanh</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500"></i>
                </button>
                <div id="sub-1" class="hidden pl-5 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('cat-man-hinh-am-thanh', 'Màn hình Android ô tô')" class="block py-1.5">• Màn hình Android ô tô (Zestech, OledPro, Gotech, Teyes...)</a>
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('cat-man-hinh-am-thanh', 'Android Box ô tô')" class="block py-1.5">• Android Box ô tô</a>
                    <a href="#cat-man-hinh-am-thanh" onclick="closeMobileMenu(); filterSubCategory('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh')" class="block py-1.5">• Độ loa &amp; Âm thanh (Loa Sub, loa cánh, amply, cách âm)</a>
                </div>
            </div>

            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-2')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-left rounded hover:bg-gray-50">
                    <span>Camera &amp; Thiết bị an toàn</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500"></i>
                </button>
                <div id="sub-2" class="hidden pl-5 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('cat-camera-an-toan', 'Camera hành trình')" class="block py-1.5">• Camera hành trình (Vietmap, 70mai...)</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('cat-camera-an-toan', 'Camera 360 độ ô tô')" class="block py-1.5">• Camera 360 độ ô tô</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('cat-camera-an-toan', 'Cảm biến áp suất lốp')" class="block py-1.5">• Cảm biến áp suất lốp (TPMS)</a>
                    <a href="#cat-camera-an-toan" onclick="closeMobileMenu(); filterSubCategory('cat-camera-an-toan', 'Cảm biến va chạm')" class="block py-1.5">• Cảm biến va chạm / Cảnh báo điểm mù</a>
                </div>
            </div>

            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-3')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-left rounded hover:bg-gray-50">
                    <span>Nội thất &amp; Tiện nghi trong xe</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500"></i>
                </button>
                <div id="sub-3" class="hidden pl-5 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô')" class="block py-1.5">• Bọc ghế da ô tô (Da Nappa, da công nghiệp, simili)</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('cat-noi-that-tien-nghi', 'Thảm lót sàn')" class="block py-1.5">• Thảm lót sàn (Thảm 360, thảm đúc TPE, thảm 5D/6D)</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('cat-noi-that-tien-nghi', 'Độ trần sao')" class="block py-1.5">• Độ trần sao / Bọc trần da lộn</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('cat-noi-that-tien-nghi', 'Cửa hít tự động')" class="block py-1.5">• Cửa hít tự động / Cốp điện tự động</a>
                    <a href="#cat-noi-that-tien-nghi" onclick="closeMobileMenu(); filterSubCategory('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey')" class="block py-1.5">• Đề nổ từ xa Smartkey</a>
                </div>
            </div>

            <div class="border-t border-gray-100 pt-1">
                <button type="button" onclick="toggleMobileSub('sub-4')" class="w-full flex items-center justify-between px-3 py-2.5 font-semibold text-left rounded hover:bg-gray-50">
                    <span>Độ đèn &amp; Ngoại thất</span>
                    <i class="fa-solid fa-chevron-down text-xs text-gray-500"></i>
                </button>
                <div id="sub-4" class="hidden pl-5 pb-1 space-y-1 text-xs text-gray-600">
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('cat-do-den-ngoai-that', 'Độ đèn tăng sáng')" class="block py-1.5">• Độ đèn tăng sáng (Bi Laser, Bi LED, Bi gầm)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('cat-do-den-ngoai-that', 'Đèn LED nội thất')" class="block py-1.5">• Đèn LED nội thất (Ambient Light)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('cat-do-den-ngoai-that', 'Dán phim cách nhiệt')" class="block py-1.5">• Dán phim cách nhiệt (3M, Llumar, Xpel, Ceramax...)</a>
                    <a href="#cat-do-den-ngoai-that" onclick="closeMobileMenu(); filterSubCategory('cat-do-den-ngoai-that', 'Phụ kiện trang trí')" class="block py-1.5">• Phụ kiện trang trí (Vè che mưa, bệ bước chân, ốp...)</a>
                </div>
            </div>

            <a href="#dich-vu-lap-dat" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-semibold border-t border-gray-100 hover:bg-red-50 hover:text-brand-red">Dịch vụ lắp đặt &amp; Độ xe</a>
            <a href="#hinh-anh-thuc-te" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-semibold hover:bg-red-50 hover:text-brand-red">Ảnh thi công thực tế</a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-semibold hover:bg-red-50 hover:text-brand-red">Tin tức</a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="block px-3 py-2.5 font-semibold hover:bg-red-50 hover:text-brand-red">Liên hệ &amp; Báo giá</a>
        </div>
        <div class="p-3 border-t border-gray-200 bg-gray-50 text-xs text-gray-600 space-y-1">
            <p class="font-semibold text-brand-dark"><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i>141 Phạm Hùng, Hòa Xuân, Đà Nẵng</p>
            <p class="font-semibold text-brand-red"><i class="fa-solid fa-phone mr-1.5"></i>Hotline/Zalo: 0933.823.435</p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH ==================== -->
    <main id="trang-chu" class="w-full max-w-full">

        <!-- ==================== BANNER TỰ TRƯỢT 2 ẢNH (3 GIÂY) - PC: 1920x1000 | MOBILE: 300x250 ==================== -->
        <section class="w-full py-2.5 md:py-4 bg-white">
            <div class="huy-container">
                <div id="heroBannerSlider" class="hero-banner-shell shadow-md select-none">
                    <div id="bannerTrack" class="banner-track">
                        <!-- SLIDE 1: Toàn bộ nội dung và chữ nằm gọn trong vùng an toàn, cách xa viền ảnh -->
                        <div class="banner-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1=w1920"
                                alt="Showroom HUY AUTO 141 Phạm Hùng Đà Nẵng"
                                onerror="handleDriveImgError(this, '1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1', 'HUY AUTO DA NANG')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <!-- Lớp phủ gradient giúp chữ tương phản cao và sắc nét -->
                            <div class="absolute inset-0 bg-gradient-to-r from-black/85 via-black/65 to-black/35"></div>
                            <!-- Vùng nội dung cách xa viền ảnh trên cả điện thoại (300x250) và máy tính (1920x1000) -->
                            <div class="relative z-10 h-full w-full flex flex-col justify-center px-9 py-6 sm:px-14 md:px-20 lg:px-28 xl:px-36">
                                <div class="max-w-[92%] md:max-w-2xl lg:max-w-3xl space-y-2 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-amber-400">
                                        HUY AUTO — 141 PHẠM HÙNG, HÒA XUÂN, ĐÀ NẴNG
                                    </p>
                                    <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                                        NÂNG CẤP NỘI THẤT &amp; PHỤ KIỆN Ô TÔ CHÍNH HÃNG
                                    </h1>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                        Chuyên Màn hình Android, Camera 360, Độ Loa, Bọc Ghế Da Nappa, Độ Đèn Bi Laser &amp; Phim Cách Nhiệt 3M chuẩn kỹ thuật.
                                    </p>
                                    <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#tat-ca-san-pham" class="inline-flex items-center gap-1.5 bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold px-3.5 py-2 md:px-6 md:py-3 rounded-md transition">
                                            <span>XEM SẢN PHẨM</span>
                                            <i class="fa-solid fa-arrow-right text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] md:text-sm font-semibold px-3.5 py-2 md:px-6 md:py-3 rounded-md transition">
                                            <span>NHẬN BÁO GIÁ</span>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- SLIDE 2: Kích thước bằng hệt Slide 1, nội dung nằm gọn và cách xa viền ảnh -->
                        <div class="banner-slide">
                            <img
                                src="https://lh3.googleusercontent.com/d/18VRXwlFzWFYBSw88uk86dsxTw1pfBbLp=w1920"
                                alt="Dịch vụ độ xe chuyên nghiệp tại HUY AUTO Đà Nẵng"
                                onerror="handleDriveImgError(this, '18VRXwlFzWFYBSw88uk86dsxTw1pfBbLp', 'DO XE HUY AUTO')"
                                class="absolute inset-0 w-full h-full object-cover object-center"
                            >
                            <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/88 via-brand-dark/70 to-black/35"></div>
                            <div class="relative z-10 h-full w-full flex flex-col justify-center px-9 py-6 sm:px-14 md:px-20 lg:px-28 xl:px-36">
                                <div class="max-w-[92%] md:max-w-2xl lg:max-w-3xl space-y-2 md:space-y-4">
                                    <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-widest uppercase text-red-400">
                                        ƯU ĐÃI LẮP ĐẶT TRỌN GÓI TẠI ĐÀ NẴNG
                                    </p>
                                    <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-snug">
                                        LẮP ĐẶT CẮM ZIN 100% — BẢO HÀNH ĐIỆN TỬ DÀI HẠN
                                    </h2>
                                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-gray-200 leading-relaxed max-w-xl">
                                        Đội ngũ kỹ thuật viên tay nghề cao, thi công tỉ mỉ, không cắt trích dây điện zin xe. Tư vấn miễn phí qua Hotline 0933.823.435.
                                    </p>
                                    <div class="pt-1 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                        <a href="#dich-vu-lap-dat" class="inline-flex items-center gap-1.5 bg-brand-red hover:bg-brand-redDark text-white text-[11px] md:text-sm font-bold px-3.5 py-2 md:px-6 md:py-3 rounded-md transition">
                                            <span>DỊCH VỤ ĐỘ XE</span>
                                            <i class="fa-solid fa-wrench text-[10px] md:text-xs"></i>
                                        </a>
                                        <a href="https://zalo.me/0933823435" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-white text-brand-dark hover:bg-gray-100 text-[11px] md:text-sm font-bold px-3.5 py-2 md:px-6 md:py-3 rounded-md transition">
                                            <span>TƯ VẤN ZALO</span>
                                        </a>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Nút điều hướng banner nhỏ gọn nằm sát mép ngoài vùng an toàn -->
                    <button type="button" onclick="prevBanner()" aria-label="Slide trước" class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                    </button>
                    <button type="button" onclick="nextBanner()" aria-label="Slide sau" class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition">
                        <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                    </button>

                    <!-- Chấm chỉ báo slide -->
                    <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                        <button type="button" onclick="goToBanner(0)" id="bannerDot0" aria-label="Banner 1" class="w-6 h-2 rounded-full bg-brand-red transition-all"></button>
                        <button type="button" onclick="goToBanner(1)" id="bannerDot1" aria-label="Banner 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== KẾT QUẢ TÌM KIẾM (CHỈ HIỂN THỊ KHI KHÁCH TÌM KIẾM) ==================== -->
        <section id="searchResultsSection" class="hidden py-5 bg-brand-light border-y border-gray-200">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 id="searchResultsTitle" class="flatsome-section-title">KẾT QUẢ TÌM KIẾM</h2>
                    <button type="button" onclick="clearSearch()" class="text-xs font-semibold text-brand-red hover:underline">
                        <i class="fa-solid fa-xmark mr-1"></i>Đóng tìm kiếm
                    </button>
                </div>
                <div id="searchResultsGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC SẢN PHẨM CHÍNH TRÊN TRANG CHỦ ==================== -->
        <div id="tat-ca-san-pham" class="py-4 md:py-6 space-y-8 md:space-y-11">

            <!-- DANH MỤC 1: MÀN HÌNH & ÂM THANH -->
            <section id="cat-man-hinh-am-thanh" class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">MÀN HÌNH &amp; ÂM THANH</h2>
                    <div class="hidden md:flex items-center gap-1.5 flex-wrap">
                        <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'all', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-semibold rounded bg-brand-red text-white">Tất cả</button>
                        <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Màn hình Android ô tô', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Màn hình Android ô tô</button>
                        <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Android Box ô tô', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Android Box ô tô</button>
                        <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Độ loa &amp; Âm thanh</button>
                    </div>
                </div>
                <!-- Bộ lọc phụ cho điện thoại -->
                <div class="flex md:hidden items-center gap-1.5 overflow-x-auto no-scrollbar pb-3">
                    <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'all', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-semibold rounded bg-brand-red text-white">Tất cả</button>
                    <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Màn hình Android ô tô', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Màn hình Android</button>
                    <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Android Box ô tô', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Android Box</button>
                    <button type="button" onclick="renderCategoryProducts('cat-man-hinh-am-thanh', 'Độ loa & Âm thanh', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Độ loa &amp; Âm thanh</button>
                </div>
                <div id="grid-cat-man-hinh-am-thanh" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 2: CAMERA & THIẾT BỊ AN TOÀN -->
            <section id="cat-camera-an-toan" class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">CAMERA &amp; THIẾT BỊ AN TOÀN</h2>
                    <div class="hidden md:flex items-center gap-1.5 flex-wrap">
                        <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'all', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-semibold rounded bg-brand-red text-white">Tất cả</button>
                        <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Camera hành trình', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Camera hành trình</button>
                        <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Camera 360 độ ô tô', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Camera 360 độ</button>
                        <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Cảm biến áp suất lốp', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Cảm biến áp suất lốp</button>
                        <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Cảm biến va chạm', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Cảm biến va chạm</button>
                    </div>
                </div>
                <div class="flex md:hidden items-center gap-1.5 overflow-x-auto no-scrollbar pb-3">
                    <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'all', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-semibold rounded bg-brand-red text-white">Tất cả</button>
                    <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Camera hành trình', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Cam hành trình</button>
                    <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Camera 360 độ ô tô', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Camera 360</button>
                    <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Cảm biến áp suất lốp', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Áp suất lốp TPMS</button>
                    <button type="button" onclick="renderCategoryProducts('cat-camera-an-toan', 'Cảm biến va chạm', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Cảm biến va chạm</button>
                </div>
                <div id="grid-cat-camera-an-toan" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 3: NỘI THẤT & TIỆN NGHI TRONG XE -->
            <section id="cat-noi-that-tien-nghi" class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">NỘI THẤT &amp; TIỆN NGHI TRONG XE</h2>
                    <div class="hidden md:flex items-center gap-1.5 flex-wrap">
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'all', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-semibold rounded bg-brand-red text-white">Tất cả</button>
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Bọc ghế da</button>
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Thảm lót sàn', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Thảm lót sàn</button>
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Độ trần sao', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Độ trần sao</button>
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Cửa hít tự động', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Cửa hít / Cốp điện</button>
                        <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Smartkey</button>
                    </div>
                </div>
                <div class="flex md:hidden items-center gap-1.5 overflow-x-auto no-scrollbar pb-3">
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'all', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-semibold rounded bg-brand-red text-white">Tất cả</button>
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Bọc ghế da ô tô', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Bọc ghế da</button>
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Thảm lót sàn', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Thảm lót sàn</button>
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Độ trần sao', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Trần sao</button>
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Cửa hít tự động', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Cửa hít</button>
                    <button type="button" onclick="renderCategoryProducts('cat-noi-that-tien-nghi', 'Đề nổ từ xa Smartkey', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Smartkey</button>
                </div>
                <div id="grid-cat-noi-that-tien-nghi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>

            <!-- DANH MỤC 4: ĐỘ ĐÈN & NGOẠI THẤT -->
            <section id="cat-do-den-ngoai-that" class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">ĐỘ ĐÈN &amp; NGOẠI THẤT</h2>
                    <div class="hidden md:flex items-center gap-1.5 flex-wrap">
                        <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'all', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-semibold rounded bg-brand-red text-white">Tất cả</button>
                        <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Độ đèn tăng sáng', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Độ đèn tăng sáng</button>
                        <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Đèn LED nội thất', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">LED nội thất</button>
                        <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Dán phim cách nhiệt', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Phim cách nhiệt</button>
                        <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Phụ kiện trang trí', this)" class="sub-tab-btn px-2.5 py-1 text-xs font-medium rounded bg-gray-100 hover:bg-gray-200 text-gray-700">Phụ kiện trang trí</button>
                    </div>
                </div>
                <div class="flex md:hidden items-center gap-1.5 overflow-x-auto no-scrollbar pb-3">
                    <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'all', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-semibold rounded bg-brand-red text-white">Tất cả</button>
                    <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Độ đèn tăng sáng', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Độ đèn Bi Laser</button>
                    <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Đèn LED nội thất', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">LED Ambient</button>
                    <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Dán phim cách nhiệt', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Phim cách nhiệt</button>
                    <button type="button" onclick="renderCategoryProducts('cat-do-den-ngoai-that', 'Phụ kiện trang trí', this)" class="sub-tab-btn shrink-0 px-2.5 py-1 text-[11px] font-medium rounded bg-gray-100 text-gray-700">Phụ kiện trang trí</button>
                </div>
                <div id="grid-cat-do-den-ngoai-that" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 md:gap-4"></div>
            </section>
        </div>

        <!-- ==================== DỊCH VỤ LẮP ĐẶT & ĐỘ XE ==================== -->
        <section id="dich-vu-lap-dat" class="py-8 md:py-10 bg-brand-light border-y border-gray-200">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">DỊCH VỤ LẮP ĐẶT &amp; ĐỘ XE CHUYÊN NGHIỆP</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand-red hover:underline whitespace-nowrap">Đặt lịch lắp đặt <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center bg-white p-4 md:p-6 rounded-lg border border-gray-200">
                    <div class="lg:col-span-5">
                        <div class="aspect-[16/10] w-full rounded-md overflow-hidden bg-gray-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz=w1000"
                                alt="Dịch vụ lắp đặt và độ xe tại HUY AUTO Đà Nẵng"
                                onerror="handleDriveImgError(this, '14brMmXnyYxL__j_eKB6ISLpzq8jbh7Hz', 'DICH VU DO XE')"
                                class="w-full h-full object-cover"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3">
                        <h3 class="text-lg md:text-xl font-bold text-brand-dark">Thi Công Nâng Cấp &amp; Độ Xe Chuẩn Kỹ Thuật Tại Đà Nẵng</h3>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed">
                            HUY AUTO trực tiếp tư vấn, lắp đặt và nâng cấp phụ kiện cho mọi dòng xe phổ thông đến xe sang và xe điện VinFast. Mọi hạng mục đều sử dụng giắc cắm zin theo xe, căn chỉnh chuẩn thông số và bảo hành điện tử chính hãng.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1 text-xs md:text-sm">
                            <div class="flex items-start gap-2.5 p-2.5 rounded bg-brand-light">
                                <i class="fa-solid fa-screwdriver-wrench text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Lắp đặt màn hình, Camera 360</p>
                                    <p class="text-xs text-gray-500">Cắm giắc zin 100%, căn chỉnh chuẩn góc nhìn</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-2.5 rounded bg-brand-light">
                                <i class="fa-solid fa-lightbulb text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Độ đèn Bi Laser / LED Nội thất</p>
                                    <p class="text-xs text-gray-500">Ánh sáng bám đường, không chói mắt, đăng kiểm tốt</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-2.5 rounded bg-brand-light">
                                <i class="fa-solid fa-volume-high text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Độ loa, Sub, Cách âm chống ồn</p>
                                    <p class="text-xs text-gray-500">Căn chỉnh DSP chuyên sâu theo gu nghe nhạc</p>
                                </div>
                            </div>
                            <div class="flex items-start gap-2.5 p-2.5 rounded bg-brand-light">
                                <i class="fa-solid fa-car-side text-brand-red mt-0.5"></i>
                                <div>
                                    <p class="font-semibold text-brand-dark">Bọc ghế da, Phim cách nhiệt, Cửa hít</p>
                                    <p class="text-xs text-gray-500">Thi công phòng sạch, thẩm mỹ sắc nét từng chi tiết</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== GIỚI THIỆU CỬA HÀNG HUY AUTO (ẢNH CỬA HÀNG THỰC TẾ) ==================== -->
        <section id="gioi-thieu" class="py-8 md:py-10 bg-white">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">GIỚI THIỆU HUY AUTO ĐÀ NẴNG</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
                    <div class="lg:col-span-6 space-y-3">
                        <h3 class="text-lg md:text-2xl font-extrabold text-brand-dark leading-snug">
                            HUY AUTO — Trung Tâm Nội Thất, Phụ Kiện &amp; Đồ Chơi Xe Hơi Uy Tín Tại Đà Nẵng
                        </h3>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed">
                            Tọa lạc tại <strong>141 Phạm Hùng, Hòa Xuân, Đà Nẵng</strong>, <strong>HUY AUTO (huyauto.com)</strong> là địa chỉ tin cậy được đông đảo chủ xe tại Đà Nẵng và khu vực Miền Trung lựa chọn khi cần nâng cấp tiện nghi, an toàn và thẩm mỹ cho xế yêu.
                        </p>
                        <p class="text-xs md:text-sm text-gray-600 leading-relaxed">
                            Chúng tôi phân phối và lắp đặt chính hãng các thương hiệu hàng đầu như <strong>Zestech, OledPro, Gotech, Teyes, TexPad, Vietmap, 70mai, Audison, Rainbow, X-Light, 3M, Kata, Kardo</strong> với giá niêm yết minh bạch, chính sách bảo hành 1 đổi 1 rõ ràng và hỗ trợ kỹ thuật tận tâm.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="p-3 rounded-md bg-brand-light border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-red">100%</p>
                                <p class="text-[11px] font-medium text-gray-600">Hàng chính hãng</p>
                            </div>
                            <div class="p-3 rounded-md bg-brand-light border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-red">5.0★</p>
                                <p class="text-[11px] font-medium text-gray-600">Đánh giá khách hàng</p>
                            </div>
                            <div class="p-3 rounded-md bg-brand-light border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-red">24T</p>
                                <p class="text-[11px] font-medium text-gray-600">Bảo hành điện tử</p>
                            </div>
                            <div class="p-3 rounded-md bg-brand-light border border-gray-200 text-center">
                                <p class="text-lg font-extrabold text-brand-red">ZIN</p>
                                <p class="text-[11px] font-medium text-gray-600">Cắm giắc an toàn</p>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-6 grid grid-cols-2 gap-3">
                        <div class="rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1', 'Mặt tiền cửa hàng HUY AUTO - 141 Phạm Hùng, Hòa Xuân, Đà Nẵng')">
                            <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1=w900"
                                    alt="Cửa hàng HUY AUTO 141 Phạm Hùng Đà Nẵng"
                                    onerror="handleDriveImgError(this, '1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1', 'SHOWROOM HUY AUTO')"
                                    class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                                >
                            </div>
                            <p class="p-2 text-[11px] md:text-xs font-medium text-gray-700 bg-gray-50 text-center">Showroom HUY AUTO - 141 Phạm Hùng</p>
                        </div>
                        <div class="rounded-lg overflow-hidden border border-gray-200 cursor-pointer group" onclick="openLightbox('18VRXwlFzWFYBSw88uk86dsxTw1pfBbLp', 'Không gian thi công & trưng bày sản phẩm tại HUY AUTO Đà Nẵng')">
                            <div class="aspect-[4/3] w-full overflow-hidden bg-gray-100">
                                <img
                                    src="https://lh3.googleusercontent.com/d/18VRXwlFzWFYBSw88uk86dsxTw1pfBbLp=w900"
                                    alt="Khu vực lắp đặt HUY AUTO Đà Nẵng"
                                    onerror="handleDriveImgError(this, '18VRXwlFzWFYBSw88uk86dsxTw1pfBbLp', 'XUONG LAP DAT HUY AUTO')"
                                    class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                                >
                            </div>
                            <p class="p-2 text-[11px] md:text-xs font-medium text-gray-700 bg-gray-50 text-center">Khu vực thi công &amp; trưng bày sản phẩm</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== HÌNH ẢNH THI CÔNG THỰC TẾ (10 ẢNH TỪ KHÁCH HÀNG) ==================== -->
        <section id="hinh-anh-thuc-te" class="py-8 md:py-10 bg-brand-light border-y border-gray-200">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">HÌNH ẢNH THI CÔNG THỰC TẾ TẠI HUY AUTO</h2>
                    <span class="text-xs text-gray-500 hidden sm:inline">Bấm vào ảnh để phóng to</span>
                </div>
                <div id="realGalleryGrid" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-5 gap-2.5 md:gap-3"></div>
            </div>
        </section>

        <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
        <section id="tin-tuc" class="py-8 md:py-10 bg-white">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">TIN TỨC &amp; KINH NGHIỆM NÂNG CẤP XE</h2>
                </div>
                <div id="blogGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- ==================== FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ ==================== -->
        <section id="form-bao-gia" class="py-8 md:py-10 bg-brand-dark text-white">
            <div class="huy-container">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <p class="text-xs font-bold uppercase tracking-widest text-amber-400">TƯ VẤN MIỄN PHÍ 24/7</p>
                        <h2 class="text-xl md:text-2xl font-extrabold leading-snug">YÊU CẦU TƯ VẤN &amp; NHẬN BÁO GIÁ NHANH</h2>
                        <p class="text-xs md:text-sm text-gray-300 leading-relaxed">
                            Quý khách vui lòng để lại thông tin dòng xe và hạng mục muốn nâng cấp. Kỹ thuật viên HUY AUTO sẽ liên hệ gửi bảng giá chi tiết kèm chương trình ưu đãi mới nhất trong vòng 5 phút.
                        </p>
                        <ul class="space-y-2 text-xs md:text-sm text-gray-200 pt-1">
                            <li><i class="fa-solid fa-check text-brand-red mr-2"></i>Tư vấn đúng nhu cầu, đúng đời xe, không phát sinh chi phí.</li>
                            <li><i class="fa-solid fa-check text-brand-red mr-2"></i>Miễn phí công lắp đặt trọn gói tại 141 Phạm Hùng, Đà Nẵng.</li>
                            <li><i class="fa-solid fa-check text-brand-red mr-2"></i>Hotline / Zalo hỗ trợ trực tiếp: <strong class="text-amber-400">0933.823.435</strong></li>
                        </ul>
                    </div>
                    <div class="lg:col-span-7">
                        <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="bg-white text-gray-800 p-4 md:p-6 rounded-lg shadow-lg space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="quoteName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="quoteName" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-xs md:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                                </div>
                                <div>
                                    <label for="quotePhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="quotePhone" required placeholder="Ví dụ: 0933 823 435" class="w-full h-10 px-3 text-xs md:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="quoteCar" class="block text-xs font-semibold text-gray-700 mb-1">Dòng xe &amp; Đời xe</label>
                                    <input type="text" id="quoteCar" placeholder="Ví dụ: Mazda CX-5 2024, VinFast VF5..." class="w-full h-10 px-3 text-xs md:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red">
                                </div>
                                <div>
                                    <label for="quoteService" class="block text-xs font-semibold text-gray-700 mb-1">Hạng mục quan tâm</label>
                                    <select id="quoteService" class="w-full h-10 px-3 text-xs md:text-sm border border-gray-300 rounded-md bg-white focus:outline-none focus:border-brand-red">
                                        <option value="Màn hình Android & Android Box">Màn hình Android &amp; Android Box</option>
                                        <option value="Độ loa & Âm thanh ô tô">Độ loa &amp; Âm thanh ô tô</option>
                                        <option value="Camera hành trình & Camera 360">Camera hành trình &amp; Camera 360</option>
                                        <option value="Cảm biến áp suất lốp / Cảm biến va chạm">Cảm biến áp suất lốp / Va chạm</option>
                                        <option value="Bọc ghế da & Thảm lót sàn">Bọc ghế da &amp; Thảm lót sàn</option>
                                        <option value="Độ trần sao / Cửa hít / Smartkey">Độ trần sao / Cửa hít / Smartkey</option>
                                        <option value="Độ đèn tăng sáng / LED nội thất">Độ đèn tăng sáng / LED nội thất</option>
                                        <option value="Dán phim cách nhiệt & Phụ kiện trang trí">Dán phim cách nhiệt &amp; Phụ kiện</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label for="quoteNote" class="block text-xs font-semibold text-gray-700 mb-1">Yêu cầu thêm</label>
                                <textarea id="quoteNote" rows="2" placeholder="Ghi chú nhu cầu lắp đặt hoặc thời gian dự kiến ghé cửa hàng..." class="w-full p-3 text-xs md:text-sm border border-gray-300 rounded-md focus:outline-none focus:border-brand-red"></textarea>
                            </div>
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                <button type="submit" class="w-full sm:w-auto px-6 py-2.5 bg-brand-red hover:bg-brand-redDark text-white font-bold text-xs md:text-sm rounded-md transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>GỬI YÊU CẦU BÁO GIÁ
                                </button>
                                <span id="quoteFeedback" class="text-xs font-semibold text-green-600 hidden"></span>
                            </div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
        <section id="lien-he" class="py-8 md:py-10 bg-brand-light border-t border-gray-200">
            <div class="huy-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">BẢN ĐỒ CHỈ ĐƯỜNG &amp; FANPAGE HUY AUTO</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                    <!-- CỘT TRÁI: ẢNH / BẢN ĐỒ GOOGLE MAPS TRỰC TIẾP -->
                    <div class="lg:col-span-7 bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-map-location-dot text-brand-red text-base"></i>
                                <span class="font-bold text-xs md:text-sm text-brand-dark">HUY AUTO — 141 Phạm Hùng, Hòa Xuân, Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=HUY+AUTO+141+Ph%E1%BA%A1m+H%C3%B9ng,+H%C3%B2a+Xu%C3%A2n,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener" class="text-xs font-semibold text-brand-red hover:underline">
                                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
                            </a>
                        </div>
                        <div class="w-full h-[320px] md:h-[380px] bg-gray-100">
                            <iframe
                                title="Bản đồ Google Maps HUY AUTO 141 Phạm Hùng, Hòa Xuân, Đà Nẵng"
                                src="https://maps.google.com/maps?q=141%20Ph%E1%BA%A1m%20H%C3%B9ng%2C%20H%C3%B2a%20Xu%C3%A2n%2C%20C%E1%BA%A9m%20L%E1%BB%87%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                class="w-full h-full border-0"
                                loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade"
                                allowfullscreen
                            ></iframe>
                        </div>
                    </div>

                    <!-- CỘT PHẢI: FANPAGE FACEBOOK HUY AUTO -->
                    <div class="lg:col-span-5 bg-white rounded-lg border border-gray-200 overflow-hidden flex flex-col">
                        <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                                <span class="font-bold text-xs md:text-sm text-brand-dark">FANPAGE CHÍNH THỨC</span>
                            </div>
                            <a href="https://www.facebook.com/Huyauto.Noithatoto.Dannang.vn/" target="_blank" rel="noopener" class="text-xs font-semibold text-[#1877F2] hover:underline">
                                Theo dõi trang <i class="fa-solid fa-arrow-up-right-from-square ml-1"></i>
                            </a>
                        </div>
                        <!-- Thẻ Fanpage trực quan kết hợp khung nhúng Facebook Page Plugin -->
                        <div class="p-3.5 flex-1 flex flex-col justify-between gap-3">
                            <!-- Card mô phỏng Fanpage luôn hiển thị đẹp kể cả khi trình duyệt chặn iframe Facebook -->
                            <div class="rounded-md overflow-hidden border border-gray-200 bg-gray-50">
                                <div class="relative h-32 w-full overflow-hidden">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1=w800"
                                        alt="Ảnh bìa Fanpage HUY AUTO Đà Nẵng"
                                        onerror="handleDriveImgError(this, '1R7Dza72JaYLTW7g4Myl1Bs04_8DZ_jU1', 'FANPAGE HUY AUTO')"
                                        class="w-full h-full object-cover"
                                    >
                                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                                    <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                                        <img
                                            src="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w200"
                                            alt="Avatar Fanpage HUY AUTO"
                                            onerror="handleDriveImgError(this, '1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc', 'HUY AUTO')"
                                            class="w-12 h-12 rounded-md border-2 border-white bg-white object-contain p-0.5 shrink-0"
                                        >
                                        <div class="min-w-0 text-white">
                                            <p class="font-bold text-sm truncate">HUY AUTO - Nội Thất Ô Tô Đà Nẵng</p>
                                            <p class="text-[11px] text-gray-200 truncate">141 Phạm Hùng, Hòa Xuân, Đà Nẵng • 0933.823.435</p>
                                        </div>
                                    </div>
                                </div>
                                <div class="p-3 bg-white flex flex-wrap items-center justify-between gap-2">
                                    <span class="text-xs text-gray-600"><i class="fa-solid fa-star text-amber-400 mr-1"></i>Đánh giá 5.0/5 • Cập nhật thi công mỗi ngày</span>
                                    <a href="https://www.facebook.com/Huyauto.Noithatoto.Dannang.vn/" target="_blank" rel="noopener" class="inline-flex items-center gap-1.5 bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold px-3 py-1.5 rounded transition">
                                        <i class="fa-brands fa-facebook-f"></i>
                                        <span>Xem Fanpage</span>
                                    </a>
                                </div>
                            </div>

                            <!-- Khung Facebook Page Plugin chính thức -->
                            <div class="w-full overflow-hidden rounded-md border border-gray-100 bg-gray-50 flex justify-center">
                                <iframe
                                    title="Fanpage Facebook HUY AUTO Đà Nẵng"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2FHuyauto.Noithatoto.Dannang.vn%2F&tabs=&width=450&height=130&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full h-[135px] border-0 overflow-hidden"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-brand-dark text-gray-300 border-t-4 border-brand-red w-full">
        <div class="huy-container py-8 md:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
                <!-- Cột 1: Thông tin thương hiệu -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img
                            src="https://lh3.googleusercontent.com/d/1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc=w300"
                            alt="Logo HUY AUTO"
                            onerror="handleDriveImgError(this, '1355KvgHHwXbG2o8dUYSuD81u3xuWuQAc', 'HUY AUTO')"
                            class="h-10 w-auto bg-white rounded p-1 object-contain"
                        >
                        <div>
                            <p class="text-white font-extrabold text-base leading-none">HUY AUTO</p>
                            <p class="text-[11px] text-amber-400 mt-0.5">huyauto.com</p>
                        </div>
                    </div>
                    <p class="text-xs leading-relaxed text-gray-400">
                        Trung tâm nâng cấp nội thất, phụ kiện và đồ chơi xe hơi chính hãng tại Đà Nẵng. Cam kết chất lượng, giá tốt và bảo hành uy tín.
                    </p>
                    <ul class="space-y-1.5 text-xs">
                        <li><i class="fa-solid fa-location-dot text-brand-red w-4"></i>141 Phạm Hùng, Hòa Xuân, Đà Nẵng</li>
                        <li><i class="fa-solid fa-phone text-brand-red w-4"></i>Hotline/Zalo: <a href="tel:0933823435" class="text-white font-semibold hover:text-amber-400">0933.823.435</a></li>
                        <li><i class="fa-solid fa-globe text-brand-red w-4"></i>Website: <span class="text-white">huyauto.com</span></li>
                        <li><i class="fa-solid fa-clock text-brand-red w-4"></i>Giờ làm việc: 07:30 – 19:00 (Thứ 2 – Chủ Nhật)</li>
                    </ul>
                </div>

                <!-- Cột 2: Danh mục sản phẩm -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider mb-3 pb-2 border-b border-gray-700">DANH MỤC SẢN PHẨM</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#cat-man-hinh-am-thanh" class="hover:text-white transition">Màn hình &amp; Âm thanh</a></li>
                        <li><a href="#cat-camera-an-toan" class="hover:text-white transition">Camera &amp; Thiết bị an toàn</a></li>
                        <li><a href="#cat-noi-that-tien-nghi" class="hover:text-white transition">Nội thất &amp; Tiện nghi trong xe</a></li>
                        <li><a href="#cat-do-den-ngoai-that" class="hover:text-white transition">Độ đèn &amp; Ngoại thất</a></li>
                        <li><a href="#dich-vu-lap-dat" class="hover:text-white transition">Dịch vụ lắp đặt &amp; Độ xe</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider mb-3 pb-2 border-b border-gray-700">CHÍNH SÁCH &amp; HỖ TRỢ</h4>
                    <ul class="space-y-2 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu về HUY AUTO</a></li>
                        <li><a href="#hinh-anh-thuc-te" class="hover:text-white transition">Hình ảnh thi công thực tế</a></li>
                        <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Kinh nghiệm độ xe</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-white transition">Đăng ký nhận báo giá nhanh</a></li>
                        <li><a href="#lien-he" class="hover:text-white transition">Chỉ đường đến Showroom</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối mạng xã hội -->
                <div>
                    <h4 class="text-white font-bold text-xs uppercase tracking-wider mb-3 pb-2 border-b border-gray-700">KẾT NỐI VỚI HUY AUTO</h4>
                    <p class="text-xs text-gray-400 mb-3">Theo dõi Fanpage và nhắn Zalo để xem video lắp đặt thực tế và nhận ưu đãi hàng tháng.</p>
                    <div class="flex items-center gap-2.5">
                        <a href="https://www.facebook.com/Huyauto.Noithatoto.Dannang.vn/" target="_blank" rel="noopener" aria-label="Facebook HUY AUTO" class="w-9 h-9 rounded-md bg-[#1877F2] hover:opacity-90 text-white flex items-center justify-center transition">
                            <i class="fa-brands fa-facebook-f"></i>
                        </a>
                        <a href="https://zalo.me/0933823435" target="_blank" rel="noopener" aria-label="Zalo HUY AUTO" class="w-9 h-9 rounded-md bg-[#0068FF] hover:opacity-90 text-white flex items-center justify-center font-bold text-xs transition">
                            Zalo
                        </a>
                        <a href="tel:0933823435" aria-label="Gọi Hotline HUY AUTO" class="w-9 h-9 rounded-md bg-brand-red hover:opacity-90 text-white flex items-center justify-center transition">
                            <i class="fa-solid fa-phone"></i>
                        </a>
                    </div>
                </div>
            </div>
        </div>
        <div class="bg-black/40 py-3 border-t border-gray-800">
            <div class="huy-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] text-gray-400 text-center">
                <p>&copy; 2026 <strong class="text-white">HUY AUTO (huyauto.com)</strong> — Nội Thất &amp; Phụ Kiện Ô Tô Đà Nẵng.</p>
                <p>141 Phạm Hùng, Hòa Xuân, Đà Nẵng • Hotline: 0933.823.435</p>
            </div>
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE) ==================== -->
    <div class="fixed right-3 bottom-4 z-50 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0933823435" target="_blank" rel="noopener" title="Nhắn Zalo HUY AUTO" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-blue-700 text-white rounded-full shadow-lg p-1.5 md:px-3.5 md:py-2 transition">
            <span class="w-9 h-9 md:w-7 md:h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="hidden md:inline text-xs font-bold pr-1">Chat Zalo</span>
        </a>
        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/Huyauto.Noithatoto.Dannang.vn/" target="_blank" rel="noopener" title="Fanpage Facebook HUY AUTO" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-blue-800 text-white rounded-full shadow-lg p-1.5 md:px-3.5 md:py-2 transition">
            <span class="w-9 h-9 md:w-7 md:h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="hidden md:inline text-xs font-bold pr-1">Facebook</span>
        </a>
        <!-- Nút Hotline -->
        <a href="tel:0933823435" title="Gọi Hotline 0933.823.435" class="pulse-hotline group flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-lg p-1.5 md:px-3.5 md:py-2 transition">
            <span class="w-9 h-9 md:w-7 md:h-7 rounded-full bg-white text-brand-red flex items-center justify-center shrink-0">
                <i class="fa-solid fa-phone-volume text-sm"></i>
            </span>
            <span class="hidden md:inline text-xs font-bold pr-1">0933.823.435</span>
        </a>
    </div>

    <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM ==================== -->
    <div id="productModal" class="fixed inset-0 z-[90] hidden items-center justify-center bg-black/65 p-3">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="productModalBody" class="p-4 md:p-6"></div>
        </div>
    </div>

    <!-- ==================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/60 z-[85] hidden" onclick="closeCartDrawer()"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[90%] max-w-[380px] bg-white z-[95] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl">
        <div class="px-4 py-3 bg-brand-dark text-white flex items-center justify-between">
            <h3 class="font-bold text-sm"><i class="fa-solid fa-cart-shopping mr-2 text-brand-red"></i>GIỎ HÀNG CỦA BẠN</h3>
            <button type="button" onclick="closeCartDrawer()" class="w-8 h-8 rounded bg-white/10 hover:bg-white/20 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>
        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
        <div class="p-4 border-t border-gray-200 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span>Tạm tính:</span>
                <span id="cartTotalPrice" class="text-brand-red text-base">0₫</span>
            </div>
            <form id="cartOrderForm" onsubmit="handleCartCheckout(event)" class="space-y-2">
                <input type="text" id="checkoutName" required placeholder="Họ tên của bạn *" class="w-full h-9 px-3 text-xs border border-gray-300 rounded focus:outline-none focus:border-brand-red">
                <input type="tel" id="checkoutPhone" required placeholder="Số điện thoại đặt hàng *" class="w-full h-9 px-3 text-xs border border-gray-300 rounded focus:outline-none focus:border-brand-red">
                <button type="submit" class="w-full py-2.5 bg-brand-red hover:bg-brand-redDark text-white font-bold text-xs rounded transition">
                    ĐẶT LỊCH LẮP ĐẶT / MUA HÀNG
                </button>
            </form>
            <p id="checkoutFeedback" class="text-xs font-semibold text-green-600 hidden"></p>
        </div>
    </aside>

    <!-- ==================== MODAL PHÓNG TO ẢNH THỰC TẾ (LIGHTBOX) ==================== -->
    <div id="lightboxModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-black/85 p-3" onclick="closeLightbox()">
        <div class="max-w-4xl w-full relative" onclick="event.stopPropagation()">
            <button type="button" onclick="closeLightbox()" class="absolute -top-10 right-0 text-white hover:text-brand-red text-xl px-2 py-1">
                <i class="fa-solid fa-xmark"></i> Đóng
            </button>
            <img id="lightboxImg" src="" alt="Ảnh thực tế HUY AUTO" class="w-full max-h-[80vh] object-contain rounded-md bg-black">
            <p id="lightboxCaption" class="text-center text-xs md:text-sm text-gray-200 mt-2.5"></p>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-[95] hidden items-center justify-center bg-black/65 p-3">
        <div class="bg-white rounded-lg max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" class="sticky top-3 float-right mr-3 mt-3 z-10 w-8 h-8 rounded-full bg-gray-100 hover:bg-brand-red hover:text-white flex items-center justify-center transition">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="articleModalBody" class="p-5 md:p-6"></div>
        </div>
    </div>

    <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
    <div id="toastBox" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-[110] hidden bg-brand-dark text-white text-xs md:text-sm font-medium px-4 py-2.5 rounded-md shadow-xl border-l-4 border-brand-red"></div>

    <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /* -------------------- 1. DANH SÁCH SẢN PHẨM CHUẨN THEO YÊU CẦU -------------------- */
        const PRODUCTS = [
            // ===== MÀN HÌNH & ÂM THANH =====
            {
                id: 'p1',
                name: 'Màn Hình Z100 Zestech',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                oldPrice: 8400000,
                price: 7400000,
                warranty: 'Bảo hành chính hãng 24 tháng (1 đổi 1 trong 12 tháng)',
                desc: 'Màn hình Android Zestech Z100 cấu hình mượt mà, điều khiển giọng nói Kiki thông minh, tích hợp dẫn đường cảnh báo tốc độ, chia đôi màn hình đa nhiệm và cắm giắc zin 100% theo xe.'
            },
            {
                id: 'p2',
                name: 'Màn Hình DVD Android OledPro A3 PlaTinum',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1tZC9e54fy_V52g31HKq3MqvNLmComkRC',
                oldPrice: 5500000,
                price: 4800000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Màn hình DVD Android OledPro A3 Platinum tấm nền QLED sắc nét, kết nối 4G LTE, hỗ trợ ra lệnh giọng nói tiếng Việt, giải trí YouTube không quảng cáo và kết nối camera lùi, cảm biến áp suất lốp.'
            },
            {
                id: 'p3',
                name: 'Màn hình ô tô thông minh Gotech G3',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '14rvKFzdePxGGwnTkt-nEpg1_Q_9NoPvF',
                oldPrice: 8500000,
                price: 7500000,
                warranty: 'Bảo hành 24 tháng 1 đổi 1',
                desc: 'Màn hình ô tô thông minh Gotech G3 sở hữu trợ lý ảo Gotech Assistant & Kiki, giao diện hiện đại, chip 8 nhân mạnh mẽ, kết nối Apple CarPlay không dây và tích hợp hệ sinh thái an toàn.'
            },
            {
                id: 'p4',
                name: 'Màn Hình Teyes CC4 Pro',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Màn hình Android ô tô',
                imgId: '1TaiIihAQVy2N-zHEvZw99XhYloiNvsxv',
                oldPrice: 16900000,
                price: 14900000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Màn hình cao cấp Teyes CC4 Pro với màn hình độ phân giải siêu nét 2K, chip âm thanh DSP đỉnh cao, cảm biến con quay hồi chuyển 3D mô phỏng chuyển động xe chân thực và tốc độ xử lý vượt trội.'
            },
            {
                id: 'p5',
                name: 'Android Box Texpad TP650 Plus',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Android Box ô tô',
                imgId: '1lzzCpPziESmFucaObp6M-ZVho3eYKE8q',
                oldPrice: 7800000,
                price: 6500000,
                warranty: 'Bảo hành chính hãng 24 tháng (1 đổi 1)',
                desc: 'Android Box Texpad TP650 Plus biến màn hình zin có Apple CarPlay thành màn hình Android thông minh chỉ bằng 1 thao tác cắm cổng USB, giữ nguyên hệ thống nguyên bản của xe.'
            },
            {
                id: 'p6',
                name: 'Loa Sub ô tô Audison APBX 10DS',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Độ loa & Âm thanh',
                imgId: '1H3diUFgbZoVctUdN1hFFoMQdDNXvrvdT',
                oldPrice: 9500000,
                price: 8500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Loa Sub hơi cao cấp Audison APBX 10DS đến từ Ý, thiết kế thùng kín nhỏ gọn tối ưu không gian cốp, mang lại dải âm trầm sâu, chắc và uy lực cho khoang nội thất ô tô.'
            },
            {
                id: 'p7',
                name: 'Loa cánh Rainbow SL C6.2',
                category: 'cat-man-hinh-am-thanh',
                categoryName: 'Màn hình & Âm thanh',
                subCategory: 'Độ loa & Âm thanh',
                imgId: '1lFGu32Ejw8_AWZ4Ip2LHSZwxm7kz-GNt',
                oldPrice: 8900000,
                price: 7900000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Bộ loa cánh phân tần 2 đường tiếng Rainbow SL C6.2 thương hiệu Đức, tái tạo âm thanh chi tiết, trung âm ngọt ngào, treble trong trẻo, lắp đặt gọn gàng vào vị trí zin của cánh cửa.'
            },

            // ===== CAMERA & THIẾT BỊ AN TOÀN =====
            {
                id: 'p8',
                name: 'Camera hành trình Vietmap S720',
                category: 'cat-camera-an-toan',
                categoryName: 'Camera & Thiết bị an toàn',
                subCategory: 'Camera hành trình',
                imgId: '1rJTqf-IudE7Z-I9PNF_d9SloT7XOeYuR',
                oldPrice: 3990000,
                price: 3590000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                desc: 'Camera hành trình Vietmap S720 ghi hình kép trước 4K siêu nét & sau Full HD, cảnh báo biển báo giao thông và camera phạt nguội bằng giọng nói, kết nối WiFi tốc độ cao.'
            },
            {
                id: 'p9',
                name: 'Camera hành trình 70mai A800SE SpeedEye',
                category: 'cat-camera-an-toan',
                categoryName: 'Camera & Thiết bị an toàn',
                subCategory: 'Camera hành trình',
                imgId: '1y7tzFaEj9B0_47ZOA7vFBUIIRW_DzdW-',
                oldPrice: 3490000,
                price: 2990000,
                warranty: 'Bảo hành chính hãng 12 tháng',
                desc: 'Camera hành trình 70mai A800SE SpeedEye ghi hình sắc nét ngày và đêm, tích hợp GPS hiển thị tốc độ, cảnh báo ADAS an toàn và giám sát đỗ xe 24/7.'
            },
            {
                id: 'p10',
                name: 'Camera 360 ô tô TexPad Zone 4 Plus',
                category: 'cat-camera-an-toan',
                categoryName: 'Camera & Thiết bị an toàn',
                subCategory: 'Camera 360 độ ô tô',
                imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                oldPrice: 16500000,
                price: 13800000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Camera 360 TexPad Zone 4 Plus với 4 mắt Sony góc rộng hiển thị toàn cảnh xung quanh xe, xóa hoàn toàn điểm mù, ghi hành trình 4 phía và cắm giắc zin an toàn cho mọi dòng xe.'
            },
            {
                id: 'p11',
                name: 'Cảm Biến Áp Suất Lốp Ô Tô TexPad TX900',
                category: 'cat-camera-an-toan',
                categoryName: 'Camera & Thiết bị an toàn',
                subCategory: 'Cảm biến áp suất lốp',
                imgId: '1grVSNuxtImpuFVIvnDrUikuaaJ00GA2Q',
                oldPrice: 2900000,
                price: 2400000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Cảm biến áp suất lốp van trong TexPad TX900 đo áp suất và nhiệt độ 4 bánh chính xác theo thời gian thực, cảnh báo tức thì khi lốp non hơi hoặc quá nhiệt giúp lái xe an toàn trên mọi cung đường.'
            },
            {
                id: 'p12',
                name: 'Cảm biến lùi TexPad Zone 3 Sensor',
                category: 'cat-camera-an-toan',
                categoryName: 'Camera & Thiết bị an toàn',
                subCategory: 'Cảm biến va chạm',
                imgId: '1QrWiXWd-GC15sU3o5Y8jpiheFbtMyVTp',
                oldPrice: 2500000,
                price: 1950000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Hệ thống cảm biến va chạm / cảm biến lùi TexPad Zone 3 Sensor phát hiện chướng ngại vật chính xác bằng sóng siêu âm, phát âm thanh cảnh báo khoảng cách giúp đỗ xe dễ dàng trong không gian hẹp.'
            },

            // ===== NỘI THẤT & TIỆN NGHI TRONG XE =====
            {
                id: 'p13',
                name: 'Bọc Ghế Da Ô Tô Nappa',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Bọc ghế da ô tô',
                imgId: '1gHpjY5t6n2WyMBIHO5VSk-S3-QT46akc',
                oldPrice: 9500000,
                price: 8200000,
                warranty: 'Bảo hành 36 tháng không bong tróc',
                desc: 'Bọc ghế da Nappa cao cấp mềm mịn, thoáng khí, không mùi hôi, may đo ôm khít form ghế nguyên bản với đa dạng màu sắc sang trọng giúp nâng tầm đẳng cấp khoang nội thất.'
            },
            {
                id: 'p14',
                name: 'Bọc ghế da công nghiệp cho ô tô',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Bọc ghế da ô tô',
                imgId: '1Nb5-cO3brIj2ezYl0DM2FeToraLmQPUN',
                oldPrice: 6200000,
                price: 5400000,
                warranty: 'Bảo hành 24 tháng',
                desc: 'Bọc ghế da công nghiệp loại 1 bền bỉ, chống thấm nước, dễ dàng vệ sinh, chi phí hợp lý và đường may sắc nét theo đúng form xe 4 chỗ, 5 chỗ, 7 chỗ.'
            },
            {
                id: 'p15',
                name: 'Thảm Lót Sàn ô tô Kata',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Thảm lót sàn',
                imgId: '1lg3cEcllr-CQMEXT4vCo3EIiejl74Ip2',
                oldPrice: 2390000,
                price: 1990000,
                warranty: 'Bảo hành chính hãng 18 tháng',
                desc: 'Thảm lót sàn ô tô KATA làm từ hạt nhựa PVC nguyên sinh an toàn tuyệt đối, không mùi, chống trơn trượt, chống nước 100% và cắt CNC chuẩn xác từng milimet theo từng dòng xe.'
            },
            {
                id: 'p16',
                name: 'Thảm lót sàn ô tô Kardo',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Thảm lót sàn',
                imgId: '1AWSosI9HzvhRmlz5FkRY0CCtgurHa-A6',
                oldPrice: 2490000,
                price: 2150000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Thảm đúc khuôn 3D TPE Kardo tràn viền bảo vệ tối đa nỉ sàn, chịu nhiệt tốt, không cong vênh, cực kỳ dễ xịt rửa sạch sẽ chỉ trong vài phút.'
            },
            {
                id: 'p17',
                name: 'Led trần sao rơi (360 bóng)',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Độ trần sao',
                imgId: '1DG7Gt4dP9Zhkc4D1NexfMX48CtneVjOA',
                oldPrice: 7500000,
                price: 6500000,
                warranty: 'Bảo hành 24 tháng',
                desc: 'Độ trần sao rơi 360 sợi quang lung linh với hiệu ứng sao băng đổi màu 64 sắc độ điều khiển qua App điện thoại, mang phong cách khoang lái xe siêu sang vào xế yêu của bạn.'
            },
            {
                id: 'p18',
                name: 'Cửa hít ô tô tự động Master Door',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Cửa hít tự động',
                imgId: '1Yu_EACTGqjhRSOd1hFlC5PZKncWrW1nW',
                oldPrice: 13500000,
                price: 11800000,
                warranty: 'Bảo hành chính hãng 36 tháng',
                desc: 'Cửa hít tự động Master Door vận hành êm ái không gây tiếng ồn, cảm biến chống kẹt an toàn cho trẻ nhỏ, lắp đặt ngoàm zin theo từng hãng xe không độ chế.'
            },
            {
                id: 'p19',
                name: 'Smartkey Ô Tô DSmart - Chìa Khóa Thông Minh Thế Hệ Mới',
                category: 'cat-noi-that-tien-nghi',
                categoryName: 'Nội thất & Tiện nghi trong xe',
                subCategory: 'Đề nổ từ xa Smartkey',
                imgId: '16-iOHohmiLJS43Rglte04zGcrSRyZvlT',
                oldPrice: 4500000,
                price: 3800000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Bộ đề nổ từ xa Smartkey DSmart giúp khởi động điều hòa làm mát xe trước khi lên xe, tự động lock/unlock cửa khi lại gần hoặc rời xa, tích hợp mở cốp tiện lợi.'
            },

            // ===== ĐỘ ĐÈN & NGOẠI THẤT =====
            {
                id: 'p20',
                name: 'Đèn bi Laser Mini Xlight F+ Ultra',
                category: 'cat-do-den-ngoai-that',
                categoryName: 'Độ đèn & Ngoại thất',
                subCategory: 'Độ đèn tăng sáng',
                imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                oldPrice: 11800000,
                price: 10500000,
                warranty: 'Bảo hành chính hãng 24 tháng',
                desc: 'Đèn Bi Laser Mini X-Light F+ Ultra kích thước 1.8 inch nhỏ gọn lắp vừa mọi chóa hẹp, công suất Cos 45W / Pha 55W tích hợp nhân Laser chiếu xa vượt trội, mặt cắt sắc nét không chói xe đối diện.'
            },
            {
                id: 'p21',
                name: 'Bộ đèn LED khoang nội thất Ambient light V3 cao cấp',
                category: 'cat-do-den-ngoai-that',
                categoryName: 'Độ đèn & Ngoại thất',
                subCategory: 'Đèn LED nội thất',
                imgId: '1RyV6gmXqICgSLpfOFsGL2SHiPeZ6agkx',
                oldPrice: 3800000,
                price: 3200000,
                warranty: 'Bảo hành 18 tháng',
                desc: 'Bộ đèn LED nội thất Ambient Light V3 với 18 chi tiết chạy dọc taplo, 4 cánh cửa, hộc để cốc và gầm ghế, 64 màu sắc chuyển động theo điệu nhạc tùy chỉnh dễ dàng qua điện thoại.'
            },
            {
                id: 'p22',
                name: 'Phim Cách Nhiệt 3M CR20 Cho Kính Sườn Giữa Xe Ô Tô',
                category: 'cat-do-den-ngoai-that',
                categoryName: 'Độ đèn & Ngoại thất',
                subCategory: 'Dán phim cách nhiệt',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                oldPrice: 4200000,
                price: 3600000,
                warranty: 'Bảo hành điện tử 3M 10 năm',
                desc: 'Phim cách nhiệt quang học 3M Crystalline CR20 cản tia hồng ngoại đến 97%, chống tia UV 99.9%, đảm bảo sự riêng tư cho hàng ghế hành khách và giảm tải tối đa cho điều hòa mùa nắng Đà Nẵng.'
            },
            {
                id: 'p23',
                name: 'Vè che mưa xe Chevrolet Aveo (2011-2025) ABS cao cấp viền Inox',
                category: 'cat-do-den-ngoai-that',
                categoryName: 'Độ đèn & Ngoại thất',
                subCategory: 'Phụ kiện trang trí',
                imgId: '1ulCe8i9-TnMJLsFirqc7Wa8p4zA3Q61I',
                oldPrice: 550000,
                price: 450000,
                warranty: 'Bảo hành 12 tháng',
                desc: 'Bộ vè che mưa nhựa ABS đúc chuẩn form xe Chevrolet Aveo (2011-2025) kết hợp viền Inox sáng bóng, ngăn nước mưa tạt khi hé kính và tạo điểm nhấn sang trọng cho phần thân xe.'
            }
        ];

        /* -------------------- 2. DANH SÁCH 10 ẢNH THI CÔNG THỰC TẾ TẠI HUY AUTO -------------------- */
        const REAL_GALLERY = [
            { id: '1MNb6aSWUDnvmTpBsEkFSINoWqw-baB8F', caption: 'Thi công nâng cấp nội thất & thiết bị thông minh tại HUY AUTO' },
            { id: '1-cOVeygdnAjZKZh9qKAqkYu9_A0Oq5ZG', caption: 'Lắp đặt màn hình Android & Camera 360 sắc nét cắm giắc zin' },
            { id: '1zAxv0NsNXjnYdAxOqhk7UV7Vyu0G12i8', caption: 'Hoàn thiện phụ kiện nội thất & tiện nghi cao cấp' },
            { id: '1BGTBC42ViRdZ_x7rtrHaCT2MAGS8W1_3', caption: 'Đội ngũ kỹ thuật HUY AUTO kiểm tra chi tiết sau khi lắp đặt' },
            { id: '1rkxNAaXAOtlq8cc2EfadGJZhEwicVsaQ', caption: 'Nâng cấp hệ thống ánh sáng & ngoại thất chuyên nghiệp' },
            { id: '1k6BtZB1YwuObW0aXq4DTPIi4OwntG4rv', caption: 'Bọc ghế da, thảm lót sàn và chăm sóc khoang nội thất' },
            { id: '1n8yc-U7EmXg2r21HtTsMaFVM1-jthRQx', caption: 'Thi công độ âm thanh, loa cánh và loa Sub ô tô' },
            { id: '1joDyCJEgLyoIp4Sofge_dGFmTln2Y1V-', caption: 'Lắp đặt camera hành trình và cảm biến áp suất lốp chuẩn kỹ thuật' },
            { id: '1dVHP6XVChVjierGMDZE3IwHHKs0Kh0Jm', caption: 'Bàn giao xe hoàn thiện cho khách hàng tại 141 Phạm Hùng, Đà Nẵng' },
            { id: '152EvEMm724f4NKb5hm0b65odkey_FCYX', caption: 'Dự án nâng cấp toàn diện đồ chơi xe hơi tại HUY AUTO' }
        ];

        /* -------------------- 3. DANH MỤC CÁC BÀI VIẾT TRANG CHỦ -------------------- */
        const ARTICLES = [
            {
                id: 'art1',
                title: 'Kinh nghiệm chọn màn hình Android ô tô phù hợp nhu cầu tại Đà Nẵng',
                date: '10/12/2026',
                category: 'Tư vấn màn hình',
                imgId: '1LzU7l66kXTclnBLUJcEV1PgZ9s0lRwNg',
                excerpt: 'So sánh chi tiết Zestech Z100, OledPro A3 Platinum, Gotech G3 và Teyes CC4 Pro giúp chủ xe chọn đúng cấu hình với ngân sách hợp lý.',
                content: 'Khi nâng cấp màn hình Android cho ô tô, chủ xe cần quan tâm 4 yếu tố chính: độ phân giải tấm nền (IPS/QLED/2K), dung lượng RAM/ROM, hệ thống tản nhiệt và chế độ bảo hành điện tử. Nếu ưu tiên tính ổn định và mức giá dễ tiếp cận, OledPro A3 Platinum hay Zestech Z100 là lựa chọn tối ưu. Với nhu cầu xử lý đa nhiệm mượt mà và nghe nhạc chất lượng cao, Teyes CC4 Pro hoặc Gotech G3 sẽ mang lại trải nghiệm vượt trội. Tại HUY AUTO (141 Phạm Hùng, Đà Nẵng), mọi màn hình đều được lắp qua mặt dưỡng và bộ giắc zin 100%, không ảnh hưởng điện xe.'
            },
            {
                id: 'art2',
                title: 'Nên dán phim cách nhiệt 3M Crystalline loại nào cho mùa nắng Đà Nẵng?',
                date: '05/12/2026',
                category: 'Phim cách nhiệt',
                imgId: '1yTAntL8hY5wy3nkVgvMleeqsfP_MZVpV',
                excerpt: 'Tìm hiểu chỉ số cách nhiệt CR60, CR40, CR20 của dòng phim quang học 3M giúp khoang xe mát sâu và bảo vệ nội thất bền đẹp.',
                content: 'Khí hậu nắng nóng gay gắt tại Đà Nẵng khiến khoang xe nhanh chóng tăng nhiệt khi di chuyển hoặc đỗ ngoài trời. Dòng phim cách nhiệt quang học 3M Crystalline ứng dụng công nghệ 200 lớp phi kim loại giúp ngăn chặn tới 99.9% tia UV, cản nhiệt vượt trội mà không gây nhiễu sóng GPS hay thẻ thu phí không dừng. Combo tiêu chuẩn thường dùng CR60 cho kính lái để đảm bảo tầm nhìn ban đêm rõ nét, kết hợp CR20 cho kính sườn giữa và kính hậu để tăng sự riêng tư và cách nhiệt tối đa.'
            },
            {
                id: 'art3',
                title: 'Độ đèn Bi Laser Mini Xlight F+ Ultra có đăng kiểm được không?',
                date: '28/11/2026',
                category: 'Độ đèn tăng sáng',
                imgId: '1cJXv9u8ruNaqqHia9vMtct-HHPs81cwm',
                excerpt: 'Giải đáp quy định ánh sáng, mặt cắt chống chói và lợi ích khi nâng cấp Bi Laser Mini cho các dòng xe có chóa đèn hẹp.',
                content: 'Đèn Bi Laser Mini Xlight F+ Ultra được thiết kế chuyên biệt với đường kính lens chỉ 1.8 inch, dễ dàng lắp đặt chuẩn zin vào các hốc đèn hẹp của nhiều dòng xe đời mới mà không cần cắt phá chóa đèn. Khi căn chỉnh bằng bảng canh đèn chuẩn tại HUY AUTO, đường cắt ánh sáng Cos cực kỳ phẳng, gom sáng tốt vào mặt đường, tuyệt đối không gây chói mắt xe đi ngược chiều, đảm bảo an toàn khi đi đèo Hải Vân hoặc cao tốc ban đêm.'
            },
            {
                id: 'art4',
                title: 'Combo phụ kiện an toàn nên lắp ngay khi mới nhận xe ô tô',
                date: '20/11/2026',
                category: 'Kinh nghiệm lái xe',
                imgId: '1cVhdCOBPo1PBcysohPNzWues-typv640',
                excerpt: 'Top 4 trang bị thiết yếu: Camera hành trình cảnh báo tốc độ, Cảm biến áp suất lốp TPMS, Camera 360 và Thảm lót sàn chuẩn form.',
                content: 'Ngay sau khi nhận xe mới, chủ xe nên ưu tiên các trang bị hỗ trợ lái xe an toàn và giữ gìn nội thất: (1) Camera hành trình Vietmap S720 hoặc 70mai A800SE để ghi hình bằng chứng và cảnh báo tốc độ; (2) Cảm biến áp suất lốp van trong TexPad TX900 theo dõi tình trạng 4 lốp liên tục; (3) Camera 360 TexPad Zone 4 Plus xóa điểm mù khi đi phố đông hoặc lùi chuồng; (4) Thảm lót sàn đúc Kata/Kardo chống bám bẩn và mùi ẩm mốc.'
            }
        ];

        /* -------------------- 4. TIỆN ÍCH ĐỊNH DẠNG GIÁ & PHẦN TRĂM GIẢM GIÁ FLATSOME -------------------- */
        function formatVND(num) {
            return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }
        function calcDiscountPercent(oldPrice, price) {
            if (!oldPrice || oldPrice <= price) return 0;
            return Math.round(((oldPrice - price) / oldPrice) * 100);
        }

        /* -------------------- 5. TẠO THẺ SẢN PHẨM CHUẨN FLATSOME -------------------- */
        function createProductCardHTML(p) {
            const discount = calcDiscountPercent(p.oldPrice, p.price);
            const safeName = p.name.replace(/'/g, "\\'");
            return `
                <article class="flatsome-card group">
                    <div class="flatsome-img-box cursor-pointer" onclick="openProductModal('${p.id}')">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img
                            src="${gdriveUrl(p.imgId, 600)}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${p.imgId}', '${safeName}')"
                        >
                    </div>
                    <div class="p-2.5 md:p-3 flex-1 flex flex-col justify-between gap-2">
                        <div class="space-y-1">
                            <p class="text-[10px] uppercase tracking-wide text-gray-400 font-medium">${p.subCategory}</p>
                            <h3 class="flatsome-product-title cursor-pointer hover:text-brand-red transition" onclick="openProductModal('${p.id}')">
                                ${p.name}
                            </h3>
                        </div>
                        <div class="pt-1 border-t border-gray-100 space-y-2">
                            <div class="flex flex-wrap items-baseline gap-x-2 gap-y-0.5">
                                <span class="text-xs md:text-sm font-bold text-brand-red">${formatVND(p.price)}</span>
                                ${p.oldPrice > p.price ? `<span class="text-[11px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')" class="flex-1 py-1.5 px-2 bg-brand-dark hover:bg-brand-red text-white text-[11px] font-semibold rounded transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')" aria-label="Xem chi tiết" class="py-1.5 px-2.5 bg-gray-100 hover:bg-gray-200 text-gray-700 text-[11px] font-semibold rounded transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /* -------------------- 6. RENDER DANH MỤC SẢN PHẨM & LỌC DANH MỤC CON -------------------- */
        function renderCategoryProducts(categoryId, subCategory, clickedBtn) {
            const grid = document.getElementById('grid-' + categoryId);
            if (!grid) return;

            // Cập nhật trạng thái nút tab nếu bấm
            const section = document.getElementById(categoryId);
            if (section && clickedBtn) {
                section.querySelectorAll('.sub-tab-btn').forEach(btn => {
                    btn.classList.remove('bg-brand-red', 'text-white', 'font-semibold');
                    btn.classList.add('bg-gray-100', 'text-gray-700', 'font-medium');
                });
                clickedBtn.classList.remove('bg-gray-100', 'text-gray-700', 'font-medium');
                clickedBtn.classList.add('bg-brand-red', 'text-white', 'font-semibold');
            }

            const list = PRODUCTS.filter(p => {
                if (p.category !== categoryId) return false;
                if (!subCategory || subCategory === 'all') return true;
                return p.subCategory === subCategory;
            });

            grid.innerHTML = list.map(createProductCardHTML).join('');
        }

        function filterSubCategory(categoryId, subCategory) {
            renderCategoryProducts(categoryId, subCategory, null);
            const section = document.getElementById(categoryId);
            if (section) {
                section.querySelectorAll('.sub-tab-btn').forEach(btn => {
                    const txt = btn.textContent.trim().toLowerCase();
                    const match = (subCategory === 'all' && txt === 'tất cả') || btn.getAttribute('onclick')?.includes(subCategory);
                    if (match) {
                        btn.classList.remove('bg-gray-100', 'text-gray-700', 'font-medium');
                        btn.classList.add('bg-brand-red', 'text-white', 'font-semibold');
                    } else {
                        btn.classList.remove('bg-brand-red', 'text-white', 'font-semibold');
                        btn.classList.add('bg-gray-100', 'text-gray-700', 'font-medium');
                    }
                });
                section.scrollIntoView({ behavior: 'smooth', block: 'start' });
            }
        }

        function jumpToSection(sectionId) {
            renderCategoryProducts(sectionId, 'all', null);
            const el = document.getElementById(sectionId);
            if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        function filterByCategory(cat) {
            if (cat === 'all') {
                ['cat-man-hinh-am-thanh', 'cat-camera-an-toan', 'cat-noi-that-tien-nghi', 'cat-do-den-ngoai-that'].forEach(c => {
                    renderCategoryProducts(c, 'all', null);
                });
            }
        }

        function resetFilterAndHome(e) {
            if (e) e.preventDefault();
            clearSearch();
            filterByCategory('all');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        /* -------------------- 7. RENDER 10 ẢNH THỰC TẾ & 4 BÀI VIẾT TRANG CHỦ -------------------- */
        function renderRealGallery() {
            const grid = document.getElementById('realGalleryGrid');
            if (!grid) return;
            grid.innerHTML = REAL_GALLERY.map((item, idx) => `
                <div class="group relative aspect-[4/3] rounded-md overflow-hidden border border-gray-200 bg-gray-100 cursor-pointer" onclick="openLightbox('${item.id}', '${item.caption.replace(/'/g, "\\'")}')">
                    <img
                        src="${gdriveUrl(item.id, 600)}"
                        alt="${item.caption}"
                        loading="lazy"
                        onerror="handleDriveImgError(this, '${item.id}', 'ANH THUC TE ${idx + 1}')"
                        class="w-full h-full object-cover group-hover:scale-105 transition duration-300"
                    >
                    <div class="absolute inset-0 bg-black/0 group-hover:bg-black/30 transition flex items-center justify-center">
                        <span class="opacity-0 group-hover:opacity-100 w-9 h-9 rounded-full bg-white/90 text-brand-dark flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass-plus text-xs"></i>
                        </span>
                    </div>
                </div>
            `).join('');
        }

        function renderArticles() {
            const grid = document.getElementById('blogGrid');
            if (!grid) return;
            grid.innerHTML = ARTICLES.map(art => `
                <article class="bg-white border border-gray-200 rounded-lg overflow-hidden flex flex-col hover:shadow-md transition cursor-pointer" onclick="openArticleModal('${art.id}')">
                    <div class="aspect-[16/10] w-full overflow-hidden bg-gray-100">
                        <img
                            src="${gdriveUrl(art.imgId, 600)}"
                            alt="${art.title}"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '${art.imgId}', 'TIN TUC HUY AUTO')"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                        >
                    </div>
                    <div class="p-3.5 flex-1 flex flex-col justify-between gap-2">
                        <div class="space-y-1.5">
                            <div class="flex items-center justify-between text-[11px] text-gray-500">
                                <span class="font-semibold text-brand-red">${art.category}</span>
                                <span>${art.date}</span>
                            </div>
                            <h3 class="text-xs md:text-sm font-bold text-brand-dark leading-snug hover:text-brand-red transition">
                                ${art.title}
                            </h3>
                            <p class="text-xs text-gray-600 leading-relaxed">
                                ${art.excerpt}
                            </p>
                        </div>
                        <span class="inline-flex items-center gap-1 text-xs font-semibold text-brand-red pt-1">
                            Đọc chi tiết <i class="fa-solid fa-arrow-right text-[10px]"></i>
                        </span>
                    </div>
                </article>
            `).join('');
        }

        /* -------------------- 8. BANNER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT CẢM ỨNG) -------------------- */
        let currentBanner = 0;
        const totalBanners = 2;
        let bannerInterval = null;

        function updateBannerUI() {
            const track = document.getElementById('bannerTrack');
            if (track) {
                track.style.transform = `translateX(-${currentBanner * 50}%)`;
            }
            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById('bannerDot' + i);
                if (!dot) continue;
                if (i === currentBanner) {
                    dot.classList.remove('w-2.5', 'bg-white/60');
                    dot.classList.add('w-6', 'bg-brand-red');
                } else {
                    dot.classList.remove('w-6', 'bg-brand-red');
                    dot.classList.add('w-2.5', 'bg-white/60');
                }
            }
        }
        function nextBanner() {
            currentBanner = (currentBanner + 1) % totalBanners;
            updateBannerUI();
            resetBannerTimer();
        }
        function prevBanner() {
            currentBanner = (currentBanner - 1 + totalBanners) % totalBanners;
            updateBannerUI();
            resetBannerTimer();
        }
        function goToBanner(idx) {
            currentBanner = idx;
            updateBannerUI();
            resetBannerTimer();
        }
        function startBannerTimer() {
            stopBannerTimer();
            bannerInterval = setInterval(() => {
                currentBanner = (currentBanner + 1) % totalBanners;
                updateBannerUI();
            }, 3000); // Tự động trượt sau mỗi 3 giây
        }
        function stopBannerTimer() {
            if (bannerInterval) clearInterval(bannerInterval);
        }
        function resetBannerTimer() {
            startBannerTimer();
        }

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
        let touchStartX = 0;
        let touchEndX = 0;
        function initBannerTouch() {
            const slider = document.getElementById('heroBannerSlider');
            if (!slider) return;
            slider.addEventListener('mouseenter', stopBannerTimer);
            slider.addEventListener('mouseleave', startBannerTimer);
            slider.addEventListener('touchstart', (e) => {
                touchStartX = e.changedTouches[0].screenX;
                stopBannerTimer();
            }, { passive: true });
            slider.addEventListener('touchend', (e) => {
                touchEndX = e.changedTouches[0].screenX;
                const diff = touchStartX - touchEndX;
                if (Math.abs(diff) > 35) {
                    if (diff > 0) nextBanner();
                    else prevBanner();
                } else {
                    startBannerTimer();
                }
            }, { passive: true });
        }

        /* -------------------- 9. TÌM KIẾM SẢN PHẨM TRỰC TIẾP -------------------- */
        function handleSearchSubmit(e) {
            e.preventDefault();
            const q = (document.getElementById('headerSearchInput').value || '').trim().toLowerCase();
            if (!q) {
                clearSearch();
                return;
            }
            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.categoryName.toLowerCase().includes(q) ||
                p.subCategory.toLowerCase().includes(q) ||
                p.desc.toLowerCase().includes(q)
            );
            const section = document.getElementById('searchResultsSection');
            const title = document.getElementById('searchResultsTitle');
            const grid = document.getElementById('searchResultsGrid');

            section.classList.remove('hidden');
            title.textContent = `KẾT QUẢ TÌM KIẾM CHO "${q.toUpperCase()}" (${matched.length})`;
            if (matched.length === 0) {
                grid.innerHTML = `<div class="col-span-full py-8 text-center text-sm text-gray-500 bg-white rounded border border-gray-200">Không tìm thấy sản phẩm phù hợp. Quý khách vui lòng liên hệ Zalo <strong>0933.823.435</strong> để được tư vấn trực tiếp.</div>`;
            } else {
                grid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            section.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
        function clearSearch() {
            const input = document.getElementById('headerSearchInput');
            if (input) input.value = '';
            const section = document.getElementById('searchResultsSection');
            if (section) section.classList.add('hidden');
        }

        /* -------------------- 10. GIỎ HÀNG TƯƠNG TÁC -------------------- */
        let cart = [];

        function addToCart(productId) {
            const product = PRODUCTS.find(p => p.id === productId);
            if (!product) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...product, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${product.name}" vào giỏ hàng`);
        }

        function changeCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            updateCartUI();
        }

        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalPrice');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

            if (badge) badge.textContent = totalQty;
            if (totalEl) totalEl.textContent = formatVND(totalPrice);

            if (!container) return;
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="py-12 text-center text-gray-400 space-y-2">
                        <i class="fa-solid fa-cart-shopping text-3xl"></i>
                        <p class="text-xs">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-md border border-gray-200 bg-white">
                    <img src="${gdriveUrl(item.imgId, 200)}" alt="${item.name}" onerror="handleDriveImgError(this, '${item.imgId}', 'HUY AUTO')" class="w-14 h-14 object-cover rounded shrink-0 bg-gray-100">
                    <div class="flex-1 min-w-0 space-y-1">
                        <p class="text-xs font-semibold text-gray-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-brand-red">${formatVND(item.price)}</p>
                        <div class="flex items-center justify-between pt-0.5">
                            <div class="inline-flex items-center border border-gray-300 rounded overflow-hidden">
                                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 text-xs bg-gray-50 hover:bg-gray-200">-</button>
                                <span class="w-7 text-center text-xs font-semibold">${item.qty}</span>
                                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 text-xs bg-gray-50 hover:bg-gray-200">+</button>
                            </div>
                            <button type="button" onclick="removeFromCart('${item.id}')" class="text-[11px] text-gray-400 hover:text-brand-red">
                                <i class="fa-solid fa-trash"></i>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCartDrawer() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function handleCartCheckout(e) {
            e.preventDefault();
            const fb = document.getElementById('checkoutFeedback');
            if (cart.length === 0) {
                fb.textContent = 'Vui lòng chọn ít nhất 1 sản phẩm trước khi đặt hàng.';
                fb.classList.remove('hidden', 'text-green-600');
                fb.classList.add('text-brand-red');
                return;
            }
            const name = document.getElementById('checkoutName').value.trim();
            const phone = document.getElementById('checkoutPhone').value.trim();
            fb.textContent = `Cảm ơn ${name}! HUY AUTO đã nhận đơn hàng và sẽ gọi xác nhận qua số ${phone} trong ít phút.`;
            fb.classList.remove('hidden', 'text-brand-red');
            fb.classList.add('text-green-600');
            cart = [];
            updateCartUI();
            document.getElementById('cartOrderForm').reset();
            showToast('Đặt hàng thành công! HUY AUTO sẽ liên hệ ngay.');
        }

        /* -------------------- 11. MODAL CHI TIẾT SẢN PHẨM, LIGHTBOX, BÀI VIẾT & MOBILE MENU -------------------- */
        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = calcDiscountPercent(p.oldPrice, p.price);
            const body = document.getElementById('productModalBody');
            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative aspect-square rounded-md overflow-hidden bg-gray-100 border border-gray-200">
                        ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
                        <img src="${gdriveUrl(p.imgId, 900)}" alt="${p.name}" onerror="handleDriveImgError(this, '${p.imgId}', 'HUY AUTO')" class="w-full h-full object-cover">
                    </div>
                    <div class="space-y-3">
                        <p class="text-[11px] font-semibold uppercase text-gray-400">${p.categoryName} / ${p.subCategory}</p>
                        <h3 class="text-base md:text-lg font-bold text-brand-dark leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-lg md:text-xl font-extrabold text-brand-red">${formatVND(p.price)}</span>
                            ${p.oldPrice > p.price ? `<span class="text-xs md:text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
                        </div>
                        <p class="text-xs text-gray-600 leading-relaxed">${p.desc}</p>
                        <div class="p-2.5 rounded bg-brand-light border border-gray-200 text-xs space-y-1">
                            <p><i class="fa-solid fa-shield-halved text-brand-red mr-1.5"></i><strong>Bảo hành:</strong> ${p.warranty}</p>
                            <p><i class="fa-solid fa-location-dot text-brand-red mr-1.5"></i><strong>Lắp đặt tại:</strong> 141 Phạm Hùng, Hòa Xuân, Đà Nẵng</p>
                        </div>
                        <div class="flex flex-col sm:flex-row gap-2 pt-1">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal(); openCartDrawer();" class="flex-1 py-2.5 px-4 bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold rounded transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>THÊM VÀO GIỎ HÀNG
                            </button>
                            <a href="https://zalo.me/0933823435" target="_blank" rel="noopener" class="py-2.5 px-4 bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-bold rounded text-center transition">
                                TƯ VẤN ZALO
                            </a>
                        </div>
                    </div>
                </div>
            `;
            const modal = document.getElementById('productModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }
        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openLightbox(imgId, caption) {
            const img = document.getElementById('lightboxImg');
            img.setAttribute('data-err-step', '0');
            img.onerror = function () { handleDriveImgError(this, imgId, 'HUY AUTO'); };
            img.src = gdriveUrl(imgId, 1400);
            document.getElementById('lightboxCaption').textContent = caption || '';
            const modal = document.getElementById('lightboxModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }
        function closeLightbox() {
            const modal = document.getElementById('lightboxModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openArticleModal(articleId) {
            const art = ARTICLES.find(a => a.id === articleId);
            if (!art) return;
            document.getElementById('articleModalBody').innerHTML = `
                <p class="text-xs font-semibold text-brand-red uppercase">${art.category} • ${art.date}</p>
                <h3 class="text-lg md:text-xl font-bold text-brand-dark mt-1 mb-3">${art.title}</h3>
                <img src="${gdriveUrl(art.imgId, 900)}" alt="${art.title}" onerror="handleDriveImgError(this, '${art.imgId}', 'TIN TUC')" class="w-full max-h-72 object-cover rounded-md mb-4">
                <p class="text-sm text-gray-700 leading-relaxed mb-4">${art.content}</p>
                <div class="p-3 rounded bg-brand-light border border-gray-200 text-xs text-gray-700 flex flex-wrap items-center justify-between gap-2">
                    <span>Cần tư vấn chi tiết cho dòng xe của bạn?</span>
                    <a href="tel:0933823435" class="font-bold text-brand-red hover:underline"><i class="fa-solid fa-phone mr-1"></i>0933.823.435</a>
                </div>
            `;
            const modal = document.getElementById('articleModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }
        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function openMobileMenu() {
            document.getElementById('mobileMenuOverlay').classList.remove('hidden');
            document.getElementById('mobileMenuDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobileMenuOverlay').classList.add('hidden');
            document.getElementById('mobileMenuDrawer').classList.add('-translate-x-full');
        }
        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /* -------------------- 12. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ -------------------- */
        function handleQuoteSubmit(e) {
            e.preventDefault();
            const name = document.getElementById('quoteName').value.trim();
            const phone = document.getElementById('quotePhone').value.trim();
            const service = document.getElementById('quoteService').value;
            const feedback = document.getElementById('quoteFeedback');
            feedback.textContent = `Cảm ơn ${name}! HUY AUTO đã nhận yêu cầu báo giá "${service}" và sẽ liên hệ số ${phone} sớm nhất.`;
            feedback.classList.remove('hidden');
            document.getElementById('quoteRequestForm').reset();
            showToast('Đã gửi yêu cầu báo giá thành công!');
        }

        /* -------------------- 13. TOAST THÔNG BÁO -------------------- */
        let toastTimer = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            if (!box) return;
            box.textContent = msg;
            box.classList.remove('hidden');
            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('hidden');
            }, 2800);
        }

        /* -------------------- 14. KHỞI TẠO TOÀN BỘ TRANG -------------------- */
        document.addEventListener('DOMContentLoaded', () => {
            const openBtn = document.getElementById('mobileMenuOpenBtn');
            if (openBtn) openBtn.addEventListener('click', openMobileMenu);

            // Render toàn bộ 4 danh mục sản phẩm chính
            renderCategoryProducts('cat-man-hinh-am-thanh', 'all', null);
            renderCategoryProducts('cat-camera-an-toan', 'all', null);
            renderCategoryProducts('cat-noi-that-tien-nghi', 'all', null);
            renderCategoryProducts('cat-do-den-ngoai-that', 'all', null);

            // Render 10 ảnh thực tế & 4 bài viết tin tức
            renderRealGallery();
            renderArticles();

            // Cập nhật giỏ hàng và kích hoạt banner tự trượt 3 giây
            updateCartUI();
            updateBannerUI();
            initBannerTouch();
            startBannerTimer();
        });
    </script>
</body>
</html>
