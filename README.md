# poudelstore
website made for learning purpose
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Poudel Store | Online Grocery Store</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        * { font-family: 'Plus Jakarta Sans', sans-serif; }
        .page { display: none; }
        .page.active { display: block; animation: fadeIn 0.35s ease-out; }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(12px); }
            to   { opacity: 1; transform: translateY(0); }
        }
        .glass { background: rgba(255,255,255,0.92); backdrop-filter: blur(14px); }

        /* Admin sidebar */
        .admin-sidebar { width: 260px; min-height: calc(100vh - 80px); }

        /* Modal */
        .modal-backdrop { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.45); z-index:200; align-items:center; justify-content:center; }
        .modal-backdrop.open { display:flex; animation: fadeIn 0.2s ease-out; }

        /* Pill badge */
        .badge { display:inline-flex; align-items:center; gap:4px; padding:2px 10px; border-radius:99px; font-size:12px; font-weight:600; }

        /* Category card hover */
        .cat-card { transition: box-shadow 0.2s, transform 0.2s; }
        .cat-card:hover { box-shadow: 0 8px 32px rgba(22,163,74,0.13); transform: translateY(-2px); }

        /* Product card */
        .prod-card { transition: box-shadow 0.2s, transform 0.2s; }
        .prod-card:hover { box-shadow: 0 6px 24px rgba(22,163,74,0.11); transform: translateY(-2px); }

        /* Toast */
        #toast { position:fixed; bottom:28px; right:28px; z-index:9999; transform:translateY(80px); opacity:0; transition: all 0.3s cubic-bezier(.4,0,.2,1); pointer-events:none; }
        #toast.show { transform:translateY(0); opacity:1; }

        /* Public products grid */
        .pub-prod-card { transition: box-shadow 0.2s, transform 0.2s; }
        .pub-prod-card:hover { box-shadow: 0 8px 28px rgba(22,163,74,0.15); transform: translateY(-3px); }

        /* Image upload area */
        .img-drop-zone { border: 2px dashed #cbd5e1; border-radius: 12px; transition: border-color 0.2s, background 0.2s; cursor:pointer; }
        .img-drop-zone:hover, .img-drop-zone.drag-over { border-color: #16a34a; background: #f0fdf4; }
        .img-drop-zone input[type=file] { display:none; }

        /* Password strength */
        .strength-bar { height:4px; border-radius:99px; transition: width 0.3s, background 0.3s; }

        /* Scrollable modal body */
        .modal-scroll { max-height: 80vh; overflow-y: auto; }
        .modal-scroll::-webkit-scrollbar { width: 5px; }
        .modal-scroll::-webkit-scrollbar-track { background: transparent; }
        .modal-scroll::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 99px; }
    </style>
</head>

<body class="bg-slate-50 text-slate-900 overflow-x-hidden">

<!-- ===== HEADER ===== -->
<header class="fixed top-0 w-full z-50 glass border-b border-slate-200 shadow-sm">
    <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
            <div class="flex items-center gap-3 cursor-pointer" onclick="navigateTo('home')">
                <div class="w-10 h-10 bg-green-600 rounded-xl flex items-center justify-center shadow">
                    <span class="text-white font-extrabold text-xl">P</span>
                </div>
                <span class="text-2xl font-extrabold tracking-tight text-slate-800">Poudel Store</span>
            </div>
            <div class="hidden md:flex items-center space-x-8" id="public-nav">
                <button onclick="navigateTo('home')" class="nav-link font-semibold text-slate-600 hover:text-green-600 transition">Home</button>
                <button onclick="navigateTo('about')" class="nav-link font-semibold text-slate-600 hover:text-green-600 transition">About</button>
                <button onclick="navigateTo('products')" class="nav-link font-semibold text-slate-600 hover:text-green-600 transition">Products</button>
                <button onclick="navigateTo('contact')" class="px-5 py-2.5 bg-green-600 text-white rounded-full font-bold shadow hover:bg-green-700 transition">Contact</button>
                <button onclick="showAdminLogin()" class="px-4 py-2 border-2 border-slate-300 text-slate-600 rounded-full font-semibold hover:border-green-600 hover:text-green-600 transition text-sm">⚙ Admin</button>
            </div>
            <div class="md:hidden">
                <button id="mobile-menu-btn" class="text-2xl">☰</button>
            </div>
        </div>
    </nav>
    <div id="mobile-menu" class="hidden p-4 space-y-2 bg-white border-t">
        <button onclick="navigateTo('home')" class="block w-full text-left py-2 font-semibold">Home</button>
        <button onclick="navigateTo('about')" class="block w-full text-left py-2 font-semibold">About</button>
        <button onclick="navigateTo('products')" class="block w-full text-left py-2 font-semibold">Products</button>
        <button onclick="navigateTo('contact')" class="block w-full text-left bg-green-600 text-white p-2 rounded-xl font-bold">Contact</button>
        <button onclick="showAdminLogin()" class="block w-full text-left py-2 font-semibold text-slate-500">⚙ Admin</button>
    </div>
</header>

<!-- ===== MAIN ===== -->
<main class="pt-24">

<!-- HOME -->
<section id="home" class="page active">
    <div class="relative overflow-hidden bg-gradient-to-br from-green-50 via-white to-emerald-50 py-24 px-6 text-center">
        <div class="absolute inset-0 opacity-5 pointer-events-none" style="background-image:radial-gradient(circle at 20% 80%, #16a34a 0, transparent 60%), radial-gradient(circle at 80% 20%, #15803d 0, transparent 60%);"></div>
        <span class="inline-block px-4 py-1.5 bg-green-100 text-green-700 rounded-full text-sm font-bold mb-6 border border-green-200">🚀 Fresh & Fast Delivery</span>
        <h1 class="text-5xl md:text-6xl font-extrabold leading-tight mb-6 text-slate-900">Your Daily Essentials<br><span class="text-green-600">Delivered to Your Door</span></h1>
        <p class="mt-2 text-slate-500 text-lg max-w-xl mx-auto">Fresh groceries, fruits, vegetables, and daily essentials delivered quickly to your home in Nepal.</p>
        <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
            <button onclick="navigateTo('products')" class="px-8 py-3.5 bg-green-600 text-white rounded-2xl font-bold shadow-lg hover:bg-green-700 transition text-lg">Shop Now →</button>
            <button onclick="navigateTo('about')" class="px-8 py-3.5 bg-white text-green-700 border-2 border-green-200 rounded-2xl font-bold hover:border-green-500 transition text-lg">Learn More</button>
        </div>
        <div class="mt-16 grid grid-cols-3 gap-6 max-w-lg mx-auto text-center">
            <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                <div class="text-2xl font-extrabold text-green-600" id="stat-products">0</div>
                <div class="text-xs text-slate-500 font-medium mt-1">Products</div>
            </div>
            <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                <div class="text-2xl font-extrabold text-green-600" id="stat-categories">0</div>
                <div class="text-xs text-slate-500 font-medium mt-1">Categories</div>
            </div>
            <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-100">
                <div class="text-2xl font-extrabold text-green-600">24h</div>
                <div class="text-xs text-slate-500 font-medium mt-1">Delivery</div>
            </div>
        </div>
    </div>
</section>

<!-- ABOUT -->
<section id="about" class="page py-20 px-6 text-center">
    <div class="max-w-3xl mx-auto">
        <span class="inline-block px-4 py-1.5 bg-green-100 text-green-700 rounded-full text-sm font-bold mb-4 border border-green-200">🌿 Our Story</span>
        <h2 class="text-4xl font-extrabold mb-6">About Poudel Store</h2>
        <p class="text-slate-600 text-lg leading-relaxed">Poudel Store is your trusted online grocery store delivering fresh, affordable groceries directly to your doorstep across Nepal. We work with local farmers and suppliers to bring you the freshest produce at fair prices.</p>
        <div class="mt-12 grid md:grid-cols-3 gap-6">
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
                <div class="text-3xl mb-3">🌾</div>
                <h3 class="font-bold text-lg mb-2">Farm Fresh</h3>
                <p class="text-slate-500 text-sm">Sourced directly from local Nepali farmers</p>
            </div>
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
                <div class="text-3xl mb-3">⚡</div>
                <h3 class="font-bold text-lg mb-2">Fast Delivery</h3>
                <p class="text-slate-500 text-sm">Same-day or next-day delivery within Kathmandu</p>
            </div>
            <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
                <div class="text-3xl mb-3">💚</div>
                <h3 class="font-bold text-lg mb-2">Best Prices</h3>
                <p class="text-slate-500 text-sm">Affordable rates with no hidden charges</p>
            </div>
        </div>
    </div>
</section>

<!-- PRODUCTS (Public) -->
<section id="products" class="page py-20 px-6">
    <div class="max-w-6xl mx-auto">
        <div class="text-center mb-12">
            <span class="inline-block px-4 py-1.5 bg-green-100 text-green-700 rounded-full text-sm font-bold mb-4 border border-green-200">🛒 Fresh Picks</span>
            <h2 class="text-4xl font-extrabold">Our Products</h2>
            <p class="text-slate-500 mt-2">Browse by category — all fresh and ready to order</p>
        </div>
        <div class="flex flex-wrap gap-2 justify-center mb-10" id="pub-cat-tabs">
            <button onclick="filterPublicProducts('all')" class="pub-cat-btn px-5 py-2 rounded-full font-semibold bg-green-600 text-white text-sm transition" data-cat="all">All</button>
        </div>
        <div id="pub-products-grid" class="grid sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-6">
            <div class="col-span-full text-center text-slate-400 py-16">
                <div class="text-5xl mb-3">🛍️</div>
                <p class="font-medium">No products yet. Check back soon!</p>
            </div>
        </div>
    </div>
</section>

<!-- CONTACT -->
<section id="contact" class="page py-20 px-6 text-center">
    <div class="max-w-md mx-auto">
        <span class="inline-block px-4 py-1.5 bg-green-100 text-green-700 rounded-full text-sm font-bold mb-4 border border-green-200">📬 Get in Touch</span>
        <h2 class="text-4xl font-extrabold mb-8">Contact Us</h2>
        <form onsubmit="handleFormSubmit(event)" class="space-y-4 text-left">
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Name</label>
                <input type="text" placeholder="Your name" required class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Email</label>
                <input type="email" placeholder="your@email.com" required class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Message</label>
                <textarea placeholder="How can we help?" required rows="4" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition"></textarea>
            </div>
            <button class="w-full bg-green-600 text-white py-3.5 rounded-xl font-bold hover:bg-green-700 transition shadow">Send Message</button>
        </form>
        <div id="success" class="hidden mt-6 p-4 bg-green-50 border border-green-200 text-green-700 rounded-xl font-semibold">✅ Message sent! We'll get back to you soon.</div>
    </div>
</section>

<!-- ===== ADMIN PAGE ===== -->
<section id="admin" class="page">
    <div class="flex min-h-screen bg-slate-100">

        <!-- Sidebar -->
        <aside class="admin-sidebar bg-slate-900 text-white flex-shrink-0 flex flex-col">
            <div class="p-6 border-b border-slate-700">
                <div class="flex items-center gap-3">
                    <div class="w-8 h-8 bg-green-500 rounded-lg flex items-center justify-center font-bold text-sm">P</div>
                    <div>
                        <div class="font-bold text-sm">Poudel Store</div>
                        <div class="text-xs text-slate-400">Admin Panel</div>
                    </div>
                </div>
            </div>
            <nav class="p-4 flex-1 space-y-1">
                <button onclick="adminTab('dashboard')" class="admin-nav-btn w-full text-left px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-3 bg-green-600 text-white" id="tab-dashboard">
                    <span>📊</span> Dashboard
                </button>
                <button onclick="adminTab('categories')" class="admin-nav-btn w-full text-left px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-3 text-slate-300 hover:bg-slate-800 transition" id="tab-categories">
                    <span>🗂️</span> Categories
                </button>
                <button onclick="adminTab('admin-products')" class="admin-nav-btn w-full text-left px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-3 text-slate-300 hover:bg-slate-800 transition" id="tab-admin-products">
                    <span>📦</span> Products
                </button>
                <button onclick="adminTab('settings')" class="admin-nav-btn w-full text-left px-4 py-2.5 rounded-xl font-semibold text-sm flex items-center gap-3 text-slate-300 hover:bg-slate-800 transition" id="tab-settings">
                    <span>🔑</span> Security
                </button>
            </nav>
            <div class="p-4 border-t border-slate-700">
                <button onclick="adminLogout()" class="w-full px-4 py-2.5 bg-slate-800 text-slate-300 rounded-xl text-sm font-semibold hover:bg-red-900 hover:text-red-200 transition flex items-center gap-2">
                    <span>🚪</span> Logout
                </button>
            </div>
        </aside>

        <!-- Admin content -->
        <div class="flex-1 p-8 overflow-auto">

            <!-- Dashboard -->
            <div id="admin-dashboard" class="admin-section">
                <h1 class="text-2xl font-extrabold mb-2">Dashboard</h1>
                <p class="text-slate-500 mb-8">Overview of your store</p>
                <div class="grid grid-cols-2 md:grid-cols-4 gap-5 mb-8">
                    <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100">
                        <div class="text-3xl font-extrabold text-green-600" id="dash-categories">0</div>
                        <div class="text-sm text-slate-500 font-medium mt-1">Categories</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100">
                        <div class="text-3xl font-extrabold text-blue-500" id="dash-products">0</div>
                        <div class="text-sm text-slate-500 font-medium mt-1">Products</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100">
                        <div class="text-3xl font-extrabold text-amber-500" id="dash-active">0</div>
                        <div class="text-sm text-slate-500 font-medium mt-1">Active Items</div>
                    </div>
                    <div class="bg-white rounded-2xl p-5 shadow-sm border border-slate-100">
                        <div class="text-3xl font-extrabold text-purple-500">∞</div>
                        <div class="text-sm text-slate-500 font-medium mt-1">Orders Ready</div>
                    </div>
                </div>
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-100 mb-6">
                    <h3 class="font-bold mb-4">Quick Actions</h3>
                    <div class="flex flex-wrap gap-3">
                        <button onclick="adminTab('categories'); openCategoryModal()" class="px-4 py-2 bg-green-100 text-green-700 rounded-xl font-semibold text-sm hover:bg-green-200 transition">+ Add Category</button>
                        <button onclick="adminTab('admin-products'); openProductModal()" class="px-4 py-2 bg-blue-100 text-blue-700 rounded-xl font-semibold text-sm hover:bg-blue-200 transition">+ Add Product</button>
                        <button onclick="adminTab('settings')" class="px-4 py-2 bg-amber-100 text-amber-700 rounded-xl font-semibold text-sm hover:bg-amber-200 transition">🔑 Change Password</button>
                    </div>
                </div>
                <!-- First-time password notice -->
                <div id="first-login-notice" class="hidden bg-amber-50 border border-amber-200 rounded-2xl p-5">
                    <div class="flex items-start gap-3">
                        <span class="text-2xl">⚠️</span>
                        <div>
                            <p class="font-bold text-amber-800">Default password in use!</p>
                            <p class="text-amber-700 text-sm mt-1">You are using the default password <code class="bg-amber-100 px-1 rounded">admin123</code>. Please change it in the <button onclick="adminTab('settings')" class="underline font-bold">Security</button> section for better privacy.</p>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Categories -->
            <div id="admin-categories" class="admin-section hidden">
                <div class="flex items-center justify-between mb-6">
                    <div>
                        <h1 class="text-2xl font-extrabold mb-1">Categories</h1>
                        <p class="text-slate-500 text-sm">Organize your products into categories</p>
                    </div>
                    <button onclick="openCategoryModal()" class="px-5 py-2.5 bg-green-600 text-white rounded-xl font-bold shadow hover:bg-green-700 transition">+ Add Category</button>
                </div>
                <div id="categories-grid" class="grid sm:grid-cols-2 md:grid-cols-3 gap-5">
                    <div class="col-span-full text-center text-slate-400 py-12 bg-white rounded-2xl border border-dashed border-slate-200">
                        <div class="text-4xl mb-2">🗂️</div>
                        <p class="font-medium">No categories yet. Add your first one!</p>
                    </div>
                </div>
            </div>

            <!-- Admin Products -->
            <div id="admin-admin-products" class="admin-section hidden">
                <div class="flex items-center justify-between mb-6">
                    <div>
                        <h1 class="text-2xl font-extrabold mb-1">Products</h1>
                        <p class="text-slate-500 text-sm">Manage your product listings</p>
                    </div>
                    <button onclick="openProductModal()" class="px-5 py-2.5 bg-green-600 text-white rounded-xl font-bold shadow hover:bg-green-700 transition">+ Add Product</button>
                </div>
                <div class="flex flex-wrap gap-2 mb-6" id="admin-cat-filter">
                    <button onclick="filterAdminProducts('all')" class="admin-filter-btn px-4 py-1.5 rounded-full font-semibold text-xs bg-slate-900 text-white" data-cat="all">All</button>
                </div>
                <div id="admin-products-list" class="space-y-3">
                    <div class="text-center text-slate-400 py-12 bg-white rounded-2xl border border-dashed border-slate-200">
                        <div class="text-4xl mb-2">📦</div>
                        <p class="font-medium">No products yet. Add your first one!</p>
                    </div>
                </div>
            </div>

            <!-- Security / Password Settings -->
            <div id="admin-settings" class="admin-section hidden">
                <h1 class="text-2xl font-extrabold mb-2">Security Settings</h1>
                <p class="text-slate-500 mb-8">Update your admin username and password</p>

                <div class="bg-white rounded-2xl p-8 shadow-sm border border-slate-100 max-w-lg">
                    <div class="flex items-center gap-3 mb-6 pb-5 border-b border-slate-100">
                        <div class="w-10 h-10 bg-amber-100 rounded-xl flex items-center justify-center text-xl">🔐</div>
                        <div>
                            <div class="font-bold text-slate-900">Change Credentials</div>
                            <div class="text-xs text-slate-400">Enter current password to make changes</div>
                        </div>
                    </div>

                    <div class="space-y-5">
                        <!-- Current password -->
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-1">Current Password <span class="text-red-500">*</span></label>
                            <div class="relative">
                                <input type="password" id="sec-current-pass" placeholder="Enter current password"
                                    class="w-full p-3 pr-10 border-2 border-slate-200 rounded-xl focus:border-amber-400 focus:outline-none transition">
                                <button type="button" onclick="togglePwdVis('sec-current-pass', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-lg">👁</button>
                            </div>
                        </div>

                        <hr class="border-slate-100">

                        <!-- New username -->
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-1">New Username</label>
                            <input type="text" id="sec-new-user" placeholder="Leave blank to keep current"
                                class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                        </div>

                        <!-- New password -->
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-1">New Password</label>
                            <div class="relative">
                                <input type="password" id="sec-new-pass" placeholder="Leave blank to keep current" oninput="checkPasswordStrength(this.value)"
                                    class="w-full p-3 pr-10 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                                <button type="button" onclick="togglePwdVis('sec-new-pass', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-lg">👁</button>
                            </div>
                            <!-- Strength meter -->
                            <div class="mt-2 space-y-1" id="strength-area" style="display:none">
                                <div class="flex gap-1">
                                    <div class="flex-1 h-1.5 rounded-full bg-slate-100 overflow-hidden"><div id="bar1" class="h-full w-0 rounded-full transition-all duration-300"></div></div>
                                    <div class="flex-1 h-1.5 rounded-full bg-slate-100 overflow-hidden"><div id="bar2" class="h-full w-0 rounded-full transition-all duration-300"></div></div>
                                    <div class="flex-1 h-1.5 rounded-full bg-slate-100 overflow-hidden"><div id="bar3" class="h-full w-0 rounded-full transition-all duration-300"></div></div>
                                    <div class="flex-1 h-1.5 rounded-full bg-slate-100 overflow-hidden"><div id="bar4" class="h-full w-0 rounded-full transition-all duration-300"></div></div>
                                </div>
                                <p id="strength-label" class="text-xs font-semibold text-slate-400"></p>
                            </div>
                        </div>

                        <!-- Confirm new password -->
                        <div>
                            <label class="block text-sm font-semibold text-slate-700 mb-1">Confirm New Password</label>
                            <div class="relative">
                                <input type="password" id="sec-confirm-pass" placeholder="Re-enter new password"
                                    class="w-full p-3 pr-10 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                                <button type="button" onclick="togglePwdVis('sec-confirm-pass', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-lg">👁</button>
                            </div>
                        </div>

                        <div id="sec-error" class="hidden text-red-500 text-sm font-medium p-3 bg-red-50 rounded-xl"></div>
                        <div id="sec-success" class="hidden text-green-700 text-sm font-medium p-3 bg-green-50 rounded-xl border border-green-200">✅ Credentials updated successfully!</div>

                        <button onclick="saveSecuritySettings()" class="w-full py-3 bg-green-600 text-white rounded-xl font-bold hover:bg-green-700 transition shadow">
                            Save Changes
                        </button>
                    </div>

                    <!-- Current credentials info -->
                    <div class="mt-6 pt-5 border-t border-slate-100">
                        <p class="text-xs text-slate-400 font-medium">Current username: <span id="current-username-display" class="text-slate-600 font-bold"></span></p>
                        <p class="text-xs text-slate-400 mt-1">Password is stored securely in your browser's localStorage.</p>
                    </div>
                </div>
            </div>

        </div>
    </div>
</section>

</main>

<footer class="bg-slate-900 text-white text-center py-8 mt-20" id="main-footer">
    <p class="font-medium text-slate-400">© 2026 Poudel Store. All rights reserved.</p>
    <p class="text-slate-500 text-sm mt-1">Delivering freshness across Nepal 🇳🇵</p>
</footer>

<!-- ===== MODALS ===== -->

<!-- Admin Login Modal -->
<div id="login-modal" class="modal-backdrop" onclick="closeLoginOnBg(event)">
    <div class="bg-white rounded-2xl shadow-2xl p-8 w-full max-w-sm mx-4" onclick="event.stopPropagation()">
        <div class="text-center mb-6">
            <div class="w-14 h-14 bg-green-100 rounded-2xl flex items-center justify-center mx-auto mb-3">
                <span class="text-2xl">🔐</span>
            </div>
            <h2 class="text-2xl font-extrabold">Admin Login</h2>
            <p class="text-slate-500 text-sm mt-1">Enter your credentials to continue</p>
        </div>
        <div class="space-y-4">
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Username</label>
                <input type="text" id="login-user" placeholder="admin" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Password</label>
                <div class="relative">
                    <input type="password" id="login-pass" placeholder="••••••••" class="w-full p-3 pr-10 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition" onkeydown="if(event.key==='Enter')doLogin()">
                    <button type="button" onclick="togglePwdVis('login-pass', this)" class="absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600 text-lg">👁</button>
                </div>
            </div>
            <div id="login-err" class="hidden text-red-500 text-sm font-medium">❌ Wrong credentials. Please try again.</div>
            <button onclick="doLogin()" class="w-full py-3 bg-green-600 text-white rounded-xl font-bold hover:bg-green-700 transition">Login →</button>
            <p class="text-center text-xs text-slate-400">Default: admin / admin123</p>
        </div>
    </div>
</div>

<!-- Category Modal -->
<div id="category-modal" class="modal-backdrop" onclick="closeCatOnBg(event)">
    <div class="bg-white rounded-2xl shadow-2xl p-8 w-full max-w-md mx-4" onclick="event.stopPropagation()">
        <h2 class="text-xl font-extrabold mb-6" id="cat-modal-title">Add Category</h2>
        <input type="hidden" id="cat-edit-id">
        <div class="space-y-4">
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Category Name <span class="text-red-500">*</span></label>
                <input type="text" id="cat-name" placeholder="e.g. Vegetables" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Emoji Icon</label>
                <input type="text" id="cat-emoji" placeholder="e.g. 🥦" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div>
                <label class="block text-sm font-semibold text-slate-700 mb-1">Description</label>
                <input type="text" id="cat-desc" placeholder="Short description" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
            </div>
            <div class="flex gap-3 pt-2">
                <button onclick="closeCategoryModal()" class="flex-1 py-3 border-2 border-slate-200 text-slate-600 rounded-xl font-bold hover:border-slate-400 transition">Cancel</button>
                <button onclick="saveCategory()" class="flex-1 py-3 bg-green-600 text-white rounded-xl font-bold hover:bg-green-700 transition">Save Category</button>
            </div>
        </div>
    </div>
</div>

<!-- Product Modal (with Image Upload) -->
<div id="product-modal" class="modal-backdrop" onclick="closeProdOnBg(event)">
    <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md mx-4 flex flex-col" style="max-height:90vh" onclick="event.stopPropagation()">
        <div class="p-6 pb-0">
            <h2 class="text-xl font-extrabold" id="prod-modal-title">Add Product</h2>
        </div>
        <div class="modal-scroll p-6 pt-4 flex-1">
            <input type="hidden" id="prod-edit-id">
            <div class="space-y-4">

                <!-- Product Image Upload -->
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-2">Product Image</label>
                    <div class="img-drop-zone p-4 text-center" id="img-drop-zone" onclick="document.getElementById('prod-img-input').click()"
                         ondragover="handleDragOver(event)" ondragleave="handleDragLeave(event)" ondrop="handleDrop(event)">
                        <input type="file" id="prod-img-input" accept="image/*" onchange="handleImageSelect(event)">
                        <!-- Preview -->
                        <div id="img-preview-wrap" class="hidden mb-3">
                            <img id="img-preview" src="" alt="Product" class="w-full h-40 object-contain rounded-lg">
                        </div>
                        <!-- Placeholder -->
                        <div id="img-placeholder">
                            <div class="text-3xl mb-1">📷</div>
                            <p class="text-sm text-slate-500 font-medium">Click or drag & drop an image</p>
                            <p class="text-xs text-slate-400 mt-0.5">PNG, JPG, WEBP up to 5MB</p>
                        </div>
                        <!-- Replace button -->
                        <div id="img-replace-btn" class="hidden mt-2">
                            <span class="text-xs text-green-600 font-semibold underline cursor-pointer">📷 Click to replace image</span>
                        </div>
                    </div>
                    <button id="img-remove-btn" onclick="removeProductImage()" class="hidden mt-2 text-xs text-red-500 font-semibold hover:text-red-700 transition">✕ Remove image</button>
                </div>

                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1">Product Name <span class="text-red-500">*</span></label>
                    <input type="text" id="prod-name" placeholder="e.g. Fresh Tomatoes" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                </div>
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1">Category <span class="text-red-500">*</span></label>
                    <select id="prod-cat" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition bg-white">
                        <option value="">— Select Category —</option>
                    </select>
                    <p id="no-cat-warning" class="hidden text-amber-500 text-xs mt-1 font-medium">⚠️ Please add a category first!</p>
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-1">Price (Rs.)</label>
                        <input type="number" id="prod-price" placeholder="0" min="0" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                    </div>
                    <div>
                        <label class="block text-sm font-semibold text-slate-700 mb-1">Unit</label>
                        <input type="text" id="prod-unit" placeholder="e.g. kg, piece" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                    </div>
                </div>
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1">Description</label>
                    <input type="text" id="prod-desc" placeholder="Short product description" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                </div>
                <div>
                    <label class="block text-sm font-semibold text-slate-700 mb-1">Emoji / Icon <span class="text-xs text-slate-400 font-normal">(used if no image)</span></label>
                    <input type="text" id="prod-emoji" placeholder="e.g. 🍅" class="w-full p-3 border-2 border-slate-200 rounded-xl focus:border-green-500 focus:outline-none transition">
                </div>
                <div class="flex items-center gap-3">
                    <input type="checkbox" id="prod-available" checked class="w-4 h-4 accent-green-600">
                    <label for="prod-available" class="text-sm font-semibold text-slate-700">Available / In Stock</label>
                </div>
                <div class="flex gap-3 pt-2">
                    <button onclick="closeProductModal()" class="flex-1 py-3 border-2 border-slate-200 text-slate-600 rounded-xl font-bold hover:border-slate-400 transition">Cancel</button>
                    <button onclick="saveProduct()" class="flex-1 py-3 bg-green-600 text-white rounded-xl font-bold hover:bg-green-700 transition">Save Product</button>
                </div>
            </div>
        </div>
    </div>
</div>

<!-- Confirm Delete Modal -->
<div id="confirm-modal" class="modal-backdrop">
    <div class="bg-white rounded-2xl shadow-2xl p-8 w-full max-w-sm mx-4 text-center">
        <div class="text-4xl mb-3">🗑️</div>
        <h2 class="text-xl font-extrabold mb-2">Delete?</h2>
        <p class="text-slate-500 text-sm mb-6" id="confirm-msg">Are you sure you want to delete this item?</p>
        <div class="flex gap-3">
            <button onclick="closeConfirmModal()" class="flex-1 py-3 border-2 border-slate-200 text-slate-600 rounded-xl font-bold hover:border-slate-400 transition">Cancel</button>
            <button id="confirm-action-btn" class="flex-1 py-3 bg-red-600 text-white rounded-xl font-bold hover:bg-red-700 transition">Delete</button>
        </div>
    </div>
</div>

<!-- Toast -->
<div id="toast" class="bg-slate-900 text-white px-5 py-3 rounded-xl shadow-xl font-semibold text-sm flex items-center gap-2">
    <span id="toast-icon">✅</span>
    <span id="toast-msg">Done!</span>
</div>

<script>
// ===== STATE =====
let store = {
    categories: [],   // { id, name, emoji, desc }
    products: []      // { id, name, catId, price, unit, desc, emoji, available, image }
};

// Admin credentials stored separately in localStorage for security
function getAdminCreds() {
    const raw = localStorage.getItem('poudel-admin-creds');
    if (raw) return JSON.parse(raw);
    return { username: 'admin', password: 'admin123', isDefault: true };
}
function saveAdminCreds(creds) {
    localStorage.setItem('poudel-admin-creds', JSON.stringify(creds));
}

// Persist store to localStorage
function saveStore() { localStorage.setItem('poudel-store', JSON.stringify(store)); }
function loadStore() {
    const raw = localStorage.getItem('poudel-store');
    if (raw) store = JSON.parse(raw);
}

// ===== NAVIGATION =====
function navigateTo(pageId) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById(pageId).classList.add('active');
    const footer = document.getElementById('main-footer');
    footer.style.display = pageId === 'admin' ? 'none' : '';
    window.scrollTo(0,0);
    if (pageId === 'products') renderPublicProducts();
    if (pageId === 'home') updateHomeStats();
}

document.getElementById('mobile-menu-btn').onclick = () => {
    document.getElementById('mobile-menu').classList.toggle('hidden');
};

// ===== ADMIN LOGIN =====
let loggedIn = false;

function showAdminLogin() {
    if (loggedIn) { navigateTo('admin'); adminTab('dashboard'); return; }
    document.getElementById('login-modal').classList.add('open');
    document.getElementById('login-user').value = '';
    document.getElementById('login-pass').value = '';
    document.getElementById('login-err').classList.add('hidden');
}
function doLogin() {
    const u = document.getElementById('login-user').value.trim();
    const p = document.getElementById('login-pass').value.trim();
    const creds = getAdminCreds();
    if (u === creds.username && p === creds.password) {
        loggedIn = true;
        document.getElementById('login-modal').classList.remove('open');
        navigateTo('admin');
        adminTab('dashboard');
        showToast('✅', 'Welcome back, Admin!');
        // Show first-login notice if still using default password
        const notice = document.getElementById('first-login-notice');
        if (creds.isDefault) { notice.classList.remove('hidden'); }
        else { notice.classList.add('hidden'); }
    } else {
        document.getElementById('login-err').classList.remove('hidden');
    }
}
function closeLoginOnBg(e) { if(e.target === document.getElementById('login-modal')) document.getElementById('login-modal').classList.remove('open'); }

function adminLogout() {
    loggedIn = false;
    navigateTo('home');
    showToast('👋', 'Logged out successfully');
}

// ===== PASSWORD VISIBILITY TOGGLE =====
function togglePwdVis(inputId, btn) {
    const inp = document.getElementById(inputId);
    if (inp.type === 'password') { inp.type = 'text'; btn.textContent = '🙈'; }
    else { inp.type = 'password'; btn.textContent = '👁'; }
}

// ===== PASSWORD STRENGTH =====
function checkPasswordStrength(pwd) {
    const area = document.getElementById('strength-area');
    const label = document.getElementById('strength-label');
    if (!pwd) { area.style.display = 'none'; return; }
    area.style.display = 'block';

    let score = 0;
    if (pwd.length >= 8) score++;
    if (/[A-Z]/.test(pwd)) score++;
    if (/[0-9]/.test(pwd)) score++;
    if (/[^A-Za-z0-9]/.test(pwd)) score++;

    const colors = ['#ef4444','#f59e0b','#3b82f6','#16a34a'];
    const labels = ['Weak','Fair','Good','Strong'];
    const bars = ['bar1','bar2','bar3','bar4'];

    bars.forEach((id, i) => {
        const bar = document.getElementById(id);
        if (i < score) { bar.style.width = '100%'; bar.style.background = colors[score-1]; }
        else { bar.style.width = '0'; }
    });
    label.textContent = `Password strength: ${labels[score-1] || 'Weak'}`;
    label.style.color = colors[score-1] || colors[0];
}

// ===== SECURITY SETTINGS =====
function adminTab(tab) {
    document.querySelectorAll('.admin-section').forEach(s => s.classList.add('hidden'));
    document.getElementById('admin-' + tab).classList.remove('hidden');
    document.querySelectorAll('.admin-nav-btn').forEach(b => {
        b.classList.remove('bg-green-600','text-white');
        b.classList.add('text-slate-300','hover:bg-slate-800');
    });
    const active = document.getElementById('tab-' + tab);
    if (active) {
        active.classList.add('bg-green-600','text-white');
        active.classList.remove('text-slate-300','hover:bg-slate-800');
    }
    if (tab === 'dashboard') updateDashboard();
    if (tab === 'categories') renderAdminCategories();
    if (tab === 'admin-products') { renderAdminCategoryFilter(); renderAdminProducts('all'); }
    if (tab === 'settings') {
        // Populate security fields
        document.getElementById('sec-current-pass').value = '';
        document.getElementById('sec-new-user').value = '';
        document.getElementById('sec-new-pass').value = '';
        document.getElementById('sec-confirm-pass').value = '';
        document.getElementById('sec-error').classList.add('hidden');
        document.getElementById('sec-success').classList.add('hidden');
        document.getElementById('strength-area').style.display = 'none';
        const creds = getAdminCreds();
        document.getElementById('current-username-display').textContent = creds.username;
    }
}

function saveSecuritySettings() {
    const currentPass = document.getElementById('sec-current-pass').value;
    const newUser = document.getElementById('sec-new-user').value.trim();
    const newPass = document.getElementById('sec-new-pass').value;
    const confirmPass = document.getElementById('sec-confirm-pass').value;
    const errEl = document.getElementById('sec-error');
    const successEl = document.getElementById('sec-success');

    errEl.classList.add('hidden');
    successEl.classList.add('hidden');

    const creds = getAdminCreds();

    // Validate current password
    if (!currentPass) { errEl.textContent = '❌ Please enter your current password.'; errEl.classList.remove('hidden'); return; }
    if (currentPass !== creds.password) { errEl.textContent = '❌ Current password is incorrect.'; errEl.classList.remove('hidden'); return; }

    // At least one change must be made
    if (!newUser && !newPass) { errEl.textContent = '⚠️ Please enter a new username or password.'; errEl.classList.remove('hidden'); return; }

    // Validate new password if provided
    if (newPass) {
        if (newPass.length < 6) { errEl.textContent = '❌ New password must be at least 6 characters.'; errEl.classList.remove('hidden'); return; }
        if (newPass !== confirmPass) { errEl.textContent = '❌ New passwords do not match.'; errEl.classList.remove('hidden'); return; }
    }

    // Save
    const updatedCreds = {
        username: newUser || creds.username,
        password: newPass || creds.password,
        isDefault: false
    };
    saveAdminCreds(updatedCreds);
    document.getElementById('current-username-display').textContent = updatedCreds.username;
    document.getElementById('first-login-notice').classList.add('hidden');
    successEl.classList.remove('hidden');
    document.getElementById('sec-current-pass').value = '';
    document.getElementById('sec-new-user').value = '';
    document.getElementById('sec-new-pass').value = '';
    document.getElementById('sec-confirm-pass').value = '';
    document.getElementById('strength-area').style.display = 'none';
    showToast('🔐', 'Credentials updated!');
}

// ===== DASHBOARD =====
function updateDashboard() {
    document.getElementById('dash-categories').textContent = store.categories.length;
    document.getElementById('dash-products').textContent = store.products.length;
    document.getElementById('dash-active').textContent = store.products.filter(p=>p.available).length;
}
function updateHomeStats() {
    document.getElementById('stat-products').textContent = store.products.length;
    document.getElementById('stat-categories').textContent = store.categories.length;
}

// ===== CATEGORIES =====
let editingCatId = null;

function openCategoryModal(id = null) {
    editingCatId = id;
    document.getElementById('cat-modal-title').textContent = id ? 'Edit Category' : 'Add Category';
    if (id) {
        const cat = store.categories.find(c=>c.id===id);
        document.getElementById('cat-name').value = cat.name;
        document.getElementById('cat-emoji').value = cat.emoji || '';
        document.getElementById('cat-desc').value = cat.desc || '';
    } else {
        document.getElementById('cat-name').value = '';
        document.getElementById('cat-emoji').value = '';
        document.getElementById('cat-desc').value = '';
    }
    document.getElementById('category-modal').classList.add('open');
    setTimeout(()=>document.getElementById('cat-name').focus(), 100);
}
function closeCategoryModal() { document.getElementById('category-modal').classList.remove('open'); }
function closeCatOnBg(e) { if(e.target===document.getElementById('category-modal')) closeCategoryModal(); }

function saveCategory() {
    const name = document.getElementById('cat-name').value.trim();
    if (!name) { showToast('⚠️','Category name is required!'); return; }
    const emoji = document.getElementById('cat-emoji').value.trim() || '📦';
    const desc = document.getElementById('cat-desc').value.trim();
    if (editingCatId) {
        const cat = store.categories.find(c=>c.id===editingCatId);
        cat.name = name; cat.emoji = emoji; cat.desc = desc;
        showToast('✅','Category updated!');
    } else {
        store.categories.push({ id: Date.now().toString(), name, emoji, desc });
        showToast('✅','Category added!');
    }
    saveStore(); closeCategoryModal(); renderAdminCategories();
}

function renderAdminCategories() {
    const grid = document.getElementById('categories-grid');
    if (!store.categories.length) {
        grid.innerHTML = `<div class="col-span-full text-center text-slate-400 py-12 bg-white rounded-2xl border border-dashed border-slate-200"><div class="text-4xl mb-2">🗂️</div><p class="font-medium">No categories yet. Add your first one!</p></div>`;
        return;
    }
    grid.innerHTML = store.categories.map(cat => {
        const pCount = store.products.filter(p=>p.catId===cat.id).length;
        return `
        <div class="cat-card bg-white rounded-2xl p-5 shadow-sm border border-slate-100 flex flex-col gap-3">
            <div class="flex items-start justify-between">
                <div class="flex items-center gap-3">
                    <div class="w-12 h-12 bg-green-50 rounded-xl flex items-center justify-center text-2xl">${cat.emoji}</div>
                    <div>
                        <div class="font-bold text-slate-900">${cat.name}</div>
                        <div class="text-xs text-slate-400">${cat.desc || 'No description'}</div>
                    </div>
                </div>
            </div>
            <div class="flex items-center justify-between">
                <span class="badge bg-green-100 text-green-700">${pCount} product${pCount!==1?'s':''}</span>
                <div class="flex gap-2">
                    <button onclick="openCategoryModal('${cat.id}')" class="px-3 py-1.5 bg-slate-100 text-slate-700 rounded-lg text-xs font-bold hover:bg-slate-200 transition">✏️ Edit</button>
                    <button onclick="confirmDeleteCategory('${cat.id}')" class="px-3 py-1.5 bg-red-50 text-red-600 rounded-lg text-xs font-bold hover:bg-red-100 transition">🗑️ Delete</button>
                </div>
            </div>
        </div>`;
    }).join('');
}

function confirmDeleteCategory(id) {
    const cat = store.categories.find(c=>c.id===id);
    const pCount = store.products.filter(p=>p.catId===id).length;
    document.getElementById('confirm-msg').textContent = `Delete "${cat.name}"? This will also remove ${pCount} product${pCount!==1?'s':''}.`;
    document.getElementById('confirm-action-btn').onclick = () => { deleteCategory(id); closeConfirmModal(); };
    document.getElementById('confirm-modal').classList.add('open');
}
function deleteCategory(id) {
    store.categories = store.categories.filter(c=>c.id!==id);
    store.products = store.products.filter(p=>p.catId!==id);
    saveStore(); renderAdminCategories(); updateDashboard();
    showToast('🗑️','Category deleted');
}

// ===== IMAGE UPLOAD =====
let currentImageBase64 = null;

function handleImageSelect(event) {
    const file = event.target.files[0];
    if (file) processImageFile(file);
}
function handleDragOver(event) {
    event.preventDefault();
    document.getElementById('img-drop-zone').classList.add('drag-over');
}
function handleDragLeave(event) {
    document.getElementById('img-drop-zone').classList.remove('drag-over');
}
function handleDrop(event) {
    event.preventDefault();
    document.getElementById('img-drop-zone').classList.remove('drag-over');
    const file = event.dataTransfer.files[0];
    if (file && file.type.startsWith('image/')) processImageFile(file);
    else showToast('⚠️', 'Please drop an image file!');
}
function processImageFile(file) {
    if (file.size > 5 * 1024 * 1024) { showToast('⚠️','Image must be under 5MB'); return; }
    const reader = new FileReader();
    reader.onload = (e) => {
        currentImageBase64 = e.target.result;
        showImagePreview(currentImageBase64);
    };
    reader.readAsDataURL(file);
}
function showImagePreview(src) {
    document.getElementById('img-preview').src = src;
    document.getElementById('img-preview-wrap').classList.remove('hidden');
    document.getElementById('img-placeholder').classList.add('hidden');
    document.getElementById('img-replace-btn').classList.remove('hidden');
    document.getElementById('img-remove-btn').classList.remove('hidden');
}
function clearImagePreview() {
    currentImageBase64 = null;
    document.getElementById('img-preview').src = '';
    document.getElementById('img-preview-wrap').classList.add('hidden');
    document.getElementById('img-placeholder').classList.remove('hidden');
    document.getElementById('img-replace-btn').classList.add('hidden');
    document.getElementById('img-remove-btn').classList.add('hidden');
    document.getElementById('prod-img-input').value = '';
}
function removeProductImage() {
    clearImagePreview();
    showToast('🗑️','Image removed');
}

// ===== PRODUCTS =====
let editingProdId = null;

function openProductModal(id = null) {
    editingProdId = id;
    document.getElementById('prod-modal-title').textContent = id ? 'Edit Product' : 'Add Product';
    const sel = document.getElementById('prod-cat');
    sel.innerHTML = '<option value="">— Select Category —</option>' + store.categories.map(c=>`<option value="${c.id}">${c.emoji} ${c.name}</option>`).join('');
    const noCatWarn = document.getElementById('no-cat-warning');
    if (!store.categories.length) { noCatWarn.classList.remove('hidden'); } else { noCatWarn.classList.add('hidden'); }

    // Reset image
    clearImagePreview();

    if (id) {
        const prod = store.products.find(p=>p.id===id);
        document.getElementById('prod-name').value = prod.name;
        document.getElementById('prod-cat').value = prod.catId;
        document.getElementById('prod-price').value = prod.price || '';
        document.getElementById('prod-unit').value = prod.unit || '';
        document.getElementById('prod-desc').value = prod.desc || '';
        document.getElementById('prod-emoji').value = prod.emoji || '';
        document.getElementById('prod-available').checked = prod.available !== false;
        if (prod.image) {
            currentImageBase64 = prod.image;
            showImagePreview(prod.image);
        }
    } else {
        document.getElementById('prod-name').value = '';
        document.getElementById('prod-cat').value = '';
        document.getElementById('prod-price').value = '';
        document.getElementById('prod-unit').value = '';
        document.getElementById('prod-desc').value = '';
        document.getElementById('prod-emoji').value = '';
        document.getElementById('prod-available').checked = true;
    }
    document.getElementById('product-modal').classList.add('open');
    setTimeout(()=>document.getElementById('prod-name').focus(), 100);
}
function closeProductModal() { document.getElementById('product-modal').classList.remove('open'); }
function closeProdOnBg(e) { if(e.target===document.getElementById('product-modal')) closeProductModal(); }

function saveProduct() {
    const name = document.getElementById('prod-name').value.trim();
    const catId = document.getElementById('prod-cat').value;
    if (!name) { showToast('⚠️','Product name is required!'); return; }
    if (!catId) { showToast('⚠️','Please select a category!'); return; }
    const price = parseFloat(document.getElementById('prod-price').value) || 0;
    const unit = document.getElementById('prod-unit').value.trim();
    const desc = document.getElementById('prod-desc').value.trim();
    const emoji = document.getElementById('prod-emoji').value.trim() || '🛒';
    const available = document.getElementById('prod-available').checked;
    const image = currentImageBase64 || null;

    if (editingProdId) {
        const prod = store.products.find(p=>p.id===editingProdId);
        Object.assign(prod, {name, catId, price, unit, desc, emoji, available, image});
        showToast('✅','Product updated!');
    } else {
        store.products.push({ id: Date.now().toString(), name, catId, price, unit, desc, emoji, available, image });
        showToast('✅','Product added!');
    }
    saveStore(); closeProductModal();
    renderAdminProducts(currentAdminFilter);
    renderAdminCategoryFilter();
    updateDashboard();
}

let currentAdminFilter = 'all';
function renderAdminCategoryFilter() {
    const el = document.getElementById('admin-cat-filter');
    el.innerHTML = `<button onclick="filterAdminProducts('all')" class="admin-filter-btn px-4 py-1.5 rounded-full font-semibold text-xs ${currentAdminFilter==='all'?'bg-slate-900 text-white':'bg-white text-slate-600 border border-slate-200 hover:border-slate-400'}" data-cat="all">All (${store.products.length})</button>` +
        store.categories.map(cat=>{
            const cnt = store.products.filter(p=>p.catId===cat.id).length;
            return `<button onclick="filterAdminProducts('${cat.id}')" class="admin-filter-btn px-4 py-1.5 rounded-full font-semibold text-xs ${currentAdminFilter===cat.id?'bg-slate-900 text-white':'bg-white text-slate-600 border border-slate-200 hover:border-slate-400'}" data-cat="${cat.id}">${cat.emoji} ${cat.name} (${cnt})</button>`;
        }).join('');
}
function filterAdminProducts(catId) {
    currentAdminFilter = catId;
    renderAdminCategoryFilter();
    renderAdminProducts(catId);
}
function renderAdminProducts(catId) {
    const list = document.getElementById('admin-products-list');
    let prods = catId === 'all' ? store.products : store.products.filter(p=>p.catId===catId);
    if (!prods.length) {
        list.innerHTML = `<div class="text-center text-slate-400 py-12 bg-white rounded-2xl border border-dashed border-slate-200"><div class="text-4xl mb-2">📦</div><p class="font-medium">No products here. Add your first one!</p></div>`;
        return;
    }
    list.innerHTML = prods.map(prod => {
        const cat = store.categories.find(c=>c.id===prod.catId);
        const thumb = prod.image
            ? `<img src="${prod.image}" alt="${prod.name}" class="w-12 h-12 object-cover rounded-xl flex-shrink-0">`
            : `<div class="w-12 h-12 bg-slate-50 rounded-xl flex items-center justify-center text-2xl flex-shrink-0">${prod.emoji}</div>`;
        return `
        <div class="prod-card bg-white rounded-2xl p-4 shadow-sm border border-slate-100 flex items-center gap-4">
            ${thumb}
            <div class="flex-1 min-w-0">
                <div class="font-bold text-slate-900 truncate">${prod.name}</div>
                <div class="flex items-center gap-2 mt-1 flex-wrap">
                    ${cat ? `<span class="badge bg-green-100 text-green-700">${cat.emoji} ${cat.name}</span>` : '<span class="badge bg-red-100 text-red-600">No category</span>'}
                    ${prod.price ? `<span class="badge bg-blue-100 text-blue-700">Rs. ${prod.price}${prod.unit?' / '+prod.unit:''}</span>` : ''}
                    <span class="badge ${prod.available?'bg-emerald-100 text-emerald-700':'bg-slate-100 text-slate-500'}">${prod.available?'✅ In Stock':'❌ Out of Stock'}</span>
                    ${prod.image ? '<span class="badge bg-purple-100 text-purple-700">📷 Has Image</span>' : ''}
                </div>
                ${prod.desc ? `<div class="text-xs text-slate-400 mt-1 truncate">${prod.desc}</div>` : ''}
            </div>
            <div class="flex gap-2 flex-shrink-0">
                <button onclick="openProductModal('${prod.id}')" class="px-3 py-1.5 bg-slate-100 text-slate-700 rounded-lg text-xs font-bold hover:bg-slate-200 transition">✏️</button>
                <button onclick="confirmDeleteProduct('${prod.id}')" class="px-3 py-1.5 bg-red-50 text-red-600 rounded-lg text-xs font-bold hover:bg-red-100 transition">🗑️</button>
            </div>
        </div>`;
    }).join('');
}

function confirmDeleteProduct(id) {
    const prod = store.products.find(p=>p.id===id);
    document.getElementById('confirm-msg').textContent = `Delete product "${prod.name}"?`;
    document.getElementById('confirm-action-btn').onclick = () => { deleteProduct(id); closeConfirmModal(); };
    document.getElementById('confirm-modal').classList.add('open');
}
function deleteProduct(id) {
    store.products = store.products.filter(p=>p.id!==id);
    saveStore(); renderAdminProducts(currentAdminFilter); renderAdminCategoryFilter(); updateDashboard();
    showToast('🗑️','Product deleted');
}
function closeConfirmModal() { document.getElementById('confirm-modal').classList.remove('open'); }

// ===== PUBLIC PRODUCTS PAGE =====
let currentPublicFilter = 'all';
function renderPublicProducts(catId) {
    catId = catId || currentPublicFilter;
    currentPublicFilter = catId;
    const tabs = document.getElementById('pub-cat-tabs');
    tabs.innerHTML = `<button onclick="filterPublicProducts('all')" class="pub-cat-btn px-5 py-2 rounded-full font-semibold text-sm transition ${catId==='all'?'bg-green-600 text-white':'bg-white text-slate-600 border border-slate-200 hover:border-green-400'}">All</button>` +
        store.categories.map(cat=>`<button onclick="filterPublicProducts('${cat.id}')" class="pub-cat-btn px-5 py-2 rounded-full font-semibold text-sm transition ${catId===cat.id?'bg-green-600 text-white':'bg-white text-slate-600 border border-slate-200 hover:border-green-400'}">${cat.emoji} ${cat.name}</button>`).join('');

    const grid = document.getElementById('pub-products-grid');
    let prods = catId === 'all' ? store.products : store.products.filter(p=>p.catId===catId);
    prods = prods.filter(p => p.available !== false); // Only show available
    if (!prods.length) {
        grid.innerHTML = `<div class="col-span-full text-center text-slate-400 py-16"><div class="text-5xl mb-3">🛍️</div><p class="font-medium">No products yet. Check back soon!</p></div>`;
        return;
    }
    grid.innerHTML = prods.map(prod => {
        const cat = store.categories.find(c=>c.id===prod.catId);
        const imgArea = prod.image
            ? `<img src="${prod.image}" alt="${prod.name}" class="w-full h-40 object-cover rounded-xl mb-3">`
            : `<div class="w-14 h-14 bg-green-50 rounded-2xl flex items-center justify-center text-3xl mb-3">${prod.emoji}</div>`;
        return `
        <div class="pub-prod-card bg-white rounded-2xl shadow-sm border border-slate-100 flex flex-col overflow-hidden">
            ${prod.image ? imgArea : `<div class="p-5 pb-0">${imgArea}</div>`}
            <div class="p-5 pt-${prod.image?'3':'0'} flex flex-col flex-1">
                <div>
                    <div class="font-bold text-slate-900">${prod.name}</div>
                    ${cat ? `<div class="text-xs text-green-600 font-semibold mt-0.5">${cat.emoji} ${cat.name}</div>` : ''}
                    ${prod.desc ? `<div class="text-xs text-slate-400 mt-1">${prod.desc}</div>` : ''}
                </div>
                <div class="flex items-center justify-between mt-auto pt-3">
                    ${prod.price ? `<span class="font-extrabold text-slate-900 text-lg">Rs. ${prod.price}<span class="text-xs font-medium text-slate-400">${prod.unit?' / '+prod.unit:''}</span></span>` : '<span class="text-slate-400 text-sm">Price on ask</span>'}
                    <span class="badge bg-emerald-100 text-emerald-700 text-xs">In Stock</span>
                </div>
            </div>
        </div>`;
    }).join('');
}
function filterPublicProducts(catId) { renderPublicProducts(catId); }

// ===== TOAST =====
let toastTimer;
function showToast(icon, msg) {
    const t = document.getElementById('toast');
    document.getElementById('toast-icon').textContent = icon;
    document.getElementById('toast-msg').textContent = msg;
    t.classList.add('show');
    clearTimeout(toastTimer);
    toastTimer = setTimeout(()=>t.classList.remove('show'), 2800);
}

// ===== FORM =====
function handleFormSubmit(e){
    e.preventDefault();
    document.getElementById('success').classList.remove('hidden');
    e.target.reset();
}

// ===== INIT =====
loadStore();
updateHomeStats();
// Ensure default creds exist
if (!localStorage.getItem('poudel-admin-creds')) {
    saveAdminCreds({ username: 'admin', password: 'admin123', isDefault: true });
}
</script>
</body>
</html>
