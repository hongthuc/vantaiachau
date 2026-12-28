<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Vận Tải A Châu - Thuê Xe Tải & Chuyển Trọ Trọn Gói Đà Nẵng | vantaiachau.com</title>
  <meta name="description" content="Vận Tải A Châu Đà Nẵng chuyên cho thuê xe tải chở đồ 500kg - 2 tấn, chuyển trọ trọn gói A-Z, chuyển phòng trọ sinh viên giá rẻ, chuyển nhà chung cư, văn phòng và bốc xếp tháo lắp nội thất. Hotline: 0905.464.553.">

  <!-- Meta Thumbnail Chia Sẻ Liên Kết (Ảnh Logo Vận Tải A Châu) -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="https://vantaiachau.com/">
  <meta property="og:title" content="Vận Tải A Châu - Thuê Xe Tải & Chuyển Trọ Trọn Gói Đà Nẵng">
  <meta property="og:description" content="Dịch vụ thuê xe tải 500kg - 2 tấn, chuyển trọ sinh viên giá rẻ, chuyển nhà trọn gói A-Z uy tín tại Đà Nẵng. Gọi ngay: 0905.464.553.">
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w1200">
  <meta property="og:image:alt" content="Logo Vận Tải A Châu Đà Nẵng">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="Vận Tải A Châu - vantaiachau.com">
  <meta name="twitter:description" content="Thuê xe tải chở đồ & chuyển nhà trọn gói giá rẻ tại Đà Nẵng - 0905.464.553">
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w1200">
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w256">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Google Font: Inter (Chuẩn hiển thị tiếng Việt sắc nét theo phong cách Flatsome) -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

  <style>
    /* ============================================================
       BIẾN MÀU CHỦ ĐẠO (ĐỒNG BỘ MÀU LOGO VẬN TẢI A CHÂU - FLATSOME)
       Bạn có thể chỉnh nhanh 2 mã màu dưới đây trong Flatsome > Style > Colors
       ============================================================ */
    :root {
      --primary: #0B3B78;        /* Xanh dương đậm vận tải (Chủ đạo) */
      --primary-dark: #072854;   /* Xanh dương đậm nền banner / hover */
      --accent: #E65100;         /* Cam đỏ nổi bật (Giá giảm, nút hành động) */
      --accent-hover: #CC4600;
      --text-main: #222222;
      --text-muted: #555555;
      --border-light: #E5E7EB;
      --bg-soft: #F7F8FA;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--text-main);
      background-color: #FFFFFF;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      width: 100%;
      max-width: 100vw;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung giao diện: 98% chiều ngang màn hình trên máy tính, 100% không tràn viền trên điện thoại */
    .flatsome-wrap {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-wrap {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* ============================================================
       TIÊU ĐỀ MỤC CHUẨN THEME FLATSOME (Section Title Center)
       ============================================================ */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
      margin-bottom: 18px;
    }
    .flatsome-section-title::before,
    .flatsome-section-title::after {
      content: "";
      flex: 1;
      height: 2px;
      background: #E5E7EB;
      max-width: 160px;
    }
    .flatsome-section-title h2 {
      font-size: 16px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--primary);
      letter-spacing: 0.4px;
      text-align: center;
      margin: 0;
      line-height: 1.3;
    }
    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 20px;
      }
    }

    /* ============================================================
       MENU DANH MỤC (1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG TÊN DANH MỤC)
       ============================================================ */
    .nav-item-link {
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.2px;
      transition: color 0.2s ease, background-color 0.2s ease;
    }
    @media (min-width: 1280px) {
      .nav-item-link {
        font-size: 13px;
      }
    }

    /* Dropdown chuẩn Flatsome */
    .has-dropdown {
      position: relative;
    }
    .has-dropdown .dropdown-menu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 265px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 2px solid var(--accent);
      box-shadow: 0 12px 28px rgba(11, 59, 120, 0.14);
      border-radius: 0 0 8px 8px;
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }
    .has-dropdown:hover .dropdown-menu,
    .has-dropdown:focus-within .dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* ============================================================
       BANNER SLIDER CHUYÊN NGHIỆP:
       - Điện thoại: đúng tỷ lệ 300 × 250 px (6/5)
       - Máy tính: đúng tỷ lệ 1920 × 1000 px
       - Chữ nổi bật, nền đậm, cách xa viền, không mất chữ
       ============================================================ */
    .hero-slider-viewport {
      position: relative;
      width: 100%;
      overflow: hidden;
      border-radius: 10px;
      background-color: #061A36;
      aspect-ratio: 300 / 250; /* Tỷ lệ chuẩn 300x250 trên điện thoại */
    }
    @media (min-width: 768px) {
      .hero-slider-viewport {
        aspect-ratio: 1920 / 1000; /* Tỷ lệ chuẩn 1920x1000 trên máy tính */
        max-height: 76vh;          /* Giữ cân đối khi màn hình siêu rộng nhưng vẫn giữ 2 slide bằng nhau */
      }
    }
    .hero-slider-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.7s cubic-bezier(0.25, 0.85, 0.25, 1);
      will-change: transform;
    }
    .hero-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
      display: flex;
      align-items: center;
    }

    /* Lớp phủ nền đậm giúp chữ cực kỳ rõ nét */
    .hero-bg-overlay-1 {
      background: linear-gradient(125deg, rgba(5, 22, 48, 0.94) 0%, rgba(11, 59, 120, 0.88) 55%, rgba(7, 29, 61, 0.92) 100%);
    }
    .hero-bg-overlay-2 {
      background: linear-gradient(125deg, rgba(16, 24, 40, 0.94) 0%, rgba(11, 45, 92, 0.89) 55%, rgba(124, 45, 18, 0.88) 100%);
    }

    /* Khoảng cách an toàn từ viền banner vào nội dung chữ */
    .hero-inner-safe {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      padding: 20px 26px; /* Mobile: cách xa viền banner */
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    @media (min-width: 640px) {
      .hero-inner-safe {
        padding: 32px 52px;
      }
    }
    @media (min-width: 1024px) {
      .hero-inner-safe {
        padding: 48px 90px; /* Desktop: cách xa viền rõ rệt, cực sang */
      }
    }
    @media (min-width: 1280px) {
      .hero-inner-safe {
        padding: 56px 120px;
      }
    }

    /* ============================================================
       THẺ SẢN PHẨM / DỊCH VỤ CHUẨN FLATSOME
       - Ảnh tỷ lệ vuông / 4:3 sắc nét
       - Huy hiệu % giảm giá tròn ở góc trái bên trên chuẩn Flatsome
       - Tên sản phẩm chữ nhỏ gọn, không tràn, không mất chữ
       ============================================================ */
    .flatsome-card {
      background: #FFFFFF;
      border: 1px solid #EBECEF;
      border-radius: 8px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
    }
    .flatsome-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(11, 59, 120, 0.1);
      border-color: #CBD5E1;
    }
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: var(--accent);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 3px 8px rgba(230, 81, 0, 0.35);
      line-height: 1;
    }
    @media (min-width: 768px) {
      .flatsome-sale-badge {
        width: 42px;
        height: 42px;
        font-size: 12px;
        top: 10px;
        left: 10px;
      }
    }
    .flatsome-product-title {
      font-size: 12.5px;
      font-weight: 500;
      color: #1F2937;
      line-height: 1.4;
      word-break: break-word;
      overflow-wrap: break-word;
    }
    @media (min-width: 768px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    /* ============================================================
       NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE)
       ============================================================ */
    .floating-contacts {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    @media (min-width: 768px) {
      .floating-contacts {
        right: 20px;
        bottom: 26px;
        gap: 12px;
      }
    }
    .float-btn {
      position: relative;
      width: 46px;
      height: 46px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #FFFFFF;
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      text-decoration: none;
    }
    @media (min-width: 768px) {
      .float-btn {
        width: 50px;
        height: 50px;
      }
    }
    .float-btn:hover {
      transform: scale(1.08);
    }
    .float-btn-tooltip {
      display: none;
    }
    @media (min-width: 1024px) {
      .float-btn-tooltip {
        display: block;
        position: absolute;
        right: 60px;
        background: #111827;
        color: #FFFFFF;
        font-size: 12px;
        font-weight: 600;
        padding: 5px 10px;
        border-radius: 6px;
        white-space: nowrap;
        opacity: 0;
        pointer-events: none;
        transform: translateX(6px);
        transition: all 0.2s ease;
      }
      .float-btn:hover .float-btn-tooltip {
        opacity: 1;
        transform: translateX(0);
      }
    }

    @keyframes ringPulse {
      0% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(230, 81, 0, 0); }
      100% { box-shadow: 0 0 0 0 rgba(230, 81, 0, 0); }
    }
    .pulse-hotline {
      animation: ringPulse 2s infinite;
    }

    /* Ẩn thanh cuộn phụ trên thanh danh mục mobile nếu cần */
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
  </style>
</head>
<body>

  <!-- =================================================================
       HEADER CHUẨN FLATSOME (2 HÀNG):
       - Hàng trên: Logo (nhỏ gọn) + Ô tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       - Hàng dưới: Danh mục trang web gọn đẹp trên 1 hàng (không xuống dòng tên)
       ================================================================= -->
  <header id="top" class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG -->
    <div class="flatsome-wrap py-2 sm:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-[#0B3B78] hover:bg-slate-50 shrink-0">
          <i class="fa-solid fa-bars text-base"></i>
        </button>

        <!-- Logo Vận Tải A Châu (Chỉnh gọn nhỏ lại) -->
        <a href="#top" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w600"
            data-drive-id="1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3"
            data-fallback="A CHAU"
            onerror="handleImgError(this)"
            alt="Logo Vận Tải A Châu"
            class="h-9 sm:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
          >
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[14px] font-extrabold text-[#0B3B78] tracking-tight whitespace-nowrap">VẬN TẢI A CHÂU</span>
            <span class="text-[10.5px] font-medium text-slate-500 whitespace-nowrap">vantaiachau.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Hiển thị gọn đẹp trên máy tính & nút tìm kiếm trên điện thoại) -->
        <form id="desktopSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4 hidden md:flex items-center" onsubmit="handleSearchSubmit(event, 'desktopSearchInput')">
          <div class="relative w-full flex">
            <input
              id="desktopSearchInput"
              type="text"
              placeholder="Tìm dịch vụ thuê xe tải 500kg, chuyển trọ sinh viên, bốc xếp..."
              class="w-full h-9 pl-3.5 pr-10 text-[13px] bg-slate-50 border border-slate-300 rounded-l-lg focus:outline-none focus:border-[#0B3B78] focus:bg-white transition"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="h-9 px-4 bg-[#0B3B78] hover:bg-[#072854] text-white text-[13px] font-medium rounded-r-lg transition flex items-center justify-center shrink-0">
              <i class="fa-solid fa-magnifying-glass"></i>
            </button>
          </div>
        </form>

        <!-- Cụm nút bên phải: Nút tìm kiếm mobile + Giỏ hàng chuẩn Flatsome -->
        <div class="flex items-center gap-1.5 sm:gap-3 shrink-0">
          <!-- Nút tìm kiếm mở ô tìm kiếm trên điện thoại -->
          <button id="mobileSearchToggle" type="button" aria-label="Tìm kiếm"
            class="md:hidden flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-[#0B3B78] hover:bg-slate-50">
            <i class="fa-solid fa-magnifying-glass text-sm"></i>
          </button>

          <!-- Nút Giỏ hàng / Dịch vụ đã chọn (Chuẩn Flatsome) -->
          <button id="cartOpenBtn" type="button"
            class="flex items-center gap-2 h-9 px-2.5 sm:px-3.5 rounded-lg border border-slate-200 hover:border-[#0B3B78] text-[#0B3B78] bg-slate-50 hover:bg-white transition">
            <span class="hidden sm:inline text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap">Giỏ hàng</span>
            <div class="relative flex items-center">
              <i class="fa-solid fa-bag-shopping text-base"></i>
              <span id="cartCountBadge"
                class="ml-1 inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold text-white bg-[#E65100] rounded-full">
                0
              </span>
            </div>
          </button>
        </div>
      </div>

      <!-- Ô tìm kiếm xổ xuống dành riêng cho Điện thoại -->
      <form id="mobileSearchBox" class="hidden md:hidden mt-2 pt-2 border-t border-slate-100" onsubmit="handleSearchSubmit(event, 'mobileSearchInput')">
        <div class="flex w-full">
          <input
            id="mobileSearchInput"
            type="text"
            placeholder="Tìm xe tải, chuyển trọ, chuyển nhà..."
            class="flex-1 min-w-0 h-9 px-3 text-[13px] bg-slate-50 border border-slate-300 rounded-l-lg focus:outline-none focus:border-[#0B3B78]"
          >
          <button type="submit" class="h-9 px-3.5 bg-[#0B3B78] text-white rounded-r-lg text-sm shrink-0">
            <i class="fa-solid fa-magnifying-glass"></i>
          </button>
        </div>
      </form>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC (DESKTOP 1 HÀNG CHỮ NHỎ GỌN KHÔNG XUỐNG DÒNG) -->
    <nav class="hidden lg:block bg-[#0B3B78] text-white border-t border-[#092E5E] w-full" aria-label="Danh mục chính">
      <div class="flatsome-wrap">
        <ul class="flex items-center justify-center flex-wrap xl:flex-nowrap gap-x-2 xl:gap-x-5 py-0 m-0 list-none">
          <li>
            <a href="#top" class="nav-item-link block py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              TRANG CHỦ
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ -->
          <li class="has-dropdown">
            <a href="#dich-vu" class="nav-item-link flex items-center gap-1 py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              <span>DỊCH VỤ</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <ul class="dropdown-menu list-none m-0">
              <li><a href="#dich-vu" onclick="filterServices('xe-tai')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Thuê xe tải chở đồ</a></li>
              <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Chuyển trọ trọn gói (A-Z)</a></li>
              <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
              <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Chuyển nhà / Căn hộ chung cư</a></li>
              <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Chuyển văn phòng nhỏ</a></li>
              <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
            </ul>
          </li>

          <!-- Dropdown BẢNG GIÁ -->
          <li class="has-dropdown">
            <a href="#bang-gia" class="nav-item-link flex items-center gap-1 py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              <span>BẢNG GIÁ</span>
              <i class="fa-solid fa-chevron-down text-[10px] opacity-80"></i>
            </a>
            <ul class="dropdown-menu list-none m-0">
              <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Bảng giá thuê xe theo tải trọng</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Bảng giá gói chuyển trọ trọn gói</a></li>
              <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="block px-4 py-2 text-[13px] text-slate-700 hover:bg-slate-50 hover:text-[#0B3B78] font-medium">Phụ phí (phí chờ, đi tỉnh, lên lầu)</a></li>
            </ul>
          </li>

          <li>
            <a href="#quy-trinh" class="nav-item-link block py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              QUY TRÌNH
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-item-link block py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="nav-item-link block py-2.5 px-2.5 text-white hover:text-[#FFB74D]">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (GỌN ĐẸP, CHỮ NHỎ, KHÔNG TRÀN VIỀN) -->
    <div class="lg:hidden bg-[#0B3B78] text-white w-full border-t border-[#092E5E]">
      <div class="flatsome-wrap py-1.5">
        <div class="flex items-center justify-between gap-1 overflow-x-auto no-scrollbar">
          <a href="#top" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Trang chủ</a>
          <a href="#dich-vu" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Dịch vụ</a>
          <a href="#bang-gia" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Bảng giá</a>
          <a href="#quy-trinh" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Quy trình</a>
          <a href="#tin-tuc" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Tin tức</a>
          <a href="#lien-he" class="whitespace-nowrap px-2 py-1 text-[11px] font-semibold uppercase text-white hover:text-[#FFB74D]">Liên hệ</a>
        </div>
      </div>
    </div>
  </header>

  <!-- =================================================================
       MENU TRƯỢT CHO ĐIỆN THOẠI (MOBILE OFF-CANVAS CHUẨN FLATSOME)
       ================================================================= -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 bg-black/50 z-[90] hidden transition-opacity" onclick="closeMobileDrawer()"></div>
  <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[280px] max-w-[85vw] bg-white z-[95] shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3 bg-[#0B3B78] text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w300"
          data-drive-id="1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3"
          data-fallback="AC"
          onerror="handleImgError(this)"
          alt="Logo Vận Tải A Châu"
          class="h-8 w-auto bg-white rounded px-1 object-contain"
        >
        <span class="font-bold text-sm">VẬN TẢI A CHÂU</span>
      </div>
      <button type="button" onclick="closeMobileDrawer()" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto py-2 px-3">
      <ul class="space-y-1 list-none p-0 m-0 text-[13.5px]">
        <li><a href="#top" onclick="closeMobileDrawer()" class="block py-2.5 px-2.5 rounded-lg font-semibold text-[#0B3B78] hover:bg-slate-100">TRANG CHỦ</a></li>
        <li class="border-t border-slate-100 pt-1">
          <div class="py-2 px-2.5 font-semibold text-[#0B3B78]">DỊCH VỤ</div>
          <ul class="pl-4 space-y-1 list-none text-[13px] text-slate-600">
            <li><a href="#dich-vu" onclick="filterServices('xe-tai'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-tro'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServices('sinh-vien'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-nha'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServices('van-phong'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('boc-xep'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Dịch vụ bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </li>
        <li class="border-t border-slate-100 pt-1">
          <div class="py-2 px-2.5 font-semibold text-[#0B3B78]">BẢNG GIÁ</div>
          <ul class="pl-4 space-y-1 list-none text-[13px] text-slate-600">
            <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Giá thuê xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi'); closeMobileDrawer();" class="block py-1.5 hover:text-[#E65100]">Phụ phí vận chuyển</a></li>
          </ul>
        </li>
        <li class="border-t border-slate-100 pt-1"><a href="#quy-trinh" onclick="closeMobileDrawer()" class="block py-2.5 px-2.5 rounded-lg font-semibold text-[#0B3B78] hover:bg-slate-100">QUY TRÌNH</a></li>
        <li class="border-t border-slate-100 pt-1"><a href="#tin-tuc" onclick="closeMobileDrawer()" class="block py-2.5 px-2.5 rounded-lg font-semibold text-[#0B3B78] hover:bg-slate-100">TIN TỨC</a></li>
        <li class="border-t border-slate-100 pt-1"><a href="#lien-he" onclick="closeMobileDrawer()" class="block py-2.5 px-2.5 rounded-lg font-semibold text-[#0B3B78] hover:bg-slate-100">LIÊN HỆ</a></li>
      </ul>
    </div>
    <div class="p-3 bg-slate-50 border-t border-slate-200 text-[12px] text-slate-600">
      <div class="font-semibold text-[#0B3B78] mb-1">Hotline Đà Nẵng: 0905.464.553</div>
      <div>Website: vantaiachau.com</div>
    </div>
  </aside>

  <!-- =================================================================
       MAIN CONTENT (UX BUILDER FLATSOME SECTIONS)
       ================================================================= -->
  <main class="w-full">

    <!-- ===============================================================
         SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (3 GIÂY)
         - Desktop: tỷ lệ 1920 × 1000 px | Mobile: tỷ lệ 300 × 250 px
         - Nền đậm rõ chữ, chữ cách xa viền, nằm gọn 100% trong banner
         =============================================================== -->
    <section class="flatsome-wrap pt-2.5 sm:pt-3.5 pb-4 sm:pb-6">
      <div id="heroSlider" class="hero-slider-viewport shadow-md">
        <div id="heroTrack" class="hero-slider-track">

          <!-- BANNER 1: THUÊ XE TẢI CHỞ ĐỒ & VẬN CHUYỂN ĐÀ NẴNG -->
          <div class="hero-slide">
            <!-- Ảnh nền mờ phía sau -->
            <img
              src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1600"
              data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
              data-fallback="VAN TAI A CHAU"
              onerror="handleImgError(this)"
              alt="Thuê xe tải chở đồ Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover opacity-30"
            >
            <!-- Nền đậm tương phản cao -->
            <div class="absolute inset-0 hero-bg-overlay-1"></div>

            <!-- Nội dung nằm trọn trong khung an toàn, cách xa viền -->
            <div class="hero-inner-safe">
              <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-[#FFB74D] mb-1.5 sm:mb-2">
                  VẬN TẢI A CHÂU • ĐÀ NẴNG
                </p>
                <h1 class="text-[18px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-2 sm:mb-3 text-white">
                  THUÊ XE TẢI CHỞ ĐỒ<br>NHANH CHÓNG - GIÁ RẺ
                </h1>
                <p class="text-[11.5px] sm:text-sm md:text-base text-slate-200 leading-relaxed mb-3 sm:mb-5 max-w-xl">
                  Đầy đủ xe tải 500kg, 1 tấn, 1.5 tấn, 2 tấn phục vụ 24/7 tại Đà Nẵng. Báo giá minh bạch, không phát sinh chi phí.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bao-gia-form"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 bg-[#E65100] hover:bg-[#CC4600] text-white text-[11.5px] sm:text-sm font-bold rounded-lg shadow transition">
                    <span>Nhận báo giá ngay</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                  </a>
                  <a href="tel:0905464553"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11.5px] sm:text-sm font-bold rounded-lg transition">
                    <i class="fa-solid fa-phone text-xs"></i>
                    <span>0905.464.553</span>
                  </a>
                </div>
              </div>

              <!-- Khung hình minh họa thực tế nằm gọn bên trong banner (Desktop/Tablet) -->
              <div class="hidden md:flex w-[38%] h-[74%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#071D3D]">
                  <img
                    src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w1000"
                    data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                    data-fallback="XE TAI DA NANG"
                    onerror="handleImgError(this)"
                    alt="Đội xe tải Vận Tải A Châu"
                    class="w-full h-full object-cover"
                  >
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: CHUYỂN TRỌ TRỌN GÓI A-Z & SINH VIÊN GIÁ RẺ -->
          <div class="hero-slide">
            <img
              src="https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1600"
              data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
              data-fallback="CHUYEN TRO TRON GOI"
              onerror="handleImgError(this)"
              alt="Chuyển trọ trọn gói Đà Nẵng"
              class="absolute inset-0 w-full h-full object-cover opacity-30"
            >
            <div class="absolute inset-0 hero-bg-overlay-2"></div>

            <div class="hero-inner-safe">
              <div class="w-full md:w-[58%] text-white flex flex-col justify-center">
                <p class="text-[11px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-[#FFB74D] mb-1.5 sm:mb-2">
                  VANTAIACHAU.COM • TRỌN GÓI A-Z
                </p>
                <h2 class="text-[18px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight mb-2 sm:mb-3 text-white">
                  CHUYỂN TRỌ & CHUYỂN NHÀ<br>AN TOÀN - TIẾT KIỆM
                </h2>
                <p class="text-[11.5px] sm:text-sm md:text-base text-slate-200 leading-relaxed mb-3 sm:mb-5 max-w-xl">
                  Hỗ trợ tháo lắp nội thất, đóng gói, bốc xếp cẩn thận cho sinh viên, căn hộ chung cư và văn phòng nhỏ tại Đà Nẵng.
                </p>
                <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                  <a href="#bang-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 bg-[#E65100] hover:bg-[#CC4600] text-white text-[11.5px] sm:text-sm font-bold rounded-lg shadow transition">
                    <span>Xem bảng giá ưu đãi</span>
                    <i class="fa-solid fa-arrow-right text-xs"></i>
                  </a>
                  <a href="https://zalo.me/0905464553" target="_blank" rel="noopener noreferrer"
                    class="inline-flex items-center gap-1.5 px-3.5 py-2 sm:px-5 sm:py-2.5 bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11.5px] sm:text-sm font-bold rounded-lg transition">
                    <i class="fa-solid fa-comments text-xs"></i>
                    <span>Tư vấn Zalo</span>
                  </a>
                </div>
              </div>

              <div class="hidden md:flex w-[38%] h-[74%] items-center justify-center">
                <div class="w-full h-full rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-[#071D3D]">
                  <img
                    src="https://drive.google.com/thumbnail?id=1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0&sz=w1000"
                    data-drive-id="1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0"
                    data-fallback="CHUYEN NHA DA NANG"
                    onerror="handleImgError(this)"
                    alt="Dịch vụ chuyển trọ trọn gói A-Z"
                    class="w-full h-full object-cover"
                  >
                </div>
              </div>
            </div>
          </div>

        </div>

        <!-- Nút điều hướng banner (Gọn sát 2 bên, không che chữ) -->
        <button type="button" id="heroPrevBtn" aria-label="Slide trước"
          class="hidden sm:flex absolute left-2.5 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-left text-sm"></i>
        </button>
        <button type="button" id="heroNextBtn" aria-label="Slide tiếp theo"
          class="hidden sm:flex absolute right-2.5 top-1/2 -translate-y-1/2 z-20 w-9 h-9 rounded-full bg-black/35 hover:bg-black/60 text-white items-center justify-center transition">
          <i class="fa-solid fa-chevron-right text-sm"></i>
        </button>

        <!-- Chấm tròn chỉ báo vị trí slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Banner 1" class="w-6 h-2 rounded-full bg-[#E65100] transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Banner 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ===============================================================
         SECTION 2: DANH MỤC DỊCH VỤ CHÍNH (CHUẨN FLATSOME PRODUCT GRID)
         - 2 cột trên điện thoại, 3 cột trên tablet, 4-6 cột gọn trên PC
         - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/mất chữ
         - Giá gốc gạch ngang + giá khuyến mãi + % giảm giá góc trái trên
         =============================================================== -->
    <section id="dich-vu" class="flatsome-wrap py-5 sm:py-8">
      <div class="flatsome-section-title">
        <h2>Dịch Vụ Vận Tải A Châu</h2>
      </div>

      <!-- Bộ lọc danh mục nhỏ gọn chuẩn Flatsome -->
      <div id="serviceFilterBar" class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-5">
        <button type="button" data-filter="all" onclick="filterServices('all')" class="filter-btn active-filter px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-[#0B3B78] text-white transition">
          Tất cả dịch vụ
        </button>
        <button type="button" data-filter="xe-tai" onclick="filterServices('xe-tai')" class="filter-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Thuê xe tải
        </button>
        <button type="button" data-filter="chuyen-tro" onclick="filterServices('chuyen-tro')" class="filter-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Chuyển trọ A-Z
        </button>
        <button type="button" data-filter="sinh-vien" onclick="filterServices('sinh-vien')" class="filter-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Trọ sinh viên
        </button>
        <button type="button" data-filter="chuyen-nha" onclick="filterServices('chuyen-nha')" class="filter-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Chuyển nhà / VP
        </button>
        <button type="button" data-filter="boc-xep" onclick="filterServices('boc-xep')" class="filter-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12.5px] font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Bốc xếp / Tháo lắp
        </button>
      </div>

      <!-- Thông báo kết quả tìm kiếm (nếu có) -->
      <div id="searchStatus" class="hidden mb-4 flex items-center justify-between bg-slate-50 border border-slate-200 rounded-lg px-3.5 py-2 text-[13px]">
        <span id="searchStatusText" class="text-slate-700"></span>
        <button type="button" onclick="resetSearch()" class="text-[#E65100] font-semibold hover:underline ml-3 whitespace-nowrap">Xem tất cả</button>
      </div>

      <!-- Lưới sản phẩm/dịch vụ: 2 cột trên điện thoại, 3 cột trên tablet, 4 cột trên máy tính -->
      <div id="servicesGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4">
        <!-- Dữ liệu được render từ mảng SERVICES bằng JS để dễ quản lý & tương tác giỏ hàng -->
      </div>
    </section>

    <!-- ===============================================================
         SECTION 3: BẢNG GIÁ DỊCH VỤ ĐÀ NẴNG (TAB FLATSOME ĐƠN GIẢN)
         1. Bảng giá thuê xe theo tải trọng (500kg, 1 tấn, 1.5 tấn, 2 tấn...)
         2. Bảng giá gói chuyển trọ trọn gói
         3. Phụ phí (phí chờ, phí đi tỉnh, phí bưng bê lên lầu)
         =============================================================== -->
    <section id="bang-gia" class="bg-[#F7F8FA] py-7 sm:py-10 border-y border-slate-200 w-full">
      <div class="flatsome-wrap">
        <div class="flatsome-section-title">
          <h2>Bảng Giá Dịch Vụ Vận Chuyển Đà Nẵng</h2>
        </div>

        <!-- Tabs chuyển đổi bảng giá -->
        <div class="flex flex-wrap items-center justify-center gap-2 mb-5">
          <button type="button" id="tabBtn-xe-tai" onclick="switchPriceTab('xe-tai')"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-[#0B3B78] text-white shadow-sm transition">
            Thuê xe theo tải trọng
          </button>
          <button type="button" id="tabBtn-tron-goi" onclick="switchPriceTab('tron-goi')"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B3B78] transition">
            Gói chuyển trọ trọn gói
          </button>
          <button type="button" id="tabBtn-phu-phi" onclick="switchPriceTab('phu-phi')"
            class="price-tab-btn px-3.5 py-2 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B3B78] transition">
            Phụ phí vận chuyển
          </button>
        </div>

        <!-- TAB 1: Bảng giá thuê xe theo tải trọng -->
        <div id="priceTab-xe-tai" class="price-tab-panel bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-4 py-3 bg-[#0B3B78] text-white flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-[13.5px] sm:text-[15px] font-bold m-0">Bảng giá thuê xe tải chở đồ nội thành Đà Nẵng</h3>
            <span class="text-[11.5px] text-slate-200">Đơn vị tính: VNĐ / chuyến</span>
          </div>
          <div class="overflow-x-auto w-full">
            <table class="w-full text-left border-collapse min-w-[600px]">
              <thead>
                <tr class="bg-slate-50 text-slate-700 text-[12.5px] border-b border-slate-200">
                  <th class="py-3 px-4 font-bold">Loại xe tải</th>
                  <th class="py-3 px-4 font-bold">Kích thước thùng (D×R×C)</th>
                  <th class="py-3 px-4 font-bold">Giá mở cửa (5km đầu)</th>
                  <th class="py-3 px-4 font-bold">Km tiếp theo</th>
                  <th class="py-3 px-4 font-bold">Phù hợp</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-[13px]">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Xe tải 500kg</td>
                  <td class="py-3 px-4 text-slate-600">2.0m × 1.3m × 1.3m</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">250.000đ</td>
                  <td class="py-3 px-4 text-slate-700">12.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Phòng trọ sinh viên, đồ ít</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Xe tải 1 tấn</td>
                  <td class="py-3 px-4 text-slate-600">3.0m × 1.6m × 1.6m</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">350.000đ</td>
                  <td class="py-3 px-4 text-slate-700">14.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Phòng trọ đầy đủ tủ lạnh, máy giặt</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Xe tải 1.5 tấn</td>
                  <td class="py-3 px-4 text-slate-600">3.5m × 1.7m × 1.7m</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">450.000đ</td>
                  <td class="py-3 px-4 text-slate-700">15.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Căn hộ 1-2 PN, hàng hóa shop</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Xe tải 2 tấn</td>
                  <td class="py-3 px-4 text-slate-600">4.3m × 1.8m × 1.85m</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">600.000đ</td>
                  <td class="py-3 px-4 text-slate-700">18.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Nhà nguyên căn, văn phòng nhỏ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Xe tải 2.5 tấn</td>
                  <td class="py-3 px-4 text-slate-600">4.3m × 1.9m × 1.9m</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">700.000đ</td>
                  <td class="py-3 px-4 text-slate-700">20.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Hàng cồng kềnh, đi liên tỉnh</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>

        <!-- TAB 2: Bảng giá gói chuyển trọ trọn gói -->
        <div id="priceTab-tron-goi" class="price-tab-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-4 py-3 bg-[#0B3B78] text-white flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-[13.5px] sm:text-[15px] font-bold m-0">Bảng giá gói chuyển trọ trọn gói (A-Z) Đà Nẵng</h3>
            <span class="text-[11.5px] text-slate-200">Đã bao gồm xe tải + nhân công bốc xếp</span>
          </div>
          <div class="grid grid-cols-1 md:grid-cols-3 divide-y md:divide-y-0 md:divide-x divide-slate-200">
            <div class="p-5 flex flex-col justify-between">
              <div>
                <h4 class="text-[15px] font-bold text-[#0B3B78] mb-1">Gói Sinh Viên Giá Rẻ</h4>
                <p class="text-[12.5px] text-slate-500 mb-3">Phòng trọ cá nhân, đồ đạc gọn nhẹ</p>
                <div class="mb-3">
                  <span class="text-xs text-slate-400 line-through mr-1.5">450.000đ</span>
                  <span class="text-xl font-extrabold text-[#E65100]">350.000đ</span>
                </div>
                <ul class="space-y-1.5 text-[12.5px] text-slate-600 list-none p-0 m-0">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 500kg (dưới 7km)</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tài xế hỗ trợ sắp xếp đồ lên xe</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tặng kèm dây ràng, màng bọc PE</li>
                </ul>
              </div>
              <a href="#bao-gia-form" onclick="prefillQuote('Chuyển phòng trọ sinh viên (Giá rẻ)')" class="mt-4 block text-center py-2 px-4 rounded-lg bg-[#0B3B78] hover:bg-[#072854] text-white text-[12.5px] font-semibold transition">Đặt gói này</a>
            </div>

            <div class="p-5 flex flex-col justify-between bg-slate-50/60">
              <div>
                <h4 class="text-[15px] font-bold text-[#0B3B78] mb-1">Gói Chuyển Trọ Trọn Gói A-Z</h4>
                <p class="text-[12.5px] text-slate-500 mb-3">Phòng trọ đầy đủ đồ gia dụng, tủ lạnh, máy giặt</p>
                <div class="mb-3">
                  <span class="text-xs text-slate-400 line-through mr-1.5">750.000đ</span>
                  <span class="text-xl font-extrabold text-[#E65100]">590.000đ</span>
                </div>
                <ul class="space-y-1.5 text-[12.5px] text-slate-600 list-none p-0 m-0">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 1 tấn thùng kín sạch sẽ</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>2 nhân viên bốc xếp trọn gói 2 đầu</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Hỗ trợ tháo lắp giường, tủ cơ bản</li>
                </ul>
              </div>
              <a href="#bao-gia-form" onclick="prefillQuote('Chuyển trọ trọn gói (A-Z)')" class="mt-4 block text-center py-2 px-4 rounded-lg bg-[#E65100] hover:bg-[#CC4600] text-white text-[12.5px] font-semibold transition">Đặt gói này</a>
            </div>

            <div class="p-5 flex flex-col justify-between">
              <div>
                <h4 class="text-[15px] font-bold text-[#0B3B78] mb-1">Gói Căn Hộ / Nhà Nguyên Căn</h4>
                <p class="text-[12.5px] text-slate-500 mb-3">Chung cư 1-3 phòng ngủ hoặc văn phòng nhỏ</p>
                <div class="mb-3">
                  <span class="text-xs text-slate-400 line-through mr-1.5">1.450.000đ</span>
                  <span class="text-xl font-extrabold text-[#E65100]">1.190.000đ</span>
                </div>
                <ul class="space-y-1.5 text-[12.5px] text-slate-600 list-none p-0 m-0">
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Xe tải 1.5 - 2 tấn chuyên dụng</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>3 nhân viên bốc xếp + đóng gói thùng carton</li>
                  <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Tháo lắp nội thất, kê dọn theo yêu cầu</li>
                </ul>
              </div>
              <a href="#bao-gia-form" onclick="prefillQuote('Chuyển nhà / Căn hộ chung cư')" class="mt-4 block text-center py-2 px-4 rounded-lg bg-[#0B3B78] hover:bg-[#072854] text-white text-[12.5px] font-semibold transition">Đặt gói này</a>
            </div>
          </div>
        </div>

        <!-- TAB 3: Phụ phí (Phí chờ, phí đi tỉnh, phí bưng bê lên lầu) -->
        <div id="priceTab-phu-phi" class="price-tab-panel hidden bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-4 py-3 bg-[#0B3B78] text-white flex flex-wrap items-center justify-between gap-2">
            <h3 class="text-[13.5px] sm:text-[15px] font-bold m-0">Bảng phụ phí minh bạch (Nếu có phát sinh thực tế)</h3>
            <span class="text-[11.5px] text-slate-200">Thỏa thuận rõ trước khi vận chuyển</span>
          </div>
          <div class="overflow-x-auto w-full">
            <table class="w-full text-left border-collapse min-w-[540px]">
              <thead>
                <tr class="bg-slate-50 text-slate-700 text-[12.5px] border-b border-slate-200">
                  <th class="py-3 px-4 font-bold">Loại phụ phí</th>
                  <th class="py-3 px-4 font-bold">Mức phí tham khảo</th>
                  <th class="py-3 px-4 font-bold">Chi tiết áp dụng</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100 text-[13px]">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Phí chờ xe</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">80.000đ – 100.000đ / giờ</td>
                  <td class="py-3 px-4 text-slate-600">Miễn phí 45 phút đầu bốc dỡ, tính phí từ giờ thứ 2 trở đi.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Phí bưng bê lên lầu (cầu thang bộ)</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">50.000đ – 100.000đ / tầng</td>
                  <td class="py-3 px-4 text-slate-600">Áp dụng từ tầng 2 trở lên khi không có thang máy (tùy khối lượng đồ).</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Phí trung chuyển hẻm nhỏ</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">50.000đ – 150.000đ</td>
                  <td class="py-3 px-4 text-slate-600">Khi hẻm sâu trên 30m xe tải không vào được, cần dùng xe đẩy tay.</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-bold text-[#0B3B78]">Phí đi tỉnh lân cận</td>
                  <td class="py-3 px-4 font-bold text-[#E65100]">Từ 11.000đ / km</td>
                  <td class="py-3 px-4 text-slate-600">Tuyến Đà Nẵng ↔ Hội An, Điện Bàn, Tam Kỳ, Huế (chưa gồm phí cầu đường BOT).</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- ===============================================================
         SECTION 4: QUY TRÌNH ĐẶT XE & VẬN CHUYỂN (4 BƯỚC ĐƠN GIẢN)
         =============================================================== -->
    <section id="quy-trinh" class="flatsome-wrap py-7 sm:py-10">
      <div class="flatsome-section-title">
        <h2>Quy Trình Đặt Xe & Vận Chuyển</h2>
      </div>

      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">
        <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm hover:border-[#0B3B78] transition">
          <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-[#0B3B78] text-white font-extrabold text-base flex items-center justify-center">01</div>
          <h3 class="text-[13.5px] sm:text-[15px] font-bold text-[#0B3B78] mb-1.5">Tiếp nhận yêu cầu</h3>
          <p class="text-[12px] sm:text-[13px] text-slate-600 leading-relaxed m-0">Liên hệ qua hotline 0905.464.553, Zalo hoặc điền form báo giá trên website.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm hover:border-[#0B3B78] transition">
          <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-[#0B3B78] text-white font-extrabold text-base flex items-center justify-center">02</div>
          <h3 class="text-[13.5px] sm:text-[15px] font-bold text-[#0B3B78] mb-1.5">Tư vấn & Báo giá</h3>
          <p class="text-[12px] sm:text-[13px] text-slate-600 leading-relaxed m-0">Chọn tải trọng xe phù hợp, chốt giá trọn gói minh bạch, cam kết không phát sinh.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm hover:border-[#0B3B78] transition">
          <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-[#0B3B78] text-white font-extrabold text-base flex items-center justify-center">03</div>
          <h3 class="text-[13.5px] sm:text-[15px] font-bold text-[#0B3B78] mb-1.5">Đóng gói & Vận chuyển</h3>
          <p class="text-[12px] sm:text-[13px] text-slate-600 leading-relaxed m-0">Xe đến đúng giờ hẹn, hỗ trợ tháo lắp, bọc lót và vận chuyển an toàn đến điểm mới.</p>
        </div>

        <div class="bg-white border border-slate-200 rounded-xl p-4 sm:p-5 text-center shadow-sm hover:border-[#0B3B78] transition">
          <div class="w-11 h-11 mx-auto mb-3 rounded-full bg-[#E65100] text-white font-extrabold text-base flex items-center justify-center">04</div>
          <h3 class="text-[13.5px] sm:text-[15px] font-bold text-[#0B3B78] mb-1.5">Nghiệm thu & Thanh toán</h3>
          <p class="text-[12px] sm:text-[13px] text-slate-600 leading-relaxed m-0">Khách hàng kiểm tra đầy đủ tài sản, hài lòng mới thanh toán chi phí vận chuyển.</p>
        </div>
      </div>
    </section>

    <!-- ===============================================================
         SECTION 5: FORM YÊU CẦU & BÁO GIÁ NHANH TRANG CHỦ
         =============================================================== -->
    <section id="bao-gia-form" class="bg-[#0B3B78] py-8 sm:py-11 w-full">
      <div class="flatsome-wrap">
        <div class="bg-white rounded-2xl shadow-xl overflow-hidden grid grid-cols-1 lg:grid-cols-12">
          <!-- Cột thông tin hỗ trợ -->
          <div class="lg:col-span-5 bg-[#072854] text-white p-6 sm:p-8 flex flex-col justify-between">
            <div>
              <h2 class="text-xl sm:text-2xl font-extrabold mb-2 text-white">Yêu Cầu Báo Giá Miễn Phí</h2>
              <p class="text-[13px] sm:text-[14px] text-slate-200 leading-relaxed mb-5">
                Để lại thông tin chuyến hàng hoặc chuyển trọ, nhân viên điều phối Vận Tải A Châu tại Đà Nẵng sẽ liên hệ báo giá chính xác chỉ sau 5 phút.
              </p>
              <div class="space-y-3 text-[13.5px]">
                <div class="flex items-start gap-3">
                  <i class="fa-solid fa-phone-volume text-[#FFB74D] mt-1"></i>
                  <div>
                    <div class="text-slate-300 text-xs">Hotline / Zalo 24/7</div>
                    <a href="tel:0905464553" class="font-bold text-base text-white hover:text-[#FFB74D]">0905.464.553</a>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <i class="fa-solid fa-location-dot text-[#FFB74D] mt-1"></i>
                  <div>
                    <div class="text-slate-300 text-xs">Khu vực phục vụ</div>
                    <div class="font-semibold">Toàn TP. Đà Nẵng (Hải Châu, Thanh Khê, Liên Chiểu, Sơn Trà, Ngũ Hành Sơn, Cẩm Lệ, Hòa Vang) & các tỉnh lân cận.</div>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <i class="fa-solid fa-globe text-[#FFB74D] mt-1"></i>
                  <div>
                    <div class="text-slate-300 text-xs">Website chính thức</div>
                    <div class="font-semibold">vantaiachau.com</div>
                  </div>
                </div>
              </div>
            </div>
            <div class="mt-6 pt-4 border-t border-white/15 text-[12px] text-slate-300">
              Cam kết đúng giờ • Bồi thường 100% nếu hư hỏng đồ đạc do vận chuyển.
            </div>
          </div>

          <!-- Cột biểu mẫu báo giá -->
          <div class="lg:col-span-7 p-6 sm:p-8">
            <form id="quoteForm" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qName" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn"
                    class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B3B78]">
                </div>
                <div>
                  <label for="qPhone" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905 xxx xxx"
                    class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B3B78]">
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qService" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Chọn dịch vụ cần báo giá</label>
                  <select id="qService" class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0B3B78]">
                    <option value="Thuê xe tải chở đồ">Thuê xe tải chở đồ</option>
                    <option value="Chuyển trọ trọn gói (A-Z)">Chuyển trọ trọn gói (A-Z)</option>
                    <option value="Chuyển phòng trọ sinh viên (Giá rẻ)">Chuyển phòng trọ sinh viên (Giá rẻ)</option>
                    <option value="Chuyển nhà / Căn hộ chung cư">Chuyển nhà / Căn hộ chung cư</option>
                    <option value="Chuyển văn phòng nhỏ">Chuyển văn phòng nhỏ</option>
                    <option value="Dịch vụ bốc xếp / Tháo lắp nội thất">Dịch vụ bốc xếp / Tháo lắp nội thất</option>
                  </select>
                </div>
                <div>
                  <label for="qTruck" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Tải trọng xe dự kiến</label>
                  <select id="qTruck" class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0B3B78]">
                    <option value="Tư vấn giúp tôi">Cần tư vấn loại xe phù hợp</option>
                    <option value="Xe tải 500kg">Xe tải 500kg</option>
                    <option value="Xe tải 1 tấn">Xe tải 1 tấn</option>
                    <option value="Xe tải 1.5 tấn">Xe tải 1.5 tấn</option>
                    <option value="Xe tải 2 tấn">Xe tải 2 tấn</option>
                    <option value="Xe tải 2.5 tấn">Xe tải 2.5 tấn</option>
                  </select>
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="qFrom" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Điểm đi (Quận/Phường)</label>
                  <input id="qFrom" type="text" placeholder="VD: Hòa Khánh Bắc, Liên Chiểu"
                    class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B3B78]">
                </div>
                <div>
                  <label for="qTo" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Điểm đến (Quận/Phường)</label>
                  <input id="qTo" type="text" placeholder="VD: Hải Châu / Sơn Trà, Đà Nẵng"
                    class="w-full h-10 px-3 text-[13.5px] border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B3B78]">
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-[12.5px] font-semibold text-slate-700 mb-1">Ghi chú đồ đạc & thời gian dự kiến</label>
                <textarea id="qNote" rows="2" placeholder="VD: 1 tủ lạnh, 1 máy giặt, 5 thùng đồ, tầng 2 có thang máy..."
                  class="w-full p-3 text-[13.5px] border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B3B78]"></textarea>
              </div>

              <button type="submit"
                class="w-full h-11 bg-[#E65100] hover:bg-[#CC4600] text-white font-bold text-[14px] uppercase tracking-wide rounded-lg shadow transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-paper-plane"></i>
                <span>Gửi Yêu Cầu Báo Giá Ngay</span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ===============================================================
         SECTION 6: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
         Sử dụng đúng 3 ảnh Google Drive bạn cung cấp
         =============================================================== -->
    <section id="tin-tuc" class="flatsome-wrap py-7 sm:py-10">
      <div class="flatsome-section-title">
        <h2>Tin Tức & Kinh Nghiệm Vận Chuyển</h2>
      </div>

      <div id="newsGrid" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5">
        <!-- Render tự động 3 bài viết từ mảng NEWS_POSTS -->
      </div>
    </section>

    <!-- ===============================================================
         SECTION 7: BẢN ĐỒ GOOGLE MAP ĐÀ NẴNG & FANPAGE TRÊN TRANG CHỦ
         =============================================================== -->
    <section id="lien-he" class="bg-[#F7F8FA] py-7 sm:py-10 border-t border-slate-200 w-full">
      <div class="flatsome-wrap">
        <div class="flatsome-section-title">
          <h2>Bản Đồ & Fanpage Vận Tải A Châu</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <!-- Google Map Đà Nẵng ra ngoài trang chủ -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <i class="fa-solid fa-map-location-dot text-[#E65100]"></i>
                <h3 class="text-[14px] font-bold text-[#0B3B78] m-0 truncate">Vị Trí Vận Tải A Châu - TP. Đà Nẵng</h3>
              </div>
              <a href="https://www.google.com/maps/search/?api=1&query=Da+Nang+Vietnam" target="_blank" rel="noopener noreferrer"
                class="text-[12px] font-semibold text-[#0B3B78] hover:text-[#E65100] whitespace-nowrap">
                Mở Google Maps <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] bg-slate-100">
              <iframe
                title="Bản đồ Vận Tải A Châu Đà Nẵng"
                src="https://maps.google.com/maps?q=Da%20Nang,%20Vietnam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                allowfullscreen>
              </iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col justify-between">
            <div>
              <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
                <div class="flex items-center gap-2">
                  <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                  <h3 class="text-[14px] font-bold text-[#0B3B78] m-0">Fanpage Chính Thức</h3>
                </div>
                <span class="text-[11.5px] text-slate-500">Hoạt động 24/7</span>
              </div>

              <!-- Khung hiển thị Fanpage chuẩn trực quan -->
              <div class="p-4">
                <div class="rounded-xl overflow-hidden border border-slate-200 bg-white">
                  <!-- Ảnh bìa Fanpage -->
                  <div class="relative h-32 bg-[#0B3B78] overflow-hidden">
                    <img
                      src="https://drive.google.com/thumbnail?id=1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I&sz=w800"
                      data-drive-id="1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I"
                      data-fallback="FANPAGE A CHAU"
                      onerror="handleImgError(this)"
                      alt="Ảnh bìa Fanpage Vận Tải A Châu"
                      class="w-full h-full object-cover opacity-55"
                    >
                    <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                    <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                      <img
                        src="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w300"
                        data-drive-id="1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3"
                        data-fallback="AC"
                        onerror="handleImgError(this)"
                        alt="Avatar Fanpage"
                        class="w-14 h-14 rounded-lg bg-white p-1 object-contain border-2 border-white shadow shrink-0"
                      >
                      <div class="min-w-0 text-white">
                        <div class="font-bold text-[15px] leading-tight truncate">Vận Tải A Châu - Đà Nẵng</div>
                        <div class="text-[11.5px] text-slate-200 mt-0.5">3.8K người theo dõi • Dịch vụ vận tải</div>
                      </div>
                    </div>
                  </div>

                  <!-- Hành động theo dõi & nhắn tin Fanpage -->
                  <div class="p-3.5 bg-slate-50 border-t border-slate-100">
                    <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3">
                      Cập nhật lịch xe chạy hàng ngày, hình ảnh thực tế chuyển trọ sinh viên, chuyển nhà trọn gói và ưu đãi giảm giá tại Đà Nẵng.
                    </p>
                    <div class="flex items-center gap-2">
                      <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer"
                        class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white text-[12.5px] font-semibold transition">
                        <i class="fa-brands fa-facebook-f"></i>
                        <span>Theo dõi Trang</span>
                      </a>
                      <a href="https://zalo.me/0905464553" target="_blank" rel="noopener noreferrer"
                        class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-white hover:bg-slate-100 border border-slate-300 text-slate-700 text-[12.5px] font-semibold transition">
                        <i class="fa-solid fa-message text-[#1877F2]"></i>
                        <span>Nhắn tin báo giá</span>
                      </a>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Thông tin liên hệ nhanh dưới Fanpage -->
            <div class="px-4 pb-4 text-[12.5px] text-slate-600 space-y-1.5">
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-phone text-[#E65100] w-4"></i>
                <span>Hotline: <a href="tel:0905464553" class="font-bold text-[#0B3B78]">0905.464.553</a></span>
              </div>
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-location-dot text-[#E65100] w-4"></i>
                <span>Địa chỉ: Thành phố Đà Nẵng</span>
              </div>
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-clock text-[#E65100] w-4"></i>
                <span>Làm việc: 06:00 – 23:00 (Cả Thứ 7, Chủ Nhật & Lễ)</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- =================================================================
       FOOTER CHUẨN FLATSOME (GỌN ĐẸP, DỄ TÁI TẠO TRÊN UX BUILDER)
       ================================================================= -->
  <footer class="bg-[#072854] text-slate-200 pt-9 pb-6 w-full">
    <div class="flatsome-wrap">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-7 border-b border-white/15">
        <!-- Cột 1: Giới thiệu -->
        <div>
          <div class="flex items-center gap-2.5 mb-3">
            <img
              src="https://drive.google.com/thumbnail?id=1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3&sz=w300"
              data-drive-id="1zRMfft1VQK3H-VPoZ-xhhBE0LZCq6WF3"
              data-fallback="AC"
              onerror="handleImgError(this)"
              alt="Logo Vận Tải A Châu"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
            >
            <div>
              <div class="font-extrabold text-white text-[15px]">VẬN TẢI A CHÂU</div>
              <div class="text-[11px] text-slate-300">vantaiachau.com</div>
            </div>
          </div>
          <p class="text-[12.5px] text-slate-300 leading-relaxed">
            Đơn vị chuyên cho thuê xe tải chở hàng, chuyển phòng trọ sinh viên, chuyển nhà chung cư và bốc xếp tháo lắp nội thất uy tín hàng đầu tại Đà Nẵng.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-white text-[13.5px] font-bold uppercase mb-3 tracking-wide">Dịch Vụ Chính</h4>
          <ul class="space-y-1.5 text-[12.5px] list-none p-0 m-0">
            <li><a href="#dich-vu" onclick="filterServices('xe-tai')" class="hover:text-[#FFB74D] transition">Thuê xe tải chở đồ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-tro')" class="hover:text-[#FFB74D] transition">Chuyển trọ trọn gói (A-Z)</a></li>
            <li><a href="#dich-vu" onclick="filterServices('sinh-vien')" class="hover:text-[#FFB74D] transition">Chuyển phòng trọ sinh viên (Giá rẻ)</a></li>
            <li><a href="#dich-vu" onclick="filterServices('chuyen-nha')" class="hover:text-[#FFB74D] transition">Chuyển nhà / Căn hộ chung cư</a></li>
            <li><a href="#dich-vu" onclick="filterServices('van-phong')" class="hover:text-[#FFB74D] transition">Chuyển văn phòng nhỏ</a></li>
            <li><a href="#dich-vu" onclick="filterServices('boc-xep')" class="hover:text-[#FFB74D] transition">Bốc xếp / Tháo lắp nội thất</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-white text-[13.5px] font-bold uppercase mb-3 tracking-wide">Thông Tin & Bảng Giá</h4>
          <ul class="space-y-1.5 text-[12.5px] list-none p-0 m-0">
            <li><a href="#bang-gia" onclick="switchPriceTab('xe-tai')" class="hover:text-[#FFB74D] transition">Bảng giá thuê xe theo tải trọng</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('tron-goi')" class="hover:text-[#FFB74D] transition">Bảng giá gói chuyển trọ trọn gói</a></li>
            <li><a href="#bang-gia" onclick="switchPriceTab('phu-phi')" class="hover:text-[#FFB74D] transition">Quy định phụ phí vận chuyển</a></li>
            <li><a href="#quy-trinh" class="hover:text-[#FFB74D] transition">Quy trình đặt xe & vận chuyển</a></li>
            <li><a href="#tin-tuc" class="hover:text-[#FFB74D] transition">Tin tức & mẹo chuyển nhà</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-white text-[13.5px] font-bold uppercase mb-3 tracking-wide">Liên Hệ Đặt Xe</h4>
          <ul class="space-y-2 text-[12.5px] list-none p-0 m-0">
            <li class="flex items-start gap-2">
              <i class="fa-solid fa-location-dot text-[#FFB74D] mt-0.5"></i>
              <span>Địa chỉ: TP. Đà Nẵng</span>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-phone text-[#FFB74D]"></i>
              <a href="tel:0905464553" class="font-bold text-white hover:text-[#FFB74D]">0905.464.553</a>
            </li>
            <li class="flex items-center gap-2">
              <i class="fa-solid fa-globe text-[#FFB74D]"></i>
              <span>Website: vantaiachau.com</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-4 text-center text-[12px] text-slate-400">
        © 2026 <strong class="text-white">Vận Tải A Châu</strong> (vantaiachau.com) - Dịch vụ vận chuyển uy tín tại Đà Nẵng.
      </div>
    </div>
  </footer>

  <!-- =================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       Tương thích mượt mà trên cả máy tính và điện thoại
       ================================================================= -->
  <div class="floating-contacts" aria-label="Liên hệ nhanh">
    <!-- Nút Zalo -->
    <a href="https://zalo.me/0905464553" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo Vận Tải A Châu"
      class="float-btn bg-[#0068FF]">
      <span class="float-btn-tooltip">Chat Zalo: 0905.464.553</span>
      <span class="font-extrabold text-[13px] tracking-tighter">Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook Vận Tải A Châu"
      class="float-btn bg-[#1877F2]">
      <span class="float-btn-tooltip">Fanpage Vận Tải A Châu</span>
      <i class="fa-brands fa-facebook-f text-xl"></i>
    </a>

    <!-- Nút Hotline -->
    <a href="tel:0905464553" aria-label="Gọi Hotline 0905.464.553"
      class="float-btn bg-[#E65100] pulse-hotline">
      <span class="float-btn-tooltip">Hotline: 0905.464.553</span>
      <i class="fa-solid fa-phone text-lg"></i>
    </a>
  </div>

  <!-- =================================================================
       DRAWER GIỎ HÀNG / ĐẶT DỊCH VỤ (CHUẨN FLATSOME CART DRAWER)
       ================================================================= -->
  <div id="cartBackdrop" class="fixed inset-0 bg-black/50 z-[90] hidden" onclick="closeCartDrawer()"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[340px] max-w-[92vw] bg-white z-[95] shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="px-4 py-3.5 bg-[#0B3B78] text-white flex items-center justify-between">
      <h3 class="text-[14px] font-bold uppercase m-0">Giỏ Dịch Vụ Đã Chọn</h3>
      <button type="button" onclick="closeCartDrawer()" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3">
      <!-- Render danh sách dịch vụ đã chọn -->
    </div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-[14px]">
        <span class="font-semibold text-slate-700">Tạm tính:</span>
        <span id="cartTotalPrice" class="font-extrabold text-[#E65100] text-base">0đ</span>
      </div>
      <button type="button" onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-[#E65100] hover:bg-[#CC4600] text-white text-[13px] font-bold uppercase transition">
        Xác nhận đặt dịch vụ
      </button>
      <a href="tel:0905464553"
        class="block w-full text-center py-2 rounded-lg border border-[#0B3B78] text-[#0B3B78] text-[12.5px] font-semibold hover:bg-white transition">
        Gọi tư vấn nhanh: 0905.464.553
      </a>
    </div>
  </aside>

  <!-- =================================================================
       MODAL XEM CHI TIẾT DỊCH VỤ / BÀI VIẾT / THÔNG BÁO
       ================================================================= -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-[100] hidden items-center justify-center p-3 sm:p-5" onclick="if(event.target===this) closeDetailModal()">
    <div class="bg-white rounded-2xl max-w-xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
      <div class="sticky top-0 bg-white px-4 py-3 border-b border-slate-200 flex items-center justify-between z-10">
        <h3 id="modalTitle" class="text-[15px] font-bold text-[#0B3B78] m-0 pr-4">Chi tiết</h3>
        <button type="button" onclick="closeDetailModal()" aria-label="Đóng" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-xmark"></i>
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5"></div>
    </div>
  </div>

  <!-- Toast thông báo gọn đẹp (Thay thế hoàn toàn alert()) -->
  <div id="toastBox" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-[110] hidden bg-[#0B3B78] text-white px-4 py-2.5 rounded-xl shadow-xl text-[13px] font-medium max-w-[92vw] text-center"></div>

  <!-- =================================================================
       JAVASCRIPT: SLIDER 3 GIÂY, DỮ LIỆU DỊCH VỤ, GIỎ HÀNG, TÌM KIẾM
       ================================================================= -->
  <script>
    // =================================================================
    // 1. XỬ LÝ TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH CÓ FALLBACK
    // =================================================================
    function handleImgError(img) {
      try {
        const step = parseInt(img.dataset.retryStep || "0", 10);
        const driveId = img.dataset.driveId || "";
        const fallbackLabel = img.dataset.fallback || "VAN TAI A CHAU";

        if (step === 0 && driveId) {
          img.dataset.retryStep = "1";
          img.src = "https://lh3.googleusercontent.com/d/" + driveId + "=w1000";
        } else {
          img.onerror = null;
          img.src = "https://placehold.co/600x450/0B3B78/FFFFFF?text=" + encodeURIComponent(fallbackLabel);
        }
      } catch (err) {
        img.onerror = null;
      }
    }

    function driveImgUrl(id) {
      return "https://drive.google.com/thumbnail?id=" + id + "&sz=w900";
    }

    // =================================================================
    // 2. DỮ LIỆU DỊCH VỤ CHUẨN FLATSOME (ĐÚNG ẢNH & TÊN DANH MỤC)
    // =================================================================
    const SERVICES = [
      {
        id: "dv-1",
        category: "xe-tai",
        categoryLabel: "Thuê xe tải",
        name: "Thuê xe tải chở đồ (500kg - 2 tấn)",
        driveId: "1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I",
        originalPrice: 300000,
        salePrice: 250000,
        discount: 17,
        desc: "Dịch vụ cho thuê xe tải thùng kín, mui bạt từ 500kg, 1 tấn, 1.5 tấn đến 2 tấn chở hàng nội thành Đà Nẵng và đi tỉnh. Xe đời mới, sạch sẽ, tài xế rành đường và hỗ trợ sắp xếp hàng hóa cẩn thận."
      },
      {
        id: "dv-2",
        category: "chuyen-tro",
        categoryLabel: "Chuyển trọ A-Z",
        name: "Chuyển trọ trọn gói (A-Z)",
        driveId: "1vyTJbcu4sx0a3nn9SSzzzaVSoIH9j8N0",
        originalPrice: 750000,
        salePrice: 590000,
        discount: 21,
        desc: "Gói chuyển phòng trọ trọn gói từ A đến Z tại Đà Nẵng: bao gồm xe tải, nhân viên bốc xếp 2 đầu, đóng gói đồ đạc, bọc màng PE chống trầy cho tủ lạnh, máy giặt và kê dọn gọn gàng tại phòng mới."
      },
      {
        id: "dv-3",
        category: "sinh-vien",
        categoryLabel: "Trọ sinh viên",
        name: "Chuyển phòng trọ sinh viên (Giá rẻ)",
        driveId: "1wVJURAIBSqDqaTltm5w27VGSk_c0__Zt",
        originalPrice: 450000,
        salePrice: 350000,
        discount: 22,
        desc: "Chương trình ưu đãi đặc biệt dành cho học sinh, sinh viên các trường đại học, cao đẳng tại Đà Nẵng. Chi phí siêu tiết kiệm, xe tải nhỏ vào tận kiệt/hẻm, hỗ trợ nhiệt tình không ngại nắng mưa."
      },
      {
        id: "dv-4",
        category: "chuyen-nha",
        categoryLabel: "Chuyển nhà",
        name: "Chuyển nhà / Căn hộ chung cư",
        driveId: "1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n",
        originalPrice: 1450000,
        salePrice: 1190000,
        discount: 18,
        desc: "Chuyển nhà nguyên căn và căn hộ chung cư chuyên nghiệp tại Đà Nẵng. Hỗ trợ làm thủ tục đăng ký thang máy chung cư, phân loại đóng gói đồ dễ vỡ, tháo lắp giường tủ và bảo hiểm tài sản 100%."
      },
      {
        id: "dv-5",
        category: "van-phong",
        categoryLabel: "Văn phòng",
        name: "Chuyển văn phòng nhỏ",
        driveId: "14bYOmXe7wOl4GHeUJvYHZzbIewwdfkeN",
        originalPrice: 1600000,
        salePrice: 1290000,
        discount: 19,
        desc: "Vận chuyển bàn ghế làm việc, máy tính, tủ hồ sơ, thiết bị văn phòng nhanh gọn ngoài giờ hành chính hoặc cuối tuần, đảm bảo không gián đoạn hoạt động kinh doanh của doanh nghiệp."
      },
      {
        id: "dv-6",
        category: "boc-xep",
        categoryLabel: "Bốc xếp & Tháo lắp",
        name: "Dịch vụ bốc xếp / Tháo lắp nội thất",
        driveId: "1WmhFO-N9owwlmwGlJu7yyVgqdJyw8k3D",
        originalPrice: 250000,
        salePrice: 200000,
        discount: 20,
        desc: "Cung cấp nhân công bốc xếp khỏe mạnh, cẩn thận theo giờ hoặc trọn gói. Nhận tháo lắp giường gỗ, tủ quần áo, bàn học, máy giặt và khiêng đồ nặng lên tầng lầu an toàn."
      },
      {
        id: "dv-7",
        category: "xe-tai",
        categoryLabel: "Thuê xe tải",
        name: "Thuê xe tải 1 tấn thùng kín chở hàng",
        driveId: "1Nrtr-fLPlZrlnVY_MRw8HsOnLbfZxH1I",
        originalPrice: 420000,
        salePrice: 350000,
        discount: 17,
        desc: "Xe tải 1 tấn thùng kín chống mưa nắng tuyệt đối, kích thước thùng rộng 3.0m × 1.6m × 1.6m, chạy được các tuyến đường nội thành Đà Nẵng, phù hợp chở đồ gia đình và hàng hóa cửa hàng."
      },
      {
        id: "dv-8",
        category: "xe-tai",
        categoryLabel: "Thuê xe tải",
        name: "Thuê xe tải 1.5 tấn - 2 tấn đi tỉnh",
        driveId: "1hvF4nn-FpxdWRdYVaqrwEmZa6ZKeLY3n",
        originalPrice: 680000,
        salePrice: 550000,
        discount: 19,
        desc: "Xe tải 1.5 tấn và 2 tấn thùng dài 3.5m - 4.3m chuyên chuyển nhà nhiều đồ, chở hàng hóa cồng kềnh nội thành Đà Nẵng và tuyến đi Hội An, Quảng Nam, Huế với cước phí tiết kiệm."
      }
    ];

    // =================================================================
    // 3. DỮ LIỆU 3 BÀI VIẾT TIN TỨC (DÙNG ĐÚNG 3 ẢNH GOOGLE DRIVE)
    // =================================================================
    const NEWS_POSTS = [
      {
        id: "news-1",
        title: "Kinh nghiệm chuyển phòng trọ sinh viên tại Đà Nẵng tiết kiệm, không thất lạc đồ",
        date: "20/12/2026",
        driveId: "1jYpAHLvOQwCXmjZDAGpvbT0TvMxIvr76",
        excerpt: "Hướng dẫn cách phân loại đồ đạc, tận dụng thùng carton và chọn xe tải 500kg phù hợp giúp sinh viên tiết kiệm đến 40% chi phí chuyển trọ.",
        content: "Khi chuyển phòng trọ tại Đà Nẵng, bạn nên lên danh sách các vật dụng quan trọng trước 2 ngày. Hãy phân loại riêng quần áo, sách vở và đồ dễ vỡ vào từng thùng carton có ghi chú rõ ràng. Với lượng đồ trung bình của 1-2 sinh viên, việc thuê xe tải 500kg kèm hỗ trợ bốc xếp của Vận Tải A Châu sẽ giúp vận chuyển gọn trong 1 chuyến duy nhất, tiết kiệm thời gian và tránh hư hỏng đồ điện tử."
      },
      {
        id: "news-2",
        title: "Cách chọn tải trọng xe tải 500kg, 1 tấn hay 1.5 tấn khi chuyển nhà chung cư",
        date: "14/12/2026",
        driveId: "1ZxESJj2puuNI7S6QaaI9rb2q1Pep5d_0",
        excerpt: "Chọn đúng loại xe tải ngay từ đầu giúp bạn không phải chạy 2 chuyến tốn kém hay lãng phí không gian thùng xe.",
        content: "Nhiều khách hàng phân vân không biết nên đặt xe tải loại nào cho phù hợp. Nếu bạn chỉ có đồ cá nhân và vài thùng quần áo, xe 500kg là lựa chọn tối ưu. Nếu phòng có thêm tủ lạnh, máy giặt, nệm và giường tháo rời, xe tải 1 tấn đến 1.5 tấn sẽ đảm bảo xếp gọn toàn bộ trong 1 chuyến. Bạn chỉ cần chụp ảnh đồ đạc gửi qua Zalo 0905.464.553, Vận Tải A Châu sẽ tư vấn chính xác loại xe tiết kiệm nhất."
      },
      {
        id: "news-3",
        title: "Lưu ý quan trọng khi đóng gói tủ lạnh, máy giặt và nội thất gỗ trước khi vận chuyển",
        date: "05/12/2026",
        driveId: "1ZE7jS4g09LBQeNh3lzlClqg_kW9xxaHt",
        excerpt: "Mẹo xả đông tủ lạnh, cố định lồng máy giặt và bọc màng PE chống trầy xước giúp thiết bị luôn bền đẹp sau khi chuyển đến nhà mới.",
        content: "Trước khi chuyển nhà khoảng 4-6 tiếng, hãy rút điện và xả sạch nước bên trong tủ lạnh, lấy hết khay kính ra bọc riêng. Đối với máy giặt, cần xả hết nước ở ống thoát và quấn màng PE quanh thân máy. Đồ gỗ nội thất như tủ quần áo, bàn làm việc nên được tháo rời từng mảng và đánh dấu ốc vít để khi sang địa chỉ mới có thể lắp đặt lại chắc chắn như ban đầu."
      }
    ];

    // =================================================================
    // 4. TRẠNG THÁI ỨNG DỤNG & FORMAT TIỀN TỆ
    // =================================================================
    let currentFilter = "all";
    let currentSearch = "";
    let cart = [];

    function formatVND(amount) {
      return amount.toLocaleString("vi-VN") + "đ";
    }

    // =================================================================
    // 5. RENDER LƯỚI DỊCH VỤ CHUẨN FLATSOME (2 CỘT MOBILE / 4 CỘT PC)
    // =================================================================
    function renderServices() {
      const grid = document.getElementById("servicesGrid");
      const statusBox = document.getElementById("searchStatus");
      const statusText = document.getElementById("searchStatusText");

      let filtered = SERVICES.filter((item) => {
        const matchCat =
          currentFilter === "all" ||
          item.category === currentFilter ||
          (currentFilter === "chuyen-nha" && (item.category === "chuyen-nha" || item.category === "van-phong"));

        const keyword = currentSearch.trim().toLowerCase();
        const matchSearch =
          !keyword ||
          item.name.toLowerCase().includes(keyword) ||
          item.categoryLabel.toLowerCase().includes(keyword) ||
          item.desc.toLowerCase().includes(keyword);

        return matchCat && matchSearch;
      });

      if (currentSearch.trim()) {
        statusBox.classList.remove("hidden");
        statusText.textContent = `Tìm thấy ${filtered.length} dịch vụ cho từ khóa "${currentSearch}"`;
      } else {
        statusBox.classList.add("hidden");
      }

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-2 md:col-span-3 lg:col-span-4 text-center py-10 bg-slate-50 rounded-xl border border-slate-200">
            <p class="text-slate-600 text-sm mb-3">Không tìm thấy dịch vụ phù hợp với từ khóa của bạn.</p>
            <button type="button" onclick="resetSearch()" class="px-4 py-2 rounded-lg bg-[#0B3B78] text-white text-xs font-semibold">Xem tất cả dịch vụ</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = filtered
        .map(
          (item) => `
          <article class="flatsome-card group">
            <!-- Khu vực ảnh dịch vụ + % Giảm giá góc trái trên chuẩn Flatsome -->
            <div class="relative aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openServiceDetail('${item.id}')">
              <span class="flatsome-sale-badge">-${item.discount}%</span>
              <img
                src="${driveImgUrl(item.driveId)}"
                data-drive-id="${item.driveId}"
                data-fallback="${item.categoryLabel}"
                onerror="handleImgError(this)"
                alt="${item.name}"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              >
            </div>

            <!-- Thông tin sản phẩm chữ nhỏ chuẩn Flatsome -->
            <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
              <div>
                <div class="text-[10.5px] uppercase tracking-wide text-slate-400 font-semibold mb-0.5 truncate">
                  ${item.categoryLabel}
                </div>
                <h3 onclick="openServiceDetail('${item.id}')" class="flatsome-product-title cursor-pointer hover:text-[#0B3B78] mb-2">
                  ${item.name}
                </h3>
              </div>

              <div>
                <!-- Giá gốc gạch ngang + Giá khuyến mãi chuẩn Flatsome -->
                <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                  <span class="text-[11px] sm:text-[12px] text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
                  <span class="text-[13.5px] sm:text-[15px] font-bold text-[#E65100]">${formatVND(item.salePrice)}</span>
                </div>

                <!-- Nút hành động gọn đẹp -->
                <div class="flex items-center gap-1.5">
                  <button type="button" onclick="addToCart('${item.id}')"
                    class="flex-1 py-1.5 sm:py-2 px-2 rounded-lg bg-[#0B3B78] hover:bg-[#072854] text-white text-[11px] sm:text-[12px] font-semibold transition flex items-center justify-center gap-1">
                    <i class="fa-solid fa-cart-plus text-[11px]"></i>
                    <span>Đặt ngay</span>
                  </button>
                  <button type="button" onclick="openServiceDetail('${item.id}')" aria-label="Xem chi tiết ${item.name}"
                    class="py-1.5 sm:py-2 px-2.5 rounded-lg border border-slate-200 hover:border-[#0B3B78] text-slate-600 hover:text-[#0B3B78] text-[11px] sm:text-[12px] transition">
                    <i class="fa-regular fa-eye"></i>
                  </button>
                </div>
              </div>
            </div>
          </article>
        `
        )
        .join("");
    }

    function filterServices(cat) {
      currentFilter = cat;
      document.querySelectorAll(".filter-btn").forEach((btn) => {
        const isActive = btn.dataset.filter === cat || (cat === "van-phong" && btn.dataset.filter === "chuyen-nha");
        if (isActive) {
          btn.classList.add("bg-[#0B3B78]", "text-white");
          btn.classList.remove("bg-slate-100", "text-slate-700");
        } else {
          btn.classList.remove("bg-[#0B3B78]", "text-white");
          btn.classList.add("bg-slate-100", "text-slate-700");
        }
      });
      renderServices();
    }

    function handleSearchSubmit(e, inputId) {
      e.preventDefault();
      const input = document.getElementById(inputId);
      currentSearch = input ? input.value : "";
      currentFilter = "all";
      filterServices("all");
      const sec = document.getElementById("dich-vu");
      if (sec) sec.scrollIntoView({ behavior: "smooth" });
    }

    function resetSearch() {
      currentSearch = "";
      const dInput = document.getElementById("desktopSearchInput");
      const mInput = document.getElementById("mobileSearchInput");
      if (dInput) dInput.value = "";
      if (mInput) mInput.value = "";
      filterServices("all");
    }

    // =================================================================
    // 6. RENDER 3 BÀI VIẾT TIN TỨC TRANG CHỦ
    // =================================================================
    function renderNews() {
      const grid = document.getElementById("newsGrid");
      grid.innerHTML = NEWS_POSTS.map(
        (post) => `
        <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden cursor-pointer" onclick="openNewsDetail('${post.id}')">
            <img
              src="${driveImgUrl(post.driveId)}"
              data-drive-id="${post.driveId}"
              data-fallback="TIN TUC A CHAU"
              onerror="handleImgError(this)"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            >
          </div>
          <div class="p-4 flex-1 flex flex-col justify-between">
            <div>
              <div class="text-[11.5px] text-slate-400 mb-1.5">
                <i class="fa-regular fa-calendar mr-1"></i>${post.date} • Kinh nghiệm vận chuyển
              </div>
              <h3 onclick="openNewsDetail('${post.id}')" class="text-[14.5px] font-bold text-[#0B3B78] hover:text-[#E65100] cursor-pointer leading-snug mb-2">
                ${post.title}
              </h3>
              <p class="text-[12.5px] text-slate-600 leading-relaxed mb-3">
                ${post.excerpt}
              </p>
            </div>
            <button type="button" onclick="openNewsDetail('${post.id}')" class="self-start text-[12.5px] font-semibold text-[#E65100] hover:underline flex items-center gap-1">
              <span>Đọc chi tiết</span>
              <i class="fa-solid fa-arrow-right text-[10px]"></i>
            </button>
          </div>
        </article>
      `
      ).join("");
    }

    // =================================================================
    // 7. SLIDER 2 BANNER TỰ TRƯỢT SANG PHẢI MỖI 3 GIÂY
    // =================================================================
    let currentSlide = 0;
    const totalSlides = 2;
    let slideTimer = null;

    function updateSlider() {
      const track = document.getElementById("heroTrack");
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      for (let i = 0; i < totalSlides; i++) {
        const dot = document.getElementById("dot-" + i);
        if (!dot) continue;
        if (i === currentSlide) {
          dot.className = "w-6 h-2 rounded-full bg-[#E65100] transition-all";
        } else {
          dot.className = "w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all";
        }
      }
    }

    function nextSlide() {
      currentSlide = (currentSlide + 1) % totalSlides;
      updateSlider();
    }

    function prevSlide() {
      currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
      updateSlider();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlider();
      restartSliderTimer();
    }

    function restartSliderTimer() {
      if (slideTimer) clearInterval(slideTimer);
      slideTimer = setInterval(nextSlide, 3000); // Tự trượt sau mỗi 3 giây
    }

    // =================================================================
    // 8. CHUYỂN TAB BẢNG GIÁ
    // =================================================================
    function switchPriceTab(tabKey) {
      document.querySelectorAll(".price-tab-panel").forEach((el) => el.classList.add("hidden"));
      const targetPanel = document.getElementById("priceTab-" + tabKey);
      if (targetPanel) targetPanel.classList.remove("hidden");

      document.querySelectorAll(".price-tab-btn").forEach((btn) => {
        btn.classList.remove("bg-[#0B3B78]", "text-white", "shadow-sm");
        btn.classList.add("bg-white", "text-slate-700", "border", "border-slate-200");
      });
      const activeBtn = document.getElementById("tabBtn-" + tabKey);
      if (activeBtn) {
        activeBtn.classList.add("bg-[#0B3B78]", "text-white", "shadow-sm");
        activeBtn.classList.remove("bg-white", "text-slate-700", "border", "border-slate-200");
      }
    }

    // =================================================================
    // 9. GIỎ HÀNG & ĐẶT DỊCH VỤ (KHÔNG DÙNG ALERT)
    // =================================================================
    function addToCart(serviceId) {
      const item = SERVICES.find((s) => s.id === serviceId);
      if (!item) return;

      const existing = cart.find((c) => c.id === serviceId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...item, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${item.name}" vào giỏ dịch vụ`);
    }

    function changeCartQty(serviceId, delta) {
      const idx = cart.findIndex((c) => c.id === serviceId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalCount = cart.reduce((sum, i) => sum + i.qty, 0);
      const totalAmount = cart.reduce((sum, i) => sum + i.salePrice * i.qty, 0);

      document.getElementById("cartCountBadge").textContent = totalCount;
      document.getElementById("cartTotalPrice").textContent = formatVND(totalAmount);

      const list = document.getElementById("cartItemsList");
      if (cart.length === 0) {
        list.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-[13px]">
            <i class="fa-solid fa-bag-shopping text-3xl mb-2 opacity-40 block"></i>
            Chưa có dịch vụ nào trong giỏ hàng.
          </div>
        `;
        return;
      }

      list.innerHTML = cart
        .map(
          (item) => `
          <div class="flex items-center gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
            <img src="${driveImgUrl(item.driveId)}" data-drive-id="${item.driveId}" data-fallback="DV" onerror="handleImgError(this)"
              alt="${item.name}" class="w-14 h-14 rounded-lg object-cover shrink-0">
            <div class="flex-1 min-w-0">
              <div class="text-[12.5px] font-semibold text-slate-800 leading-snug mb-1">${item.name}</div>
              <div class="text-[12.5px] font-bold text-[#E65100]">${formatVND(item.salePrice)}</div>
              <div class="flex items-center gap-2 mt-1.5">
                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">-</button>
                <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-bold">+</button>
              </div>
            </div>
          </div>
        `
        )
        .join("");
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast("Vui lòng chọn ít nhất 1 dịch vụ trước khi đặt.");
        return;
      }
      const summary = cart.map((c) => `${c.name} (x${c.qty})`).join(", ");
      closeCartDrawer();
      const noteField = document.getElementById("qNote");
      if (noteField) {
        noteField.value = "Đặt dịch vụ từ giỏ hàng: " + summary;
      }
      const formSection = document.getElementById("bao-gia-form");
      if (formSection) formSection.scrollIntoView({ behavior: "smooth" });
      showToast("Đã chuyển danh sách dịch vụ xuống form báo giá bên dưới!");
    }

    // =================================================================
    // 10. MODAL CHI TIẾT DỊCH VỤ, BÀI VIẾT & FORM BÁO GIÁ
    // =================================================================
    function openServiceDetail(serviceId) {
      const item = SERVICES.find((s) => s.id === serviceId);
      if (!item) return;
      document.getElementById("modalTitle").textContent = item.name;
      document.getElementById("modalBody").innerHTML = `
        <div class="relative rounded-xl overflow-hidden mb-4 aspect-[16/10] bg-slate-100">
          <span class="flatsome-sale-badge">-${item.discount}%</span>
          <img src="${driveImgUrl(item.driveId)}" data-drive-id="${item.driveId}" data-fallback="${item.categoryLabel}" onerror="handleImgError(this)"
            alt="${item.name}" class="w-full h-full object-cover">
        </div>
        <div class="flex items-baseline gap-2 mb-3">
          <span class="text-sm text-slate-400 line-through">${formatVND(item.originalPrice)}</span>
          <span class="text-xl font-extrabold text-[#E65100]">${formatVND(item.salePrice)}</span>
          <span class="text-xs text-slate-500">/ chuyến cơ bản</span>
        </div>
        <p class="text-[13.5px] text-slate-600 leading-relaxed mb-4">${item.desc}</p>
        <div class="flex flex-wrap gap-2.5">
          <button type="button" onclick="addToCart('${item.id}'); closeDetailModal();"
            class="flex-1 py-2.5 px-4 rounded-lg bg-[#0B3B78] hover:bg-[#072854] text-white text-[13px] font-bold transition">
            Thêm vào giỏ dịch vụ
          </button>
          <a href="#bao-gia-form" onclick="prefillQuote('${item.name}'); closeDetailModal();"
            class="flex-1 text-center py-2.5 px-4 rounded-lg bg-[#E65100] hover:bg-[#CC4600] text-white text-[13px] font-bold transition">
            Yêu cầu báo giá
          </a>
        </div>
      `;
      showDetailModal();
    }

    function openNewsDetail(postId) {
      const post = NEWS_POSTS.find((p) => p.id === postId);
      if (!post) return;
      document.getElementById("modalTitle").textContent = "Tin tức vận chuyển";
      document.getElementById("modalBody").innerHTML = `
        <img src="${driveImgUrl(post.driveId)}" data-drive-id="${post.driveId}" data-fallback="TIN TUC" onerror="handleImgError(this)"
          alt="${post.title}" class="w-full rounded-xl aspect-[16/10] object-cover mb-4">
        <div class="text-xs text-slate-400 mb-1.5"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • Vận Tải A Châu Đà Nẵng</div>
        <h4 class="text-base sm:text-lg font-bold text-[#0B3B78] mb-3 leading-snug">${post.title}</h4>
        <p class="text-[13.5px] text-slate-700 leading-relaxed mb-4">${post.content}</p>
        <div class="p-3.5 bg-slate-50 rounded-xl border border-slate-200 flex flex-wrap items-center justify-between gap-2">
          <span class="text-[13px] font-semibold text-[#0B3B78]">Cần tư vấn đặt xe nhanh tại Đà Nẵng?</span>
          <a href="tel:0905464553" class="px-3.5 py-2 rounded-lg bg-[#E65100] text-white text-xs font-bold">Gọi 0905.464.553</a>
        </div>
      `;
      showDetailModal();
    }

    function prefillQuote(serviceName) {
      const sel = document.getElementById("qService");
      if (sel) {
        for (let i = 0; i < sel.options.length; i++) {
          if (sel.options[i].value === serviceName) {
            sel.selectedIndex = i;
            break;
          }
        }
      }
    }

    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById("qName").value.trim();
      const phone = document.getElementById("qPhone").value.trim();
      const service = document.getElementById("qService").value;
      const truck = document.getElementById("qTruck").value;

      document.getElementById("modalTitle").textContent = "Đã tiếp nhận yêu cầu báo giá";
      document.getElementById("modalBody").innerHTML = `
        <div class="text-center py-2">
          <div class="w-14 h-14 mx-auto mb-3 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-2xl">
            <i class="fa-solid fa-check"></i>
          </div>
          <h4 class="text-base font-bold text-[#0B3B78] mb-2">Cảm ơn ${name}!</h4>
          <p class="text-[13.5px] text-slate-600 leading-relaxed mb-4">
            Vận Tải A Châu đã nhận yêu cầu dịch vụ <strong>${service}</strong> (${truck}) với số điện thoại <strong>${phone}</strong>. Nhân viên điều phối tại Đà Nẵng sẽ gọi lại báo giá trong 5 phút.
          </p>
          <div class="flex items-center justify-center gap-2.5">
            <a href="tel:0905464553" class="px-4 py-2 rounded-lg bg-[#E65100] text-white text-xs font-bold">Gọi gấp: 0905.464.553</a>
            <button type="button" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-slate-100 text-slate-700 text-xs font-semibold">Đóng</button>
          </div>
        </div>
      `;
      showDetailModal();
      e.target.reset();
    }

    function showDetailModal() {
      const m = document.getElementById("detailModal");
      m.classList.remove("hidden");
      m.classList.add("flex");
    }

    function closeDetailModal() {
      const m = document.getElementById("detailModal");
      m.classList.add("hidden");
      m.classList.remove("flex");
    }

    // =================================================================
    // 11. DRAWER MOBILE & CART + TOAST
    // =================================================================
    function openMobileDrawer() {
      document.getElementById("mobileDrawerBackdrop").classList.remove("hidden");
      document.getElementById("mobileDrawer").classList.remove("-translate-x-full");
    }
    function closeMobileDrawer() {
      document.getElementById("mobileDrawerBackdrop").classList.add("hidden");
      document.getElementById("mobileDrawer").classList.add("-translate-x-full");
    }

    function openCartDrawer() {
      document.getElementById("cartBackdrop").classList.remove("hidden");
      document.getElementById("cartDrawer").classList.remove("translate-x-full");
    }
    function closeCartDrawer() {
      document.getElementById("cartBackdrop").classList.add("hidden");
      document.getElementById("cartDrawer").classList.add("translate-x-full");
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById("toastBox");
      box.textContent = msg;
      box.classList.remove("hidden");
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add("hidden");
      }, 2800);
    }

    // =================================================================
    // 12. KHỞI TẠO SỰ KIỆN KHI TẢI TRANG
    // =================================================================
    window.addEventListener("DOMContentLoaded", () => {
      renderServices();
      renderNews();
      updateCartUI();

      // Khởi chạy slider tự trượt 3 giây
      updateSlider();
      restartSliderTimer();

      const heroEl = document.getElementById("heroSlider");
      heroEl.addEventListener("mouseenter", () => clearInterval(slideTimer));
      heroEl.addEventListener("mouseleave", restartSliderTimer);

      // Hỗ trợ vuốt cảm ứng trên điện thoại cho banner
      let touchStartX = 0;
      heroEl.addEventListener("touchstart", (e) => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      heroEl.addEventListener("touchend", (e) => {
        const diff = touchStartX - e.changedTouches[0].screenX;
        if (Math.abs(diff) > 40) {
          if (diff > 0) nextSlide();
          else prevSlide();
          restartSliderTimer();
        }
      }, { passive: true });

      document.getElementById("heroPrevBtn").addEventListener("click", () => {
        prevSlide();
        restartSliderTimer();
      });
      document.getElementById("heroNextBtn").addEventListener("click", () => {
        nextSlide();
        restartSliderTimer();
      });

      document.getElementById("mobileMenuBtn").addEventListener("click", openMobileDrawer);
      document.getElementById("cartOpenBtn").addEventListener("click", openCartDrawer);
      document.getElementById("mobileSearchToggle").addEventListener("click", () => {
        document.getElementById("mobileSearchBox").classList.toggle("hidden");
      });
    });
  </script>
</body>
</html>
