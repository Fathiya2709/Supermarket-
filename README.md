<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>🛒 Supermarket Game</title>
    <style>
        /* ---------- RESET & BASE ---------- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(145deg, #f8f0e6 0%, #e8ddd0 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .game-container {
            width: 1000px;
            max-width: 100%;
            background: #ffffffdd;
            backdrop-filter: blur(4px);
            border-radius: 40px;
            padding: 24px 28px 32px;
            box-shadow: 0 25px 50px -10px rgba(0, 0, 0, 0.3);
            border: 1px solid #fff5e8;
            transition: all 0.2s;
        }

        /* ---------- HEADER ---------- */
        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 20px;
            padding-bottom: 14px;
            border-bottom: 3px dashed #d9c5b0;
        }

        .header h1 {
            font-size: 28px;
            color: #4b2e1e;
            display: flex;
            align-items: center;
            gap: 8px;
            letter-spacing: -0.5px;
        }
        .header h1 span {
            background: #f7d9c4;
            padding: 0 12px;
            border-radius: 40px;
            font-size: 18px;
            color: #5a3a28;
        }

        .stats {
            display: flex;
            gap: 18px;
            flex-wrap: wrap;
            font-weight: 600;
            color: #4b2e1e;
        }
        .stats div {
            background: #f3e7dd;
            padding: 6px 16px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            gap: 6px;
            font-size: 15px;
            box-shadow: inset 0 1px 3px #ffffffaa, 0 3px 6px #0000000d;
        }
        .stats div span {
            color: #a3572e;
            font-size: 18px;
        }

        /* ---------- LAYOUT UTAMA ---------- */
        .main-grid {
            display: grid;
            grid-template-columns: 1fr 2.2fr;
            gap: 20px;
            margin-bottom: 16px;
        }

        /* ---------- DAFTAR BELANJA (KIRI) ---------- */
        .shopping-list {
            background: #fcf6f0;
            border-radius: 28px;
            padding: 18px 16px 20px;
            box-shadow: inset 0 2px 8px #0000000a, 0 8px 20px #0000000d;
            border: 1px solid #f0e3d8;
        }

        .shopping-list h2 {
            font-size: 18px;
            color: #5a3a28;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 14px;
            border-bottom: 2px solid #ecdacd;
            padding-bottom: 10px;
        }
        .shopping-list h2 small {
            font-weight: 400;
            font-size: 14px;
            color: #8b6b58;
        }

        .list-items {
            display: flex;
            flex-direction: column;
            gap: 8px;
            min-height: 150px;
        }

        .list-item {
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: #ffffff;
            padding: 10px 14px;
            border-radius: 16px;
            border-left: 5px solid #dbaa8a;
            box-shadow: 0 2px 6px #00000008;
            transition: all 0.2s;
        }
        .list-item.done {
            opacity: 0.5;
            border-left-color: #7fba7f;
            background: #f0f7ed;
            text-decoration: line-through;
        }
        .list-item .item-info {
            display: flex;
            align-items: center;
            gap: 10px;
            font-size: 16px;
        }
        .list-item .item-info .emoji {
            font-size: 24px;
        }
        .list-item .item-price {
            font-weight: 600;
            color: #7a5a44;
            font-size: 14px;
        }
        .list-item .check-icon {
            color: #5fa85f;
            font-size: 20px;
        }

        /* ---------- RAK BARANG (KANAN) ---------- */
        .shelf {
            background: #fcf6f0;
            border-radius: 28px;
            padding: 18px 16px 20px;
            box-shadow: inset 0 2px 8px #0000000a, 0 8px 20px #0000000d;
            border: 1px solid #f0e3d8;
        }

        .shelf h2 {
            font-size: 18px;
            color: #5a3a28;
            display: flex;
            align-items: center;
            gap: 8px;
            margin-bottom: 14px;
            border-bottom: 2px solid #ecdacd;
            padding-bottom: 10px;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
            gap: 12px;
        }

        .product-card {
            background: #ffffff;
            border-radius: 20px;
            padding: 12px 6px 10px;
            text-align: center;
            cursor: pointer;
            box-shadow: 0 4px 10px #0000000a;
            border: 2px solid transparent;
            transition: all 0.15s ease;
            user-select: none;
        }
        .product-card:hover {
            transform: translateY(-3px);
            border-color: #dbaa8a;
            box-shadow: 0 8px 20px #00000015;
        }
        .product-card:active {
            transform: scale(0.94);
        }
        .product-card .emoji {
            font-size: 38px;
            display: block;
            margin-bottom: 2px;
        }
        .product-card .name {
            font-weight: 600;
            color: #4b2e1e;
            font-size: 14px;
        }
        .product-card .price {
            font-size: 13px;
            color: #8b6b58;
            font-weight: 500;
        }
        .product-card .stock-badge {
            display: inline-block;
            margin-top: 4px;
            background: #e8ddd0;
            padding: 0 10px;
            border-radius: 20px;
            font-size: 11px;
            color: #5a3a28;
            font-weight: 600;
        }
        .product-card.disabled {
            opacity: 0.4;
            cursor: not-allowed;
            transform: none !important;
            border-color: #ddd;
        }
        .product-card.disabled:hover {
            transform: none;
            border-color: #ddd;
        }

        /* ---------- KERANJANG & CHECKOUT ---------- */
        .cart-section {
            margin-top: 8px;
            background: #fcf6f0;
            border-radius: 28px;
            padding: 16px 18px 20px;
            border: 1px solid #f0e3d8;
            box-shadow: 0 8px 20px #0000000d;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 8px;
            margin-bottom: 10px;
        }
        .cart-header h2 {
            font-size: 18px;
            color: #5a3a28;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .cart-header .cart-count {
            background: #dbaa8a;
            color: #fff;
            padding: 0 14px;
            border-radius: 30px;
            font-size: 14px;
            font-weight: 600;
        }

        .cart-items {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            min-height: 44px;
            padding: 6px 4px;
            margin-bottom: 12px;
        }

        .cart-item {
            background: #ffffff;
            padding: 6px 14px 6px 12px;
            border-radius: 30px;
            display: flex;
            align-items: center;
            gap: 6px;
            box-shadow: 0 2px 8px #0000000a;
            border: 1px solid #ecdacd;
            font-size: 15px;
        }
        .cart-item .remove-btn {
            background: none;
            border: none;
            color: #c97a5a;
            cursor: pointer;
            font-size: 18px;
            line-height: 1;
            margin-left: 4px;
            padding: 0 2px;
            transition: 0.15s;
        }
        .cart-item .remove-btn:hover {
            color: #b34a2a;
            transform: scale(1.2);
        }

        .cart-empty {
            color: #b39582;
            font-style: italic;
            padding: 8px 0;
            font-size: 15px;
        }

        /* ---------- CHECKOUT AREA ---------- */
        .checkout-area {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 12px 18px;
            padding-top: 12px;
            border-top: 2px dashed #ecdacd;
        }

        .total-display {
            font-size: 20px;
            font-weight: 700;
            color: #4b2e1e;
            background: #f3e7dd;
            padding: 4px 18px;
            border-radius: 30px;
            min-width: 120px;
            text-align: center;
        }
        .total-display .rp {
            font-size: 14px;
            font-weight: 400;
            color: #8b6b58;
        }

        .payment-group {
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }
        .payment-group label {
            font-weight: 600;
            color: #5a3a28;
            font-size: 15px;
        }
        .payment-group input {
            width: 110px;
            padding: 8px 12px;
            border-radius: 30px;
            border: 2px solid #ecdacd;
            font-size: 16px;
            font-weight: 600;
            outline: none;
            background: #fff;
            transition: 0.2s;
        }
        .payment-group input:focus {
            border-color: #dbaa8a;
            box-shadow: 0 0 0 4px #dbaa8a33;
        }

        .btn {
            padding: 10px 24px;
            border: none;
            border-radius: 40px;
            font-weight: 700;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.15s;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }
        .btn:active {
            transform: scale(0.95);
        }
        .btn-primary {
            background: #dbaa8a;
            color: #3d2a1e;
            box-shadow: 0 4px 12px #dbaa8a55;
        }
        .btn-primary:hover {
            background: #d49a76;
            transform: translateY(-2px);
            box-shadow: 0 6px 18px #dbaa8a66;
        }
        .btn-primary:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none !important;
        }

        .btn-success {
            background: #7fba7f;
            color: #fff;
            box-shadow: 0 4px 12px #7fba7f55;
        }
        .btn-success:hover {
            background: #6aaa6a;
            transform: translateY(-2px);
        }
        .btn-success:disabled {
            opacity: 0.5;
            cursor: not-allowed;
            transform: none !important;
        }

        .btn-danger {
            background: #e07a5f;
            color: #fff;
            box-shadow: 0 4px 12px #e07a5f55;
        }
        .btn-danger:hover {
            background: #d1664a;
            transform: translateY(-2px);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid #dbaa8a;
            color: #5a3a28;
        }
        .btn-outline:hover {
            background: #f3e7dd;
        }

        .feedback {
            font-weight: 600;
            font-size: 15px;
            padding: 6px 14px;
            border-radius: 30px;
            min-width: 100px;
            text-align: center;
        }
        .feedback.success {
            color: #2d7a2d;
            background: #e3f3e3;
        }
        .feedback.error {
            color: #b34a2a;
            background: #fde8e0;
        }
        .feedback.info {
            color: #7a5a44;
            background: #f3e7dd;
        }

        /* ---------- RESPONSIVE ---------- */
        @media (max-width: 740px) {
            .game-container {
                padding: 16px;
            }
            .main-grid {
                grid-template-columns: 1fr;
            }
            .header h1 {
                font-size: 22px;
            }
            .stats {
                gap: 8px;
            }
            .stats div {
                font-size: 13px;
                padding: 4px 12px;
            }
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
                gap: 8px;
            }
            .product-card .emoji {
                font-size: 30px;
            }
            .checkout-area {
                flex-direction: column;
                align-items: stretch;
            }
            .payment-group {
                justify-content: center;
            }
            .total-display {
                text-align: center;
            }
        }

        @media (max-width: 440px) {
            .header h1 {
                font-size: 18px;
            }
            .stats div {
                font-size: 11px;
                padding: 2px 10px;
            }
            .products-grid {
                grid-template-columns: repeat(auto-fill, minmax(68px, 1fr));
                gap: 6px;
            }
            .product-card {
                padding: 8px 4px 6px;
            }
            .product-card .emoji {
                font-size: 24px;
            }
            .product-card .name {
                font-size: 11px;
            }
            .btn {
                padding: 8px 16px;
                font-size: 14px;
            }
        }

        /* ---------- ANIMASI ---------- */
        @keyframes pop {
            0% {
                transform: scale(0.7);
                opacity: 0.3;
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }
        .pop-in {
            animation: pop 0.2s ease;
        }

        @keyframes shake {
            0%,
            100% {
                transform: translateX(0);
            }
            25% {
                transform: translateX(-6px);
            }
            75% {
                transform: translateX(6px);
            }
        }
        .shake {
            animation: shake 0.25s ease;
        }

        /* ---------- NOTIFIKASI ---------- */
        .toast {
            position: fixed;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: #4b2e1e;
            color: #fff;
            padding: 12px 28px;
            border-radius: 40px;
            font-weight: 600;
            box-shadow: 0 10px 30px #00000033;
            z-index: 999;
            transition: all 0.4s;
            opacity: 0;
            pointer-events: none;
            font-size: 16px;
            border: 1px solid #ffffff33;
        }
        .toast.show {
            opacity: 1;
            transform: translateX(-50%) translateY(0);
        }
        .toast.success {
            background: #4a7a4a;
        }
        .toast.error {
            background: #b34a2a;
        }
        .toast.info {
            background: #7a5a44;
        }
    </style>
</head>
<body>

    <!-- TOAST NOTIFICATION -->
    <div id="toast" class="toast"></div>

    <div class="game-container">

        <!-- HEADER -->
        <header class="header">
            <h1>🛒 Supermarket <span>Game</span></h1>
            <div class="stats">
                <div>⭐ Skor <span id="scoreDisplay">0</span></div>
                <div>📦 Level <span id="levelDisplay">1</span></div>
                <div>❤️ Nyawa <span id="livesDisplay">❤️❤️❤️</span></div>
            </div>
        </header>

        <!-- MAIN GRID -->
        <div class="main-grid">

            <!-- KIRI: Daftar Belanja -->
            <section class="shopping-list">
                <h2>📋 Daftar Belanja <small id="progressLabel">(0 / 3)</small></h2>
                <div id="shoppingListContainer" class="list-items">
                    <!-- akan diisi JS -->
                </div>
            </section>

            <!-- KANAN: Rak Barang -->
            <section class="shelf">
                <h2>🏷️ Rak Barang</h2>
                <div id="productsContainer" class="products-grid">
                    <!-- akan diisi JS -->
                </div>
            </section>

        </div>

        <!-- KERANJANG & CHECKOUT -->
        <section class="cart-section">
            <div class="cart-header">
                <h2>🛍️ Keranjang <span class="cart-count" id="cartCount">0</span></h2>
                <div>
                    <button class="btn btn-danger" id="clearCartBtn" title="Kosongkan keranjang">🗑️ Kosongkan</button>
                </div>
            </div>

            <div id="cartItemsContainer" class="cart-items">
                <div class="cart-empty">Belum ada barang di keranjang.</div>
            </div>

            <div class="checkout-area">
                <div class="total-display">
                    <span class="rp">Rp</span> <span id="totalPrice">0</span>
                </div>

                <div class="payment-group">
                    <label>💵 Bayar Rp</label>
                    <input type="number" id="paymentInput" placeholder="0" min="0" step="1000" />
                    <button class="btn btn-success" id="checkoutBtn">✅ Bayar</button>
                </div>

                <div id="feedbackDisplay" class="feedback info">➡️ Ambil barang sesuai daftar</div>

                <button class="btn btn-outline" id="newCustomerBtn">🔄 Pelanggan Baru</button>
            </div>
        </section>

    </div>

    <script>
        // ============================================================
        //  DATA PRODUK
        // ============================================================
        const PRODUCTS = [
            { id: 'apel', emoji: '🍎', name: 'Apel', price: 5000 },
            { id: 'pisang', emoji: '🍌', name: 'Pisang', price: 3000 },
            { id: 'jeruk', emoji: '🍊', name: 'Jeruk', price: 4000 },
            { id: 'anggur', emoji: '🍇', name: 'Anggur', price: 8000 },
            { id: 'roti', emoji: '🍞', name: 'Roti', price: 7000 },
            { id: 'susu', emoji: '🥛', name: 'Susu', price: 6000 },
            { id: 'keju', emoji: '🧀', name: 'Keju', price: 9000 },
            { id: 'coklat', emoji: '🍫', name: 'Coklat', price: 3000 },
            { id: 'eskrim', emoji: '🍦', name: 'Es Krim', price: 5000 },
            { id: 'kue', emoji: '🍰', name: 'Kue', price: 12000 },
        ];

        // ============================================================
        //  STATE GAME
        // ============================================================
        const state = {
            score: 0,
            level: 1,
            lives: 3,
            maxLives: 3,

            // daftar belanja saat ini (array of product id)
            shoppingList: [],
            // barang yang sudah diambil (boolean per id)
            collected: {},

            // keranjang (array of product objects)
            cart: [],

            // apakah sedang dalam proses checkout?
            isCheckingOut: false,

            // produk yang sudah habis di rak (untuk mencegah double click)
            usedProducts: new Set(),
        };

        // ============================================================
        //  DOM REFS
        // ============================================================
       
