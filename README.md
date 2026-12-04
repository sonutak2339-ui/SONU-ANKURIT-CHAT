```html
<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>सोनू अंकुरित दाल चना चाट | Sonu Ankurit Dal Chana Chat</title>
  <!-- Load Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter & Noto Sans Devanagari fonts for crisp Hindi + English typography -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+Devanagari:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans Devanagari"', 'Inter', 'system-ui', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#E23744',
              darkRed: '#C82333',
              orange: '#FF6B35',
              softBg: '#FFF8F7',
              green: '#24963F',
            },
          },
        },
      },
    };
  </script>
  <style>
    /* Smooth subtle scrollbar & safe bottom padding for sticky cart bar */
    body {
      padding-bottom: 96px;
      -webkit-tap-highlight-color: transparent;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-gray-50 text-gray-900 antialiased selection:bg-red-100 selection:text-red-700">

  <!-- ===================================================================== -->
  <!-- OWNER CONFIGURATION (EDIT WHATSAPP NUMBER, UPI ID & MENU ITEMS HERE)  -->
  <!-- ===================================================================== -->
  <script>
    const SHOP_CONFIG = {
      whatsappNumber: '919999999999', // Replace with owner's 10-digit number prefixed with 91 (e.g., 919876543210)
      upiId: 'sonuchat@upi',          // Replace with shop's actual UPI ID
      shopNameHi: 'सोनू अंकुरित दाल चना चाट',
      shopNameEn: 'Sonu Ankurit Dal Chana Chat',
      taglineHi: 'ताज़ा अंकुरित मूंग, दाल और काला चना चाट • शुद्ध व चटपटा',
      taglineEn: 'Fresh Sprouted Moong, Dal & Kala Chana Chaat • Fresh & Tangy',
      locationHi: 'मुख्य बाज़ार • 20-30 मिनट डिलीवरी',
      locationEn: 'Main Market • 20-30 mins delivery',
      overallRating: '4.8',
      totalReviews: '1.2K+',
      isOpen: true,
      deliveryFee: 20,
      freeDeliveryAbove: 199,
      gstRate: 0.05, // 5% packaging/tax
    };

    /**
     * EASY-TO-EDIT MENU ITEMS ARRAY (WITH HALF PLATE & FULL PLATE PRICES)
     * Edit halfPrice, fullPrice (in ₹), names, descriptions, or badges below.
     */
    const MENU_ITEMS = [
      {
        id: 'ankurit-moong-dal-chaat',
        nameHi: 'अंकुरित मूंग दाल चाट',
        nameEn: 'Sprouted Moong Dal Chaat',
        halfPrice: 40,
        fullPrice: 70,
        halfLabelHi: 'हाफ प्लेट (250g)',
        halfLabelEn: 'Half Plate (200g)',
        fullLabelHi: 'फुल प्लेट (4500g)',
        fullLabelEn: 'Full Plate (380g)',
        rating: 4.8,
        ratingCount: '450+',
        isVeg: true,
        isBestseller: true,
        isSpicy: true,
        isHealthy: true,
        isCombo: false,
        descHi: 'ताज़ा अंकुरित हरी मूंग, बारीक प्याज़, टमाटर, खीरा, हरा धनिया, नींबू और घर का पिसा चाट मसाला।',
        descEn: 'Freshly sprouted green moong tossed with onions, tomatoes, cucumber, coriander, lemon & house chaat masala.',
        image: 'https://placehold.co/320x240/FFF0E5/C82333?text=Moong+Dal+Chaat',
      },
      {
        id: 'kala-chana-masala-chaat',
        nameHi: 'काला चना मसाला चाट',
        nameEn: 'Kala Chana Masala Chaat',
        halfPrice: 40,
        fullPrice: 70,
        halfLabelHi: 'हाफ प्लेट (200g)',
        halfLabelEn: 'Half Plate (200g)',
        fullLabelHi: 'फुल प्लेट (450g)',
        fullLabelEn: 'Full Plate (4500g)',
        rating: 4.7,
        ratingCount: '330+',
        isVeg: true,
        isBestseller: true,
        isSpicy: true,
        isHealthy: true,
        isCombo: false,
        descHi: 'प्रोटीन से भरपूर अंकुरित देसी काला चना, अनारदाना, हरी मिर्च, भुना जीरा और ताज़ा नींबू रस।',
        descEn: 'Protein-rich sprouted desi black chana with pomegranate, green chilli, roasted cumin & fresh lime juice.',
        image: 'https://placehold.co/320x240/FFE8D6/9B1C1C?text=Kala+Chana+Chaat',
      },
      {
        id: 'special-mix-dal-chana-chaat',
        nameHi: 'स्पेशल मिक्स दाल चना चाट',
        nameEn: 'Special Mix Dal Chana Chaat',
        halfPrice: 50,
        fullPrice: 85,
        halfLabelHi: 'हाफ प्लेट (220g)',
        halfLabelEn: 'Half Plate (220g)',
        fullLabelHi: 'फुल प्लेट (420g)',
        fullLabelEn: 'Full Plate (420g)',
        rating: 4.9,
        ratingCount: '580+',
        isVeg: true,
        isBestseller: true,
        isSpicy: false,
        isHealthy: true,
        isCombo: false,
        descHi: 'अंकुरित मूंग, मोठ, मसूर दाल व काला चना का सुपर हेल्दी कॉम्बो — जिम और मॉर्निंग वॉक वालों की पहली पसंद।',
        descEn: 'Super-healthy blend of sprouted moong, moth, lentil dal & black chana — top pick for fitness lovers.',
        image: 'https://placehold.co/320x240/FFF4E6/E23744?text=Mix+Dal+Chana+Bowl',
      },
      {
        id: 'paneer-ankurit-chaat',
        nameHi: 'पनीर अंकुरित चाट',
        nameEn: 'Paneer Sprout Chaat',
        halfPrice: 60,
        fullPrice: 110,
        halfLabelHi: 'हाफ प्लेट (220g)',
        halfLabelEn: 'Half Plate (220g)',
        fullLabelHi: 'फुल प्लेट (420g)',
        fullLabelEn: 'Full Plate (420g)',
        rating: 4.7,
        ratingCount: '215+',
        isVeg: true,
        isBestseller: false,
        isSpicy: true,
        isHealthy: true,
        isCombo: false,
        descHi: 'नरम ताज़ा पनीर क्यूब्स, अंकुरित दाल-चना, पुदीना चटनी, क्रिस्पी सेव और चाट मसाले का शाही स्वाद।',
        descEn: 'Soft fresh paneer cubes with sprouted dal-chana, mint chutney, crispy sev & tangy chaat seasoning.',
        image: 'https://placehold.co/320x240/FFF0E5/B91C1C?text=Paneer+Sprout+Chaat',
      },
      {
        id: 'dahi-bhalla-style-ankurit',
        nameHi: 'दही भल्ला स्टाइल अंकुरित चाट',
        nameEn: 'Dahi Bhalla Style Sprout Chaat',
        halfPrice: 45,
        fullPrice: 80,
        halfLabelHi: 'हाफ प्लेट',
        halfLabelEn: 'Half Plate',
        fullLabelHi: 'फुल प्लेट',
        fullLabelEn: 'Full Plate',
        rating: 4.6,
        ratingCount: '240+',
        isVeg: true,
        isBestseller: false,
        isSpicy: false,
        isHealthy: false,
        isCombo: false,
        descHi: 'ठंडा मलाईदार दही, खजूर-इमली की मीठी सोंठ, तीखी हरी चटनी और कुरकुरे अंकुरित दाल-चना का लाजवाब स्वाद।',
        descEn: 'Chilled creamy curd, sweet tamarind-date chutney, spicy green chutney & crisp sprouted dal-chana.',
        image: 'https://placehold.co/320x240/FEF3C7/92400E?text=Dahi+Sprout+Chaat',
      },
      {
        id: 'nimbu-pudina-chatpati-chaat',
        nameHi: 'नींबू-पुदीना चटपटी चाट',
        nameEn: 'Nimbu-Pudina Chatpati Chaat',
        halfPrice: 35,
        fullPrice: 65,
        halfLabelHi: 'हाफ प्लेट',
        halfLabelEn: 'Half Plate',
        fullLabelHi: 'फुल प्लेट',
        fullLabelEn: 'Full Plate',
        rating: 4.7,
        ratingCount: '195+',
        isVeg: true,
        isBestseller: false,
        isSpicy: true,
        isHealthy: true,
        isCombo: false,
        descHi: 'ताज़ा पुदीना चटनी, भरपूर नींबू रस, काला नमक, भुना जीरा और हरी मिर्च के साथ ज़ायकेदार अंकुरित चाट।',
        descEn: 'Zesty sprouted chaat tossed with fresh mint chutney, generous lime juice, black salt & roasted cumin.',
        image: 'https://placehold.co/320x240/ECFDF5/065F46?text=Nimbu+Pudina+Chaat',
      },
      {
        id: 'family-chaat-box',
        nameHi: 'सोनू फैमिली चाट बॉक्स',
        nameEn: 'Sonu Family Chaat Box',
        halfPrice: 130,
        fullPrice: 240,
        halfLabelHi: 'मिनी फैमिली पैक (2 प्लेट)',
        halfLabelEn: 'Mini Family Pack (2 Plates)',
        fullLabelHi: 'फुल फैमिली बॉक्स (4 प्लेट)',
        fullLabelEn: 'Full Family Box (4 Plates)',
        rating: 4.9,
        ratingCount: '175+',
        isVeg: true,
        isBestseller: true,
        isSpicy: true,
        isHealthy: false,
        isCombo: true,
        descHi: 'परिवार और दोस्तों के लिए स्पेशल कॉम्बो — मूंग चाट, काला चना चाट, मिक्स दाल चाट व एक्स्ट्रा चटनी-मसाला।',
        descEn: 'Special group combo — Moong Chaat, Kala Chana Chaat, Mix Dal Chaat with extra chutneys & masala.',
        image: 'https://placehold.co/320x240/FEE2E2/991B1B?text=Family+Chaat+Box',
      },
    ];
  </script>

  <!-- ===================================================================== -->
  <!-- TOP STICKY HEADER (ZOMATO RESTAURANT BANNER + SEARCH + FILTER CHIPS)  -->
  <!-- ===================================================================== -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur-md border-b border-gray-200 shadow-sm">
    <div class="max-w-5xl mx-auto px-4 py-3">
      <!-- Row 1: Brand Title, Badges & Language Switcher -->
      <div class="flex items-start justify-between gap-3">
        <div class="min-w-0 flex-1">
          <div class="flex items-start gap-2.5">
            <span class="inline-flex items-center justify-center w-10 h-10 rounded-2xl bg-gradient-to-br from-brand-red to-brand-orange text-white font-extrabold text-xl shadow-sm shrink-0 mt-0.5">
              स
            </span>
            <div class="min-w-0 flex-1">
              <div class="flex flex-wrap items-center gap-1.5">
                <h1 id="brandTitle" class="text-base sm:text-xl font-extrabold text-gray-900 leading-tight truncate">
                  सोनू अंकुरित दाल चना चाट
                </h1>
                <!-- Zomato Rating Pill -->
                <span class="inline-flex items-center gap-0.5 text-[11px] font-extrabold bg-brand-green text-white px-2 py-0.5 rounded-md shadow-2xs shrink-0">
                  <span id="overallRatingVal">4.8</span> ★
                </span>
              </div>
              <p id="brandSubtitle" class="text-xs text-gray-500 truncate mt-0.5">
                ताज़ा अंकुरित मूंग, दाल और काला चना चाट • शुद्ध व चटपटा
              </p>
              <!-- Status Bar: Pure Veg + Live Open Badge + Location -->
              <div class="flex flex-wrap items-center gap-2 mt-1.5 text-[11px]">
                <span class="inline-flex items-center gap-1 font-bold text-brand-green bg-green-50 border border-green-200 px-2 py-0.5 rounded-full">
                  <span class="w-3 h-3 border-[1.4px] border-brand-green rounded-[2px] inline-flex items-center justify-center">
                    <span class="w-1.5 h-1.5 rounded-full bg-brand-green"></span>
                  </span>
                  <span id="pureVegHeaderBadge">100% शुद्ध शाकाहारी</span>
                </span>
                <span id="liveStatusBadge" class="inline-flex items-center gap-1 font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-full">
                  <span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>
                  <span id="liveStatusText">अभी खुला है</span>
                </span>
                <span id="locationInfoText" class="text-gray-500 font-medium hidden sm:inline">
                  • मुख्य बाज़ार • 20-30 मिनट डिलीवरी
                </span>
              </div>
            </div>
          </div>
        </div>

        <!-- Bilingual Toggle (हिंदी / EN) -->
        <div class="flex items-center bg-gray-100 p-1 rounded-xl border border-gray-200 shrink-0" role="group" aria-label="Language toggle">
          <button
            id="langHiBtn"
            type="button"
            onclick="setLanguage('hi')"
            class="px-2.5 py-1 text-xs font-bold rounded-lg transition bg-brand-red text-white shadow-xs"
          >
            हिंदी
          </button>
          <button
            id="langEnBtn"
            type="button"
            onclick="setLanguage('en')"
            class="px-2.5 py-1 text-xs font-bold rounded-lg transition text-gray-700 hover:text-gray-900"
          >
            EN
          </button>
        </div>
      </div>

      <!-- Row 2: Search Bar -->
      <div class="mt-3 relative">
        <span class="absolute inset-y-0 left-3.5 flex items-center text-gray-400 pointer-events-none">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M11 19a8 8 0 100-16 8 8 0 000 16z" />
          </svg>
        </span>
        <input
          id="searchInput"
          type="text"
          oninput="handleSearch(this.value)"
          placeholder="अंकुरित मूंग, काला चना, पनीर या दही चाट खोजें..."
          class="w-full pl-10 pr-9 py-2.5 text-sm bg-gray-100 focus:bg-white border border-gray-200 focus:border-brand-red rounded-xl outline-none transition"
        />
        <button
          id="clearSearchBtn"
          type="button"
          onclick="clearSearch()"
          class="hidden absolute inset-y-0 right-2.5 flex items-center text-gray-400 hover:text-gray-700 p-1 rounded-full"
          aria-label="Clear search"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Row 3: Quick Filter Chips -->
      <div class="mt-2.5 flex items-center gap-2 overflow-x-auto no-scrollbar pb-0.5">
        <button
          id="chip-all"
          type="button"
          onclick="toggleFilter('all')"
          class="filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-brand-red text-white border-brand-red shadow-xs"
        >
          <span id="chipAllText">सभी आइटम</span>
        </button>

        <button
          id="chip-bestseller"
          type="button"
          onclick="toggleFilter('bestseller')"
          class="filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-white text-gray-700 border-gray-300 hover:border-amber-500"
        >
          <span>🔥</span>
          <span id="chipBestsellerText">बेस्टसेलर</span>
        </button>

        <button
          id="chip-spicy"
          type="button"
          onclick="toggleFilter('spicy')"
          class="filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-white text-gray-700 border-gray-300 hover:border-orange-500"
        >
          <span>🌶️</span>
          <span id="chipSpicyText">चटपटा / तीखा</span>
        </button>

        <button
          id="chip-healthy"
          type="button"
          onclick="toggleFilter('healthy')"
          class="filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-white text-gray-700 border-gray-300 hover:border-brand-green"
        >
          <span>🥗</span>
          <span id="chipHealthyText">कम कैलोरी / हेल्दी</span>
        </button>

        <button
          id="chip-combo"
          type="button"
          onclick="toggleFilter('combo')"
          class="filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-white text-gray-700 border-gray-300 hover:border-purple-500"
        >
          <span>🍱</span>
          <span id="chipComboText">कॉम्बो</span>
        </button>
      </div>
    </div>
  </header>

  <!-- ===================================================================== -->
  <!-- MAIN MENU SECTION                                                     -->
  <!-- ===================================================================== -->
  <main class="max-w-5xl mx-auto px-4 pt-5">
    <!-- Section Heading & Live Item Count -->
    <div class="flex items-center justify-between mb-4">
      <div>
        <h2 id="menuHeading" class="text-lg sm:text-xl font-bold text-gray-900">
          आज का ताज़ा मेनू (हाफ व फुल प्लेट उपलब्ध)
        </h2>
        <p id="freeDeliveryBanner" class="text-xs text-brand-green font-medium mt-0.5">
          ₹199+ के ऑर्डर पर फ़्री डिलीवरी • ताज़ा तैयार चाट
        </p>
      </div>
      <span id="resultCount" class="text-xs font-semibold text-gray-500 bg-gray-100 px-2.5 py-1 rounded-full shrink-0"></span>
    </div>

    <!-- Menu Cards Grid -->
    <div id="menuGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

    <!-- Empty State when no search/filter matches -->
    <div id="emptyState" class="hidden text-center py-14 px-4 bg-white rounded-2xl border border-dashed border-gray-300 mt-4">
      <div class="text-4xl mb-2">🥣</div>
      <h3 id="emptyTitle" class="text-base font-bold text-gray-800">कोई आइटम नहीं मिला</h3>
      <p id="emptySubtitle" class="text-xs text-gray-500 mt-1 mb-4">कृपया दूसरा नाम या फ़िल्टर आज़माएँ।</p>
      <button
        type="button"
        onclick="resetFilters()"
        class="px-4 py-2 rounded-xl bg-brand-red text-white text-xs font-bold hover:bg-brand-darkRed transition"
      >
        <span id="resetBtnText">फ़िल्टर रीसेट करें</span>
      </button>
    </div>
  </main>

  <!-- ===================================================================== -->
  <!-- ZOMATO-STYLE VARIANT SELECTION BOTTOM SHEET (HALF / FULL PLATE)       -->
  <!-- ===================================================================== -->
  <div
    id="variantModalBackdrop"
    class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4"
    onclick="handleVariantBackdropClick(event)"
  >
    <div class="bg-white w-full max-w-md rounded-t-3xl sm:rounded-3xl shadow-2xl overflow-hidden animate-[fadeIn_0.15s_ease-out]">
      <!-- Variant Sheet Header -->
      <div class="flex items-start justify-between gap-3 px-5 py-4 border-b border-gray-100 bg-brand-softBg">
        <div class="flex items-center gap-3 min-w-0">
          <img
            id="variantItemImg"
            src=""
            alt=""
            class="w-14 h-14 rounded-2xl object-cover border border-gray-200 shrink-0 bg-white"
          />
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 border-[1.5px] border-brand-green rounded-[3px] inline-flex items-center justify-center shrink-0">
                <span class="w-1.5 h-1.5 rounded-full bg-brand-green"></span>
              </span>
              <span id="variantCustomizeBadge" class="text-[11px] font-bold text-brand-red uppercase tracking-wide">
                प्लेट साइज़ चुनें
              </span>
            </div>
            <h3 id="variantItemName" class="text-base font-extrabold text-gray-900 truncate mt-0.5"></h3>
            <p id="variantItemSubname" class="text-xs text-gray-500 truncate"></p>
          </div>
        </div>
        <button
          type="button"
          onclick="closeVariantModal()"
          class="w-8 h-8 rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-600 hover:text-gray-900 shrink-0"
          aria-label="Close customization"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Variant Selection Body -->
      <div class="p-5 space-y-4">
        <div>
          <div class="flex items-center justify-between mb-2">
            <span id="selectPlateTitle" class="text-xs font-extrabold text-gray-800 uppercase tracking-wide">
              क्वांटिटी / प्लेट चुनें (आवश्यक)
            </span>
            <span id="requiredPill" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-red-50 text-brand-red border border-red-200">
              1 चुनें
            </span>
          </div>

          <div class="space-y-2.5">
            <!-- Option 1: Half Plate -->
            <label
              id="optionHalfCard"
              onclick="selectVariantSize('half')"
              class="flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-brand-red bg-red-50/40"
            >
              <div class="flex items-center gap-3">
                <span id="radioHalfDot" class="w-5 h-5 rounded-full border-2 border-brand-red flex items-center justify-center">
                  <span class="w-2.5 h-2.5 rounded-full bg-brand-red"></span>
                </span>
                <div>
                  <div id="halfOptionTitle" class="text-sm font-extrabold text-gray-900">हाफ प्लेट (Half Plate)</div>
                  <div id="halfOptionSub" class="text-xs text-gray-500">हल्की भूख के लिए बढ़िया</div>
                </div>
              </div>
              <span class="text-sm font-extrabold text-gray-900">₹<span id="halfOptionPrice">0</span></span>
            </label>

            <!-- Option 2: Full Plate -->
            <label
              id="optionFullCard"
              onclick="selectVariantSize('full')"
              class="flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-gray-200 bg-white hover:border-gray-300"
            >
              <div class="flex items-center gap-3">
                <span id="radioFullDot" class="w-5 h-5 rounded-full border-2 border-gray-300 flex items-center justify-center">
                  <span class="w-2.5 h-2.5 rounded-full bg-transparent"></span>
                </span>
                <div>
                  <div id="fullOptionTitle" class="text-sm font-extrabold text-gray-900">फुल प्लेट (Full Plate)</div>
                  <div id="fullOptionSub" class="text-xs text-gray-500">भरपूर मात्रा • बेस्ट वैल्यू</div>
                </div>
              </div>
              <span class="text-sm font-extrabold text-gray-900">₹<span id="fullOptionPrice">0</span></span>
            </label>
          </div>
        </div>

        <!-- Quick Taste / Spice Preference Chips inside Bottom Sheet -->
        <div>
          <span id="variantTasteHeading" class="block text-xs font-extrabold text-gray-800 mb-2">
            स्वाद / मसाला पसंद (वैकल्पिक)
          </span>
          <div class="flex flex-wrap gap-2" id="variantTasteChips">
            <button type="button" onclick="toggleVariantTaste('कम तीखा')" class="taste-chip text-xs px-3 py-1.5 rounded-full border border-gray-300 bg-white text-gray-700 font-semibold transition">
              कम तीखा
            </button>
            <button type="button" onclick="toggleVariantTaste('मीडियम चटपटा')" class="taste-chip text-xs px-3 py-1.5 rounded-full border border-gray-300 bg-white text-gray-700 font-semibold transition">
              मीडियम चटपटा
            </button>
            <button type="button" onclick="toggleVariantTaste('ज़्यादा चटपटा')" class="taste-chip text-xs px-3 py-1.5 rounded-full border border-gray-300 bg-white text-gray-700 font-semibold transition">
              ज़्यादा चटपटा 🌶️
            </button>
            <button type="button" onclick="toggleVariantTaste('अतिरिक्त नींबू / प्याज़')" class="taste-chip text-xs px-3 py-1.5 rounded-full border border-gray-300 bg-white text-gray-700 font-semibold transition">
              अतिरिक्त नींबू / प्याज़ 🍋
            </button>
          </div>
        </div>
      </div>

      <!-- Bottom Sheet Footer: Quantity + Confirm Add Button -->
      <div class="px-5 py-4 border-t border-gray-100 bg-gray-50 flex items-center gap-3">
        <!-- Modal Stepper -->
        <div class="h-11 px-2 rounded-2xl bg-white border border-gray-300 flex items-center gap-3 font-extrabold text-base text-brand-red shrink-0">
          <button
            type="button"
            onclick="changeModalQty(-1)"
            class="w-7 h-7 rounded-lg hover:bg-red-50 flex items-center justify-center"
            aria-label="Decrease modal quantity"
          >
            −
          </button>
          <span id="variantModalQty" class="text-gray-900 min-w-[1.25rem] text-center">1</span>
          <button
            type="button"
            onclick="changeModalQty(1)"
            class="w-7 h-7 rounded-lg hover:bg-red-50 flex items-center justify-center"
            aria-label="Increase modal quantity"
          >
            +
          </button>
        </div>

        <!-- Confirm Add Button -->
        <button
          type="button"
          onclick="confirmAddVariant()"
          class="flex-1 h-11 rounded-2xl bg-brand-red hover:bg-brand-darkRed active:scale-[0.99] text-white font-extrabold text-sm sm:text-base shadow-md transition flex items-center justify-center gap-2 px-4"
        >
          <span id="confirmAddLabel">आइटम जोड़ें</span>
          <span>₹<span id="confirmAddTotal">0</span></span>
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- STICKY BOTTOM CART BAR (ZOMATO STYLE)                                 -->
  <!-- ===================================================================== -->
  <div
    id="stickyCartBar"
    class="hidden fixed bottom-3 left-0 right-0 z-40 px-4 pointer-events-none"
  >
    <div class="max-w-5xl mx-auto pointer-events-auto">
      <button
        type="button"
        onclick="openCartModal()"
        class="w-full flex items-center justify-between bg-gradient-to-r from-brand-red to-brand-orange text-white px-4 py-3.5 rounded-2xl shadow-xl hover:brightness-105 active:scale-[0.99] transition"
      >
        <div class="flex items-center gap-3 text-left">
          <span class="bg-white/20 backdrop-blur-xs px-2.5 py-1 rounded-lg text-xs font-extrabold tracking-wide">
            <span id="stickyItemCount">0</span> <span id="stickyItemsLabel">आइटम</span>
          </span>
          <div>
            <div class="text-sm font-extrabold leading-tight">
              <span id="stickyTotalLabel">कुल राशि:</span> ₹<span id="stickyTotalAmount">0</span>
            </div>
            <div id="stickySubtext" class="text-[11px] text-white/90">
              बिल देखें व WhatsApp से ऑर्डर करें
            </div>
          </div>
        </div>

        <div class="flex items-center gap-1.5 text-sm font-extrabold">
          <span id="stickyViewCartBtn">ऑर्डर देखें</span>
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
          </svg>
        </div>
      </button>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- CART & CHECKOUT MODAL / DRAWER                                        -->
  <!-- ===================================================================== -->
  <div
    id="cartModalBackdrop"
    class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4"
    onclick="handleBackdropClick(event)"
  >
    <div class="bg-white w-full max-w-xl max-h-[92vh] rounded-t-3xl sm:rounded-3xl shadow-2xl flex flex-col overflow-hidden">
      <!-- Modal Header -->
      <div class="flex items-center justify-between px-5 py-4 border-b border-gray-100 bg-brand-softBg">
        <div>
          <h3 id="modalTitle" class="text-lg font-extrabold text-gray-900">आपका ऑर्डर व बिल</h3>
          <p id="modalSubtitle" class="text-xs text-gray-500">हाफ/फुल प्लेट जांचें और WhatsApp पर तुरंत ऑर्डर भेजें</p>
        </div>
        <button
          type="button"
          onclick="closeCartModal()"
          class="w-9 h-9 rounded-full bg-white border border-gray-200 flex items-center justify-center text-gray-600 hover:text-gray-900 shadow-2xs"
          aria-label="Close cart"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Scrollable Modal Body -->
      <div class="flex-1 overflow-y-auto px-5 py-4 space-y-5">
        <!-- Cart Items List (with Half/Full badges) -->
        <div id="cartItemsContainer" class="space-y-3"></div>

        <!-- Additional Cooking / Spice Note -->
        <div>
          <label for="spicePreference" id="spiceLabel" class="block text-xs font-bold text-gray-700 mb-1.5">
            अतिरिक्त निर्देश / मसाला पसंद (वैकल्पिक)
          </label>
          <input
            id="spicePreference"
            type="text"
            placeholder="जैसे: प्याज़ कम डालें या एक्स्ट्रा हरी चटनी दें..."
            class="w-full px-3.5 py-2 text-sm border border-gray-300 rounded-xl focus:border-brand-red outline-none"
          />
        </div>

        <!-- Customer Details Form -->
        <div class="bg-gray-50 p-4 rounded-2xl border border-gray-200 space-y-3">
          <div class="flex items-center justify-between">
            <h4 id="customerDetailsHeading" class="text-sm font-extrabold text-gray-900">ग्राहक व डिलीवरी विवरण</h4>
            <!-- Delivery / Pickup Toggle -->
            <div class="flex bg-white p-0.5 rounded-xl border border-gray-200 text-xs font-bold">
              <button
                type="button"
                id="modeDeliveryBtn"
                onclick="setOrderMode('delivery')"
                class="px-2.5 py-1 rounded-lg bg-brand-red text-white transition"
              >
                डिलीवरी
              </button>
              <button
                type="button"
                id="modePickupBtn"
                onclick="setOrderMode('pickup')"
                class="px-2.5 py-1 rounded-lg text-gray-600 hover:text-gray-900 transition"
              >
                पिकअप
              </button>
            </div>
          </div>

          <div>
            <label for="custName" id="labelName" class="block text-xs font-semibold text-gray-700 mb-1">
              आपका नाम <span class="text-brand-red">*</span>
            </label>
            <input
              id="custName"
              type="text"
              placeholder="अपना पूरा नाम लिखें"
              class="w-full px-3.5 py-2 text-sm bg-white border border-gray-300 rounded-xl focus:border-brand-red outline-none"
            />
          </div>

          <div>
            <label for="custPhone" id="labelPhone" class="block text-xs font-semibold text-gray-700 mb-1">
              मोबाइल नंबर <span class="text-brand-red">*</span>
            </label>
            <input
              id="custPhone"
              type="tel"
              placeholder="10 अंकों का मोबाइल नंबर"
              class="w-full px-3.5 py-2 text-sm bg-white border border-gray-300 rounded-xl focus:border-brand-red outline-none"
            />
          </div>

          <div id="addressFieldWrapper">
            <label for="custAddress" id="labelAddress" class="block text-xs font-semibold text-gray-700 mb-1">
              डिलीवरी पता / लैंडमार्क <span class="text-brand-red">*</span>
            </label>
            <textarea
              id="custAddress"
              rows="2"
              placeholder="मकान/दुकान नंबर, गली/सेक्टर और नज़दीकी लैंडमार्क"
              class="w-full px-3.5 py-2 text-sm bg-white border border-gray-300 rounded-xl focus:border-brand-red outline-none resize-none"
            ></textarea>
          </div>

          <p id="formErrorMsg" class="hidden text-xs font-semibold text-brand-red bg-red-50 border border-red-200 px-3 py-2 rounded-xl"></p>
        </div>

        <!-- Itemised Bill Breakdown -->
        <div class="bg-white p-4 rounded-2xl border border-gray-200 space-y-2 text-sm">
          <h4 id="billHeading" class="font-extrabold text-gray-900 mb-1">बिल विवरण (Itemised Bill)</h4>
          <div class="flex justify-between text-gray-600">
            <span id="billItemTotalLabel">आइटम कुल (Item Total)</span>
            <span class="font-semibold text-gray-900">₹<span id="billItemTotal">0</span></span>
          </div>
          <div class="flex justify-between text-gray-600">
            <span id="billDeliveryLabel">डिलीवरी शुल्क (Delivery)</span>
            <span id="billDeliveryDisplay" class="font-semibold text-brand-green">FREE</span>
          </div>
          <div class="flex justify-between text-gray-600">
            <span id="billTaxLabel">पैकेजिंग व कर (5%)</span>
            <span class="font-semibold text-gray-900">₹<span id="billTax">0</span></span>
          </div>
          <div class="border-t border-dashed border-gray-300 pt-2.5 mt-2 flex justify-between items-center text-base font-extrabold text-gray-900">
            <span id="billGrandTotalLabel">देय कुल राशि (To Pay)</span>
            <span class="text-brand-red">₹<span id="billGrandTotal">0</span></span>
          </div>
        </div>

        <!-- UPI / QR Payment Section -->
        <div class="bg-amber-50/80 border border-amber-200 p-4 rounded-2xl">
          <div class="flex items-start justify-between gap-3">
            <div>
              <div class="flex items-center gap-1.5">
                <span class="text-base">💳</span>
                <h4 id="upiHeading" class="text-sm font-extrabold text-gray-900">UPI / QR से भुगतान करें</h4>
              </div>
              <p id="upiDesc" class="text-xs text-gray-600 mt-1 leading-relaxed">
                Google Pay, PhonePe, Paytm या किसी भी UPI ऐप से भुगतान करके स्क्रीनशॉट WhatsApp पर भेजें।
              </p>
              <div class="mt-2 flex flex-wrap items-center gap-2">
                <span class="text-xs font-mono font-bold bg-white px-2.5 py-1 rounded-lg border border-amber-300 text-gray-800" id="upiIdDisplay"></span>
                <button
                  type="button"
                  onclick="copyUpiId()"
                  class="text-xs font-bold px-2.5 py-1 rounded-lg bg-amber-600 text-white hover:bg-amber-700 transition"
                >
                  <span id="copyUpiBtnText">UPI कॉपी करें</span>
                </button>
              </div>
              <p id="copyFeedback" class="hidden text-[11px] font-bold text-brand-green mt-1"></p>
            </div>

            <!-- Clean SVG QR Code Placeholder for UPI -->
            <div class="bg-white p-2 rounded-xl border border-amber-200 shrink-0 text-center shadow-2xs">
              <svg class="w-16 h-16 text-gray-900 mx-auto" viewBox="0 0 64 64" fill="currentColor" aria-label="UPI QR Code">
                <rect x="4" y="4" width="18" height="18" rx="3" fill="none" stroke="currentColor" stroke-width="4"/>
                <rect x="10" y="10" width="6" height="6" rx="1"/>
                <rect x="42" y="4" width="18" height="18" rx="3" fill="none" stroke="currentColor" stroke-width="4"/>
                <rect x="48" y="10" width="6" height="6" rx="1"/>
                <rect x="4" y="42" width="18" height="18" rx="3" fill="none" stroke="currentColor" stroke-width="4"/>
                <rect x="10" y="48" width="6" height="6" rx="1"/>
                <rect x="28" y="6" width="5" height="5"/>
                <rect x="28" y="16" width="5" height="8"/>
                <rect x="6" y="28" width="8" height="5"/>
                <rect x="18" y="28" width="6" height="5"/>
                <rect x="28" y="28" width="8" height="8"/>
                <rect x="40" y="28" width="6" height="5"/>
                <rect x="52" y="28" width="8" height="8"/>
                <rect x="28" y="40" width="5" height="8"/>
                <rect x="38" y="40" width="8" height="5"/>
                <rect x="40" y="50" width="6" height="10"/>
                <rect x="50" y="42" width="10" height="5"/>
                <rect x="52" y="52" width="8" height="8"/>
              </svg>
              <span class="text-[10px] font-bold text-gray-500 block mt-0.5">SCAN UPI</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Modal Footer: WhatsApp Order Button -->
      <div class="p-4 border-t border-gray-200 bg-white">
        <button
          type="button"
          onclick="placeWhatsAppOrder()"
          class="w-full flex items-center justify-center gap-2 bg-[#25D366] hover:bg-[#1ebe5d] active:scale-[0.99] text-white font-extrabold py-3.5 px-5 rounded-2xl shadow-lg transition text-sm sm:text-base"
        >
          <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
            <path d="M12.031 2c-5.516 0-9.969 4.453-9.969 9.969 0 1.75.453 3.469 1.328 4.984L2 22l5.188-1.359c1.469.797 3.125 1.219 4.844 1.219 5.516 0 9.969-4.453 9.969-9.969S17.547 2 12.031 2zm5.813 14.125c-.25.703-1.438 1.344-1.984 1.422-.516.078-1.172.109-1.891-.125-.438-.141-1-.328-1.766-.656-3.109-1.344-5.141-4.5-5.297-4.703-.156-.203-1.266-1.688-1.266-3.219s.797-2.281 1.078-2.594c.281-.313.625-.391.828-.391.203 0 .406 0 .594.016.188.016.438-.063.688.516.25.594.859 2.094.938 2.25.078.156.125.344.016.547-.109.203-.156.328-.313.516-.156.188-.328.406-.469.547-.156.156-.328.328-.141.641.188.313.844 1.391 1.813 2.25 1.25 1.109 2.297 1.453 2.609 1.609.313.156.5.125.688-.078.188-.203.797-.922 1.016-1.234.219-.313.422-.266.719-.156.297.109 1.891.891 2.219 1.047.328.156.547.234.625.359.078.141.078.797-.172 1.5z"/>
          </svg>
          <span id="whatsappOrderBtnText">WhatsApp पर ऑर्डर भेजें</span>
        </button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- TOAST NOTIFICATION FOR QUICK ACTIONS                                  -->
  <!-- ===================================================================== -->
  <div
    id="toastBanner"
    class="hidden fixed top-20 left-1/2 -translate-x-1/2 z-50 bg-gray-900 text-white text-xs font-bold px-4 py-2.5 rounded-full shadow-lg"
  ></div>

  <!-- ===================================================================== -->
  <!-- APPLICATION LOGIC (HALF/FULL VARIANTS, CART, BILLING & WHATSAPP)      -->
  <!-- ===================================================================== -->
  <script>
    // Reactive Application State
    const state = {
      lang: 'hi', // 'hi' | 'en'
      searchQuery: '',
      activeFilter: 'all', // 'all' | 'bestseller' | 'spicy' | 'healthy' | 'combo'
      orderMode: 'delivery', // 'delivery' | 'pickup'
      /**
       * Cart keyed by `${itemId}__${size}` where size is 'half' or 'full'.
       * Value: { itemId, size: 'half' | 'full', qty: number, tasteNote: string }
       */
      cart: {},
      // Active item inside the Half/Full Variant Selection Modal
      variantModal: {
        itemId: null,
        selectedSize: 'half', // 'half' | 'full'
        qty: 1,
        selectedTastes: [],
      },
    };

    // Localized UI Dictionary
    const I18N = {
      hi: {
        brandTitle: SHOP_CONFIG.shopNameHi,
        brandSubtitle: SHOP_CONFIG.taglineHi,
        pureVegHeader: '100% शुद्ध शाकाहारी',
        liveStatusOpen: 'अभी खुला है',
        liveStatusClosed: 'अभी बंद है',
        locationInfo: `• ${SHOP_CONFIG.locationHi}`,
        searchPlaceholder: 'अंकुरित मूंग, काला चना, पनीर या दही चाट खोजें...',
        chipAll: 'सभी आइटम',
        chipBestseller: 'बेस्टसेलर',
        chipSpicy: 'चटपटा / तीखा',
        chipHealthy: 'कम कैलोरी / हेल्दी',
        chipCombo: 'कॉम्बो',
        menuHeading: 'आज का ताज़ा मेनू (हाफ व फुल प्लेट उपलब्ध)',
        freeDeliveryBanner: `₹${SHOP_CONFIG.freeDeliveryAbove}+ के ऑर्डर पर फ़्री डिलीवरी • ताज़ा तैयार चाट`,
        addBtn: 'ADD',
        halfFullAvailable: 'हाफ / फुल उपलब्ध',
        halfShort: 'हाफ',
        fullShort: 'फुल',
        halfPlateLabel: 'हाफ प्लेट',
        fullPlateLabel: 'फुल प्लेट',
        bestsellerTag: 'बेस्टसेलर',
        spicyTag: 'चटपटा',
        healthyTag: 'हेल्दी',
        comboTag: 'कॉम्बो',
        emptyTitle: 'कोई आइटम नहीं मिला',
        emptySubtitle: 'कृपया दूसरा नाम या फ़िल्टर आज़माएँ।',
        resetBtn: 'फ़िल्टर रीसेट करें',
        variantCustomizeBadge: 'प्लेट साइज़ चुनें',
        selectPlateTitle: 'क्वांटिटी / प्लेट चुनें (आवश्यक)',
        requiredPill: '1 चुनें',
        halfOptionSub: 'हल्की भूख के लिए बढ़िया',
        fullOptionSub: 'भरपूर मात्रा • बेस्ट वैल्यू',
        variantTasteHeading: 'स्वाद / मसाला पसंद (वैकल्पिक)',
        confirmAddLabel: 'आइटम जोड़ें',
        itemsLabel: 'आइटम',
        totalLabel: 'कुल राशि:',
        stickySubtext: 'बिल देखें व WhatsApp से ऑर्डर करें',
        viewCartBtn: 'ऑर्डर देखें',
        modalTitle: 'आपका ऑर्डर व बिल',
        modalSubtitle: 'हाफ/फुल प्लेट जांचें और WhatsApp पर तुरंत ऑर्डर भेजें',
        spiceLabel: 'अतिरिक्त निर्देश / मसाला पसंद (वैकल्पिक)',
        spicePlaceholder: 'जैसे: प्याज़ कम डालें या एक्स्ट्रा हरी चटनी दें...',
        customerDetailsHeading: 'ग्राहक व डिलीवरी विवरण',
        modeDelivery: 'डिलीवरी',
        modePickup: 'पिकअप',
        labelName: 'आपका नाम',
        placeholderName: 'अपना पूरा नाम लिखें',
        labelPhone: 'मोबाइल नंबर',
        placeholderPhone: '10 अंकों का मोबाइल नंबर',
        labelAddress: 'डिलीवरी पता / लैंडमार्क',
        placeholderAddress: 'मकान/दुकान नंबर, गली/सेक्टर और नज़दीकी लैंडमार्क',
        billHeading: 'बिल विवरण (Itemised Bill)',
        billItemTotalLabel: 'आइटम कुल',
        billDeliveryLabel: 'डिलीवरी शुल्क',
        billPickupFree: 'पिकअप (FREE)',
        billTaxLabel: 'पैकेजिंग व कर (5%)',
        billGrandTotalLabel: 'देय कुल राशि',
        upiHeading: 'UPI / QR से भुगतान करें',
        upiDesc: 'Google Pay, PhonePe, Paytm या किसी भी UPI ऐप से भुगतान करके स्क्रीनशॉट WhatsApp पर भेजें।',
        copyUpiBtn: 'UPI कॉपी करें',
        copiedMsg: 'UPI ID कॉपी हो गई!',
        whatsappBtn: 'WhatsApp पर ऑर्डर भेजें',
        errEmptyCart: 'कृपया पहले मेनू से कम से कम एक आइटम चुनें।',
        errName: 'कृपया अपना नाम दर्ज करें।',
        errPhone: 'कृपया 10 अंकों का सही मोबाइल नंबर दर्ज करें।',
        errAddress: 'कृपया डिलीवरी पता / लैंडमार्क दर्ज करें।',
        addedToast: 'कार्ट में जोड़ा गया!',
      },
      en: {
        brandTitle: SHOP_CONFIG.shopNameEn,
        brandSubtitle: SHOP_CONFIG.taglineEn,
        pureVegHeader: '100% Pure Veg',
        liveStatusOpen: 'Open Now',
        liveStatusClosed: 'Closed Now',
        locationInfo: `• ${SHOP_CONFIG.locationEn}`,
        searchPlaceholder: 'Search sprouted moong, kala chana, paneer or dahi chaat...',
        chipAll: 'All Items',
        chipBestseller: 'Bestseller',
        chipSpicy: 'Spicy / Tangy',
        chipHealthy: 'Low-Cal / Healthy',
        chipCombo: 'Combos',
        menuHeading: "Today's Fresh Menu (Half & Full Plate Available)",
        freeDeliveryBanner: `Free delivery on orders ₹${SHOP_CONFIG.freeDeliveryAbove}+ • Freshly tossed chaat`,
        addBtn: 'ADD',
        halfFullAvailable: 'Half / Full available',
        halfShort: 'Half',
        fullShort: 'Full',
        halfPlateLabel: 'Half Plate',
        fullPlateLabel: 'Full Plate',
        bestsellerTag: 'Bestseller',
        spicyTag: 'Spicy',
        healthyTag: 'Healthy',
        comboTag: 'Combo',
        emptyTitle: 'No items found',
        emptySubtitle: 'Try a different keyword or clear your active filters.',
        resetBtn: 'Reset Filters',
        variantCustomizeBadge: 'Choose Plate Size',
        selectPlateTitle: 'Select Plate Size (Required)',
        requiredPill: 'Select 1',
        halfOptionSub: 'Ideal for a light snack',
        fullOptionSub: 'Generous portion • Best value',
        variantTasteHeading: 'Taste / Spice Preference (Optional)',
        confirmAddLabel: 'Add Item',
        itemsLabel: 'ITEMS',
        totalLabel: 'Total:',
        stickySubtext: 'View bill & order on WhatsApp',
        viewCartBtn: 'View Cart',
        modalTitle: 'Your Order & Bill',
        modalSubtitle: 'Verify Half/Full plates & send instant order on WhatsApp',
        spiceLabel: 'Extra Instructions / Spice Preference (Optional)',
        spicePlaceholder: 'e.g., Less onion or extra green chutney...',
        customerDetailsHeading: 'Customer & Delivery Details',
        modeDelivery: 'Delivery',
        modePickup: 'Pickup',
        labelName: 'Your Name',
        placeholderName: 'Enter your full name',
        labelPhone: 'Mobile Number',
        placeholderPhone: '10-digit mobile number',
        labelAddress: 'Delivery Address / Landmark',
        placeholderAddress: 'House/Shop no., street/sector & nearby landmark',
        billHeading: 'Itemised Bill',
        billItemTotalLabel: 'Item Total',
        billDeliveryLabel: 'Delivery Fee',
        billPickupFree: 'Pickup (FREE)',
        billTaxLabel: 'Packaging & Tax (5%)',
        billGrandTotalLabel: 'To Pay',
        upiHeading: 'Pay via UPI / QR',
        upiDesc: 'Pay using Google Pay, PhonePe, Paytm or any UPI app and share payment screenshot on WhatsApp.',
        copyUpiBtn: 'Copy UPI',
        copiedMsg: 'UPI ID copied!',
        whatsappBtn: 'Send Order on WhatsApp',
        errEmptyCart: 'Please add at least one item to your cart first.',
        errName: 'Please enter your name.',
        errPhone: 'Please enter a valid 10-digit mobile number.',
        errAddress: 'Please enter your delivery address / landmark.',
        addedToast: 'Added to cart!',
      },
    };

    function t(key) {
      return I18N[state.lang][key] || key;
    }

    function showToast(msg) {
      const toast = document.getElementById('toastBanner');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(window._toastTimer);
      window._toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 1800);
    }

    // Switch Hindi / English language
    function setLanguage(lang) {
      state.lang = lang;
      document.documentElement.lang = lang;

      const hiBtn = document.getElementById('langHiBtn');
      const enBtn = document.getElementById('langEnBtn');
      if (lang === 'hi') {
        hiBtn.className = 'px-2.5 py-1 text-xs font-bold rounded-lg transition bg-brand-red text-white shadow-xs';
        enBtn.className = 'px-2.5 py-1 text-xs font-bold rounded-lg transition text-gray-700 hover:text-gray-900';
      } else {
        enBtn.className = 'px-2.5 py-1 text-xs font-bold rounded-lg transition bg-brand-red text-white shadow-xs';
        hiBtn.className = 'px-2.5 py-1 text-xs font-bold rounded-lg transition text-gray-700 hover:text-gray-900';
      }

      applyLocalizedLabels();
      renderMenu();
      renderStickyCart();
      if (!document.getElementById('variantModalBackdrop').classList.contains('hidden')) {
        renderVariantModal();
      }
      if (!document.getElementById('cartModalBackdrop').classList.contains('hidden')) {
        renderCartModal();
      }
    }

    function applyLocalizedLabels() {
      document.getElementById('brandTitle').textContent = t('brandTitle');
      document.getElementById('brandSubtitle').textContent = t('brandSubtitle');
      document.getElementById('overallRatingVal').textContent = SHOP_CONFIG.overallRating;
      document.getElementById('pureVegHeaderBadge').textContent = t('pureVegHeader');
      document.getElementById('liveStatusText').textContent = SHOP_CONFIG.isOpen
        ? t('liveStatusOpen')
        : t('liveStatusClosed');
      document.getElementById('locationInfoText').textContent = t('locationInfo');

      document.getElementById('searchInput').placeholder = t('searchPlaceholder');
      document.getElementById('chipAllText').textContent = t('chipAll');
      document.getElementById('chipBestsellerText').textContent = t('chipBestseller');
      document.getElementById('chipSpicyText').textContent = t('chipSpicy');
      document.getElementById('chipHealthyText').textContent = t('chipHealthy');
      document.getElementById('chipComboText').textContent = t('chipCombo');

      document.getElementById('menuHeading').textContent = t('menuHeading');
      document.getElementById('freeDeliveryBanner').textContent = t('freeDeliveryBanner');
      document.getElementById('emptyTitle').textContent = t('emptyTitle');
      document.getElementById('emptySubtitle').textContent = t('emptySubtitle');
      document.getElementById('resetBtnText').textContent = t('resetBtn');

      document.getElementById('variantCustomizeBadge').textContent = t('variantCustomizeBadge');
      document.getElementById('selectPlateTitle').textContent = t('selectPlateTitle');
      document.getElementById('requiredPill').textContent = t('requiredPill');
      document.getElementById('halfOptionSub').textContent = t('halfOptionSub');
      document.getElementById('fullOptionSub').textContent = t('fullOptionSub');
      document.getElementById('variantTasteHeading').textContent = t('variantTasteHeading');
      document.getElementById('confirmAddLabel').textContent = t('confirmAddLabel');

      document.getElementById('stickyItemsLabel').textContent = t('itemsLabel');
      document.getElementById('stickyTotalLabel').textContent = t('totalLabel');
      document.getElementById('stickySubtext').textContent = t('stickySubtext');
      document.getElementById('stickyViewCartBtn').textContent = t('viewCartBtn');

      document.getElementById('modalTitle').textContent = t('modalTitle');
      document.getElementById('modalSubtitle').textContent = t('modalSubtitle');
      document.getElementById('spiceLabel').textContent = t('spiceLabel');
      document.getElementById('spicePreference').placeholder = t('spicePlaceholder');
      document.getElementById('customerDetailsHeading').textContent = t('customerDetailsHeading');
      document.getElementById('modeDeliveryBtn').textContent = t('modeDelivery');
      document.getElementById('modePickupBtn').textContent = t('modePickup');
      document.getElementById('labelName').innerHTML = `${t('labelName')} <span class="text-brand-red">*</span>`;
      document.getElementById('custName').placeholder = t('placeholderName');
      document.getElementById('labelPhone').innerHTML = `${t('labelPhone')} <span class="text-brand-red">*</span>`;
      document.getElementById('custPhone').placeholder = t('placeholderPhone');
      document.getElementById('labelAddress').innerHTML = `${t('labelAddress')} <span class="text-brand-red">*</span>`;
      document.getElementById('custAddress').placeholder = t('placeholderAddress');
      document.getElementById('billHeading').textContent = t('billHeading');
      document.getElementById('billItemTotalLabel').textContent = t('billItemTotalLabel');
      document.getElementById('billDeliveryLabel').textContent = t('billDeliveryLabel');
      document.getElementById('billTaxLabel').textContent = t('billTaxLabel');
      document.getElementById('billGrandTotalLabel').textContent = t('billGrandTotalLabel');
      document.getElementById('upiHeading').textContent = t('upiHeading');
      document.getElementById('upiDesc').textContent = t('upiDesc');
      document.getElementById('upiIdDisplay').textContent = SHOP_CONFIG.upiId;
      document.getElementById('copyUpiBtnText').textContent = t('copyUpiBtn');
      document.getElementById('whatsappOrderBtnText').textContent = t('whatsappBtn');
    }

    // Search & filter handlers
    function handleSearch(value) {
      state.searchQuery = value.trim().toLowerCase();
      const clearBtn = document.getElementById('clearSearchBtn');
      clearBtn.classList.toggle('hidden', state.searchQuery.length === 0);
      renderMenu();
    }

    function clearSearch() {
      const input = document.getElementById('searchInput');
      input.value = '';
      handleSearch('');
      input.focus();
    }

    function toggleFilter(filterKey) {
      state.activeFilter = filterKey;
      updateFilterChipStyles();
      renderMenu();
    }

    function resetFilters() {
      state.activeFilter = 'all';
      state.searchQuery = '';
      document.getElementById('searchInput').value = '';
      document.getElementById('clearSearchBtn').classList.add('hidden');
      updateFilterChipStyles();
      renderMenu();
    }

    function updateFilterChipStyles() {
      const keys = ['all', 'bestseller', 'spicy', 'healthy', 'combo'];
      keys.forEach((key) => {
        const el = document.getElementById(`chip-${key}`);
        if (key === state.activeFilter) {
          el.className = 'filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-brand-red text-white border-brand-red shadow-xs';
        } else {
          el.className = 'filter-chip inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-semibold border transition shrink-0 bg-white text-gray-700 border-gray-300 hover:border-brand-red';
        }
      });
    }

    // Filter menu items
    function getFilteredItems() {
      return MENU_ITEMS.filter((item) => {
        if (state.activeFilter === 'bestseller' && !item.isBestseller) return false;
        if (state.activeFilter === 'spicy' && !item.isSpicy) return false;
        if (state.activeFilter === 'healthy' && !item.isHealthy) return false;
        if (state.activeFilter === 'combo' && !item.isCombo) return false;

        if (state.searchQuery) {
          const haystack = [item.nameHi, item.nameEn, item.descHi, item.descEn]
            .join(' ')
            .toLowerCase();
          if (!haystack.includes(state.searchQuery)) return false;
        }
        return true;
      });
    }

    // Helper: Get combined quantity for an item across Half + Full plates
    function getItemCartBreakdown(itemId) {
      const halfEntry = state.cart[`${itemId}__half`];
      const fullEntry = state.cart[`${itemId}__full`];
      const halfQty = halfEntry ? halfEntry.qty : 0;
      const fullQty = fullEntry ? fullEntry.qty : 0;
      return { halfQty, fullQty, totalQty: halfQty + fullQty };
    }

    // Render Zomato-style menu cards with Half & Full pricing + Customizable ADD
    function renderMenu() {
      const grid = document.getElementById('menuGrid');
      const emptyState = document.getElementById('emptyState');
      const countBadge = document.getElementById('resultCount');
      const items = getFilteredItems();

      countBadge.textContent =
        state.lang === 'hi' ? `${items.length} आइटम` : `${items.length} items`;

      if (items.length === 0) {
        grid.innerHTML = '';
        emptyState.classList.remove('hidden');
        return;
      }

      emptyState.classList.add('hidden');

      grid.innerHTML = items
        .map((item) => {
          const title = state.lang === 'hi' ? item.nameHi : item.nameEn;
          const secondaryTitle = state.lang === 'hi' ? item.nameEn : item.nameHi;
          const desc = state.lang === 'hi' ? item.descHi : item.descEn;
          const { halfQty, fullQty, totalQty } = getItemCartBreakdown(item.id);

          const badges = [];
          if (item.isBestseller) {
            badges.push(
              `<span class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-md bg-amber-100 text-amber-800">🔥 ${t('bestsellerTag')}</span>`
            );
          }
          if (item.isSpicy) {
            badges.push(
              `<span class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-md bg-orange-100 text-orange-800">🌶️ ${t('spicyTag')}</span>`
            );
          }
          if (item.isHealthy) {
            badges.push(
              `<span class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-800">🥗 ${t('healthyTag')}</span>`
            );
          }
          if (item.isCombo) {
            badges.push(
              `<span class="inline-flex items-center gap-1 text-[11px] font-bold px-2 py-0.5 rounded-md bg-purple-100 text-purple-800">🍱 ${t('comboTag')}</span>`
            );
          }

          // Active cart pill breakdown under item title if added
          const inCartPills = [];
          if (halfQty > 0) {
            inCartPills.push(
              `<span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-red-50 text-brand-red border border-red-200">${t('halfShort')}: ${halfQty}</span>`
            );
          }
          if (fullQty > 0) {
            inCartPills.push(
              `<span class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-red-50 text-brand-red border border-red-200">${t('fullShort')}: ${fullQty}</span>`
            );
          }

          // Zomato-style ADD button or Stepper
          const actionControl =
            totalQty === 0
              ? `<button
                   type="button"
                   onclick="openVariantModal('${item.id}')"
                   class="w-24 h-9 rounded-xl bg-white hover:bg-red-50 text-brand-red border border-gray-300 hover:border-brand-red font-extrabold text-sm shadow-md transition active:scale-95 relative"
                 >
                   <span>${t('addBtn')}</span>
                   <span class="absolute top-0.5 right-1.5 text-xs font-bold">+</span>
                 </button>`
              : `<div class="w-24 h-9 rounded-xl bg-brand-red text-white font-extrabold text-sm shadow-md flex items-center justify-between px-1.5">
                   <button
                     type="button"
                     onclick="handleCardDecrement('${item.id}')"
                     class="w-7 h-7 rounded-lg hover:bg-white/20 flex items-center justify-center transition"
                     aria-label="Decrease quantity"
                   >
                     −
                   </button>
                   <span>${totalQty}</span>
                   <button
                     type="button"
                     onclick="openVariantModal('${item.id}')"
                     class="w-7 h-7 rounded-lg hover:bg-white/20 flex items-center justify-center transition"
                     aria-label="Choose Half or Full plate to add"
                   >
                     +
                   </button>
                 </div>`;

          return `
            <article class="bg-white rounded-2xl border border-gray-200/90 hover:border-gray-300 shadow-2xs hover:shadow-md transition p-4 flex justify-between gap-3.5">
              <!-- Left Content -->
              <div class="flex-1 min-w-0 flex flex-col justify-between">
                <div>
                  <!-- Veg Mark + Badges -->
                  <div class="flex flex-wrap items-center gap-1.5 mb-1.5">
                    <span class="w-4 h-4 border-[1.6px] border-brand-green rounded-[3px] inline-flex items-center justify-center shrink-0">
                      <span class="w-2 h-2 rounded-full bg-brand-green"></span>
                    </span>
                    ${badges.join('')}
                  </div>

                  <!-- Title & Bilingual Subtitle -->
                  <h3 class="text-base font-bold text-gray-900 leading-snug">${title}</h3>
                  <p class="text-[11px] text-gray-400 font-medium">${secondaryTitle}</p>

                  <!-- Half & Full Plate Clear Price Pill -->
                  <div class="mt-2 inline-flex flex-wrap items-center gap-1.5 bg-gray-100 px-2.5 py-1 rounded-lg border border-gray-200/80">
                    <span class="text-xs font-extrabold text-gray-900">
                      ${t('halfShort')} ₹${item.halfPrice}
                    </span>
                    <span class="text-gray-400 text-xs">•</span>
                    <span class="text-xs font-extrabold text-brand-red">
                      ${t('fullShort')} ₹${item.fullPrice}
                    </span>
                  </div>

                  <!-- Rating -->
                  <div class="flex items-center gap-2 mt-2">
                    <span class="inline-flex items-center gap-1 text-xs font-bold bg-brand-green text-white px-2 py-0.5 rounded-md shadow-2xs">
                      <span>${item.rating.toFixed(1)}</span>
                      <span>★</span>
                    </span>
                    <span class="text-[11px] text-gray-400">(${item.ratingCount})</span>
                    ${inCartPills.join('')}
                  </div>

                  <!-- Description -->
                  <p class="text-xs text-gray-600 mt-2 line-clamp-2 leading-relaxed">${desc}</p>
                </div>
              </div>

              <!-- Right Image + Floating ADD / Stepper + Half/Full Available Label -->
              <div class="relative w-28 sm:w-32 shrink-0 flex flex-col items-center">
                <img
                  src="${item.image}"
                  alt="${title}"
                  loading="lazy"
                  onerror="this.onerror=null;this.src='https://placehold.co/320x240/FFF0E5/E23744?text=Sonu+Chaat';"
                  class="w-28 sm:w-32 h-24 sm:h-28 object-cover rounded-2xl border border-gray-100 bg-gray-100"
                />
                <div class="-mt-4 z-10 flex flex-col items-center">
                  ${actionControl}
                  <span class="text-[10px] font-semibold text-gray-500 mt-1 text-center leading-tight">
                    ${t('halfFullAvailable')}
                  </span>
                </div>
              </div>
            </article>
          `;
        })
        .join('');
    }

    // ===================================================================== //
    // ZOMATO VARIANT SELECTION BOTTOM SHEET LOGIC (HALF PLATE / FULL PLATE) //
    // ===================================================================== //
    function openVariantModal(itemId) {
      const item = MENU_ITEMS.find((m) => m.id === itemId);
      if (!item) return;

      state.variantModal = {
        itemId,
        selectedSize: 'half',
        qty: 1,
        selectedTastes: [],
      };

      renderVariantModal();
      document.getElementById('variantModalBackdrop').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeVariantModal() {
      document.getElementById('variantModalBackdrop').classList.add('hidden');
      if (document.getElementById('cartModalBackdrop').classList.contains('hidden')) {
        document.body.style.overflow = '';
      }
    }

    function handleVariantBackdropClick(event) {
      if (event.target.id === 'variantModalBackdrop') {
        closeVariantModal();
      }
    }

    function selectVariantSize(size) {
      state.variantModal.selectedSize = size;
      renderVariantModal();
    }

    function toggleVariantTaste(tasteLabel) {
      const idx = state.variantModal.selectedTastes.indexOf(tasteLabel);
      if (idx === -1) {
        state.variantModal.selectedTastes.push(tasteLabel);
      } else {
        state.variantModal.selectedTastes.splice(idx, 1);
      }
      renderVariantModal();
    }

    function changeModalQty(delta) {
      state.variantModal.qty = Math.max(1, state.variantModal.qty + delta);
      renderVariantModal();
    }

    function renderVariantModal() {
      const { itemId, selectedSize, qty, selectedTastes } = state.variantModal;
      const item = MENU_ITEMS.find((m) => m.id === itemId);
      if (!item) return;

      document.getElementById('variantItemImg').src = item.image;
      document.getElementById('variantItemImg').alt = item.nameHi;
      document.getElementById('variantItemName').textContent =
        state.lang === 'hi' ? item.nameHi : item.nameEn;
      document.getElementById('variantItemSubname').textContent =
        state.lang === 'hi' ? item.nameEn : item.nameHi;

      document.getElementById('halfOptionTitle').textContent =
        state.lang === 'hi' ? item.halfLabelHi : item.halfLabelEn;
      document.getElementById('fullOptionTitle').textContent =
        state.lang === 'hi' ? item.fullLabelHi : item.fullLabelEn;

      document.getElementById('halfOptionPrice').textContent = item.halfPrice;
      document.getElementById('fullOptionPrice').textContent = item.fullPrice;

      // Update radio card styles
      const halfCard = document.getElementById('optionHalfCard');
      const fullCard = document.getElementById('optionFullCard');
      const radioHalfDot = document.getElementById('radioHalfDot');
      const radioFullDot = document.getElementById('radioFullDot');

      if (selectedSize === 'half') {
        halfCard.className = 'flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-brand-red bg-red-50/40';
        radioHalfDot.className = 'w-5 h-5 rounded-full border-2 border-brand-red flex items-center justify-center';
        radioHalfDot.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-brand-red"></span>';

        fullCard.className = 'flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-gray-200 bg-white hover:border-gray-300';
        radioFullDot.className = 'w-5 h-5 rounded-full border-2 border-gray-300 flex items-center justify-center';
        radioFullDot.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-transparent"></span>';
      } else {
        fullCard.className = 'flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-brand-red bg-red-50/40';
        radioFullDot.className = 'w-5 h-5 rounded-full border-2 border-brand-red flex items-center justify-center';
        radioFullDot.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-brand-red"></span>';

        halfCard.className = 'flex items-center justify-between p-3.5 rounded-2xl border-2 cursor-pointer transition border-gray-200 bg-white hover:border-gray-300';
        radioHalfDot.className = 'w-5 h-5 rounded-full border-2 border-gray-300 flex items-center justify-center';
        radioHalfDot.innerHTML = '<span class="w-2.5 h-2.5 rounded-full bg-transparent"></span>';
      }

      // Highlight selected taste chips
      document.querySelectorAll('#variantTasteChips .taste-chip').forEach((btn) => {
        const label = btn.textContent.replace(/[🌶️🍋]/g, '').trim();
        const isSelected = selectedTastes.some((tItem) => tItem.includes(label));
        if (isSelected) {
          btn.className = 'taste-chip text-xs px-3 py-1.5 rounded-full border border-brand-red bg-red-50 text-brand-red font-bold transition';
        } else {
          btn.className = 'taste-chip text-xs px-3 py-1.5 rounded-full border border-gray-300 bg-white text-gray-700 font-semibold transition';
        }
      });

      const unitPrice = selectedSize === 'half' ? item.halfPrice : item.fullPrice;
      document.getElementById('variantModalQty').textContent = qty;
      document.getElementById('confirmAddTotal').textContent = unitPrice * qty;
    }

    // Confirm adding selected Half/Full variant to cart
    function confirmAddVariant() {
      const { itemId, selectedSize, qty, selectedTastes } = state.variantModal;
      if (!itemId) return;

      const cartKey = `${itemId}__${selectedSize}`;
      const existing = state.cart[cartKey];
      const tasteStr = selectedTastes.join(', ');

      if (existing) {
        existing.qty += qty;
        if (tasteStr) {
          existing.tasteNote = existing.tasteNote
            ? Array.from(new Set([...existing.tasteNote.split(', '), ...selectedTastes])).join(', ')
            : tasteStr;
        }
      } else {
        state.cart[cartKey] = {
          itemId,
          size: selectedSize,
          qty,
          tasteNote: tasteStr,
        };
      }

      closeVariantModal();
      renderMenu();
      renderStickyCart();
      showToast(t('addedToast'));
    }

    // Handle '-' click directly from menu card
    function handleCardDecrement(itemId) {
      const halfKey = `${itemId}__half`;
      const fullKey = `${itemId}__full`;
      const hasHalf = !!state.cart[halfKey];
      const hasFull = !!state.cart[fullKey];

      if (hasHalf && hasFull) {
        // Both Half & Full exist in cart; open Cart Modal so user can pick which size to reduce
        openCartModal();
        showToast(
          state.lang === 'hi'
            ? 'कार्ट में हाफ व फुल दोनों हैं — यहाँ से कम करें'
            : 'Both Half & Full in cart — adjust here'
        );
        return;
      }

      const activeKey = hasHalf ? halfKey : fullKey;
      updateCartLine(activeKey, -1);
    }

    // Update a specific cart line (`itemId__half` or `itemId__full`)
    function updateCartLine(cartKey, delta) {
      const entry = state.cart[cartKey];
      if (!entry) return;

      const nextQty = entry.qty + delta;
      if (nextQty <= 0) {
        delete state.cart[cartKey];
      } else {
        entry.qty = nextQty;
      }

      renderMenu();
      renderStickyCart();
      if (!document.getElementById('cartModalBackdrop').classList.contains('hidden')) {
        renderCartModal();
      }
    }

    // Calculate bill totals
    function calculateTotals() {
      let itemCount = 0;
      let itemTotal = 0;

      for (const entry of Object.values(state.cart)) {
        const item = MENU_ITEMS.find((m) => m.id === entry.itemId);
        if (item && entry.qty > 0) {
          const unitPrice = entry.size === 'half' ? item.halfPrice : item.fullPrice;
          itemCount += entry.qty;
          itemTotal += unitPrice * entry.qty;
        }
      }

      const deliveryFee =
        itemTotal === 0 || state.orderMode === 'pickup'
          ? 0
          : itemTotal >= SHOP_CONFIG.freeDeliveryAbove
          ? 0
          : SHOP_CONFIG.deliveryFee;

      const tax = Math.round(itemTotal * SHOP_CONFIG.gstRate);
      const grandTotal = itemTotal + deliveryFee + tax;

      return { itemCount, itemTotal, deliveryFee, tax, grandTotal };
    }

    // Render sticky bottom cart bar
    function renderStickyCart() {
      const bar = document.getElementById('stickyCartBar');
      const { itemCount, grandTotal } = calculateTotals();

      if (itemCount === 0) {
        bar.classList.add('hidden');
        return;
      }

      bar.classList.remove('hidden');
      document.getElementById('stickyItemCount').textContent = itemCount;
      document.getElementById('stickyTotalAmount').textContent = grandTotal;
    }

    // Toggle Delivery vs Pickup inside Cart Modal
    function setOrderMode(mode) {
      state.orderMode = mode;
      const delBtn = document.getElementById('modeDeliveryBtn');
      const pickBtn = document.getElementById('modePickupBtn');
      const addrWrapper = document.getElementById('addressFieldWrapper');

      if (mode === 'delivery') {
        delBtn.className = 'px-2.5 py-1 rounded-lg bg-brand-red text-white transition';
        pickBtn.className = 'px-2.5 py-1 rounded-lg text-gray-600 hover:text-gray-900 transition';
        addrWrapper.classList.remove('hidden');
      } else {
        pickBtn.className = 'px-2.5 py-1 rounded-lg bg-brand-red text-white transition';
        delBtn.className = 'px-2.5 py-1 rounded-lg text-gray-600 hover:text-gray-900 transition';
        addrWrapper.classList.add('hidden');
      }

      renderCartModal();
      renderStickyCart();
    }

    // Open / Close Cart Modal
    function openCartModal() {
      const { itemCount } = calculateTotals();
      if (itemCount === 0) return;

      document.getElementById('formErrorMsg').classList.add('hidden');
      renderCartModal();
      document.getElementById('cartModalBackdrop').classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeCartModal() {
      document.getElementById('cartModalBackdrop').classList.add('hidden');
      if (document.getElementById('variantModalBackdrop').classList.contains('hidden')) {
        document.body.style.overflow = '';
      }
    }

    function handleBackdropClick(event) {
      if (event.target.id === 'cartModalBackdrop') {
        closeCartModal();
      }
    }

    // Render items & bill inside Cart Modal
    function renderCartModal() {
      const container = document.getElementById('cartItemsContainer');
      const entries = Object.entries(state.cart).filter(([, entry]) => entry.qty > 0);

      if (entries.length === 0) {
        closeCartModal();
        return;
      }

      container.innerHTML = entries
        .map(([cartKey, entry]) => {
          const item = MENU_ITEMS.find((m) => m.id === entry.itemId);
          if (!item) return '';
          const title = state.lang === 'hi' ? item.nameHi : item.nameEn;
          const unitPrice = entry.size === 'half' ? item.halfPrice : item.fullPrice;
          const lineTotal = unitPrice * entry.qty;

          const sizeBadge =
            entry.size === 'half'
              ? `<span class="inline-flex items-center text-[11px] font-extrabold px-2 py-0.5 rounded-md bg-amber-100 text-amber-900 border border-amber-200">${t('halfPlateLabel')}</span>`
              : `<span class="inline-flex items-center text-[11px] font-extrabold px-2 py-0.5 rounded-md bg-red-100 text-brand-red border border-red-200">${t('fullPlateLabel')}</span>`;

          const tasteLine = entry.tasteNote
            ? `<p class="text-[11px] text-emerald-700 font-medium mt-0.5">✨ ${entry.tasteNote}</p>`
            : '';

          return `
            <div class="flex items-center justify-between gap-3 bg-gray-50 p-3 rounded-2xl border border-gray-200">
              <div class="min-w-0 flex-1">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="w-3.5 h-3.5 border-[1.5px] border-brand-green rounded-[3px] inline-flex items-center justify-center shrink-0">
                    <span class="w-1.5 h-1.5 rounded-full bg-brand-green"></span>
                  </span>
                  <h5 class="text-sm font-bold text-gray-900 truncate">${title}</h5>
                  ${sizeBadge}
                </div>
                ${tasteLine}
                <p class="text-xs text-gray-500 mt-1">₹${unitPrice} × ${entry.qty} = <strong class="text-gray-900">₹${lineTotal}</strong></p>
              </div>

              <div class="w-24 h-8 rounded-xl bg-brand-red text-white font-extrabold text-xs flex items-center justify-between px-1.5 shrink-0">
                <button type="button" onclick="updateCartLine('${cartKey}', -1)" class="w-6 h-6 rounded-lg hover:bg-white/20 flex items-center justify-center">−</button>
                <span>${entry.qty}</span>
                <button type="button" onclick="updateCartLine('${cartKey}', 1)" class="w-6 h-6 rounded-lg hover:bg-white/20 flex items-center justify-center">+</button>
              </div>
            </div>
          `;
        })
        .join('');

      const { itemTotal, deliveryFee, tax, grandTotal } = calculateTotals();
      document.getElementById('billItemTotal').textContent = itemTotal;
      document.getElementById('billTax').textContent = tax;
      document.getElementById('billGrandTotal').textContent = grandTotal;

      const deliveryEl = document.getElementById('billDeliveryDisplay');
      if (state.orderMode === 'pickup') {
        deliveryEl.textContent = t('billPickupFree');
        deliveryEl.className = 'font-bold text-brand-green';
      } else if (deliveryFee === 0) {
        deliveryEl.textContent = state.lang === 'hi' ? 'फ़्री (FREE)' : 'FREE';
        deliveryEl.className = 'font-bold text-brand-green';
      } else {
        deliveryEl.textContent = `₹${deliveryFee}`;
        deliveryEl.className = 'font-semibold text-gray-900';
      }
    }

    // Copy UPI ID using execCommand fallback for iframe compatibility
    function copyUpiId() {
      const feedback = document.getElementById('copyFeedback');
      try {
        const tempInput = document.createElement('input');
        tempInput.value = SHOP_CONFIG.upiId;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);

        feedback.textContent = t('copiedMsg');
        feedback.classList.remove('hidden');
        setTimeout(() => {
          feedback.classList.add('hidden');
        }, 2500);
      } catch (err) {
        feedback.textContent = SHOP_CONFIG.upiId;
        feedback.classList.remove('hidden');
      }
    }

    // Validate form and generate WhatsApp order message with explicit Half / Full Plate tags
    function placeWhatsAppOrder() {
      const errBox = document.getElementById('formErrorMsg');
      const { itemCount, itemTotal, deliveryFee, tax, grandTotal } = calculateTotals();

      const name = document.getElementById('custName').value.trim();
      const phone = document.getElementById('custPhone').value.trim();
      const address = document.getElementById('custAddress').value.trim();
      const extraNote = document.getElementById('spicePreference').value.trim();

      const showError = (msg) => {
        errBox.textContent = msg;
        errBox.classList.remove('hidden');
      };

      if (itemCount === 0) return showError(t('errEmptyCart'));
      if (!name) return showError(t('errName'));
      if (!phone || phone.replace(/\D/g, '').length < 10) return showError(t('errPhone'));
      if (state.orderMode === 'delivery' && !address) return showError(t('errAddress'));

      errBox.classList.add('hidden');

      const orderLines = Object.values(state.cart)
        .filter((entry) => entry.qty > 0)
        .map((entry) => {
          const item = MENU_ITEMS.find((m) => m.id === entry.itemId);
          const unitPrice = entry.size === 'half' ? item.halfPrice : item.fullPrice;
          const plateTag =
            entry.size === 'half'
              ? 'हाफ प्लेट / Half Plate'
              : 'फुल प्लेट / Full Plate';
          const tasteSuffix = entry.tasteNote ? ` [${entry.tasteNote}]` : '';
          return `• *${item.nameHi}* (${plateTag}) × ${entry.qty} = ₹${unitPrice * entry.qty}${tasteSuffix}`;
        })
        .join('\n');

      const orderTypeLabel =
        state.orderMode === 'delivery'
          ? 'होम डिलीवरी (Home Delivery)'
          : 'सेल्फ पिकअप (Self Pickup)';

      const message = [
        `🥣 *नया ऑर्डर — ${SHOP_CONFIG.shopNameHi}*`,
        `*(${SHOP_CONFIG.shopNameEn})*`,
        `------------------------`,
        `*ऑर्डर प्रकार:* ${orderTypeLabel}`,
        `*ग्राहक (Customer):* ${name}`,
        `*फ़ोन (Phone):* ${phone}`,
        state.orderMode === 'delivery' ? `*पता (Address):* ${address}` : null,
        extraNote ? `*अतिरिक्त नोट:* ${extraNote}` : null,
        `------------------------`,
        `*ऑर्डर आइटम (हाफ / फुल प्लेट):*`,
        orderLines,
        `------------------------`,
        `आइटम कुल: ₹${itemTotal}`,
        `डिलीवरी शुल्क: ${deliveryFee === 0 ? 'FREE' : '₹' + deliveryFee}`,
        `पैकेजिंग व कर (5%): ₹${tax}`,
        `*देय कुल राशि (Total): ₹${grandTotal}*`,
        `UPI ID: ${SHOP_CONFIG.upiId}`,
      ]
        .filter(Boolean)
        .join('\n');

      const cleanPhone = SHOP_CONFIG.whatsappNumber.replace(/\D/g, '');
      const whatsappUrl = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
      window.open(whatsappUrl, '_blank', 'noopener,noreferrer');
    }

    // Initialize app on load
    document.addEventListener('DOMContentLoaded', () => {
      try {
        applyLocalizedLabels();
        renderMenu();
        renderStickyCart();
      } catch (error) {
        console.error('Failed to initialize ordering app:', error);
      }
    });
  </script>
</body>
</html>
```
