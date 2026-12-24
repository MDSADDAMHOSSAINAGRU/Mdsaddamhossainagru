<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>সাদ্দাম হোসেনের আধুনিক এগ্রো - খামার ব্যবস্থাপনা সফটওয়্যার</title>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&display=swap');
        body { font-family: 'Hind Siliguri', sans-serif; background-color: #f3f4f6; }
    </style>
</head>
<body class="bg-gray-100 text-gray-800">
    <!-- Header -->
    <header class="bg-green-800 text-white shadow-md">
        <div class="container mx-auto px-4 py-4 flex flex-wrap justify-between items-center gap-2">
            <div>
                <h1 class="text-2xl font-bold">🐐 সাদ্দাম হোসেনের আধুনিক এগ্রো</h1>
                <p class="text-xs text-green-100">ধানতুলিয়া দক্ষিণ পশ্চিম পাড়া, চাতলপাড়, নাসিরনগর, ব্রাহ্মণবাড়িয়া</p>
            </div>
            <span class="text-sm bg-green-700 px-3 py-1 rounded-full">স্মার্ট খামার ও হিসাব ম্যানেজমেন্ট</span>
        </div>
    </header>

    <main class="container mx-auto px-4 py-6">
        <!-- Navigation Tabs -->
        <div class="flex flex-wrap gap-2 mb-6 border-b pb-4">
            <button type="button" onclick="switchTab('dashboard')" id="btn-dashboard" class="px-4 py-2 bg-green-700 text-white rounded-lg font-semibold shadow">ড্যাশবোর্ড</button>
            <button type="button" onclick="switchTab('medGuide')" id="btn-medGuide" class="px-4 py-2 bg-white text-gray-700 rounded-lg font-semibold shadow hover:bg-gray-50">ওষুধ ও ভ্যাকসিন গাইড</button>
            <button type="button" onclick="switchTab('repro')" id="btn-repro" class="px-4 py-2 bg-white text-gray-700 rounded-lg font-semibold shadow hover:bg-gray-50">প্রজনন ও ডেলিভারি</button>
            <button type="button" onclick="switchTab('expenses')" id="btn-expenses" class="px-4 py-2 bg-white text-gray-700 rounded-lg font-semibold shadow hover:bg-gray-50">দৈনিক হিসাব ও খরচ</button>
            <button type="button" onclick="switchTab('syncSettings')" id="btn-syncSettings" class="px-4 py-2 bg-white text-gray-700 rounded-lg font-semibold shadow hover:bg-gray-50">গুগল ড্রাইভ সিঙ্ক সেটআপ</button>
        </div>

        <!-- TAB 1: DASHBOARD -->
        <div id="tab-dashboard" class="space-y-6">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-4">
                <div class="bg-white p-4 rounded-xl shadow border-l-4 border-green-600">
                    <h3 class="text-gray-500 text-sm">মোট ছাগল</h3>
                    <p class="text-2xl font-bold text-green-800" id="stat-total">25 টি</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow border-l-4 border-blue-600">
                    <h3 class="text-gray-500 text-sm">গাভিন ছাগল</h3>
                    <p class="text-2xl font-bold text-blue-800" id="stat-pregnant">0 টি</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow border-l-4 border-yellow-600">
                    <h3 class="text-gray-500 text-sm">চলতি মাসের খরচ</h3>
                    <p class="text-2xl font-bold text-yellow-800" id="stat-expense">৳ 0</p>
                </div>
                <div class="bg-white p-4 rounded-xl shadow border-l-4 border-purple-600">
                    <h3 class="text-gray-500 text-sm">চলতি মাসের আয়</h3>
                    <p class="text-2xl font-bold text-purple-800" id="stat-income">৳ 42,000</p>
                </div>
            </div>

            <div class="bg-white p-6 rounded-xl shadow">
                <h3 class="text-lg font-bold text-green-800 mb-4">🚨 ডেলিভারি ও জরুরি অ্যালার্ট (৪ দিন বা তার কম বাকি)</h3>
                <div id="alert-box" class="bg-gray-50 border-l-4 border-gray-400 p-4 rounded">
                    <p class="text-gray-700 font-medium">এখনও ৪ দিনের মধ্যে কোনো ডেলিভারি অ্যালার্ট নেই।</p>
                </div>
            </div>
        </div>

        <!-- TAB 2: MEDICINE & VACCINE GUIDE -->
        <div id="tab-medGuide" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-xl shadow">
                <h3 class="text-xl font-bold text-green-800 mb-4">💊 রোগ বা সমস্যা অনুযায়ী ওষুধ ও ভ্যাকসিন নির্দেশিকা</h3>
                <div class="mb-4">
                    <label for="med-select" class="block font-medium mb-2">সমস্যা বা রোগ সিলেক্ট করুন:</label>
                    <select id="med-select" onchange="showMedicineDetails()" class="w-full md:w-1/2 p-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-green-600">
                        <option value="">-- রোগ বা ভ্যাকসিন সিলেক্ট করুন --</option>
                        <option value="fever">জ্বর (Fever)</option>
                        <option value="worms">কৃমি (Worms)</option>
                        <option value="ppr">পিপিআর (PPR)</option>
                        <option value="fmd">খুরা রোগ (FMD)</option>
                        <option value="bloat">পেট ফোলা (Bloat / Tympany)</option>
                        <option value="pneumonia">নিউমোনিয়া (Pneumonia)</option>
                    </select>
                </div>

                <div id="med-result" class="bg-green-50 p-4 rounded-lg border border-green-200 hidden">
                    <h4 class="font-bold text-green-900 text-lg" id="res-title"></h4>
                    <p class="mt-2"><strong>ওষুধের নাম:</strong> <span id="res-name"></span></p>
                    <p class="mt-1"><strong>গ্রুপ / জেনেরিক:</strong> <span id="res-group"></span></p>
                    <p class="mt-1"><strong>ডোজ / মাত্রা:</strong> <span id="res-dose"></span></p>
                    <p class="mt-1"><strong>প্রয়োগের নিয়ম:</strong> <span id="res-route"></span></p>
                    <p class="mt-1 text-red-600"><strong>বিশেষ সতর্কতা:</strong> <span id="res-warning"></span></p>
                </div>
            </div>
        </div>

        <!-- TAB 3: BREEDING & DELIVERY -->
        <div id="tab-repro" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-xl shadow">
                <h3 class="text-xl font-bold text-green-800 mb-4">🐐 প্রজনন ও সম্ভাব্য ডেলিভারি ক্যালকুলেটর</h3>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                    <div>
                        <label for="goat-tag" class="block font-medium mb-1">ছাগলের ট্যাগ বা আইডি:</label>
                        <input type="text" id="goat-tag" placeholder="যেমন: G-105" class="w-full p-3 border rounded-lg">
                    </div>
                    <div>
                        <label for="mating-date" class="block font-medium mb-1">হিটে আসার বা বীজদানের তারিখ:</label>
                        <input type="date" id="mating-date" class="w-full p-3 border rounded-lg">
                    </div>
                </div>
                <button type="button" onclick="calculateDelivery()" class="bg-green-700 text-white px-6 py-2 rounded-lg font-semibold hover:bg-green-800">হিসাব করুন ও সেভ করুন</button>

                <div class="mt-6">
                    <h4 class="font-bold text-gray-700 mb-2">সংরক্ষিত প্রজনন তালিকা:</h4>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-green-800 text-white">
                                    <th class="p-3">ট্যাগ আইডি</th>
                                    <th class="p-3">বীজদানের তারিখ</th>
                                    <th class="p-3">সম্ভাব্য ডেলিভারি (১৫০ দিন পর)</th>
                                    <th class="p-3">অবস্থা</th>
                                </tr>
                            </thead>
                            <tbody id="repro-table-body"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB 4: EXPENSES -->
        <div id="tab-expenses" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-xl shadow">
                <h3 class="text-xl font-bold text-green-800 mb-4">💰 দৈনিক খাদ্য, ওষুধ ও খরচ এন্ট্রি</h3>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
                    <div>
                        <label for="exp-date" class="block font-medium mb-1">তারিখ:</label>
                        <input type="date" id="exp-date" class="w-full p-3 border rounded-lg">
                    </div>
                    <div>
                        <label for="exp-category" class="block font-medium mb-1">বিভাগ:</label>
                        <select id="exp-category" class="w-full p-3 border rounded-lg">
                            <option value="খাবার">খাবার খরচ</option>
                            <option value="ওষুধ">ওষুধ ও চিকিৎসা</option>
                            <option value="লেবার">লেবার বেতন</option>
                            <option value="অন্যান্য">অন্যান্য খরচ</option>
                        </select>
                    </div>
                    <div>
                        <label for="exp-desc" class="block font-medium mb-1">বিবরণ:</label>
                        <input type="text" id="exp-desc" placeholder="যেমন: ২ বস্তা ভুষি ক্রয়" class="w-full p-3 border rounded-lg">
                    </div>
                    <div>
                        <label for="exp-qty" class="block font-medium mb-1">পরিমাণ:</label>
                        <input type="text" id="exp-qty" placeholder="যেমন: ২ বস্তা" class="w-full p-3 border rounded-lg">
                    </div>
                    <div>
                        <label for="exp-amount" class="block font-medium mb-1">টাকা (৳):</label>
                        <input type="number" id="exp-amount" min="0" step="any" placeholder="যেমন: ২৫০০" class="w-full p-3 border rounded-lg">
                    </div>
                </div>
                <button type="button" onclick="addExpense()" class="bg-green-700 text-white px-6 py-2 rounded-lg font-semibold hover:bg-green-800">খরচ সেভ করুন ও ড্রাইভে পাঠান</button>

                <div class="mt-6">
                    <h4 class="font-bold text-gray-700 mb-2">সংরক্ষিত খরচের তালিকা:</h4>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse">
                            <thead>
                                <tr class="bg-green-800 text-white">
                                    <th class="p-3">তারিখ</th>
                                    <th class="p-3">বিভাগ</th>
                                    <th class="p-3">বিবরণ</th>
                                    <th class="p-3">পরিমাণ</th>
                                    <th class="p-3">টাকা (৳)</th>
                                </tr>
                            </thead>
                            <tbody id="expense-table-body"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <!-- TAB 5: SYNC SETTINGS -->
        <div id="tab-syncSettings" class="hidden space-y-6">
            <div class="bg-white p-6 rounded-xl shadow">
                <h3 class="text-xl font-bold text-green-800 mb-4">☁️ গুগল ড্রাইভ ও এক্সেল অটো-সিঙ্ক কনফিগারেশন</h3>
                <p class="text-gray-600 mb-4">আপনার গুগল স্ক্রিপ্ট ওয়েব অ্যাপ ইউআরএল এখানে বসিয়ে দিলে প্রতিটি হিসাব লোকালি সেভ হওয়ার পাশাপাশি গুগল শিটে পাঠানোর চেষ্টা করবে।</p>
                <div class="mb-4">
                    <label for="script-url" class="block font-medium mb-1">Google Apps Script Web App URL:</label>
                    <input type="url" id="script-url" placeholder="https://script.google.com/macros/s/.../exec" class="w-full p-3 border rounded-lg">
                </div>
                <button type="button" onclick="saveScriptUrl()" class="bg-green-700 text-white px-6 py-2 rounded-lg font-semibold hover:bg-green-800">সেভ করুন</button>
            </div>
        </div>
    </main>

    <script>
        const STORAGE_KEYS = {
            repro: 'saddam_agro_repro_v1',
            expenses: 'saddam_agro_expenses_v1',
            scriptUrl: 'saddam_agro_script_url_v1'
        };

        function readStorage(key, fallback) {
            try {
                const raw = localStorage.getItem(key);
                return raw ? JSON.parse(raw) : fallback;
            } catch (_) {
                return fallback;
            }
        }

        function writeStorage(key, value) {
            localStorage.setItem(key, JSON.stringify(value));
        }

        function switchTab(tabId) {
            ['dashboard', 'medGuide', 'repro', 'expenses', 'syncSettings'].forEach(t => {
                document.getElementById('tab-' + t).classList.add('hidden');
                const btn = document.getElementById('btn-' + t);
                btn.classList.remove('bg-green-700', 'text-white');
                btn.classList.add('bg-white', 'text-gray-700');
            });
            document.getElementById('tab-' + tabId).classList.remove('hidden');
            const activeBtn = document.getElementById('btn-' + tabId);
            activeBtn.classList.add('bg-green-700', 'text-white');
            activeBtn.classList.remove('bg-white', 'text-gray-700');
        }

        const medicineData = {
            fever: { title: "জ্বর (Fever)", name: "Paracetamol Vet / Fast-vet", group: "Paracetamol", dose: "১ মিলি প্রতি ১০ কেজি ওজন", route: "পেশীতে (IM)", warning: "বেশি জ্বর থাকলে চিকিৎসকের পরামর্শ নিন" },
            worms: { title: "কৃমি (Worms)", name: "Alben / Fenbac", group: "Albendazole / Fenbendazole", dose: "১ মি.লি. প্রতি ৫ কেজি ওজন", route: "মুখে খাওয়ানো (Oral)", warning: "গর্ভবতী ছাগলের প্রথম ৩ মাসে নিষেধ" },
            ppr: { title: "পিপিআর (PPR)", name: "PPR Vaccine", group: "Live Attenuated Virus", dose: "১ মিলি", route: "চামড়ার নিচে (Subcutaneous)", warning: "বছরে ১ বার টিকা দিতে হবে" },
            fmd: { title: "খুরা রোগ (FMD)", name: "FMD Vaccine", group: "Inactivated Virus", dose: "২ মিলি", route: "মাংসে বা চামড়ার নিচে", warning: "৪ মাস বয়স থেকে শুরু" },
            bloat: { title: "পেট ফোলা (Bloat)", name: "Bloatosil / Tympol", group: "Simethicone / Carminative", dose: "১০-১৫ মিলি", route: "মুখে সিরিঞ্জ দিয়ে খাওয়ানো", warning: "গ্যাস বেশি হলে নল বা সুই ব্যবহার করুন" },
            pneumonia: { title: "নিউমোনিয়া", name: "Oxy-Tetracycline / Tylosin", group: "Tylosin Tartrate", dose: "১ মিলি প্রতি ১০ কেজি ওজন", route: "গভীর পেশীতে (Deep IM)", warning: "ঠান্ডা ও স্যাঁতসেঁতে পরিবেশ থেকে দূরে রাখুন" }
        };

        function showMedicineDetails() {
            const val = document.getElementById('med-select').value;
            const box = document.getElementById('med-result');
            if (!val || !medicineData[val]) { box.classList.add('hidden'); return; }
            const med = medicineData[val];
            document.getElementById('res-title').textContent = med.title;
            document.getElementById('res-name').textContent = med.name;
            document.getElementById('res-group').textContent = med.group;
            document.getElementById('res-dose').textContent = med.dose;
            document.getElementById('res-route').textContent = med.route;
            document.getElementById('res-warning').textContent = med.warning;
            box.classList.remove('hidden');
        }

        function addDaysUtc(dateStr, days) {
            const [y, m, d] = dateStr.split('-').map(Number);
            const dt = new Date(Date.UTC(y, m - 1, d));
            dt.setUTCDate(dt.getUTCDate() + days);
            return dt.toISOString().split('T')[0];
        }

        function daysUntilUtc(dateStr) {
            const now = new Date();
            const todayUtc = Date.UTC(now.getUTCFullYear(), now.getUTCMonth(), now.getUTCDate());
            const [y, m, d] = dateStr.split('-').map(Number);
            const targetUtc = Date.UTC(y, m - 1, d);
            return Math.ceil((targetUtc - todayUtc) / (1000 * 60 * 60 * 24));
        }

        function renderReproTable() {
            const list = readStorage(STORAGE_KEYS.repro, []);
            const tbody = document.getElementById('repro-table-body');
            tbody.innerHTML = '';

            list.forEach(item => {
                const tr = document.createElement('tr');
                const tagTd = document.createElement('td');
                tagTd.className = 'p-3 border';
                tagTd.textContent = item.tag;

                const matingTd = document.createElement('td');
                matingTd.className = 'p-3 border';
                matingTd.textContent = item.matingDate;

                const deliveryTd = document.createElement('td');
                deliveryTd.className = 'p-3 border font-bold text-green-700';
                deliveryTd.textContent = item.deliveryDate;

                const statusTd = document.createElement('td');
                statusTd.className = 'p-3 border text-green-600 font-semibold';
                statusTd.textContent = 'গাভিন';

                tr.append(tagTd, matingTd, deliveryTd, statusTd);
                tbody.appendChild(tr);
            });

            document.getElementById('stat-pregnant').textContent = `${list.length} টি`;

            const alerts = list
                .map(item => ({ ...item, daysLeft: daysUntilUtc(item.deliveryDate) }))
                .filter(item => item.daysLeft >= 0 && item.daysLeft <= 4);

            const alertBox = document.getElementById('alert-box');
            if (alerts.length === 0) {
                alertBox.className = 'bg-gray-50 border-l-4 border-gray-400 p-4 rounded';
                alertBox.innerHTML = '<p class="text-gray-700 font-medium">এখনও ৪ দিনের মধ্যে কোনো ডেলিভারি অ্যালার্ট নেই।</p>';
            } else {
                alertBox.className = 'bg-yellow-50 border-l-4 border-yellow-400 p-4 rounded space-y-1';
                alertBox.innerHTML = '';
                alerts.forEach(a => {
                    const p = document.createElement('p');
                    p.className = 'text-yellow-800 font-medium';
                    p.textContent = `⚠️ ট্যাগ #${a.tag} ছাগলের সম্ভাব্য প্রসব তারিখ আগামী ${a.daysLeft} দিন পর (${a.deliveryDate})।`;
                    alertBox.appendChild(p);
                });
            }
        }

        function calculateDelivery() {
            const tag = document.getElementById('goat-tag').value.trim();
            const dateStr = document.getElementById('mating-date').value;
            if (!tag || !dateStr) { alert("দয়া করে ট্যাগ আইডি এবং তারিখ দিন।"); return; }

            const deliveryDateStr = addDaysUtc(dateStr, 150);
            const list = readStorage(STORAGE_KEYS.repro, []);
            list.push({ tag, matingDate: dateStr, deliveryDate: deliveryDateStr });
            writeStorage(STORAGE_KEYS.repro, list);

            renderReproTable();
            document.getElementById('goat-tag').value = '';
            alert("সফলভাবে প্রজনন রেকর্ড যুক্ত হয়েছে! সম্ভাব্য ডেলিভারি ডেট: " + deliveryDateStr);
        }

        function renderExpenseTable() {
            const list = readStorage(STORAGE_KEYS.expenses, []);
            const tbody = document.getElementById('expense-table-body');
            tbody.innerHTML = '';

            const now = new Date();
            const currentMonthPrefix = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
            let monthlyTotal = 0;

            list.forEach(item => {
                const amt = Number(item.amount) || 0;
                if (item.date && item.date.startsWith(currentMonthPrefix)) {
                    monthlyTotal += amt;
                }

                const tr = document.createElement('tr');
                [item.date, item.category, item.description || '-', item.quantity || '-', `৳ ${amt.toLocaleString('en-US')}`].forEach(val => {
                    const td = document.createElement('td');
                    td.className = 'p-3 border';
                    td.textContent = val;
                    tr.appendChild(td);
                });
                tbody.appendChild(tr);
            });

            document.getElementById('stat-expense').textContent = `৳ ${monthlyTotal.toLocaleString('en-US')}`;
        }

        function addExpense() {
            const date = document.getElementById('exp-date').value;
            const category = document.getElementById('exp-category').value;
            const desc = document.getElementById('exp-desc').value.trim();
            const qty = document.getElementById('exp-qty').value.trim();
            const amount = Number(document.getElementById('exp-amount').value);

            if (!date || Number.isNaN(amount) || amount <= 0) {
                alert("তারিখ এবং সঠিক টাকার পরিমাণ আবশ্যক।");
                return;
            }

            const entry = { date, category, description: desc, quantity: qty, amount };
            const list = readStorage(STORAGE_KEYS.expenses, []);
            list.push(entry);
            writeStorage(STORAGE_KEYS.expenses, list);
            renderExpenseTable();

            const scriptUrl = localStorage.getItem(STORAGE_KEYS.scriptUrl);
            if (scriptUrl) {
                fetch(scriptUrl, {
                    method: "POST",
                    mode: "no-cors",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify(entry)
                }).then(() => {
                    alert("খরচ লোকালি সেভ হয়েছে এবং গুগল ড্রাইভ সিঙ্কে পাঠানো হয়েছে!");
                }).catch(err => {
                    alert("লোকালি সেভ হয়েছে কিন্তু সিঙ্কে সমস্যা হয়েছে: " + err);
                });
            } else {
                alert("খরচ লোকালি সেভ হয়েছে! (ড্রাইভ সিঙ্কের জন্য 'গুগল ড্রাইভ সিঙ্ক সেটআপ' ট্যাবে URL দিন)");
            }

            document.getElementById('exp-desc').value = '';
            document.getElementById('exp-qty').value = '';
            document.getElementById('exp-amount').value = '';
        }

        function saveScriptUrl() {
            const url = document.getElementById('script-url').value.trim();
            if (url && !url.startsWith('https://script.google.com/')) {
                alert("দয়া করে বৈধ Google Apps Script Web App URL দিন।");
                return;
            }
            localStorage.setItem(STORAGE_KEYS.scriptUrl, url);
            alert("গুগল স্ক্রিপ্ট ইউআরএল সফলভাবে সেভ করা হয়েছে!");
        }

        document.addEventListener('DOMContentLoaded', () => {
            const savedUrl = localStorage.getItem(STORAGE_KEYS.scriptUrl);
            if (savedUrl) document.getElementById('script-url').value = savedUrl;
            const today = new Date().toISOString().split('T')[0];
            document.getElementById('exp-date').value = today;
            renderReproTable();
            renderExpenseTable();
        });
    </script>
</body>
</html>
