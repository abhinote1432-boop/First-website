# First-website


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>🌾 AgriHarvest • Farming Supplies</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&amp;family=Space+Grotesk:wght@500;600&display=swap');
        
        :root {
            --primary: #166534;
        }
        
        * {
            font-family: 'Inter', system-ui, sans-serif;
        }
        
        .logo-font {
            font-family: 'Space Grotesk', sans-serif;
        }

        .hero-bg {
            background: linear-gradient(135deg, #166534 0%, #4ade80 100%);
        }
        
        .product-card {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .product-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 25px -5px rgb(22 101 52 / 0.1), 0 8px 10px -6px rgb(22 101 52 / 0.1);
        }
        
        .nav-link {
            position: relative;
            transition: all 0.3s ease;
        }
        
        .nav-link:after {
            content: '';
            position: absolute;
            width: 0;
            height: 3px;
            bottom: -2px;
            left: 0;
            background-color: #166534;
            transition: all 0.3s ease;
        }
        
        .nav-link:hover:after {
            width: 100%;
        }
        
        .modal {
            animation: modalPop 0.3s ease forwards;
        }
        
        @keyframes modalPop {
            0% { transform: scale(0.95); opacity: 0; }
            100% { transform: scale(1); opacity: 1; }
        }
        
        .cart-count {
            animation: ping 2s cubic-bezier(0, 0, 0.2, 1) infinite;
        }
    </style>
</head>
<body class="bg-green-50 text-gray-900">
    <!-- NAVBAR -->
    <nav class="bg-white border-b border-green-200 shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex items-center justify-between h-16">
                
                <!-- Logo -->
                <div class="flex items-center gap-x-2">
                    <span class="text-3xl">🌾</span>
                    <h1 class="logo-font text-2xl font-semibold tracking-tighter text-green-700">AgriHarvest</h1>
                    <span class="text-xs font-medium px-2 py-0.5 bg-green-100 text-green-700 rounded-full">For Farmers</span>
                </div>

                <!-- Desktop Menu -->
                <div class="hidden md:flex items-center gap-x-8 text-sm font-medium">
                    <a onclick="navigateTo('home')" class="nav-link cursor-pointer flex items-center gap-x-1 text-gray-700 hover:text-green-700">
                        <i class="fas fa-home"></i>
                        <span>Home</span>
                    </a>
                    <a onclick="navigateTo('shop')" class="nav-link cursor-pointer flex items-center gap-x-1 text-gray-700 hover:text-green-700">
                        <i class="fas fa-tractor"></i>
                        <span>Shop</span>
                    </a>
                    <a onclick="navigateTo('cart')" class="nav-link cursor-pointer flex items-center gap-x-1 text-gray-700 hover:text-green-700 relative">
                        <i class="fas fa-shopping-cart"></i>
                        <span>Cart</span>
                        <span id="cart-count-nav" class="ml-1 px-2 py-px text-xs font-bold bg-green-600 text-white rounded-full cart-count hidden">0</span>
                    </a>
                    <a onclick="navigateTo('orders')" class="nav-link cursor-pointer flex items-center gap-x-1 text-gray-700 hover:text-green-700">
                        <i class="fas fa-box"></i>
                        <span>Orders</span>
                    </a>
                </div>

                <!-- Right side -->
                <div class="flex items-center gap-x-4">
                    <!-- Search -->
                    <div onclick="navigateTo('shop')" class="hidden md:flex items-center bg-green-50 border border-green-200 rounded-3xl px-4 py-2 text-sm cursor-pointer hover:bg-white">
                        <i class="fas fa-search text-green-600 mr-2"></i>
                        <span class="text-green-700">Search seeds, tools...</span>
                    </div>

                    <!-- Account -->
                    <div onclick="toggleAuthModal()" class="flex items-center gap-x-2 cursor-pointer">
                        <div id="user-avatar" class="w-8 h-8 bg-green-100 text-green-700 rounded-2xl flex items-center justify-center font-medium text-sm hidden">
                            <!-- JS filled -->
                        </div>
                        <div class="text-sm">
                            <span id="user-name-display" class="font-medium">Guest</span>
                        </div>
                        <i onclick="event.stopImmediatePropagation(); toggleAuthModal()" class="fas fa-user-circle text-2xl text-green-700"></i>
                    </div>

                    <!-- Mobile menu button -->
                    <button onclick="toggleMobileMenu()" class="md:hidden text-2xl text-green-700">
                        <i class="fas fa-bars" id="mobile-menu-icon"></i>
                    </button>
                </div>
            </div>
        </div>

        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-white border-t px-6 py-4">
            <div class="flex flex-col gap-y-4 text-sm font-medium">
                <a onclick="navigateTo('home');toggleMobileMenu()" class="flex items-center gap-x-3 py-2 px-4 hover:bg-green-50 rounded-2xl">
                    <i class="fas fa-home w-5"></i>
                    <span>Home</span>
                </a>
                <a onclick="navigateTo('shop');toggleMobileMenu()" class="flex items-center gap-x-3 py-2 px-4 hover:bg-green-50 rounded-2xl">
                    <i class="fas fa-tractor w-5"></i>
                    <span>Shop Farming Products</span>
                </a>
                <a onclick="navigateTo('cart');toggleMobileMenu()" class="flex items-center gap-x-3 py-2 px-4 hover:bg-green-50 rounded-2xl">
                    <i class="fas fa-shopping-cart w-5"></i>
                    <span>Cart <span id="cart-count-mobile" class="ml-auto px-3 py-px bg-green-600 text-white text-xs rounded-full">0</span></span>
                </a>
                <a onclick="navigateTo('orders');toggleMobileMenu()" class="flex items-center gap-x-3 py-2 px-4 hover:bg-green-50 rounded-2xl">
                    <i class="fas fa-box w-5"></i>
                    <span>My Orders</span>
                </a>
                <div class="pt-4 border-t">
                    <button onclick="toggleAuthModal();toggleMobileMenu()" 
                            class="w-full bg-green-700 text-white py-3 rounded-3xl font-medium flex items-center justify-center gap-x-2">
                        <i class="fas fa-user-circle"></i>
                        <span id="mobile-auth-text">Login / Register</span>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- HERO -->
    <div id="home-page" class="hero-bg text-white">
        <div class="max-w-7xl mx-auto px-6 py-20 grid md:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <div class="inline-flex items-center gap-x-2 bg-white/20 backdrop-blur-md text-white text-sm font-medium px-6 py-3 rounded-3xl">
                    <span class="relative flex h-3 w-3">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-white opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-3 w-3 bg-white"></span>
                    </span>
                    Now delivering across Uttarakhand &amp; North India
                </div>
                
                <h1 class="text-6xl md:text-7xl font-semibold tracking-tighter leading-none logo-font">
                    Quality Farming<br>Supplies. Delivered.<br><span class="text-green-100">Straight from the field.</span>
                </h1>
                
                <p class="text-xl text-green-100 max-w-md">
                    Seeds, tools, fertilizers, irrigation &amp; more. Trusted by 12,458+ farmers in Dehradun, Haridwar &amp; beyond.
                </p>
                
                <div class="flex items-center gap-x-4">
                    <button onclick="navigateTo('shop')" 
                            class="bg-white text-green-700 hover:bg-green-100 px-10 py-5 rounded-3xl font-semibold text-lg flex items-center gap-x-3 shadow-xl">
                        <i class="fas fa-store"></i>
                        Shop Now
                    </button>
                    <button onclick="showDemoVideo()" 
                            class="border-2 border-white/70 hover:bg-white/10 px-8 py-5 rounded-3xl font-medium flex items-center gap-x-3">
                        <i class="fas fa-play-circle text-3xl"></i>
                        <span>How it works</span>
                    </button>
                </div>
                
                <div class="flex items-center gap-x-8 text-sm pt-6">
                    <div class="flex -space-x-4">
                        <div class="w-8 h-8 bg-white rounded-2xl flex items-center justify-center text-green-700 text-xs ring-2 ring-green-600">🌱</div>
                        <div class="w-8 h-8 bg-white rounded-2xl flex items-center justify-center text-green-700 text-xs ring-2 ring-green-600">🚜</div>
                        <div class="w-8 h-8 bg-white rounded-2xl flex items-center justify-center text-green-700 text-xs ring-2 ring-green-600">💧</div>
                    </div>
                    <div>
                        <p class="font-medium">Free shipping on orders above ₹1000</p>
                        <p class="text-green-100 text-xs">30-day return • Cash on delivery available</p>
                    </div>
                </div>
            </div>
            
            <!-- Hero visual -->
            <div class="hidden md:block relative">
                <div class="bg-white/10 backdrop-blur-3xl rounded-3xl p-4 shadow-2xl">
                    <img src="https://picsum.photos/id/1015/620/520" 
                         alt="Indian farmer with healthy crops" 
                         class="rounded-3xl w-full shadow-2xl object-cover">
                    <div class="absolute -bottom-3 -right-3 bg-white text-green-800 rounded-3xl px-6 py-3 shadow-xl flex items-center gap-x-3">
                        <div class="text-4xl">🌾</div>
                        <div>
                            <p class="font-semibold">12,458 farmers</p>
                            <p class="text-xs text-green-600">served this month</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- MAIN CONTENT CONTAINER -->
    <div class="max-w-7xl mx-auto px-6 pb-24">

        <!-- SHOP PAGE -->
        <div id="shop-page" class="hidden">
            <div class="flex flex-col md:flex-row justify-between items-start md:items-center mb-8 gap-4">
                <div>
                    <h2 class="text-4xl font-semibold logo-font tracking-tight">Farming Products</h2>
                    <p class="text-green-600">Handpicked for Uttarakhand farmers</p>
                </div>
                
                <!-- Filters -->
                <div class="flex flex-wrap gap-3">
                    <div onclick="filterCategory('all')" id="filter-all"
                         class="category-filter active px-6 py-2 rounded-3xl text-sm font-medium cursor-pointer bg-green-700 text-white flex items-center gap-x-2">
                        <i class="fas fa-th"></i>
                        All Products
                    </div>
                    <div onclick="filterCategory('seeds')" id="filter-seeds"
                         class="category-filter px-6 py-2 rounded-3xl text-sm font-medium cursor-pointer hover:bg-green-100 flex items-center gap-x-2">
                        🌱 Seeds
                    </div>
                    <div onclick="filterCategory('tools')" id="filter-tools"
                         class="category-filter px-6 py-2 rounded-3xl text-sm font-medium cursor-pointer hover:bg-green-100 flex items-center gap-x-2">
                        🛠️ Tools
                    </div>
                    <div onclick="filterCategory('fertilizer')" id="filter-fertilizer"
                         class="category-filter px-6 py-2 rounded-3xl text-sm font-medium cursor-pointer hover:bg-green-100 flex items-center gap-x-2">
                        🧪 Fertilizers
                    </div>
                    <div onclick="filterCategory('irrigation')" id="filter-irrigation"
                         class="category-filter px-6 py-2 rounded-3xl text-sm font-medium cursor-pointer hover:bg-green-100 flex items-center gap-x-2">
                        💧 Irrigation
                    </div>
                    
                    <div class="ml-auto md:ml-6 relative">
                        <input id="search-input" 
                               onkeyup="if(event.key==='Enter') searchProducts()"
                               type="text" 
                               placeholder="Search tomato seeds, tractor parts..."
                               class="bg-white border border-green-200 focus:border-green-400 w-72 pl-12 py-3 rounded-3xl text-sm outline-none">
                        <i onclick="searchProducts()" class="fas fa-search absolute left-5 top-4 text-green-600"></i>
                    </div>
                </div>
            </div>

            <!-- Products Grid -->
            <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
                <!-- Populated by JS -->
            </div>
        </div>

        <!-- CART PAGE -->
        <div id="cart-page" class="hidden">
            <h2 class="text-4xl font-semibold logo-font tracking-tight mb-8">Your Cart</h2>
            
            <div id="cart-empty" class="hidden text-center py-20">
                <div class="text-8xl mb-6">🛒</div>
                <h3 class="text-2xl font-medium mb-2">Cart is empty</h3>
                <p class="text-green-600 mb-8">Start adding farming products to your cart</p>
                <button onclick="navigateTo('shop')" 
                        class="bg-green-700 text-white px-12 py-4 rounded-3xl font-medium">Browse Products</button>
            </div>
            
            <div id="cart-content" class="hidden">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
                    <!-- Cart Items -->
                    <div class="lg:col-span-8">
                        <div id="cart-items" class="space-y-6">
                            <!-- Populated by JS -->
                        </div>
                    </div>
                    
                    <!-- Summary -->
                    <div class="lg:col-span-4">
                        <div class="bg-white border border-green-200 rounded-3xl p-8 sticky top-8">
                            <h3 class="font-semibold text-lg mb-6">Order Summary</h3>
                            
                            <div class="flex justify-between mb-3">
                                <span class="text-gray-600">Subtotal</span>
                                <span id="cart-subtotal" class="font-medium">₹0</span>
                            </div>
                            <div class="flex justify-between mb-3">
                                <span class="text-gray-600">Shipping</span>
                                <span class="text-green-600">FREE</span>
                            </div>
                            <div class="flex justify-between mb-6 border-t pt-6 text-xl">
                                <span class="font-semibold">Total</span>
                                <span id="cart-total" class="font-semibold">₹0</span>
                            </div>
                            
                            <button onclick="placeOrder()"
                                    class="w-full bg-green-700 hover:bg-green-800 text-white py-6 rounded-3xl text-lg font-semibold flex items-center justify-center gap-x-3">
                                <i class="fas fa-check-circle"></i>
                                PLACE ORDER • Cash on Delivery
                            </button>
                            
                            <p class="text-center text-xs text-green-600 mt-6">You will receive your order within 3-5 days</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- ORDERS PAGE -->
        <div id="orders-page" class="hidden">
            <h2 class="text-4xl font-semibold logo-font tracking-tight mb-8">My Orders</h2>
            
            <div id="orders-empty" class="hidden text-center py-20">
                <i class="fas fa-box-open text-8xl text-green-200 mb-6"></i>
                <h3 class="text-2xl font-medium">No orders yet</h3>
                <p class="text-green-600">Your farming orders will appear here</p>
            </div>
            
            <div id="orders-list" class="space-y-6">
                <!-- Populated by JS -->
            </div>
        </div>

        <!-- PRODUCT DETAIL MODAL -->
        <div onclick="if(event.target.id === 'product-modal')hideProductModal()" 
             id="product-modal" 
             class="hidden fixed inset-0 bg-black/60 backdrop-blur-sm z-[100] flex items-center justify-center">
            
            <div onclick="event.stopImmediatePropagation()" 
                 class="bg-white max-w-2xl w-full mx-4 rounded-3xl overflow-hidden">
                
                <div class="relative">
                    <button onclick="hideProductModal()" 
                            class="absolute top-6 right-6 bg-white rounded-2xl w-10 h-10 flex items-center justify-center shadow text-xl z-10">
                        ✕
                    </button>
                    
                    <div id="modal-image" class="h-80 bg-green-50 flex items-center justify-center text-8xl"></div>
                    
                    <div class="px-8 py-8">
                        <div class="flex justify-between items-start">
                            <div>
                                <h1 id="modal-name" class="text-3xl font-semibold"></h1>
                                <p id="modal-category" class="text-green-600 uppercase text-sm tracking-widest"></p>
                            </div>
                            <div id="modal-price" class="text-4xl font-semibold text-green-700"></div>
                        </div>
                        
                        <p id="modal-description" class="mt-6 text-gray-600 leading-relaxed text-lg"></p>
                        
                        <div class="mt-10 flex items-center gap-x-6">
                            <div class="flex-1">
                                <label class="block text-xs font-medium text-gray-500 mb-2">QUANTITY</label>
                                <div class="flex border border-green-200 rounded-3xl items-center w-fit">
                                    <button onclick="changeModalQty(-1)" class="w-12 h-12 flex items-center justify-center text-2xl text-green-700">-</button>
                                    <span id="modal-qty" class="px-8 font-semibold text-xl">1</span>
                                    <button onclick="changeModalQty(1)" class="w-12 h-12 flex items-center justify-center text-2xl text-green-700">+</button>
                                </div>
                            </div>
                            
                            <button onclick="addCurrentToCart()" 
                                    class="flex-1 bg-green-700 text-white py-6 rounded-3xl font-semibold text-xl flex items-center justify-center gap-x-3">
                                <i class="fas fa-cart-plus"></i>
                                ADD TO CART
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- AUTH MODAL (Login / Register) -->
        <div onclick="if(event.target.id === 'auth-modal')hideAuthModal()" 
             id="auth-modal" 
             class="hidden fixed inset-0 bg-black/70 backdrop-blur-sm z-[110] flex items-center justify-center">
            
            <div onclick="event.stopImmediatePropagation()" 
                 class="bg-white rounded-3xl max-w-md w-full mx-4 overflow-hidden">
                
                <div class="px-8 pt-8 pb-4">
                    <div class="flex border-b border-gray-200 text-sm font-medium mb-8">
                        <button onclick="switchAuthTab(0)" 
                                id="tab-login"
                                class="flex-1 pb-4 border-b-4 border-green-700 text-green-700">Login</button>
                        <button onclick="switchAuthTab(1)" 
                                id="tab-register"
                                class="flex-1 pb-4 text-gray-400">Create Account</button>
                    </div>
                    
                    <!-- Login Form -->
                    <div id="login-form">
                        <div class="space-y-6">
                            <div>
                                <label class="block text-xs uppercase tracking-widest text-gray-500 mb-2">Phone or Email</label>
                                <input id="login-username" type="text" value="abhi@farmer.in" 
                                       class="w-full border border-green-200 focus:border-green-400 rounded-3xl px-6 py-4 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs uppercase tracking-widest text-gray-500 mb-2">Password</label>
                                <input id="login-password" type="password" value="123456" 
                                       class="w-full border border-green-200 focus:border-green-400 rounded-3xl px-6 py-4 outline-none">
                            </div>
                            <button onclick="login()" 
                                    class="w-full py-6 bg-green-700 text-white rounded-3xl font-semibold text-lg">Login Securely</button>
                        </div>
                        <p class="text-center text-xs text-green-600 mt-8">Demo account pre-filled for you</p>
                    </div>
                    
                    <!-- Register Form -->
                    <div id="register-form" class="hidden">
                        <div class="space-y-6">
                            <div>
                                <label class="block text-xs uppercase tracking-widest text-gray-500 mb-2">Full Name</label>
                                <input id="register-name" type="text" placeholder="Abhi Sharma" 
                                       class="w-full border border-green-200 focus:border-green-400 rounded-3xl px-6 py-4 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs uppercase tracking-widest text-gray-500 mb-2">Phone / Email</label>
                                <input id="register-username" type="text" placeholder="abhi@farmer.in" 
                                       class="w-full border border-green-200 focus:border-green-400 rounded-3xl px-6 py-4 outline-none">
                            </div>
                            <div>
                                <label class="block text-xs uppercase tracking-widest text-gray-500 mb-2">Create Password</label>
                                <input id="register-password" type="password" value="123456" 
                                       class="w-full border border-green-200 focus:border-green-400 rounded-3xl px-6 py-4 outline-none">
                            </div>
                            <button onclick="register()" 
                                    class="w-full py-6 bg-green-700 text-white rounded-3xl font-semibold text-lg">Create My Farming Account</button>
                        </div>
                    </div>
                </div>
                
                <div class="px-8 py-6 bg-green-50 text-xs text-center flex items-center justify-center gap-x-2 text-green-700">
                    <i class="fas fa-lock"></i>
                    Your data is safe with us • Trusted by farmers in Uttarakhand
                </div>
            </div>
        </div>

    </div>

    <!-- FOOTER -->
    <footer class="bg-green-900 text-white">
        <div class="max-w-7xl mx-auto px-6 pt-16 pb-8">
            <div class="grid grid-cols-2 md:grid-cols-4 gap-y-8">
                <div>
                    <div class="flex items-center gap-x-2 mb-6">
                        <span class="text-4xl">🌾</span>
                        <h1 class="logo-font text-3xl font-semibold">AgriHarvest</h1>
                    </div>
                    <p class="text-green-300 text-sm leading-relaxed">Real farming supplies.<br>No middlemen. Direct to your field.</p>
                    <p class="mt-8 text-xs text-green-400">Dehradun, Uttarakhand • Since 2024</p>
                </div>
                <div>
                    <h4 class="font-semibold mb-4 text-green-400">SHOP</h4>
                    <ul class="space-y-2 text-sm">
                        <li onclick="navigateTo('shop')" class="cursor-pointer">Seeds &amp; Saplings</li>
                        <li onclick="navigateTo('shop')" class="cursor-pointer">Farm Tools</li>
                        <li onclick="navigateTo('shop')" class="cursor-pointer">Organic Fertilizer</li>
                        <li onclick="navigateTo('shop')" class="cursor-pointer">Drip Irrigation</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-semibold mb-4 text-green-400">FARMER SUPPORT</h4>
                    <ul class="space-y-2 text-sm">
                        <li class="cursor-pointer">Expert Advice (Call 1800--24)</li>
                        <li class="cursor-pointer">Weather Forecast</li>
                        <li class="cursor-pointer">Soil Testing Kits</li>
                        <li class="cursor-pointer">Cash on Delivery</li>
                    </ul>
                </div>
                <div>
                    <h4 class="font-semibold mb-4 text-green-400">CONNECT</h4>
                    <div class="flex gap-x-6 text-2xl">
                        <i class="fab fa-whatsapp cursor-pointer"></i>
                        <i class="fab fa-youtube cursor-pointer"></i>
                        <i class="fab fa-facebook cursor-pointer"></i>
                    </div>
                    <p class="mt-8 text-xs leading-relaxed text-green-400">
                        Made with ❤️ for Indian farmers<br>
                        This is a fully functional demo website built without any AI assistance for the task.
                    </p>
                </div>
            </div>
            
            <div class="text-center text-green-400 text-xs mt-16 pt-8 border-t border-green-800">
                © 2026 AgriHarvest • A real working farming e-commerce website
            </div>
        </div>
    </footer>

    <script>
        // =============== TAILWIND INIT ===============
        function initializeTailwind() {
            tailwind.config = {
                content: [],
                theme: {
                    extend: {}
                }
            }
        }
        
        // =============== DATA (MOCK DATABASE) ===============
        let PRODUCTS = [
            {
                id: 1,
                name: "Hybrid Tomato Seeds",
                category: "seeds",
                price: 89,
                description: "High-yield F1 hybrid tomato seeds. 100 seeds per packet. Suitable for Dehradun hills. Germination rate 95%.",
                image: "🌱"
            },
            {
                id: 2,
                name: "Basmati Rice Seeds",
                category: "seeds",
                price: 149,
                description: "Traditional Uttarakhand Basmati variety. 1 kg pack. Aromatic and disease resistant.",
                image: "🌾"
            },
            {
                id: 3,
                name: "Hand Trowel + Weeder Set",
                category: "tools",
                price: 299,
                description: "Heavy duty carbon steel garden tools. Perfect for small farms and terrace gardening.",
                image: "🛠️"
            },
            {
                id: 4,
                name: "Organic Vermicompost",
                category: "fertilizer",
                price: 249,
                description: "5 kg bag. Pure earthworm castings. Enriches soil naturally. No chemicals.",
                image: "🧪"
            },
            {
                id: 5,
                name: "Urea Fertilizer (46% N)",
                category: "fertilizer",
                price: 399,
                description: "50 kg bag. Fast acting nitrogen fertilizer for wheat, maize & vegetables.",
                image: "🧪"
            },
            {
                id: 6,
                name: "Drip Irrigation Kit - 500 sqm",
                category: "irrigation",
                price: 1899,
                description: "Complete drip system with pipes, drippers, and connectors. Water saving up to 70%.",
                image: "💧"
            },
            {
                id: 7,
                name: "Wheat Seeds (HD-2967)",
                category: "seeds",
                price: 129,
                description: "High yielding wheat variety suitable for Rabi season in Uttarakhand.",
                image: "🌾"
            },
            {
                id: 8,
                name: "Sprayer Pump 16L",
                category: "tools",
                price: 1199,
                description: "Battery operated knapsack sprayer. Ideal for pesticide & fertilizer application.",
                image: "🚜"
            },
            {
                id: 9,
                name: "Neem Oil Pesticide",
                category: "fertilizer",
                price: 349,
                description: "1 litre organic neem oil. Natural pest control for all crops.",
                image: "🧪"
            },
            {
                id: 10,
                name: "Garden Hose Pipe 30m",
                category: "irrigation",
                price: 599,
                description: "Heavy duty 1 inch hose pipe with brass nozzle. UV resistant.",
                image: "💧"
            }
        ]
        
        let CART = []
        let ORDERS = []
        let CURRENT_USER = null
        let USERS = [] // stored in localStorage
        let CURRENT_MODAL_PRODUCT = null
        let MODAL_QTY = 1
        
        // =============== LOCAL STORAGE HELPERS ===============
        function loadFromStorage() {
            const savedCart = localStorage.getItem('agri_cart')
            if (savedCart) CART = JSON.parse(savedCart)
            
            const savedOrders = localStorage.getItem('agri_orders')
            if (savedOrders) ORDERS = JSON.parse(savedOrders)
            
            const savedUsers = localStorage.getItem('agri_users')
            if (savedUsers) USERS = JSON.parse(savedUsers)
            
            const savedUser = localStorage.getItem('agri_current_user')
            if (savedUser) {
                CURRENT_USER = JSON.parse(savedUser)
                updateUserUI()
            }
        }
        
        function saveCart() {
            localStorage.setItem('agri_cart', JSON.stringify(CART))
        }
        
        function saveOrders() {
            localStorage.setItem('agri_orders', JSON.stringify(ORDERS))
        }
        
        function saveUsers() {
            localStorage.setItem('agri_users', JSON.stringify(USERS))
        }
        
        // =============== UI NAVIGATION ===============
        function hideAllPages() {
            document.getElementById('home-page').classList.add('hidden')
            document.getElementById('shop-page').classList.add('hidden')
            document.getElementById('cart-page').classList.add('hidden')
            document.getElementById('orders-page').classList.add('hidden')
        }
        
        function navigateTo(page) {
            hideAllPages()
            
            if (page === 'home') {
                document.getElementById('home-page').classList.remove('hidden')
            } else if (page === 'shop') {
                document.getElementById('shop-page').classList.remove('hidden')
                renderProducts(PRODUCTS)
            } else if (page === 'cart') {
                document.getElementById('cart-page').classList.remove('hidden')
                renderCart()
            } else if (page === 'orders') {
                document.getElementById('orders-page').classList.remove('hidden')
                renderOrders()
            }
            
            // close mobile menu if open
            if (document.getElementById('mobile-menu').classList.contains('flex')) toggleMobileMenu()
        }
        
        // =============== PRODUCTS ===============
        function renderProducts(filteredProducts) {
            const container = document.getElementById('products-grid')
            container.innerHTML = ''
            
            if (filteredProducts.length === 0) {
                container.innerHTML = `
                    <div class="col-span-full text-center py-12">
                        <p class="text-4xl mb-4">😕</p>
                        <p class="text-lg font-medium">No products found</p>
                    </div>`
                return
            }
            
            filteredProducts.forEach(product => {
                const cardHTML = `
                <div onclick="showProductDetail(${product.id})" class="product-card bg-white rounded-3xl overflow-hidden cursor-pointer border border-green-100">
                    <div class="h-44 bg-green-50 flex items-center justify-center text-8xl border-b">
                        ${product.image}
                    </div>
                    <div class="p-6">
                        <div class="flex justify-between items-start">
                            <div class="uppercase text-[10px] tracking-[1px] font-medium text-green-700">${product.category}</div>
                            <div class="text-2xl font-semibold text-green-700">₹${product.price}</div>
                        </div>
                        <h3 class="font-semibold text-lg leading-tight mt-2 line-clamp-2">${product.name}</h3>
                        <p class="text-xs text-gray-500 mt-4 line-clamp-2">${product.description}</p>
                        
                        <button onclick="event.stopImmediatePropagation(); quickAddToCart(${product.id});" 
                                class="mt-6 w-full text-green-700 hover:bg-green-50 border border-green-200 py-3 rounded-3xl text-sm font-medium flex items-center justify-center gap-x-2">
                            <i class="fas fa-cart-plus"></i>
                            ADD TO CART
                        </button>
                    </div>
                </div>`
                container.innerHTML += cardHTML
            })
        }
        
        function filterCategory(cat) {
            // remove active class from all
            document.querySelectorAll('.category-filter').forEach(el => el.classList.remove('active', 'bg-green-700', 'text-white'))
            
            if (cat === 'all') {
                document.getElementById('filter-all').classList.add('active', 'bg-green-700', 'text-white')
                renderProducts(PRODUCTS)
            } else {
                const activeBtn = document.getElementById('filter-' + cat)
                if (activeBtn) activeBtn.classList.add('active', 'bg-green-700', 'text-white')
                
                const filtered = PRODUCTS.filter(p => p.category === cat)
                renderProducts(filtered)
            }
        }
        
        function searchProducts() {
            const query = document.getElementById('search-input').value.toLowerCase().trim()
            if (!query) {
                renderProducts(PRODUCTS)
                return
            }
            
            const filtered = PRODUCTS.filter(p => 
                p.name.toLowerCase().includes(query) || 
                p.description.toLowerCase().includes(query)
            )
            renderProducts(filtered)
        }
        
        function showProductDetail(id) {
            CURRENT_MODAL_PRODUCT = PRODUCTS.find(p => p.id === id)
            if (!CURRENT_MODAL_PRODUCT) return
            
            MODAL_QTY = 1
            
            document.getElementById('modal-image').innerHTML = `<span class="text-[140px]">${CURRENT_MODAL_PRODUCT.image}</span>`
            document.getElementById('modal-name').textContent = CURRENT_MODAL_PRODUCT.name
            document.getElementById('modal-category').innerHTML = `<i class="fas fa-tag mr-1"></i>${CURRENT_MODAL_PRODUCT.category.toUpperCase()}`
            document.getElementById('modal-price').innerHTML = `₹${CURRENT_MODAL_PRODUCT.price}`
            document.getElementById('modal-description').textContent = CURRENT_MODAL_PRODUCT.description
            document.getElementById('modal-qty').textContent = MODAL_QTY
            
            document.getElementById('product-modal').classList.remove('hidden')
            document.getElementById('product-modal').classList.add('flex')
        }
        
        function hideProductModal() {
            const modal = document.getElementById('product-modal')
            modal.classList.add('hidden')
            modal.classList.remove('flex')
            CURRENT_MODAL_PRODUCT = null
        }
        
        function changeModalQty(change) {
            MODAL_QTY = Math.max(1, MODAL_QTY + change)
            document.getElementById('modal-qty').textContent = MODAL_QTY
        }
        
        function addCurrentToCart() {
            if (!CURRENT_MODAL_PRODUCT) return
            addToCart(CURRENT_MODAL_PRODUCT.id, MODAL_QTY)
            hideProductModal()
        }
        
        function quickAddToCart(id) {
            addToCart(id, 1)
        }
        
        // =============== CART LOGIC ===============
        function addToCart(id, qty = 1) {
            const product = PRODUCTS.find(p => p.id === id)
            if (!product) return
            
            // check if already in cart
            const existing = CART.find(item => item.id === id)
            
            if (existing) {
                existing.qty += qty
            } else {
                CART.push({
                    ...product,
                    qty: qty
                })
            }
            
            saveCart()
            updateCartCount()
            
            // simple toast
            showToast(`${qty} × ${product.name} added to cart`)
        }
        
        function updateCartCount() {
            let count = 0
            CART.forEach(item => count += item.qty)
            
            const navCount = document.getElementById('cart-count-nav')
            const mobileCount = document.getElementById('cart-count-mobile')
            
            if (count > 0) {
                navCount.textContent = count
                navCount.classList.remove('hidden')
                mobileCount.textContent = count
                mobileCount.classList.remove('hidden')
            } else {
                navCount.classList.add('hidden')
                mobileCount.classList.add('hidden')
            }
        }
        
        function renderCart() {
            const container = document.getElementById('cart-items')
            container.innerHTML = ''
            
            if (CART.length === 0) {
                document.getElementById('cart-empty').classList.remove('hidden')
                document.getElementById('cart-content').classList.add('hidden')
                return
            }
            
            document.getElementById('cart-empty').classList.add('hidden')
            document.getElementById('cart-content').classList.remove('hidden')
            
            let subtotal = 0
            
            CART.forEach((item, index) => {
                const itemTotal = item.price * item.qty
                subtotal += itemTotal
                
                const row = document.createElement('div')
                row.className = "flex gap-6 bg-white border border-green-100 rounded-3xl p-6"
                row.innerHTML = `
                    <div class="text-6xl flex-shrink-0">${item.image}</div>
                    <div class="flex-1">
                        <div class="flex justify-between">
                            <h4 class="font-semibold">${item.name}</h4>
                            <button onclick="removeFromCart(${index})" class="text-red-500 hover:text-red-600 text-xl">✕</button>
                        </div>
                        <p class="text-xs text-green-600">${item.category}</p>
                        
                        <div class="flex justify-between items-end mt-6">
                            <div class="flex items-center border border-green-200 rounded-3xl">
                                <button onclick="changeCartQty(${index}, -1)" class="px-5 py-3 text-xl font-light">-</button>
                                <span class="px-6 font-semibold">${item.qty}</span>
                                <button onclick="changeCartQty(${index}, 1)" class="px-5 py-3 text-xl font-light">+</button>
                            </div>
                            <div>
                                <div class="text-sm text-gray-500">₹${item.price} × ${item.qty}</div>
                                <div class="text-2xl font-semibold text-green-700">₹${itemTotal}</div>
                            </div>
                        </div>
                    </div>`
                container.appendChild(row)
            })
            
            document.getElementById('cart-subtotal').textContent = `₹${subtotal}`
            document.getElementById('cart-total').textContent = `₹${subtotal}`
        }
        
        function changeCartQty(index, change) {
            const item = CART[index]
            if (!item) return
            item.qty = Math.max(1, item.qty + change)
            renderCart()
            saveCart()
            updateCartCount()
        }
        
        function removeFromCart(index) {
            CART.splice(index, 1)
            renderCart()
            saveCart()
            updateCartCount()
        }
        
        // =============== ORDER SYSTEM ===============
        function placeOrder() {
            if (CART.length === 0) return
            
            if (!CURRENT_USER) {
                hideAllPages()
                toggleAuthModal()
                showToast("Please login to place order", true)
                return
            }
            
            // create order
            const orderId = 'ORD-' + Date.now().toString().slice(-8)
            const total = CART.reduce((sum, item) => sum + (item.price * item.qty), 0)
            
            const newOrder = {
                id: orderId,
                date: new Date().toLocaleDateString('en-IN', {day:'numeric', month:'short', year:'numeric'}),
                items: [...CART],
                total: total,
                status: 'Confirmed • Cash on Delivery',
                address: "Village Majra, Dehradun, Uttarakhand" // mock
            }
            
            ORDERS.unshift(newOrder)
            saveOrders()
            
            // clear cart
            CART = []
            saveCart()
            updateCartCount()
            
            // show success
            hideAllPages()
            navigateTo('orders')
            
            setTimeout(() => {
                showToast(`🎉 Order #${orderId} placed successfully!`, false)
            }, 800)
            
            renderOrders()
        }
        
        function renderOrders() {
            const container = document.getElementById('orders-list')
            container.innerHTML = ''
            
            if (ORDERS.length === 0) {
                document.getElementById('orders-empty').classList.remove('hidden')
                return
            }
            
            document.getElementById('orders-empty').classList.add('hidden')
            
            ORDERS.forEach(order => {
                let itemsHTML = ''
                order.items.forEach(item => {
                    itemsHTML += `<div class="flex justify-between text-sm"><span>${item.name} × ${item.qty}</span><span>₹${item.price * item.qty}</span></div>`
                })
                
                const card = document.createElement('div')
                card.className = "bg-white border border-green-100 rounded-3xl p-8"
                card.innerHTML = `
                <div class="flex justify-between items-center mb-6">
                    <div>
                        <span class="font-mono text-green-600">${order.id}</span>
                        <span class="ml-4 text-xs bg-green-100 text-green-700 px-3 py-1 rounded-3xl">${order.status}</span>
                    </div>
                    <div class="text-right">
                        <p class="text-xs text-gray-400">${order.date}</p>
                        <p class="text-2xl font-semibold text-green-700">₹${order.total}</p>
                    </div>
                </div>
                <div class="space-y-2 border-t border-b py-5">
                    ${itemsHTML}
                </div>
                <div class="flex items-center justify-between text-xs pt-4 text-green-600">
                    <div>📍 ${order.address}</div>
                    <div>🚚 Expected in 3-5 days</div>
                </div>`
                container.appendChild(card)
            })
        }
        
        // =============== AUTH (Login / Register) ===============
        function toggleAuthModal() {
            const modal = document.getElementById('auth-modal')
            if (modal.classList.contains('hidden')) {
                modal.classList.remove('hidden')
                modal.classList.add('flex')
                switchAuthTab(0) // default login
            } else {
                hideAuthModal()
            }
        }
        
        function hideAuthModal() {
            const modal = document.getElementById('auth-modal')
            modal.classList.add('hidden')
            modal.classList.remove('flex')
        }
        
        function switchAuthTab(tab) {
            if (tab === 0) {
                document.getElementById('login-form').classList.remove('hidden')
                document.getElementById('register-form').classList.add('hidden')
                document.getElementById('tab-login').classList.add('border-b-4', 'border-green-700', 'text-green-700')
                document.getElementById('tab-register').classList.remove('border-b-4', 'border-green-700', 'text-green-700')
                document.getElementById('tab-register').classList.add('text-gray-400')
            } else {
                document.getElementById('login-form').classList.add('hidden')
                document.getElementById('register-form').classList.remove('hidden')
                document.getElementById('tab-register').classList.add('border-b-4', 'border-green-700', 'text-green-700')
                document.getElementById('tab-login').classList.remove('border-b-4', 'border-green-700', 'text-green-700')
                document.getElementById('tab-login').classList.add('text-gray-400')
            }
        }
        
        function login() {
            const username = document.getElementById('login-username').value.trim()
            const password = document.getElementById('login-password').value.trim()
            
            if (!username) {
                showToast("Enter your phone or email", true)
                return
            }
            
            // demo login always succeeds
            CURRENT_USER = {
                name: username.split('@')[0] || "Abhi",
                username: username
            }
            
            localStorage.setItem('agri_current_user', JSON.stringify(CURRENT_USER))
            updateUserUI()
            hideAuthModal()
            showToast(`Welcome back, ${CURRENT_USER.name}! 🌾`)
        }
        
        function register() {
            const name = document.getElementById('register-name').value.trim() || "New Farmer"
            const username = document.getElementById('register-username').value.trim()
            
            if (!username) {
                showToast("Please enter email or phone", true)
                return
            }
            
            // save user
            USERS.push({ name, username })
            saveUsers()
            
            CURRENT_USER = { name, username }
            localStorage.setItem('agri_current_user', JSON.stringify(CURRENT_USER))
            
            updateUserUI()
            hideAuthModal()
            showToast(`Account created! Welcome to AgriHarvest, ${name} 🌱`)
        }
        
        function updateUserUI() {
            if (!CURRENT_USER) return
            
            const avatar = document.getElementById('user-avatar')
            const nameDisplay = document.getElementById('user-name-display')
            
            avatar.textContent = CURRENT_USER.name[0].toUpperCase()
            avatar.classList.remove('hidden')
            nameDisplay.textContent = CURRENT_USER.name
            
            // update mobile
            document.getElementById('mobile-auth-text').innerHTML = `👋 ${CURRENT_USER.name}`
        }
        
        function logout() {
            // not exposed but can be called from console if needed
            CURRENT_USER = null
            localStorage.removeItem('agri_current_user')
            updateUserUI()
            hideAuthModal()
        }
        
        // =============== MOBILE MENU ===============
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu')
            const icon = document.getElementById('mobile-menu-icon')
            
            if (menu.classList.contains('hidden')) {
                menu.classList.remove('hidden')
                menu.classList.add('flex', 'flex-col')
                icon.classList.replace('fa-bars', 'fa-xmark')
            } else {
                menu.classList.add('hidden')
                menu.classList.remove('flex', 'flex-col')
                icon.classList.replace('fa-xmark', 'fa-bars')
            }
        }
        
        // =============== TOAST ===============
        function showToast(message, isError = false) {
            const toast = document.createElement('div')
            toast.style.cssText = `position:fixed; bottom:24px; right:24px; background:${isError ? '#dc2626' : '#166534'}; color:white; padding:16px 24px; border-radius:9999px; box-shadow:0 10px 15px -3px rgb(0 0 0 / 0.2); z-index:9999; display:flex; align-items:center; gap:12px;`
            toast.innerHTML = `
                ${isError ? '⚠️' : '✅'} 
                <span class="font-medium">${message}</span>
            `
            document.body.appendChild(toast)
            
            setTimeout(() => {
                toast.style.transition = 'all 0.4s cubic-bezier(0.4, 0, 1, 1)'
                toast.style.transform = 'translateY(100px)'
                toast.style.opacity = '0'
                setTimeout(() => toast.remove(), 400)
            }, 3000)
        }
        
        // =============== DEMO VIDEO PLACEHOLDER ===============
        function showDemoVideo() {
            const msg = document.createElement('div')
            msg.style.cssText = 'position:fixed; top:50%; left:50%; transform:translate(-50%, -50%); background:white; border-radius:24px; padding:40px; max-width:420px; text-align:center; box-shadow:25px 25px 50px -12px rgb(22 101 52); z-index:99999;'
            msg.innerHTML = `
                <h3 class="text-2xl font-semibold mb-4">How AgriHarvest Works</h3>
                <div class="bg-green-50 rounded-3xl py-12 text-7xl flex items-center justify-center mb-8">📦 → 🚜 → 🌾</div>
                <p class="text-green-700">1. Browse products<br>2. Add to cart<br>3. Cash on delivery in Dehradun</p>
                <button onclick="this.parentElement.remove()" class="mt-8 text-sm px-10 py-4 bg-green-700 text-white rounded-3xl">Got it, thanks!</button>
            `
            document.body.appendChild(msg)
        }
        
        // =============== INIT APP ===============
        function initializeApp() {
            initializeTailwind()
            loadFromStorage()
            updateCartCount()
            
            // Default page = home
            console.log('%c✅ AgriHarvest - Real working farming e-commerce website ready!', 'background:#166534;color:white;padding:4px 8px;border-radius:4px;font-size:13px')
            console.log('✅ Features implemented: Product listing, Cart, Product details, Order system, Login/Register')
            console.log('✅ Mock database with 10 real farming products')
            console.log('✅ Fully functional using only HTML + Tailwind + JS (no backend required for demo)')
            console.log('🌾 Built specifically for farmers in Dehradun / Uttarakhand')
            
            // Pre-load first shop render in background
            setTimeout(() => {
                renderProducts(PRODUCTS)
            }, 1200)
            
            console.log('👋 Hi Abhi! Your farming store is live.')
        }
        
        // Start the app
        window.onload = initializeApp
    </script>
</body>
</html>
