<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>सोनू अंकुरित दाल चना चाट | Sonu Sprout Chaat - Order Online</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Hind:wght@400;500;600;700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Hind', 'sans-serif'],
                    },
                    colors: {
                        zred: {
                            50: '#fff1f2',
                            100: '#ffe4e6',
                            200: '#fecdd3',
                            500: '#ef4444',
                            600: '#E23744',
                            700: '#cb202d',
                        },
                        zgreen: {
                            600: '#24963F',
                            700: '#1b7a31',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-gray-50 text-gray-900 font-sans antialiased pb-28 select-none sm:select-auto">

    <!-- Top Zomato-Inspired Header -->
    <header class="bg-white sticky top-0 z-30 shadow-sm border-b border-gray-100">
        <div class="max-w-2xl mx-auto px-4 pt-3 pb-3 space-y-3">
            <div class="flex items-start justify-between gap-3">
                <div class="flex items-start gap-2.5">
                    <div class="mt-0.5 bg-zred-50 text-zred-600 p-2 rounded-xl border border-zred-100 shrink-0">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5a2.5 2.5 0 0 1 0-5 2.5 2.5 0 0 1 0 5z"/>
                        </svg>
                    </div>
                    <div>
                        <div class="flex items-center gap-1.5 flex-wrap">
                            <h1 class="text-lg sm:text-xl font-extrabold text-gray-900 leading-tight">
                                सोनू अंकुरित दाल चना चाट
                            </h1>
                            <span class="inline-flex items-center px-1.5 py-0.5 rounded text-[10px] font-bold bg-green-50 text-zgreen-600 border border-green-200">
                                100% VEG
                            </span>
                        </div>
                        <p class="text-xs sm:text-sm text-gray-500 font-medium">
                            Sonu Ankurit Dal Chana Chaat • ताज़ा और सेहतमंद
                        </p>
                    </div>
                </div>

                <!-- Rating Badge -->
                <div class="bg-zgreen-600 text-white rounded-xl px-2.5 py-1.5 text-center shadow-xs shrink-0">
                    <div class="flex items-center justify-center gap-0.5 font-extrabold text-sm leading-none">
                        <span>4.8</span>
                        <span class="text-xs">★</span>
                    </div>
                    <div class="text-[10px] text-green-100 font-medium mt-0.5">500+ ऑर्डर</div>
                </div>
            </div>

            <!-- Live Search Bar -->
            <div class="relative">
                <span class="absolute inset-y-0 left-3.5 flex items-center text-zred-600 pointer-events-none">
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.5">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1 0 6.5 6.5a7.5 7.5 0 0 0 10.15 10.15z" />
                    </svg>
                </span>
                <input type="text" id="search-input" oninput="handleSearch(this.value)"
                    placeholder="चाट खोजें... (उदा. पनीर, मूंग, मसाला, कॉम्बो)"
                    class="w-full pl-10 pr-9 py-2.5 bg-gray-50 border border-gray-200 rounded-xl text-sm text-gray-800 placeholder-gray-400 focus:bg-white focus:border-zred-600 focus:ring-2 focus:ring-zred-100 outline-none transition">
                <button type="button" id="clear-search-btn" onclick="clearSearch()"
                    class="hidden absolute inset-y-0 right-3 items-center text-gray-400 hover:text-gray-600 text-sm font-bold">
                    ✕
                </button>
            </div>

            <!-- Category Filter Chips -->
            <div id="category-chips" class="flex items-center gap-2 overflow-x-auto no-scrollbar pt-0.5"></div>
        </div>
    </header>

    <!-- Main Menu Feed -->
    <main class="max-w-2xl mx-auto px-4 pt-4 space-y-4">
        
        <!-- Offer Banner -->
        <div class="bg-gradient-to-r from-zred-50 via-rose-50 to-amber-50 border border-zred-100 rounded-2xl p-3.5 flex items-center justify-between gap-3">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-zred-600 text-white flex items-center justify-center font-extrabold text-lg shrink-0 shadow-xs">
                    %
                </div>
                <div>
                    <p class="text-xs sm:text-sm font-extrabold text-gray-900">मुफ़्त पैकिंग और डिलीवरी (Free Packaging & Delivery)</p>
                    <p class="text-xs text-gray-600">हर ऑर्डर पर ताज़ा नींबू और घर का भुना चाट मसाला साथ में!</p>
                </div>
            </div>
            <span class="text-[11px] font-bold text-zred-600 bg-white px-2.5 py-1 rounded-lg border border-zred-200 shrink-0">
                FRESH
            </span>
        </div>

        <!-- Section Heading -->
        <div class="flex items-center justify-between pt-1">
            <h2 id="active-category-title" class="text-base sm:text-lg font-extrabold text-gray-900">
                Recommended For You (सभी चाट)
            </h2>
            <span id="item-count-label" class="text-xs font-semibold text-gray-500">0 items</span>
        </div>

        <!-- Menu Items List -->
        <div id="menu-container" class="space-y-4"></div>

        <!-- Empty Search State -->
        <div id="empty-state" class="hidden bg-white rounded-2xl p-8 text-center border border-gray-100 shadow-xs space-y-2">
            <div class="text-4xl">🥗</div>
            <h3 class="text-base font-bold text-gray-800">कोई आइटम नहीं मिला (No items found)</h3>
            <p class="text-xs text-gray-500">कृपया दूसरा नाम खोजें या 'All' कैटेगरी चुनें।</p>
            <button type="button" onclick="resetFilters()" class="mt-2 inline-block bg-zred-600 text-white text-xs font-bold px-4 py-2 rounded-xl">
                सभी आइटम दिखाएं (Show All)
            </button>
        </div>
    </main>

    <!-- Floating Bottom Cart Bar -->
    <div id="bottom-cart-bar" class="fixed bottom-3 inset-x-0 px-4 z-40 transition-all duration-300 translate-y-28 opacity-0 pointer-events-none">
        <div class="max-w-2xl mx-auto">
            <button type="button" onclick="openCartDrawer()"
                class="w-full bg-zred-600 hover:bg-zred-700 text-white rounded-2xl px-4 py-3.5 shadow-xl flex items-center justify-between transition active:scale-[0.99]">
                <div class="text-left">
                    <div class="text-xs font-semibold text-rose-100 uppercase tracking-wider">
                        <span id="bar-item-count">0 ITEM</span> ADDED
                    </div>
                    <div class="text-base sm:text-lg font-extrabold leading-tight flex items-center gap-1.5">
                        <span id="bar-total-price">₹0</span>
                        <span class="text-xs font-normal text-rose-100">+ फ्री पैकिंग</span>
                    </div>
                </div>
                <div class="flex items-center gap-1.5 font-extrabold text-sm sm:text-base bg-white/15 px-3.5 py-2 rounded-xl">
                    <span>View Cart (कार्ट देखें)</span>
                    <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2.8">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
                    </svg>
                </div>
            </button>
        </div>
    </div>

    <!-- Slide-Up Cart & Checkout Drawer -->
    <div id="cart-drawer-backdrop" onclick="closeCartDrawer()" class="fixed inset-0 bg-black/60 backdrop-blur-xs z-50 hidden transition-opacity"></div>
    
    <aside id="cart-drawer" aria-label="Cart and Checkout"
        class="fixed inset-x-0 bottom-0 z-50 max-w-2xl mx-auto bg-gray-50 rounded-t-3xl shadow-2xl transform translate-y-full transition-transform duration-300 max-h-[92vh] flex flex-col">
        
        <div class="bg-white rounded-t-3xl px-5 pt-3 pb-3.5 border-b border-gray-200 shrink-0">
            <div class="w-12 h-1.5 bg-gray-300 rounded-full mx-auto mb-3"></div>
            <div class="flex items-center justify-between">
                <div>
                    <h2 class="text-lg font-extrabold text-gray-900">आपका कार्ट (Your Cart)</h2>
                    <p class="text-xs text-gray-500">सोनू अंकुरित दाल चना चाट • त्वरित ऑर्डर</p>
                </div>
                <button type="button" onclick="closeCartDrawer()" aria-label="Close Cart"
                    class="w-9 h-9 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 font-bold flex items-center justify-center transition">
                    ✕
                </button>
            </div>
        </div>

        <div class="overflow-y-auto px-4 py-4 space-y-4 flex-1">
            <!-- Selected Cart Items -->
            <div class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 space-y-3">
                <div class="flex items-center justify-between border-b border-gray-100 pb-2">
                    <span class="text-xs font-extrabold uppercase tracking-wider text-gray-500">चुने गए आइटम (Items)</span>
                    <button type="button" onclick="clearCart()" class="text-xs font-bold text-zred-600 hover:underline">
                        खाली करें (Clear)
                    </button>
                </div>
                <div id="drawer-items-list" class="space-y-3"></div>
            </div>

            <!-- Spice Level -->
            <div class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 space-y-2.5">
                <div class="text-sm font-extrabold text-gray-900">तीखापन चुनें (Select Spice Level)</div>
                <div class="grid grid-cols-3 gap-2" id="drawer-spice-options">
                    <button type="button" onclick="setSpice('Kam Teekha (कम तीखा)')" data-spice="Kam Teekha (कम तीखा)"
                        class="drawer-spice-btn p-2.5 rounded-xl border text-center transition">
                        <div class="text-base">🌿</div>
                        <div class="text-xs font-bold mt-0.5">कम तीखा</div>
                        <div class="text-[10px] opacity-75">Kam Teekha</div>
                    </button>
                    <button type="button" onclick="setSpice('Medium (मध्यम)')" data-spice="Medium (मध्यम)"
                        class="drawer-spice-btn p-2.5 rounded-xl border text-center transition">
                        <div class="text-base">🌶️</div>
                        <div class="text-xs font-bold mt-0.5">मध्यम</div>
                        <div class="text-[10px] opacity-75">Medium</div>
                    </button>
                    <button type="button" onclick="setSpice('Chatpata (चटपटा तीखा)')" data-spice="Chatpata (चटपटा तीखा)"
                        class="drawer-spice-btn p-2.5 rounded-xl border text-center transition">
                        <div class="text-base">🔥</div>
                        <div class="text-xs font-bold mt-0.5">चटपटा</div>
                        <div class="text-[10px] opacity-75">Chatpata</div>
                    </button>
                </div>
            </div>

            <!-- Extra Toppings -->
            <div class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 space-y-2.5">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-extrabold text-gray-900">एक्स्ट्रा टॉपिंग्स (Extra Toppings)</span>
                    <span class="text-[11px] font-semibold text-gray-400">Optional</span>
                </div>
                <div id="drawer-toppings-list" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
            </div>

            <!-- Delivery / Pickup & Customer Details -->
            <div class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 space-y-3.5">
                <div class="flex items-center justify-between">
                    <span class="text-sm font-extrabold text-gray-900">ऑर्डर का प्रकार (Order Mode)</span>
                    <div class="inline-flex bg-gray-100 p-1 rounded-xl border border-gray-200">
                        <button type="button" id="mode-delivery-btn" onclick="setOrderMode('Delivery (डिलीवरी)')"
                            class="px-3 py-1.5 rounded-lg text-xs font-extrabold transition bg-zred-600 text-white shadow-xs">
                            🛵 Delivery
                        </button>
                        <button type="button" id="mode-pickup-btn" onclick="setOrderMode('Pickup / Table (पिकअप)')"
                            class="px-3 py-1.5 rounded-lg text-xs font-extrabold transition text-gray-600">
                            🛍️ Pickup
                        </button>
                    </div>
                </div>

                <div class="space-y-3 pt-1">
                    <div>
                        <label for="cust-name" class="block text-xs font-bold text-gray-700 mb-1">
                            ग्राहक का नाम (Customer Name) <span class="text-zred-600">*</span>
                        </label>
                        <input type="text" id="cust-name" placeholder="अपना पूरा नाम लिखें"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-200 bg-gray-50 focus:bg-white focus:border-zred-600 outline-none text-sm">
                    </div>

                    <div>
                        <label for="cust-phone" class="block text-xs font-bold text-gray-700 mb-1">
                            मोबाइल नंबर (Phone Number) <span class="text-zred-600">*</span>
                        </label>
                        <input type="tel" id="cust-phone" maxlength="10" placeholder="10 अंकों का मोबाइल नंबर"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-200 bg-gray-50 focus:bg-white focus:border-zred-600 outline-none text-sm">
                    </div>

                    <div>
                        <label for="cust-address" id="address-label" class="block text-xs font-bold text-gray-700 mb-1">
                            डिलीवरी पता / टेबल नंबर (Delivery Address / Table No.) <span class="text-zred-600">*</span>
                        </label>
                        <input type="text" id="cust-address" placeholder="उदा. मकान नं., गली / टेबल नं. 3"
                            class="w-full px-3.5 py-2.5 rounded-xl border border-gray-200 bg-gray-50 focus:bg-white focus:border-zred-600 outline-none text-sm">
                    </div>
                </div>
            </div>

            <!-- Live Bill Breakdown -->
            <div class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 space-y-2 text-sm">
                <div class="text-xs font-extrabold uppercase tracking-wider text-gray-500 pb-1">बिल विवरण (Bill Summary)</div>
                <div class="flex justify-between text-gray-700">
                    <span>आइटम कुल (Item Total)</span>
                    <span id="bill-item-total" class="font-semibold">₹0</span>
                </div>
                <div class="flex justify-between text-gray-700">
                    <span>एक्स्ट्रा टॉपिंग्स (Toppings)</span>
                    <span id="bill-toppings-total" class="font-semibold">₹0</span>
                </div>
                <div class="flex justify-between text-gray-700">
                    <span>पैकिंग और डिलीवरी (Packaging & Delivery)</span>
                    <span class="font-bold text-zgreen-600">₹0 (FREE)</span>
                </div>
                <div class="border-t border-dashed border-gray-200 pt-2.5 mt-2 flex justify-between items-center">
                    <span class="text-base font-extrabold text-gray-900">कुल देय राशि (Grand Total)</span>
                    <span id="bill-grand-total" class="text-xl font-extrabold text-zred-600">₹0</span>
                </div>
            </div>
        </div>

        <!-- Sticky Footer Buttons -->
        <div class="bg-white border-t border-gray-200 px-4 py-3.5 shrink-0 grid grid-cols-1 sm:grid-cols-2 gap-2.5">
            <button type="button" onclick="copyOrderReceipt()"
                class="w-full py-3 px-4 rounded-xl border-2 border-gray-200 hover:border-gray-300 bg-gray-50 text-gray-800 font-extrabold text-sm flex items-center justify-center gap-2 transition">
                <span>📋 Copy Receipt (रसीद कॉपी)</span>
            </button>
            <button type="button" onclick="placeWhatsAppOrder()"
                class="w-full py-3 px-4 rounded-xl bg-zgreen-600 hover:bg-zgreen-700 text-white font-extrabold text-sm flex items-center justify-center gap-2 shadow-md transition">
                <span>WhatsApp Order भेजें</span>
            </button>
        </div>
    </aside>

    <!-- Toast Notification -->
    <div id="toast-box" class="fixed top-20 inset-x-0 px-4 z-50 pointer-events-none flex justify-center transition-all duration-300 opacity-0 -translate-y-4">
        <div id="toast-content" class="bg-gray-900 text-white text-xs sm:text-sm font-bold px-4 py-3 rounded-2xl shadow-xl border border-gray-700 max-w-md text-center">
            Message
        </div>
    </div>

    <script>
        // यहाँ अपना 10 अंकों का WhatsApp नंबर 91 लगाकर डालें (उदाहरण: "919876543210")
        const SHOP_WHATSAPP_NUMBER = "";

        const categories = [
            { id: 'All', label: 'All (सभी)' },
            { id: 'Classic Chaat', label: 'Classic Chaat' },
            { id: 'High Protein', label: 'High Protein' },
            { id: 'Special Bowls', label: 'Special Bowls' },
            { id: 'Combos', label: 'Combos (कॉम्बो)' }
        ];

        // हर आइटम में img: 'images/...' सेट है — जब आप GitHub में images फ़ोल्डर में फ़ोटो डालेंगे तो असली फ़ोटो दिखेगी, वरना इमोजी दिखेगी
        const menuItems = [
            {
                id: 'classic-moong',
                category: 'Classic Chaat',
                nameHi: 'क्लासिक मूंग-चना स्प्राउट चाट',
                nameEn: 'Classic Moong-Chana Sprout Chaat',
                desc: 'ताज़े अंकुरित हरे मूंग, काला चना, बारीक प्याज़, टमाटर, हरा धनिया, नींबू और घर का खास चाट मसाला।',
                price: 50,
                rating: '4.9',
                prepTime: '5-8 mins',
                tag: 'Bestseller',
                accentBg: 'from-emerald-50 to-green-100',
                img: 'images/classic-moong.jpg',
                emoji: '🌱'
            },
            {
                id: 'desi-masala',
                category: 'Classic Chaat',
                nameHi: 'स्पेशल देसी मसाला चाट',
                nameEn: 'Special Desi Masala Chaat',
                desc: 'भुना जीरा, काला नमक, हरी मिर्च, अदरक लच्छे और चटपटी हरी धनिया-पुदीना चटनी के साथ।',
                price: 60,
                rating: '4.7',
                prepTime: '5-8 mins',
                tag: 'Chatpata',
                accentBg: 'from-orange-50 to-amber-100',
                img: 'images/desi-masala.jpg',
                emoji: '🌶️'
            },
            {
                id: 'paneer-corn',
                category: 'High Protein',
                nameHi: 'पनीर और स्वीट कॉर्न स्प्राउट चाट',
                nameEn: 'Paneer & Sweet Corn Sprout Chaat',
                desc: 'नरम ताज़ा पनीर क्यूब्स, उबले हुए मीठे स्वीट कॉर्न और प्रोटीन से भरपूर अंकुरित दाल-चना बाउल।',
                price: 70,
                rating: '4.9',
                prepTime: '8-10 mins',
                tag: 'High Protein',
                accentBg: 'from-yellow-50 to-amber-100',
                img: 'images/paneer-corn.jpg',
                emoji: '🧀'
            },
            {
                id: 'diet-bowl',
                category: 'High Protein',
                nameHi: 'डाइट लेमन-हर्ब स्प्राउट बाउल',
                nameEn: 'Diet Lemon-Herb Sprout Bowl',
                desc: 'बिना तेल और कम नमक वाला जिम व फिटनेस स्पेशल बाउल — खीरा, चुकंदर, गाजर और ताज़ा नींबू।',
                price: 65,
                rating: '4.8',
                prepTime: '5-7 mins',
                tag: 'Zero Oil',
                accentBg: 'from-lime-50 to-emerald-100',
                img: 'images/diet-bowl.jpg',
                emoji: '🥗'
            },
            {
                id: 'imli-special',
                category: 'Special Bowls',
                nameHi: 'खट्टी-मीठी इमली अनार चाट',
                nameEn: 'Khatti-Meethi Imli & Pomegranate Chaat',
                desc: 'गुड़-इमली की खट्टी-मीठी सोंठ चटनी, ताज़ा अनार दाना और कुरकुरी भुजिया सेव से सजी स्पेशल चाट।',
                price: 60,
                rating: '4.8',
                prepTime: '6-9 mins',
                tag: 'Chef Special',
                accentBg: 'from-rose-50 to-orange-100',
                img: 'images/imli-special.jpg',
                emoji: '🍒'
            },
            {
                id: 'fitness-combo',
                category: 'Combos',
                nameHi: 'हेल्दी चाट + मसाला छाछ कॉम्बो',
                nameEn: 'Sprout Chaat + Masala Chaas Combo',
                desc: '1 फुल प्लेट क्लासिक मूंग-चना स्प्राउट चाट के साथ ठंडी भुना जीरा मसाला छाछ (Buttermilk)।',
                price: 85,
                rating: '4.9',
                prepTime: '8-10 mins',
                tag: 'Value Combo',
                accentBg: 'from-sky-50 to-emerald-100',
                img: 'images/fitness-combo.jpg',
                emoji: '🥤'
            },
            {
                id: 'family-combo',
                category: 'Combos',
                nameHi: 'डबल धमाका चाट कॉम्बो (2 प्लेट)',
                nameEn: 'Double Dhamaka Chaat Combo (2 Plates)',
                desc: '1 पनीर-कॉर्न स्प्राउट चाट + 1 देसी मसाला चाट साथ में एक्स्ट्रा सेव और नींबू मसाला पैक।',
                price: 120,
                rating: '4.8',
                prepTime: '10-12 mins',
                tag: 'Save ₹10',
                accentBg: 'from-red-50 to-amber-100',
                img: 'images/family-combo.jpg',
                emoji: '🍱'
            }
        ];

        const toppingsData = [
            { id: 'paneer', name: 'एक्स्ट्रा पनीर (Extra Paneer)', price: 15 },
            { id: 'anar', name: 'ताज़ा अनार दाना (Pomegranate)', price: 15 },
            { id: 'corn', name: 'स्वीट कॉर्न (Sweet Corn)', price: 10 },
            { id: 'sev', name: 'कुरकुरी सेव (Bhujia Sev)', price: 10 }
        ];

        const state = {
            activeCategory: 'All',
            searchQuery: '',
            cart: {},
            spiceLevel: 'Medium (मध्यम)',
            selectedToppings: new Set(),
            orderMode: 'Delivery (डिलीवरी)'
        };

        let toastTimer = null;

        function showToast(msg) {
            const box = document.getElementById('toast-box');
            const content = document.getElementById('toast-content');
            content.textContent = msg;
            box.classList.remove('opacity-0', '-translate-y-4');
            box.classList.add('opacity-100', 'translate-y-0');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                box.classList.add('opacity-0', '-translate-y-4');
                box.classList.remove('opacity-100', 'translate-y-0');
            }, 2600);
        }

        function renderCategories() {
            const container = document.getElementById('category-chips');
            container.innerHTML = categories.map(cat => {
                const isActive = state.activeCategory === cat.id;
                return `
                    <button type="button" onclick="selectCategory('${cat.id}')"
                        class="px-3.5 py-1.5 rounded-full text-xs sm:text-sm font-bold whitespace-nowrap border transition ${
                            isActive 
                            ? 'bg-zred-600 text-white border-zred-600 shadow-xs' 
                            : 'bg-white text-gray-700 border-gray-200 hover:border-zred-300'
                        }">
                        ${cat.label}
                    </button>
                `;
            }).join('');
        }

        function selectCategory(catId) {
            state.activeCategory = catId;
            renderCategories();
            renderMenu();
        }

        function handleSearch(val) {
            state.searchQuery = val.trim().toLowerCase();
            const clearBtn = document.getElementById('clear-search-btn');
            if (state.searchQuery.length > 0) {
                clearBtn.classList.remove('hidden');
                clearBtn.classList.add('flex');
            } else {
                clearBtn.classList.add('hidden');
                clearBtn.classList.remove('flex');
            }
            renderMenu();
        }

        function clearSearch() {
            document.getElementById('search-input').value = '';
            handleSearch('');
        }

        function resetFilters() {
            state.activeCategory = 'All';
            clearSearch();
            renderCategories();
            renderMenu();
        }

        function renderMenu() {
            const container = document.getElementById('menu-container');
            const emptyState = document.getElementById('empty-state');
            const countLabel = document.getElementById('item-count-label');
            const titleLabel = document.getElementById('active-category-title');

            const catObj = categories.find(c => c.id === state.activeCategory);
            titleLabel.textContent = state.activeCategory === 'All' 
                ? 'Recommended For You (सभी चाट)' 
                : catObj.label;

            const filtered = menuItems.filter(item => {
                const matchesCat = state.activeCategory === 'All' || item.category === state.activeCategory;
                const matchesQuery = !state.searchQuery || 
                    item.nameHi.toLowerCase().includes(state.searchQuery) ||
                    item.nameEn.toLowerCase().includes(state.searchQuery) ||
                    item.desc.toLowerCase().includes(state.searchQuery);
                return matchesCat && matchesQuery;
            });

            countLabel.textContent = `${filtered.length} items`;

            if (filtered.length === 0) {
                container.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            container.innerHTML = filtered.map(item => {
                const qty = state.cart[item.id] || 0;
                return `
                <article class="bg-white rounded-2xl p-4 shadow-xs border border-gray-100 flex justify-between gap-3.5 transition hover:shadow-md">
                    <div class="flex-1 space-y-1.5">
                        <div class="flex items-center gap-2 flex-wrap">
                            <span class="w-4 h-4 border-2 border-zgreen-600 rounded-xs flex items-center justify-center shrink-0" title="Pure Veg">
                                <span class="w-2 h-2 rounded-full bg-zgreen-600"></span>
                            </span>
                            <span class="text-[10px] font-extrabold uppercase tracking-wide px-2 py-0.5 rounded-md bg-zred-50 text-zred-600 border border-zred-100">
                                ${item.tag}
                            </span>
                            <span class="text-[11px] font-medium text-gray-400">⏱ ${item.prepTime}</span>
                        </div>

                        <div>
                            <h3 class="text-base sm:text-lg font-extrabold text-gray-900 leading-snug">${item.nameHi}</h3>
                            <p class="text-xs font-semibold text-gray-500">${item.nameEn}</p>
                        </div>

                        <div class="flex items-center gap-2.5 pt-0.5">
                            <span class="text-base sm:text-lg font-extrabold text-gray-900">₹${item.price}</span>
                            <span class="inline-flex items-center gap-0.5 bg-amber-50 text-amber-700 border border-amber-200 px-1.5 py-0.5 rounded-md text-[11px] font-bold">
                                ★ ${item.rating}
                            </span>
                        </div>

                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed pt-0.5">
                            ${item.desc}
                        </p>
                    </div>

                    <!-- Photo Card with Automatic Emoji Fallback -->
                    <div class="w-28 sm:w-32 shrink-0 flex flex-col items-center">
                        <div class="w-28 h-24 sm:w-32 sm:h-28 rounded-2xl bg-gradient-to-br ${item.accentBg} border border-gray-100 overflow-hidden relative shadow-inner flex items-center justify-center">
                            <img src="${item.img}" alt="${item.nameHi}"
                                onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
                                class="w-full h-full object-cover">
                            <div class="hidden flex-col items-center justify-center w-full h-full">
                                <span class="text-4xl sm:text-5xl drop-shadow-xs">${item.emoji}</span>
                                <span class="text-[10px] font-bold text-gray-600 mt-1">Fresh Bowl</span>
                            </div>
                        </div>

                        <div class="-mt-4 z-10 w-24 sm:w-28">
                            ${qty === 0 ? `
                                <button type="button" onclick="updateItemQty('${item.id}', 1)"
                                    class="w-full bg-white hover:bg-zred-50 text-zred-600 border border-zred-300 font-extrabold text-sm py-2 rounded-xl shadow-md transition active:scale-95 flex items-center justify-center gap-1">
                                    <span>ADD</span>
                                    <span class="text-base leading-none">+</span>
                                </button>
                            ` : `
                                <div class="w-full bg-zred-600 text-white font-extrabold text-sm rounded-xl shadow-md flex items-center justify-between overflow-hidden">
                                    <button type="button" onclick="updateItemQty('${item.id}', -1)"
                                        class="w-8 py-2 hover:bg-zred-700 flex items-center justify-center text-base">−</button>
                                    <span class="px-1 text-sm font-extrabold">${qty}</span>
                                    <button type="button" onclick="updateItemQty('${item.id}', 1)"
                                        class="w-8 py-2 hover:bg-zred-700 flex items-center justify-center text-base">+</button>
                                </div>
                            `}
                        </div>
                    </div>
                </article>
                `;
            }).join('');
        }

        function updateItemQty(itemId, delta) {
            const current = state.cart[itemId] || 0;
            const next = Math.max(0, Math.min(20, current + delta));
            if (next === 0) delete state.cart[itemId];
            else state.cart[itemId] = next;
            renderMenu();
            updateCartUI();
        }

        function getTotals() {
            let totalCount = 0;
            let itemTotal = 0;
            Object.entries(state.cart).forEach(([id, qty]) => {
                const item = menuItems.find(m => m.id === id);
                if (item && qty > 0) {
                    totalCount += qty;
                    itemTotal += item.price * qty;
                }
            });
            let toppingsTotal = 0;
            if (totalCount > 0) {
                state.selectedToppings.forEach(topId => {
                    const top = toppingsData.find(t => t.id === topId);
                    if (top) toppingsTotal += top.price;
                });
            }
            const grandTotal = totalCount > 0 ? (itemTotal + toppingsTotal) : 0;
            return { totalCount, itemTotal, toppingsTotal, grandTotal };
        }

        function updateCartUI() {
            const { totalCount, itemTotal, toppingsTotal, grandTotal } = getTotals();
            const bar = document.getElementById('bottom-cart-bar');
            const barCount = document.getElementById('bar-item-count');
            const barTotal = document.getElementById('bar-total-price');

            if (totalCount > 0) {
                bar.classList.remove('translate-y-28', 'opacity-0', 'pointer-events-none');
                bar.classList.add('translate-y-0', 'opacity-100', 'pointer-events-auto');
                barCount.textContent = `${totalCount} ${totalCount === 1 ? 'ITEM' : 'ITEMS'}`;
                barTotal.textContent = `₹${grandTotal}`;
            } else {
                bar.classList.add('translate-y-28', 'opacity-0', 'pointer-events-none');
                bar.classList.remove('translate-y-0', 'opacity-100', 'pointer-events-auto');
                closeCartDrawer();
            }

            const drawerList = document.getElementById('drawer-items-list');
            const entries = Object.entries(state.cart);
            if (entries.length === 0) {
                drawerList.innerHTML = `<p class="text-xs text-gray-400 text-center py-2">कार्ट खाली है (Cart is empty)</p>`;
            } else {
                drawerList.innerHTML = entries.map(([id, qty]) => {
                    const item = menuItems.find(m => m.id === id);
                    return `
                        <div class="flex items-center justify-between gap-2">
                            <div class="flex items-start gap-2 flex-1">
                                <span class="w-3.5 h-3.5 mt-1 border-2 border-zgreen-600 rounded-xs flex items-center justify-center shrink-0">
                                    <span class="w-1.5 h-1.5 rounded-full bg-zgreen-600"></span>
                                </span>
                                <div>
                                    <div class="text-sm font-bold text-gray-900 leading-tight">${item.nameHi}</div>
                                    <div class="text-xs text-gray-500">₹${item.price} × ${qty}</div>
                                </div>
                            </div>
                            <div class="flex items-center gap-3">
                                <div class="inline-flex items-center border border-zred-200 bg-zred-50 rounded-lg text-zred-600 font-extrabold text-xs">
                                    <button type="button" onclick="updateItemQty('${id}', -1)" class="px-2.5 py-1.5 hover:bg-zred-100">−</button>
                                    <span class="px-1.5">${qty}</span>
                                    <button type="button" onclick="updateItemQty('${id}', 1)" class="px-2.5 py-1.5 hover:bg-zred-100">+</button>
                                </div>
                                <span class="text-sm font-extrabold text-gray-900 w-12 text-right">₹${item.price * qty}</span>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            document.getElementById('bill-item-total').textContent = `₹${itemTotal}`;
            document.getElementById('bill-toppings-total').textContent = `₹${toppingsTotal}`;
            document.getElementById('bill-grand-total').textContent = `₹${grandTotal}`;
        }

        function renderDrawerOptions() {
            document.querySelectorAll('.drawer-spice-btn').forEach(btn => {
                if (btn.dataset.spice === state.spiceLevel) {
                    btn.className = 'drawer-spice-btn p-2.5 rounded-xl border-2 border-zred-600 bg-zred-50 text-zred-600 text-center transition shadow-xs';
                } else {
                    btn.className = 'drawer-spice-btn p-2.5 rounded-xl border border-gray-200 bg-gray-50 text-gray-700 text-center transition hover:border-gray-300';
                }
            });

            const topContainer = document.getElementById('drawer-toppings-list');
            topContainer.innerHTML = toppingsData.map(top => {
                const checked = state.selectedToppings.has(top.id);
                return `
                    <button type="button" onclick="toggleTopping('${top.id}')"
                        class="flex items-center justify-between p-2.5 rounded-xl border text-left transition ${
                            checked 
                            ? 'border-zred-600 bg-zred-50/70 text-gray-900' 
                            : 'border-gray-200 bg-gray-50 text-gray-700 hover:border-gray-300'
                        }">
                        <span class="text-xs font-bold">${top.name}</span>
                        <span class="flex items-center gap-1.5 shrink-0">
                            <span class="text-xs font-extrabold text-zred-600">+₹${top.price}</span>
                            <span class="w-4 h-4 rounded flex items-center justify-center text-[10px] font-bold border ${
                                checked ? 'bg-zred-600 border-zred-600 text-white' : 'bg-white border-gray-300'
                            }">
                                ${checked ? '✓' : ''}
                            </span>
                        </span>
                    </button>
                `;
            }).join('');
        }

        function setSpice(level) {
            state.spiceLevel = level;
            renderDrawerOptions();
        }

        function toggleTopping(topId) {
            if (state.selectedToppings.has(topId)) state.selectedToppings.delete(topId);
            else state.selectedToppings.add(topId);
            renderDrawerOptions();
            updateCartUI();
        }

        function setOrderMode(mode) {
            state.orderMode = mode;
            const delBtn = document.getElementById('mode-delivery-btn');
            const pickBtn = document.getElementById('mode-pickup-btn');
            const addrLabel = document.getElementById('address-label');
            const addrInput = document.getElementById('cust-address');

            if (mode.startsWith('Delivery')) {
                delBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-extrabold transition bg-zred-600 text-white shadow-xs';
                pickBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-extrabold transition text-gray-600';
                addrLabel.innerHTML = 'डिलीवरी पता / टेबल नंबर (Delivery Address / Table No.) <span class="text-zred-600">*</span>';
                addrInput.placeholder = 'उदा. मकान नं., गली / मोहल्ला / पता';
            } else {
                pickBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-extrabold transition bg-zred-600 text-white shadow-xs';
                delBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-extrabold transition text-gray-600';
                addrLabel.innerHTML = 'टेबल नंबर या पिकअप समय (Table No. / Pickup Note) <span class="text-zred-600">*</span>';
                addrInput.placeholder = 'उदा. टेबल नं. 2 या 10 मिनट में पिकअप';
            }
        }

        function openCartDrawer() {
            const backdrop = document.getElementById('cart-drawer-backdrop');
            const drawer = document.getElementById('cart-drawer');
            backdrop.classList.remove('hidden');
            requestAnimationFrame(() => drawer.classList.remove('translate-y-full'));
        }

        function closeCartDrawer() {
            const backdrop = document.getElementById('cart-drawer-backdrop');
            const drawer = document.getElementById('cart-drawer');
            drawer.classList.add('translate-y-full');
            setTimeout(() => backdrop.classList.add('hidden'), 280);
        }

        function clearCart() {
            state.cart = {};
            state.selectedToppings.clear();
            renderMenu();
            renderDrawerOptions();
            updateCartUI();
            showToast('कार्ट खाली कर दिया गया है');
        }

        function buildReceiptText() {
            const { totalCount, itemTotal, toppingsTotal, grandTotal } = getTotals();
            if (totalCount === 0) {
                showToast('कृपया पहले कम से कम 1 चाट आइटम जोड़ें!');
                return null;
            }

            const name = document.getElementById('cust-name').value.trim();
            const phone = document.getElementById('cust-phone').value.trim();
            const address = document.getElementById('cust-address').value.trim();

            if (!name || !phone || !address) {
                showToast('कृपया नाम, फ़ोन नंबर और पता/टेबल नंबर जरूर भरें!');
                return null;
            }

            const itemLines = Object.entries(state.cart).map(([id, qty]) => {
                const item = menuItems.find(m => m.id === id);
                return `• ${item.nameHi} x ${qty} = ₹${item.price * qty}`;
            });

            const chosenToppings = Array.from(state.selectedToppings).map(id => {
                const top = toppingsData.find(t => t.id === id);
                return `${top.name} (+₹${top.price})`;
            });

            return [
                `🥗 *नया ऑर्डर — सोनू अंकुरित दाल चना चाट*`,
                `----------------------------------`,
                `📦 *ऑर्डर मोड:* ${state.orderMode}`,
                `👤 *नाम:* ${name}`,
                `📞 *फ़ोन:* ${phone}`,
                `📍 *पता/टेबल:* ${address}`,
                `----------------------------------`,
                `🍽️ *ऑर्डर आइटम:*`,
                ...itemLines,
                `🌶️ *तीखापन:* ${state.spiceLevel}`,
                chosenToppings.length > 0 ? `✨ *टॉपिंग्स:* ${chosenToppings.join(', ')}` : null,
                `----------------------------------`,
                `आइटम कुल: ₹${itemTotal}`,
                toppingsTotal > 0 ? `एक्स्ट्रा टॉपिंग्स: ₹${toppingsTotal}` : null,
                `पैकिंग/डिलीवरी: ₹0 (FREE)`,
                `💰 *कुल देय राशि (Grand Total): ₹${grandTotal}*`
            ].filter(Boolean).join('\n');
        }

        function copyOrderReceipt() {
            const text = buildReceiptText();
            if (!text) return;
            const textarea = document.createElement('textarea');
            textarea.value = text;
            document.body.appendChild(textarea);
            textarea.select();
            document.execCommand('copy');
            document.body.removeChild(textarea);
            showToast('✅ ऑर्डर रसीद कॉपी हो गई है!');
        }

        function placeWhatsAppOrder() {
            const text = buildReceiptText();
            if (!text) return;
            const encoded = encodeURIComponent(text);
            const url = SHOP_WHATSAPP_NUMBER
                ? `https://wa.me/${SHOP_WHATSAPP_NUMBER}?text=${encoded}`
                : `https://wa.me/?text=${encoded}`;
            window.open(url, '_blank');
        }

        window.onload = function() {
            renderCategories();
            renderMenu();
            renderDrawerOptions();
            updateCartUI();
        };
    </script>
</body>
</html>
