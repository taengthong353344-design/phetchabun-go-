<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>เพชรบูรณ์โก (Phetchabun Go)</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Prompt:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    body { font-family: 'Prompt', sans-serif; background-color: #f1f5f9; }
    .active-tab { background-color: #059669; color: #ffffff; }
  </style>
</head>
<body class="min-h-screen flex flex-col max-w-md mx-auto bg-white shadow-lg">

  <!-- Header -->
  <header class="bg-emerald-600 text-white p-4 shadow-md sticky top-0 z-10">
    <div class="flex items-center justify-between">
      <div>
        <h1 class="text-xl font-bold tracking-tight">เพชรบูรณ์โก</h1>
        <p class="text-xs text-emerald-100">เรียกรถ • ส่งพัสดุ • ฝากซื้อทั่วเพชรบูรณ์</p>
      </div>
      <button id="roleBtn" onclick="toggleRole()" class="bg-emerald-700 hover:bg-emerald-800 text-xs px-3 py-1.5 rounded-full font-medium transition">
        โหมดลูกค้า
      </button>
    </div>
  </header>

  <!-- Main Content: Customer View -->
  <main id="customerView" class="flex-1 p-4 space-y-4">
    <!-- Service Selector -->
    <div class="grid grid-cols-3 gap-2">
      <button onclick="selectService('ride')" id="btn-ride" class="active-tab py-2.5 px-2 rounded-xl border border-emerald-600 text-sm font-medium transition">
        🛵 เรียกรถ
      </button>
      <button onclick="selectService('parcel')" id="btn-parcel" class="py-2.5 px-2 rounded-xl border border-slate-200 text-slate-700 text-sm font-medium transition">
        📦 ส่งพัสดุ
      </button>
      <button onclick="selectService('buy')" id="btn-buy" class="py-2.5 px-2 rounded-xl border border-slate-200 text-slate-700 text-sm font-medium transition">
        🛒 ฝากซื้อ
      </button>
    </div>

    <!-- Form Card -->
    <div class="bg-slate-50 p-4 rounded-2xl border border-slate-200 space-y-3">
      <div>
        <label class="block text-xs font-medium text-slate-600 mb-1">อำเภอ / พื้นที่ให้บริการ</label>
        <select id="district" onchange="calcPrice()" class="w-full p-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
          <option value="เมืองเพชรบูรณ์">เมืองเพชรบูรณ์</option>
          <option value="หล่มสัก">หล่มสัก</option>
          <option value="หล่มเก่า (ภูทับเบิก)">หล่มเก่า (ภูทับเบิก)</option>
          <option value="เขาค้อ">เขาค้อ</option>
          <option value="หนองไผ่">หนองไผ่</option>
          <option value="บึงสามพัน">บึงสามพัน</option>
          <option value="วิเชียรบุรี">วิเชียรบุรี</option>
          <option value="ศรีเทพ (อุทยานประวัติศาสตร์)">ศรีเทพ (อุทยานประวัติศาสตร์)</option>
          <option value="ชนแดน">ชนแดน</option>
          <option value="วังโป่ง">วังโป่ง</option>
          <option value="น้ำหนาว">น้ำหนาว</option>
        </select>
      </div>

      <div>
        <label class="block text-xs font-medium text-slate-600 mb-1">จุดรับ</label>
        <input id="pickup" type="text" placeholder="เช่น ตลาดสด, หน้าโรงเรียน, ปั๊ม ปตท." class="w-full p-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
      </div>

      <div>
        <label class="block text-xs font-medium text-slate-600 mb-1">จุดส่ง / ปลายทาง</label>
        <input id="dropoff" type="text" placeholder="เช่น โรงพยาบาล, บ้านเลขที่, จุดชมวิว" class="w-full p-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
      </div>

      <div id="noteBox">
        <label id="noteLabel" class="block text-xs font-medium text-slate-600 mb-1">รายละเอียดเพิ่มเติม / เบอร์โทร</label>
        <input id="note" type="text" placeholder="เบอร์โทรติดต่อกลับ หรือรายละเอียดงาน" class="w-full p-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
      </div>

      <div class="grid grid-cols-2 gap-2 pt-1">
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">ประเภทรถ</label>
          <select id="vehicle" onchange="calcPrice()" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-sm">
            <option value="moto">มอเตอร์ไซค์</option>
            <option value="car">รถยนต์</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-600 mb-1">การชำระเงิน</label>
          <select id="payment" class="w-full p-2 rounded-xl border border-slate-300 bg-white text-sm">
            <option value="เงินสด">เงินสด</option>
            <option value="พร้อมเพย์">พร้อมเพย์ (โอน)</option>
          </select>
        </div>
      </div>

      <div class="flex items-center justify-between pt-2 border-t border-slate-200">
        <span class="text-sm text-slate-600">ค่าบริการโดยประมาณ</span>
        <span id="priceDisplay" class="text-lg font-bold text-emerald-600">฿40</span>
      </div>

      <button onclick="submitOrder()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white font-semibold py-3 rounded-xl shadow transition">
        ยืนยันการเรียกงาน
      </button>
    </div>

    <!-- Order History -->
    <div class="space-y-2">
      <h2 class="text-sm font-semibold text-slate-700">ประวัติคำสั่งซื้อล่าสุด</h2>
      <div id="orderList" class="space-y-2 text-sm text-slate-500">
        <p class="text-center py-4 bg-slate-50 rounded-xl border border-dashed border-slate-300">ยังไม่มีรายการ</p>
      </div>
    </div>
  </main>

  <!-- Driver View -->
  <main id="driverView" class="flex-1 p-4 space-y-4 hidden">
    <div class="bg-emerald-50 border border-emerald-200 p-4 rounded-2xl flex items-center justify-between">
      <div>
        <h2 class="font-bold text-emerald-900">สถานะคนขับ</h2>
        <p id="driverStatusText" class="text-xs text-emerald-700">กำลังเปิดรับงานในพื้นที่เพชรบูรณ์</p>
      </div>
      <button onclick="toggleDriverOnline()" id="driverOnlineBtn" class="bg-emerald-600 text-white text-xs px-4 py-2 rounded-full font-medium">
        ออนไลน์
      </button>
    </div>

    <div class="space-y-2">
      <h3 class="text-sm font-semibold text-slate-700">งานที่เข้ามา</h3>
      <div id="driverOrderList" class="space-y-2 text-sm text-slate-500">
        <p class="text-center py-4 bg-slate-50 rounded-xl border border-dashed border-slate-300">รอคำสั่งซื้อใหม่...</p>
      </div>
    </div>
  </main>

  <!-- Toast -->
  <div id="toast" class="fixed bottom-4 left-1/2 -translate-x-1/2 bg-slate-900 text-white text-xs px-4 py-2.5 rounded-full shadow-lg hidden transition"></div>

  <script>
    let currentService = 'ride';
    let isDriverMode = false;
    let isDriverOnline = true;
    let orders = JSON.parse(localStorage.getItem('pbg_orders') || '[]');

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.remove('hidden');
      setTimeout(() => t.classList.add('hidden'), 2500);
    }

    function selectService(service) {
      currentService = service;
      ['ride', 'parcel', 'buy'].forEach(s => {
        const btn = document.getElementById('btn-' + s);
        if (s === service) {
          btn.classList.add('active-tab', 'border-emerald-600');
          btn.classList.remove('border-slate-200', 'text-slate-700');
        } else {
          btn.classList.remove('active-tab', 'border-emerald-600');
          btn.classList.add('border-slate-200', 'text-slate-700');
        }
      });
      const label = document.getElementById('noteLabel');
      if (service === 'buy') label.textContent = 'รายการที่ต้องการฝากซื้อ / งบประมาณ';
      else if (service === 'parcel') label.textContent = 'ขนาดพัสดุ / เบอร์ผู้รับ';
      else label.textContent = 'รายละเอียดเพิ่มเติม / เบอร์โทร';
      calcPrice();
    }

    function calcPrice() {
      const vehicle = document.getElementById('vehicle').value;
      const district = document.getElementById('district').value;
      let base = vehicle === 'moto' ? 40 : 120;
      if (currentService === 'parcel') base += 10;
      if (currentService === 'buy') base += 20;
      if (district.includes('ภูทับเบิก') || district.includes('เขาค้อ') || district.includes('น้ำหนาว')) {
        base += vehicle === 'moto' ? 30 : 80;
      }
      document.getElementById('priceDisplay').textContent = '฿' + base;
      return base;
    }

    function submitOrder() {
      const pickup = document.getElementById('pickup').value.trim();
      const dropoff = document.getElementById('dropoff').value.trim();
      if (!pickup || !dropoff) {
        showToast('กรุณากรอกจุดรับและจุดส่ง');
        return;
      }
      const order = {
        id: 'PBG-' + Math.floor(1000 + Math.random() * 9000),
        service: currentService === 'ride' ? 'เรียกรถ' : currentService === 'parcel' ? 'ส่งพัสดุ' : 'ฝากซื้อ',
        district: document.getElementById('district').value,
        pickup,
        dropoff,
        note: document.getElementById('note').value.trim(),
        vehicle: document.getElementById('vehicle').value === 'moto' ? 'มอเตอร์ไซค์' : 'รถยนต์',
        payment: document.getElementById('payment').value,
        price: calcPrice(),
        status: 'กำลังรอคนขับ',
        time: new Date().toLocaleTimeString('th-TH', { hour: '2-digit', minute: '2-digit' })
      };
      orders.unshift(order);
      localStorage.setItem('pbg_orders', JSON.stringify(orders));
      document.getElementById('pickup').value = '';
      document.getElementById('dropoff').value = '';
      document.getElementById('note').value = '';
      renderOrders();
      showToast('ส่งคำสั่งซื้อ ' + order.id + ' แล้ว!');
    }

    function acceptOrder(id) {
      orders = orders.map(o => o.id === id ? { ...o, status: 'คนขับรับงานแล้ว' } : o);
      localStorage.setItem('pbg_orders', JSON.stringify(orders));
      renderOrders();
      showToast('รับงาน ' + id + ' เรียบร้อย');
    }

    function toggleRole() {
      isDriverMode = !isDriverMode;
      document.getElementById('customerView').classList.toggle('hidden', isDriverMode);
      document.getElementById('driverView').classList.toggle('hidden', !isDriverMode);
      document.getElementById('roleBtn').textContent = isDriverMode ? 'โหมดคนขับ' : 'โหมดลูกค้า';
      renderOrders();
    }

    function toggleDriverOnline() {
      isDriverOnline = !isDriverOnline;
      const btn = document.getElementById('driverOnlineBtn');
      const txt = document.getElementById('driverStatusText');
      btn.textContent = isDriverOnline ? 'ออนไลน์' : 'พักรับงาน';
      btn.className = isDriverOnline
        ? 'bg-emerald-600 text-white text-xs px-4 py-2 rounded-full font-medium'
        : 'bg-slate-400 text-white text-xs px-4 py-2 rounded-full font-medium';
      txt.textContent = isDriverOnline ? 'กำลังเปิดรับงานในพื้นที่เพชรบูรณ์' : 'ปิดรับงานชั่วคราว';
    }

    function renderOrders() {
      const custList = document.getElementById('orderList');
      const drvList = document.getElementById('driverOrderList');
      if (orders.length === 0) {
        custList.innerHTML = '<p class="text-center py-4 bg-slate-50 rounded-xl border border-dashed border-slate-300">ยังไม่มีรายการ</p>';
        drvList.innerHTML = '<p class="text-center py-4 bg-slate-50 rounded-xl border border-dashed border-slate-300">รอคำสั่งซื้อใหม่...</p>';
        return;
      }
      custList.innerHTML = orders.map(o => `
        <div class="p-3 bg-white border border-slate-200 rounded-xl shadow-sm space-y-1">
          <div class="flex justify-between font-semibold text-slate-800">
            <span>${o.service} • ${o.id}</span>
            <span class="text-emerald-600">฿${o.price}</span>
          </div>
          <p class="text-xs text-slate-600">📍 ${o.pickup} → ${o.dropoff} (${o.district})</p>
          <div class="flex justify-between items-center text-xs pt-1">
            <span class="px-2 py-0.5 rounded-full ${o.status === 'กำลังรอคนขับ' ? 'bg-amber-100 text-amber-700' : 'bg-emerald-100 text-emerald-700'}">${o.status}</span>
            <span class="text-slate-400">${o.time} • ${o.payment}</span>
          </div>
        </div>
      `).join('');

      drvList.innerHTML = orders.map(o => `
        <div class="p-3 bg-white border border-slate-200 rounded-xl shadow-sm space-y-2">
          <div class="flex justify-between font-semibold text-slate-800">
            <span>${o.service} (${o.vehicle})</span>
            <span class="text-emerald-600">฿${o.price}</span>
          </div>
          <p class="text-xs text-slate-600">รับ: ${o.pickup}<br>ส่ง: ${o.dropoff}<br>พื้นที่: ${o.district}</p>
          ${o.note ? `<p class="text-xs text-slate-500 bg-slate-50 p-2 rounded-lg">หมายเหตุ: ${o.note}</p>` : ''}
          ${o.status === 'กำลังรอคนขับ'
            ? `<button onclick="acceptOrder('${o.id}')" class="w-full bg-emerald-600 text-white text-xs py-2 rounded-lg font-medium">กดรับงานนี้</button>`
            : `<div class="text-center text-xs text-emerald-600 font-medium py-1">รับงานแล้ว ✓</div>`}
        </div>
      `).join('');
    }

    calcPrice();
    renderOrders();
  </script>
</body>
</html>
