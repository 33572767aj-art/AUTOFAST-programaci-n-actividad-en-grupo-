# AUTOFAST-programaci-n-actividad-en-grupo-

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LubriFast Pro - Checkout y Lubricantes</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { background-color: #0f172a; color: #f8fafc; }
        .metal-card { background: linear-gradient(145deg, #1e293b, #0f172a); border: 1px solid #334155; }
        .accent-yellow { color: #fbbf24; }
        .bg-yellow { background-color: #fbbf24; }
        .loader { border: 4px solid #334155; border-top: 4px solid #fbbf24; border-radius: 50%; width: 24px; height: 24px; animation: spin 1s linear infinite; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body class="font-sans">

    <nav class="bg-black border-b-4 border-yellow-500 p-6 sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-3xl font-black italic tracking-widest text-white">LUBRI<span class="accent-yellow">FAST</span> <span class="text-sm font-normal text-gray-400">PRO</span></h1>
            <div class="flex items-center gap-4">
                <button onclick="toggleTracking()" class="text-xs font-bold uppercase bg-gray-800 hover:bg-gray-700 px-4 py-2 rounded">Rastreo</button>
                <button onclick="toggleCart()" class="relative p-3 bg-yellow-600 rounded hover:bg-yellow-500 text-black font-bold">
                    🛒 <span id="cart-count" class="absolute -top-1 -right-1 bg-white text-black text-xs px-2 py-0.5 rounded-full">0</span>
                </button>
            </div>
        </div>
    </nav>

    <main class="container mx-auto p-6 py-12">
        <h2 class="text-4xl font-extrabold mb-8 text-white uppercase tracking-tight">Catálogo Oficial LubriFast</h2>
        <div id="catalog" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8"></div>
    </main>

    <!-- Modal Carrito / Checkout -->
    <div id="cart-modal" class="hidden fixed inset-0 bg-black/80 z-50 flex items-center justify-center p-4">
        <div class="bg-slate-900 border-t-4 border-yellow-500 w-full max-w-lg p-8 rounded shadow-2xl">
            <!-- Vista Carrito -->
            <div id="view-cart">
                <h3 class="text-2xl font-bold mb-6">Tu Pedido</h3>
                <div id="cart-items" class="mb-6 space-y-2"></div>
                <div class="border-t border-slate-700 pt-4 font-bold text-2xl mb-6">Total: <span class="accent-yellow">$<span id="final-total">0</span></span></div>
                <button onclick="showCheckout()" class="w-full bg-yellow-500 hover:bg-yellow-400 text-black font-bold py-3 rounded uppercase tracking-widest">Ir a Datos de Envío</button>
            </div>
            
            <!-- Vista Checkout -->
            <div id="view-checkout" class="hidden">
                <h3 class="text-2xl font-bold mb-6 text-yellow-500">Datos de Envío</h3>
                <input type="text" id="address" placeholder="Dirección Completa" class="w-full bg-slate-800 border p-3 mb-4 rounded">
                <input type="text" id="phone" placeholder="Teléfono de contacto" class="w-full bg-slate-800 border p-3 mb-6 rounded">
                <select id="payment-method" class="w-full bg-slate-800 border border-slate-700 p-3 mb-6 rounded">
                    <option value="card">Tarjeta de Crédito/Débito</option>
                    <option value="paypal">PayPal</option>
                </select>
                <button onclick="processPayment()" id="pay-btn" class="w-full bg-green-600 hover:bg-green-500 text-white font-bold py-3 rounded uppercase tracking-widest">Pagar Ahora</button>
                <button onclick="showCart()" class="w-full mt-4 text-gray-400 underline">Volver al Carrito</button>
            </div>
        </div>
    </div>

    <!-- Ticket -->
    <div id="ticket-modal" class="hidden fixed inset-0 bg-black/90 z-50 flex items-center justify-center p-4">
        <div class="bg-white text-black w-full max-w-sm p-8 rounded shadow-2xl border-l-8 border-yellow-500">
            <h2 class="text-2xl font-black text-center uppercase">Ticket Verificado</h2>
            <div class="text-6xl text-center my-6">✅</div>
            <div id="ticket-details" class="text-sm border-t border-b border-black py-4 mb-4"></div>
            <button onclick="closeTicket()" class="w-full bg-black text-white py-3 rounded font-bold uppercase">Cerrar</button>
        </div>
    </div>

    <script>
        const products = [
            { id: 1, name: "Lubricante Sintético 5W-30", price: 45, stock: 12, img: "https://images.unsplash.com/photo-1596492784531-206263f3b970?auto=format&fit=crop&w=300" },
            { id: 2, name: "Aceite Mineral 20W-50", price: 25, stock: 8, img: "https://images.unsplash.com/photo-1571241907662-8419747514a4?auto=format&fit=crop&w=300" },
            { id: 3, name: "Grasa Multipropósito Litio", price: 15, stock: 20, img: "https://images.unsplash.com/photo-1621905251189-08b45d6a268e?auto=format&fit=crop&w=300" }
        ];

        let cart = [];
        let orders = {};

        function renderCatalog() {
            document.getElementById('catalog').innerHTML = products.map(p => `
                <div class="metal-card p-6 rounded shadow-xl transition-transform hover:scale-105">
                    <img src="${p.img}" alt="${p.name}" class="w-full h-48 object-cover mb-6 border-2 border-slate-700 bg-slate-800">
                    <h3 class="text-xl font-bold mb-2">${p.name}</h3>
                    <p class="text-2xl font-black accent-yellow mb-4">$${p.price}</p>
                    <button onclick="addToCart(${p.id})" class="w-full bg-yellow-600 hover:bg-yellow-500 text-black font-bold py-3 uppercase tracking-widest">Agregar</button>
                </div>
            `).join('');
        }

        function addToCart(id) {
            const p = products.find(prod => prod.id === id);
            if(p.stock > 0) { cart.push(p); p.stock--; renderCatalog(); updateCartUI(); }
        }

        function updateCartUI() {
            document.getElementById('cart-count').innerText = cart.length;
            document.getElementById('cart-items').innerHTML = cart.map(p => `<div class="flex justify-between py-2 border-b border-slate-700"><span>${p.name}</span><span>$${p.price}</span></div>`).join('');
            document.getElementById('final-total').innerText = cart.reduce((sum, p) => sum + p.price, 0);
        }

        function showCheckout() { document.getElementById('view-cart').classList.add('hidden'); document.getElementById('view-checkout').classList.remove('hidden'); }
        function showCart() { document.getElementById('view-checkout').classList.add('hidden'); document.getElementById('view-cart').classList.remove('hidden'); }

        async function processPayment() {
            const address = document.getElementById('address').value;
            if(!address) { alert("Por favor ingresa una dirección"); return; }
            const btn = document.getElementById('pay-btn');
            btn.innerHTML = '<div class="loader mx-auto"></div>';
            await new Promise(r => setTimeout(r, 2000));
            const orderId = 'LUB-' + Math.floor(Math.random() * 10000);
            document.getElementById('ticket-details').innerHTML = `<p><strong>ID:</strong> ${orderId}</p><p><strong>Dirección:</strong> ${address}</p><p><strong>Estado:</strong> VERIFICADO</p>`;
            cart = []; toggleCart(); document.getElementById('ticket-modal').classList.remove('hidden'); showCart(); updateCartUI(); btn.innerHTML = 'Pagar Ahora';
        }

        function closeTicket() { document.getElementById('ticket-modal').classList.add('hidden'); }
        function toggleCart() { document.getElementById('cart-modal').classList.toggle('hidden'); }
        function toggleTracking() { alert("Sistema de rastreo activo."); }

        renderCatalog();
    </script>
</body>
</html>

```
