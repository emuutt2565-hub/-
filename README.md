<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบรายงานอุปกรณ์ชำรุดรายเดือน</title>
    <!-- Tailwind CSS for modern styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js for beautiful analytics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <!-- Font Awesome for modern icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Sarabun:ital,wght@0,300;0,400;0,500;0,600;0,700;1,300;1,400;1,500;1,600;1,700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Sarabun', sans-serif;
        }
    </style>
</head>
<body class="bg-slate-50 min-h-screen text-slate-800">

    <!-- Navbar -->
    <nav class="bg-blue-600 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center space-x-3">
                    <div class="bg-white text-blue-600 p-2 rounded-lg shadow-inner">
                        <i class="fa-solid fa-cloud-medical text-2xl"></i>
                    </div>
                    <div>
                        <span class="font-bold text-lg block leading-tight">ระบบบันทึกอุปกรณ์ชำรุดออนไลน์</span>
                        <span class="text-xs text-blue-100 block">Cloud-Connected Defective Equipment System</span>
                    </div>
                </div>
                <div class="flex items-center space-x-3">
                    <!-- Cloud Status Indicator -->
                    <div id="cloud-status-badge" class="text-xs bg-slate-700/50 px-3 py-1.5 rounded-full border border-slate-500/50 flex items-center space-x-1.5">
                        <span class="relative flex h-2.5 w-2.5">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-400 opacity-75"></span>
                            <span id="cloud-status-dot" class="relative inline-flex rounded-full h-2.5 w-2.5 bg-amber-500"></span>
                        </span>
                        <span id="cloud-status-text">กำลังเชื่อมต่อฐานข้อมูล...</span>
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Container -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
        
        <!-- Dashboard Alert Messages -->
        <div id="toast" class="hidden fixed bottom-5 right-5 z-50 bg-emerald-500 text-white px-6 py-3 rounded-lg shadow-xl flex items-center space-x-2 transition-all duration-300">
            <i class="fa-solid fa-circle-check text-xl"></i>
            <span id="toast-message" class="font-medium">บันทึกข้อมูลคลาวด์เรียบร้อยแล้ว</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8">
            
            <!-- Left Panel: Form & Actions (5 Columns) -->
            <section class="lg:col-span-5 space-y-6">
                
                <!-- Reporting Form Card -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-100 p-6 overflow-hidden relative">
                    <div class="absolute top-0 left-0 w-full h-1.5 bg-blue-500"></div>
                    <div class="flex items-center justify-between mb-4">
                        <h2 class="text-lg font-bold text-slate-800 flex items-center">
                            <i class="fa-solid fa-pen-to-square text-blue-500 mr-2"></i>
                            กรอกรายงานประจำเดือน
                        </h2>
                        <span class="text-xs text-slate-400 font-medium">*บันทึกร่วมกันแบบเรียลไทม์</span>
                    </div>

                    <form id="report-form" class="space-y-4">
                        <!-- Reporter Information -->
                        <div>
                            <label for="reporter-name" class="block text-sm font-semibold text-slate-700 mb-1">ชื่อผู้บันทึกรายงาน</label>
                            <div class="relative">
                                <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none text-slate-400">
                                    <i class="fa-solid fa-user-pen"></i>
                                </div>
                                <input type="text" id="reporter-name" placeholder="ระบุชื่อหรือฝ่ายของคุณ" class="w-full rounded-lg border border-slate-300 pl-10 pr-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" required>
                            </div>
                        </div>

                        <!-- Month/Year Selection -->
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <label for="report-month" class="block text-sm font-semibold text-slate-700 mb-1">เลือกเดือน</label>
                                <select id="report-month" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" required>
                                    <option value="1">มกราคม</option>
                                    <option value="2">กุมภาพันธ์</option>
                                    <option value="3">มีนาคม</option>
                                    <option value="4">เมษายน</option>
                                    <option value="5">พฤษภาคม</option>
                                    <option value="6">มิถุนายน</option>
                                    <option value="7">กรกฎาคม</option>
                                    <option value="8">สิงหาคม</option>
                                    <option value="9">กันยายน</option>
                                    <option value="10">ตุลาคม</option>
                                    <option value="11">พฤศจิกายน</option>
                                    <option value="12">ธันวาคม</option>
                                </select>
                            </div>
                            <div>
                                <label for="report-year" class="block text-sm font-semibold text-slate-700 mb-1">เลือกปี (พ.ศ.)</label>
                                <select id="report-year" class="w-full rounded-lg border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500" required>
                                    <!-- Dynamic Years will be loaded here -->
                                </select>
                            </div>
                        </div>

                        <hr class="border-slate-100 my-4">

                        <!-- Equipment Inputs -->
                        <div class="space-y-3 max-h-[350px] overflow-y-auto pr-2 custom-scrollbar">
                            <span class="text-xs font-bold text-slate-500 uppercase tracking-wider block mb-2">ระบุจำนวนอุปกรณ์ชำรุด</span>
                            
                            <!-- Item 1 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">1. Disposable Breathing Circuit</span>
                                    <span class="text-xs text-blue-600 bg-blue-50 font-medium px-2 py-0.5 rounded-full">หน่วย: set</span>
                                </div>
                                <input type="number" min="0" id="item-1" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 2 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800 text-left">2. สายเครื่องช่วยหายใจ Carina/BN840/Nihon</span>
                                    <span class="text-xs text-blue-600 bg-blue-50 font-medium px-2 py-0.5 rounded-full whitespace-nowrap">หน่วย: set</span>
                                </div>
                                <input type="number" min="0" id="item-2" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 3 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">3. High flow breathing circuit</span>
                                    <span class="text-xs text-blue-600 bg-blue-50 font-medium px-2 py-0.5 rounded-full">หน่วย: set</span>
                                </div>
                                <input type="number" min="0" id="item-3" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 4 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">4. High flow Nasal canula adult</span>
                                    <span class="text-xs text-blue-600 bg-blue-50 font-medium px-2 py-0.5 rounded-full">หน่วย: set</span>
                                </div>
                                <input type="number" min="0" id="item-4" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 5 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">5. Main flow filter</span>
                                    <span class="text-xs text-emerald-600 bg-emerald-50 font-medium px-2 py-0.5 rounded-full">หน่วย: pcs</span>
                                </div>
                                <input type="number" min="0" id="item-5" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 6 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">6. Reusable Bacteria / Virus filter</span>
                                    <span class="text-xs text-emerald-600 bg-emerald-50 font-medium px-2 py-0.5 rounded-full">หน่วย: pcs</span>
                                </div>
                                <input type="number" min="0" id="item-6" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>

                            <!-- Item 7 -->
                            <div class="p-3 bg-slate-50 rounded-xl border border-slate-100 hover:border-blue-200 transition">
                                <div class="flex justify-between items-start mb-1.5">
                                    <span class="text-sm font-semibold text-slate-800">7. Flow sensor C1</span>
                                    <span class="text-xs text-emerald-600 bg-emerald-50 font-medium px-2 py-0.5 rounded-full">หน่วย: pcs</span>
                                </div>
                                <input type="number" min="0" id="item-7" value="0" class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 text-right font-semibold" required>
                            </div>
                        </div>

                        <!-- Submit Button -->
                        <button type="submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-xl shadow-md transition duration-200 flex items-center justify-center space-x-2 mt-4 cursor-pointer">
                            <i class="fa-solid fa-cloud-arrow-up text-lg"></i>
                            <span>บันทึกส่งคลาวด์ออนไลน์</span>
                        </button>
                    </form>
                </div>

                <!-- Backup & Import Card -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-100 p-6">
                    <h3 class="text-sm font-bold text-slate-700 mb-3 flex items-center">
                        <i class="fa-solid fa-database text-slate-500 mr-2"></i>
                        เครื่องมือจัดการฐานข้อมูลสำรอง
                    </h3>
                    <div class="grid grid-cols-2 gap-3">
                        <button id="btn-export-json" class="flex flex-col items-center justify-center p-3 bg-slate-50 hover:bg-slate-100 border border-slate-200 rounded-xl transition cursor-pointer">
                            <i class="fa-solid fa-file-export text-lg text-indigo-500 mb-1"></i>
                            <span class="text-xs font-semibold text-slate-700">ส่งออกไฟล์ JSON</span>
                        </button>
                        <button id="btn-import-trigger" class="flex flex-col items-center justify-center p-3 bg-slate-50 hover:bg-slate-100 border border-slate-200 rounded-xl transition cursor-pointer">
                            <i class="fa-solid fa-file-import text-lg text-emerald-500 mb-1"></i>
                            <span class="text-xs font-semibold text-slate-700">นำเข้าไฟล์ JSON</span>
                        </button>
                    </div>
                    <!-- Hidden File Input -->
                    <input type="file" id="import-file" class="hidden" accept=".json">
                    
                    <button id="btn-mock-data" class="w-full mt-3 py-2 px-3 border border-dashed border-amber-300 hover:bg-amber-50 text-amber-700 rounded-xl transition text-xs font-semibold flex items-center justify-center space-x-1.5 cursor-pointer">
                        <i class="fa-solid fa-vial"></i>
                        <span>ใส่ข้อมูลจำลองออนไลน์สำหรับสาธิต</span>
                    </button>
                </div>

            </section>

            <!-- Right Panel: Summary Dashboard & Charts (7 Columns) -->
            <section class="lg:col-span-7 space-y-6">

                <!-- Quick Stats Section -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex items-center justify-between">
                        <div>
                            <span class="text-xs text-slate-500 font-semibold block uppercase">ยอดรวมอุปกรณ์ชำรุด</span>
                            <span id="stat-total-defective" class="text-3xl font-black text-slate-800 leading-tight">0</span>
                            <span class="text-xs text-slate-400 block mt-1">ทั้งหมดบนคลาวด์</span>
                        </div>
                        <div class="p-3 bg-rose-50 text-rose-500 rounded-xl">
                            <i class="fa-solid fa-dumpster-fire text-2xl"></i>
                        </div>
                    </div>

                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex items-center justify-between">
                        <div>
                            <span class="text-xs text-slate-500 font-semibold block uppercase">เดือนที่ชำรุดมากสุด</span>
                            <span id="stat-peak-month" class="text-lg font-bold text-slate-800 leading-tight block mt-1.5">-</span>
                            <span id="stat-peak-val" class="text-xs text-slate-400 block mt-0.5">0 ชิ้น</span>
                        </div>
                        <div class="p-3 bg-amber-50 text-amber-500 rounded-xl">
                            <i class="fa-solid fa-chart-line text-2xl"></i>
                        </div>
                    </div>

                    <div class="bg-white p-5 rounded-2xl shadow-sm border border-slate-100 flex items-center justify-between">
                        <div>
                            <span class="text-xs text-slate-500 font-semibold block uppercase">อุปกรณ์ที่มีปัญหาหลัก</span>
                            <span id="stat-worst-item" class="text-xs font-bold text-slate-800 leading-tight block mt-1.5 truncate max-w-[130px]">-</span>
                            <span id="stat-worst-val" class="text-xs text-slate-400 block mt-0.5">0 ชิ้น</span>
                        </div>
                        <div class="p-3 bg-blue-50 text-blue-500 rounded-xl">
                            <i class="fa-solid fa-triangle-exclamation text-2xl"></i>
                        </div>
                    </div>
                </div>

                <!-- Charts Display (Tabbed or Split) -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-100 p-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-6">
                        <div>
                            <h2 class="text-lg font-bold text-slate-800 flex items-center">
                                <i class="fa-solid fa-chart-bar text-emerald-500 mr-2"></i>
                                แดชบอร์ดวิเคราะห์คลาวด์ (Cloud Analytics)
                            </h2>
                            <p class="text-xs text-slate-400">อัปเดตอัตโนมัติเมื่อมีคนกรอกเพิ่ม</p>
                        </div>
                        <!-- Chart View Options -->
                        <div class="flex bg-slate-100 p-1 rounded-lg">
                            <button id="view-trend" class="px-3 py-1.5 text-xs font-bold rounded-md bg-white text-slate-800 shadow-sm transition">
                                แนวโน้มรายเดือน
                            </button>
                            <button id="view-distribution" class="px-3 py-1.5 text-xs font-bold rounded-md text-slate-500 hover:text-slate-800 transition">
                                สัดส่วนการชำรุด
                            </button>
                        </div>
                    </div>

                    <div class="relative w-full h-[320px] flex items-center justify-center">
                        <canvas id="analyticsChart" class="w-full h-full"></canvas>
                        <div id="no-chart-data" class="absolute inset-0 bg-white/90 flex flex-col items-center justify-center text-slate-400 space-y-2 hidden">
                            <i class="fa-solid fa-folder-open text-5xl text-slate-300"></i>
                            <span class="text-sm font-medium">ไม่มีข้อมูลที่จะแสดงผล กรุณากรอกบันทึกทางด้านซ้าย</span>
                        </div>
                    </div>
                </div>

                <!-- Historical Table list -->
                <div class="bg-white rounded-2xl shadow-sm border border-slate-100 p-6">
                    <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 mb-4">
                        <div>
                            <h2 class="text-lg font-bold text-slate-800 flex items-center">
                                <i class="fa-solid fa-receipt text-indigo-500 mr-2"></i>
                                รายงานออนไลน์จากทุกผู้ใช้
                            </h2>
                            <p class="text-xs text-slate-400">แสดงผลเรียลไทม์พร้อมระบุชื่อผู้ส่งรายงาน</p>
                        </div>
                        <div class="flex items-center space-x-2">
                            <!-- Download CSV button -->
                            <button id="btn-export-csv" class="bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs py-2 px-3 rounded-lg flex items-center space-x-1 shadow transition cursor-pointer">
                                <i class="fa-solid fa-file-csv"></i>
                                <span>ดาวน์โหลด Excel (CSV)</span>
                            </button>
                        </div>
                    </div>

                    <!-- Filter Control -->
                    <div class="flex flex-col sm:flex-row gap-2 mb-4 bg-slate-50 p-3 rounded-xl border border-slate-100">
                        <div class="flex-1">
                            <input type="text" id="table-search" placeholder="ค้นหาตามเดือน ปี หรือชื่อผู้ส่ง..." class="w-full bg-white rounded-lg border border-slate-200 px-3 py-1.5 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500">
                        </div>
                        <div>
                            <select id="filter-year" class="w-full bg-white rounded-lg border border-slate-200 px-3 py-1.5 text-xs focus:outline-none focus:ring-2 focus:ring-blue-500">
                                <option value="all">แสดงทุกปี</option>
                            </select>
                        </div>
                    </div>

                    <!-- Responsive Table Wrapper -->
                    <div class="overflow-x-auto border border-slate-100 rounded-xl">
                        <table class="w-full text-left border-collapse text-xs">
                            <thead>
                                <tr class="bg-slate-100 text-slate-600 font-bold border-b border-slate-100">
                                    <th class="py-3 px-4">เดือน / ปี (พ.ศ.)</th>
                                    <th class="py-3 px-4">ผู้ส่งรายงาน</th>
                                    <th class="py-3 px-4 text-center">อุปกรณ์ชำรุดรวม</th>
                                    <th class="py-3 px-4">รายการชำรุดมากที่สุด</th>
                                    <th class="py-3 px-4 text-right">จัดการข้อมูล</th>
                                </tr>
                            </thead>
                            <tbody id="report-table-body" class="divide-y divide-slate-100">
                                <!-- Dynamic records inserted here -->
                            </tbody>
                        </table>
                    </div>
                </div>

            </section>
        </div>
    </main>

    <!-- Detailed Modal View for Month -->
    <div id="detail-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center z-50 p-4 hidden">
        <div class="bg-white rounded-2xl w-full max-w-lg shadow-2xl border border-slate-100 overflow-hidden transform scale-95 opacity-0 transition-all duration-300" id="modal-container">
            <div class="bg-blue-600 px-6 py-4 text-white flex justify-between items-center">
                <div>
                    <h3 id="modal-title" class="font-bold text-lg">รายละเอียดความเสียหาย</h3>
                    <p id="modal-subtitle" class="text-xs text-blue-100">ประจำเดือน...</p>
                </div>
                <button onclick="closeModal()" class="text-white/80 hover:text-white hover:bg-white/10 p-2 rounded-full transition cursor-pointer">
                    <i class="fa-solid fa-times text-xl"></i>
                </button>
            </div>
            <div class="p-6">
                <div class="space-y-3" id="modal-list">
                    <!-- Dynamic details -->
                </div>
            </div>
            <div class="bg-slate-50 px-6 py-4 flex justify-end">
                <button onclick="closeModal()" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-xs py-2 px-4 rounded-lg cursor-pointer">
                    ปิดหน้าต่าง
                </button>
            </div>
        </div>
    </div>

    <!-- Confirm Dialog Custom Modal -->
    <div id="confirm-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm flex items-center justify-center z-50 p-4 hidden">
        <div class="bg-white rounded-xl w-full max-w-md shadow-2xl p-6 text-center">
            <i class="fa-solid fa-triangle-exclamation text-amber-500 text-5xl mb-4"></i>
            <h4 id="confirm-title" class="text-lg font-bold text-slate-800 mb-2">ลบรายงานบนคลาวด์</h4>
            <p id="confirm-body" class="text-sm text-slate-500 mb-6">คุณแน่ใจหรือไม่ว่าต้องการลบข้อมูลนี้จากฐานข้อมูลคลาวด์ส่วนกลาง?</p>
            <div class="flex space-x-3 justify-center">
                <button id="confirm-btn-cancel" class="bg-slate-200 hover:bg-slate-300 text-slate-700 font-bold text-xs py-2.5 px-5 rounded-lg cursor-pointer">ยกเลิก</button>
                <button id="confirm-btn-ok" class="bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs py-2.5 px-5 rounded-lg cursor-pointer">ยืนยันการลบ</button>
            </div>
        </div>
    </div>

    <!-- Import & Sync Firebase Engine -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, getDoc, collection, onSnapshot, deleteDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Constants definition
        const EQUIPMENT_LIST = [
            { id: 1, name: "Disposable Breathing Circuit", unit: "set" },
            { id: 2, name: "สายเครื่องช่วยหายใจ Carina/BN840/Nihon", unit: "set" },
            { id: 3, name: "High flow breathing circuit", unit: "set" },
            { id: 4, name: "High flow Nasal canula adult", unit: "set" },
            { id: 5, name: "Main flow filter", unit: "pcs" },
            { id: 6, name: "Reusable Bacteria / Virus filter", unit: "pcs" },
            { id: 7, name: "Flow sensor C1", unit: "pcs" }
        ];

        const MONTHS = [
            "มกราคม", "กุมภาพันธ์", "มีนาคม", "เมษายน", "พฤษภาคม", "มิถุนายน",
            "กรกฎาคม", "สิงหาคม", "กันยายน", "ตุลาคม", "พฤศจิกายน", "ธันวาคม"
        ];

        // State variables
        let reports = [];
        let activeChartType = 'trend'; 
        let chartInstance = null;
        let deleteCandidateId = null;
        let isCloud = false;

        // Firebase State
        let db = null;
        let auth = null;
        let currentUser = null;
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'hospital-defective-equipment';

        // Initialize App
        window.addEventListener('DOMContentLoaded', () => {
            initializeYears();
            initFirebaseAndSync();
            setupEventListeners();
        });

        function initializeYears() {
            const currentYear = new Date().getFullYear(); 
            const thaiYear = currentYear + 543; 
            const yearSelect = document.getElementById('report-year');
            const filterYearSelect = document.getElementById('filter-year');

            for (let i = 0; i < 5; i++) {
                const yearVal = thaiYear - i;
                const opt = document.createElement('option');
                opt.value = yearVal;
                opt.textContent = yearVal;
                yearSelect.appendChild(opt);

                const filterOpt = document.createElement('option');
                filterOpt.value = yearVal;
                filterOpt.textContent = yearVal;
                filterYearSelect.appendChild(filterOpt);
            }
        }

        // Firebase Bootstrapping and Authentication Integration (Follow Rule 3)
        async function initFirebaseAndSync() {
            const cloudBadge = document.getElementById('cloud-status-badge');
            const cloudDot = document.getElementById('cloud-status-dot');
            const cloudText = document.getElementById('cloud-status-text');

            if (typeof __firebase_config !== 'undefined' && __firebase_config) {
                try {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    auth = getAuth(app);
                    db = getFirestore(app);

                    // Perform authentication prior to queries
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }

                    onAuthStateChanged(auth, (user) => {
                        if (user) {
                            currentUser = user;
                            isCloud = true;
                            
                            // UI Update
                            cloudBadge.className = "text-xs bg-emerald-700/50 px-3 py-1.5 rounded-full border border-emerald-500/50 flex items-center space-x-1.5";
                            cloudDot.className = "relative inline-flex rounded-full h-2.5 w-2.5 bg-emerald-500";
                            cloudText.textContent = "เชื่อมต่อคลาวด์ออนไลน์แล้ว";

                            // Establish real-time sync
                            subscribeToFirestore();
                        } else {
                            fallbackToLocalStorage();
                        }
                    });

                } catch (e) {
                    console.error("Firebase init failed:", e);
                    fallbackToLocalStorage();
                }
            } else {
                fallbackToLocalStorage();
            }
        }

        function fallbackToLocalStorage() {
            isCloud = false;
            const cloudBadge = document.getElementById('cloud-status-badge');
            const cloudDot = document.getElementById('cloud-status-dot');
            const cloudText = document.getElementById('cloud-status-text');

            cloudBadge.className = "text-xs bg-amber-700/50 px-3 py-1.5 rounded-full border border-amber-500/50 flex items-center space-x-1.5";
            cloudDot.className = "relative inline-flex rounded-full h-2.5 w-2.5 bg-amber-500";
            cloudText.textContent = "โหมดออฟไลน์ (เซฟในเครื่อง)";

            loadLocalReports();
            updateDashboard();
        }

        // Subscribe to Firestore (Rule 1 & Rule 2 compliance)
        function subscribeToFirestore() {
            if (!currentUser || !db) return;

            // Strict collection path for public workspace sharing
            const collectionRef = collection(db, 'artifacts', appId, 'public', 'data', 'equipment_reports');

            onSnapshot(collectionRef, (snapshot) => {
                const cloudReports = [];
                snapshot.forEach((doc) => {
                    cloudReports.push(doc.data());
                });
                reports = cloudReports;
                updateDashboard();
            }, (error) => {
                console.error("Firestore sync error:", error);
                showToast("การซิงค์ข้อมูลล้มเหลว");
            });
        }

        function loadLocalReports() {
            const raw = localStorage.getItem('equipment_reports');
            if (raw) {
                try { reports = JSON.parse(raw); } catch (e) { reports = []; }
            } else {
                reports = [];
            }
        }

        async function saveReportData(newReport) {
            if (isCloud && db && currentUser) {
                try {
                    // Save to Firestore central path
                    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'equipment_reports', newReport.id);
                    await setDoc(docRef, newReport);
                    showToast(`บันทึกคลาวด์ของเดือน ${MONTHS[newReport.month - 1]} สำเร็จ`);
                } catch (e) {
                    console.error(e);
                    showToast("ไม่สามารถอัปโหลดข้อมูลไปยังคลาวด์ได้");
                }
            } else {
                // Save locally
                const existingIndex = reports.findIndex(r => r.id === newReport.id);
                if (existingIndex > -1) {
                    reports[existingIndex] = newReport;
                } else {
                    reports.push(newReport);
                }
                localStorage.setItem('equipment_reports', JSON.stringify(reports));
                showToast(`บันทึกข้อมูลของเดือน ${MONTHS[newReport.month - 1]} ลงในเครื่องเรียบร้อย`);
                updateDashboard();
            }
        }

        // Action Handlers
        function setupEventListeners() {
            const form = document.getElementById('report-form');
            form.addEventListener('submit', (e) => {
                e.preventDefault();
                submitReport();
            });

            // Search inputs
            document.getElementById('table-search').addEventListener('input', updateTable);
            document.getElementById('filter-year').addEventListener('change', updateTable);

            // Chart Swapping controls
            const btnTrend = document.getElementById('view-trend');
            const btnDist = document.getElementById('view-distribution');

            btnTrend.addEventListener('click', () => {
                activeChartType = 'trend';
                btnTrend.className = "px-3 py-1.5 text-xs font-bold rounded-md bg-white text-slate-800 shadow-sm transition";
                btnDist.className = "px-3 py-1.5 text-xs font-bold rounded-md text-slate-500 hover:text-slate-800 transition";
                renderChart();
            });

            btnDist.addEventListener('click', () => {
                activeChartType = 'dist';
                btnDist.className = "px-3 py-1.5 text-xs font-bold rounded-md bg-white text-slate-800 shadow-sm transition";
                btnTrend.className = "px-3 py-1.5 text-xs font-bold rounded-md text-slate-500 hover:text-slate-800 transition";
                renderChart();
            });

            // Storage actions
            document.getElementById('btn-export-json').addEventListener('click', exportToJSON);
            document.getElementById('btn-import-trigger').addEventListener('click', () => {
                document.getElementById('import-file').click();
            });
            document.getElementById('import-file').addEventListener('change', importFromJSON);
            document.getElementById('btn-export-csv').addEventListener('click', exportToCSV);
            document.getElementById('btn-mock-data').addEventListener('click', injectMockData);

            // Custom Confirm modal close & action
            document.getElementById('confirm-btn-cancel').addEventListener('click', () => {
                document.getElementById('confirm-modal').classList.add('hidden');
            });

            document.getElementById('confirm-btn-ok').addEventListener('click', async () => {
                if (deleteCandidateId) {
                    if (isCloud && db && currentUser) {
                        try {
                            const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'equipment_reports', deleteCandidateId);
                            await deleteDoc(docRef);
                            showToast('ลบรายงานออกจากระบบคลาวด์แล้ว');
                        } catch (e) {
                            showToast('เกิดข้อผิดพลาดในการลบจากคลาวด์');
                        }
                    } else {
                        reports = reports.filter(r => r.id !== deleteCandidateId);
                        localStorage.setItem('equipment_reports', JSON.stringify(reports));
                        showToast('ลบรายการในเครื่องเรียบร้อย');
                        updateDashboard();
                    }
                }
                document.getElementById('confirm-modal').classList.add('hidden');
                deleteCandidateId = null;
            });
        }

        // Submission
        function submitReport() {
            const reporter = document.getElementById('reporter-name').value.trim();
            const month = parseInt(document.getElementById('report-month').value);
            const year = parseInt(document.getElementById('report-year').value);
            const reportId = `${year}-${month}`;

            const counts = {};
            let monthlyTotal = 0;
            EQUIPMENT_LIST.forEach(item => {
                const val = parseInt(document.getElementById(`item-${item.id}`).value) || 0;
                counts[item.id] = val;
                monthlyTotal += val;
            });

            const newReport = {
                id: reportId,
                reporter: reporter || 'ไม่ระบุชื่อ',
                month: month,
                year: year,
                data: counts,
                total: monthlyTotal,
                timestamp: Date.now()
            };

            saveReportData(newReport);

            // Clear item count inputs
            EQUIPMENT_LIST.forEach(item => {
                document.getElementById(`item-${item.id}`).value = "0";
            });
        }

        // Global function attachments
        window.confirmDelete = function(id) {
            deleteCandidateId = id;
            const target = reports.find(r => r.id === id);
            document.getElementById('confirm-body').innerHTML = `คุณแน่ใจหรือไม่ว่าต้องการลบข้อมูลรายงานประจำเดือน <strong>${MONTHS[target.month - 1]} ${target.year}</strong>? การกระทำนี้จะมีผลกับทุกคนที่เข้ามาใช้งาน`;
            document.getElementById('confirm-modal').classList.remove('hidden');
        };

        window.viewReportDetail = function(id) {
            const report = reports.find(r => r.id === id);
            if (!report) return;

            document.getElementById('modal-title').textContent = `รายงานความเสียหายอุปกรณ์`;
            document.getElementById('modal-subtitle').textContent = `ประจำเดือน ${MONTHS[report.month - 1]} ${report.year} (ผู้บันทึก: ${report.reporter || 'ไม่ระบุชื่อ'})`;

            const list = document.getElementById('modal-list');
            list.innerHTML = '';

            EQUIPMENT_LIST.forEach(item => {
                const count = report.data[item.id] || 0;
                const percent = report.total > 0 ? Math.round((count / report.total) * 100) : 0;
                
                const itemDiv = document.createElement('div');
                itemDiv.className = "flex items-center justify-between p-3 bg-slate-50 rounded-xl border border-slate-100";
                itemDiv.innerHTML = `
                    <div class="space-y-1 max-w-[70%]">
                        <span class="text-xs font-semibold text-slate-800 block leading-tight">${item.name}</span>
                        <div class="flex items-center space-x-2">
                            <span class="text-[10px] bg-slate-200 text-slate-600 px-1.5 py-0.5 rounded">${item.unit}</span>
                            ${count > 0 ? `<span class="text-[10px] bg-rose-50 text-rose-600 px-1.5 py-0.5 rounded font-bold">${percent}% ของยอดชำรุด</span>` : ''}
                        </div>
                    </div>
                    <div class="text-right">
                        <span class="text-lg font-black ${count > 0 ? 'text-rose-600' : 'text-slate-400'}">${count.toLocaleString()}</span>
                    </div>
                `;
                list.appendChild(itemDiv);
            });

            const modal = document.getElementById('detail-modal');
            const container = document.getElementById('modal-container');
            
            modal.classList.remove('hidden');
            setTimeout(() => {
                container.classList.remove('scale-95', 'opacity-0');
                container.classList.add('scale-100', 'opacity-100');
            }, 10);
        };

        window.closeModal = function() {
            const modal = document.getElementById('detail-modal');
            const container = document.getElementById('modal-container');
            
            container.classList.remove('scale-100', 'opacity-100');
            container.classList.add('scale-95', 'opacity-0');
            setTimeout(() => {
                modal.classList.add('hidden');
            }, 300);
        };

        window.editReport = function(id) {
            const report = reports.find(r => r.id === id);
            if (!report) return;

            document.getElementById('reporter-name').value = report.reporter || '';
            document.getElementById('report-month').value = report.month;
            document.getElementById('report-year').value = report.year;

            EQUIPMENT_LIST.forEach(item => {
                document.getElementById(`item-${item.id}`).value = report.data[item.id] || 0;
            });

            document.getElementById(`item-1`).focus();
            window.scrollTo({ top: 0, behavior: 'smooth' });
            showToast(`โหลดประวัติของเดือน ${MONTHS[report.month - 1]} ${report.year} เข้าแบบฟอร์มแล้ว สามารถแก้ไขและกดยืนยันบันทึกเพื่อบันทึกทับได้`);
        };

        // Redraw functions
        function updateDashboard() {
            updateStats();
            updateTable();
            renderChart();
        }

        function updateStats() {
            if (reports.length === 0) {
                document.getElementById('stat-total-defective').textContent = '0';
                document.getElementById('stat-peak-month').textContent = '-';
                document.getElementById('stat-peak-val').textContent = '0 ชิ้น';
                document.getElementById('stat-worst-item').textContent = '-';
                document.getElementById('stat-worst-val').textContent = '0 ชิ้น';
                return;
            }

            const sumTotal = reports.reduce((acc, curr) => acc + curr.total, 0);
            document.getElementById('stat-total-defective').textContent = sumTotal.toLocaleString();

            const peakReport = [...reports].sort((a, b) => b.total - a.total)[0];
            if (peakReport) {
                document.getElementById('stat-peak-month').textContent = `${MONTHS[peakReport.month - 1]} ${peakReport.year}`;
                document.getElementById('stat-peak-val').textContent = `${peakReport.total.toLocaleString()} ชิ้น`;
            }

            const totalByDevice = {};
            EQUIPMENT_LIST.forEach(item => totalByDevice[item.id] = 0);

            reports.forEach(report => {
                EQUIPMENT_LIST.forEach(item => {
                    totalByDevice[item.id] += (report.data[item.id] || 0);
                });
            });

            let worstId = null;
            let worstSum = -1;
            EQUIPMENT_LIST.forEach(item => {
                if (totalByDevice[item.id] > worstSum) {
                    worstSum = totalByDevice[item.id];
                    worstId = item.id;
                }
            });

            if (worstId !== null && worstSum > 0) {
                const targetDevice = EQUIPMENT_LIST.find(e => e.id === worstId);
                document.getElementById('stat-worst-item').textContent = targetDevice.name;
                document.getElementById('stat-worst-item').title = targetDevice.name;
                document.getElementById('stat-worst-val').textContent = `${worstSum.toLocaleString()} ${targetDevice.unit}`;
            } else {
                document.getElementById('stat-worst-item').textContent = '-';
                document.getElementById('stat-worst-val').textContent = '0 ชิ้น';
            }
        }

        function updateTable() {
            const body = document.getElementById('report-table-body');
            const search = document.getElementById('table-search').value.toLowerCase();
            const yearFilter = document.getElementById('filter-year').value;

            body.innerHTML = '';

            const sortedReports = [...reports].sort((a, b) => {
                if (a.year !== b.year) return b.year - a.year;
                return b.month - a.month;
            });

            const filtered = sortedReports.filter(r => {
                const monthName = MONTHS[r.month - 1].toLowerCase();
                const reporterName = (r.reporter || '').toLowerCase();
                const matchesSearch = monthName.includes(search) || r.year.toString().includes(search) || reporterName.includes(search);
                const matchesYear = yearFilter === 'all' || r.year.toString() === yearFilter;
                return matchesSearch && matchesYear;
            });

            if (filtered.length === 0) {
                body.innerHTML = `
                    <tr>
                        <td colspan="5" class="py-6 text-center text-slate-400">
                            <i class="fa-solid fa-clipboard-list text-3xl mb-1 block"></i>
                            ไม่มีข้อมูลในระบบ หรือไม่พบผลลัพธ์การค้นหา
                        </td>
                    </tr>
                `;
                return;
            }

            filtered.forEach(report => {
                let maxDefectItemName = '-';
                let maxDefectCount = 0;
                let maxUnit = '';

                EQUIPMENT_LIST.forEach(item => {
                    const cnt = report.data[item.id] || 0;
                    if (cnt > maxDefectCount) {
                        maxDefectCount = cnt;
                        maxDefectItemName = item.name;
                        maxUnit = item.unit;
                    }
                });

                const tr = document.createElement('tr');
                tr.className = "hover:bg-slate-50 transition border-b border-slate-100";
                tr.innerHTML = `
                    <td class="py-3.5 px-4 font-semibold text-slate-800">
                        ${MONTHS[report.month - 1]} ${report.year}
                    </td>
                    <td class="py-3.5 px-4 text-slate-600 font-medium">
                        <span class="inline-flex items-center px-2 py-0.5 rounded-full text-xs font-semibold bg-slate-100 text-slate-800">
                            <i class="fa-solid fa-circle-user text-slate-400 mr-1.5"></i>
                            ${report.reporter || 'ไม่ระบุ'}
                        </span>
                    </td>
                    <td class="py-3.5 px-4 text-center font-bold text-slate-700">
                        ${report.total.toLocaleString()} ชิ้น
                    </td>
                    <td class="py-3.5 px-4 text-slate-500">
                        ${maxDefectCount > 0 ? `<span class="bg-rose-50 text-rose-700 text-[10px] font-bold px-2 py-0.5 rounded-full mr-1.5">${maxDefectCount} ${maxUnit}</span> ${maxDefectItemName}` : '- ไม่มีชำรุด -'}
                    </td>
                    <td class="py-3.5 px-4 text-right space-x-1 whitespace-nowrap">
                        <button onclick="viewReportDetail('${report.id}')" class="bg-blue-50 text-blue-600 hover:bg-blue-100 font-semibold p-1.5 rounded-md text-xs transition inline-flex items-center justify-center cursor-pointer" title="ดูรายละเอียด">
                            <i class="fa-solid fa-eye text-sm px-0.5"></i>
                        </button>
                        <button onclick="editReport('${report.id}')" class="bg-indigo-50 text-indigo-600 hover:bg-indigo-100 font-semibold p-1.5 rounded-md text-xs transition inline-flex items-center justify-center cursor-pointer" title="แก้ไข">
                            <i class="fa-solid fa-pen text-sm px-0.5"></i>
                        </button>
                        <button onclick="confirmDelete('${report.id}')" class="bg-rose-50 text-rose-600 hover:bg-rose-100 font-semibold p-1.5 rounded-md text-xs transition inline-flex items-center justify-center cursor-pointer" title="ลบ">
                            <i class="fa-solid fa-trash-can text-sm px-0.5"></i>
                        </button>
                    </td>
                `;
                body.appendChild(tr);
            });
        }

        function renderChart() {
            const chartDom = document.getElementById('analyticsChart');
            const placeholder = document.getElementById('no-chart-data');

            if (reports.length === 0) {
                placeholder.classList.remove('hidden');
                if (chartInstance) {
                    chartInstance.destroy();
                    chartInstance = null;
                }
                return;
            } else {
                placeholder.classList.add('hidden');
            }

            const sorted = [...reports].sort((a, b) => {
                if (a.year !== b.year) return a.year - b.year;
                return a.month - b.month;
            });

            const chartSubset = sorted.slice(-8);
            const labels = chartSubset.map(r => `${MONTHS[r.month - 1].substring(0, 5)}. ${r.year.toString().slice(-2)}`);

            if (chartInstance) {
                chartInstance.destroy();
            }

            if (activeChartType === 'trend') {
                const datasets = EQUIPMENT_LIST.map((item, idx) => {
                    const colors = [
                        '#3b82f6', '#ef4444', '#f59e0b', '#10b981', '#8b5cf6', '#ec4899', '#64748b'
                    ];

                    return {
                        label: item.name,
                        data: chartSubset.map(r => r.data[item.id] || 0),
                        borderColor: colors[idx % colors.length],
                        backgroundColor: colors[idx % colors.length] + '20',
                        tension: 0.2,
                        borderWidth: 2,
                        fill: false
                    };
                });

                chartInstance = new Chart(chartDom, {
                    type: 'line',
                    data: { labels: labels, datasets: datasets },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                display: true,
                                position: 'bottom',
                                labels: { boxWidth: 10, font: { family: 'Sarabun', size: 9 } }
                            }
                        },
                        scales: {
                            y: { beginAtZero: true, ticks: { font: { family: 'Sarabun' } } },
                            x: { ticks: { font: { family: 'Sarabun' } } }
                        }
                    }
                });

            } else {
                const aggregates = EQUIPMENT_LIST.map(item => {
                    return {
                        name: item.name,
                        val: reports.reduce((acc, curr) => acc + (curr.data[item.id] || 0), 0)
                    };
                });

                chartInstance = new Chart(chartDom, {
                    type: 'doughnut',
                    data: {
                        labels: aggregates.map(a => a.name),
                        datasets: [{
                            data: aggregates.map(a => a.val),
                            backgroundColor: [
                                '#3b82f6', '#ef4444', '#f59e0b', '#10b981', '#8b5cf6', '#ec4899', '#64748b'
                            ],
                            borderWidth: 1
                        }]
                    },
                    options: {
                        responsive: true,
                        maintainAspectRatio: false,
                        plugins: {
                            legend: {
                                display: true,
                                position: 'bottom',
                                labels: { boxWidth: 10, font: { family: 'Sarabun', size: 9 } }
                            }
                        }
                    }
                });
            }
        }

        // Import & Export utilities
        function exportToJSON() {
            if (reports.length === 0) {
                showToast("ไม่มีข้อมูลรายงานที่จะส่งออก");
                return;
            }
            const dataStr = JSON.stringify(reports, null, 2);
            const blob = new Blob([dataStr], { type: "application/json" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = `defective_equipment_report_${new Date().toISOString().slice(0, 10)}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast("ส่งออกไฟล์สำรอง JSON สำเร็จ");
        }

        async function importFromJSON(event) {
            const file = event.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = async function(e) {
                try {
                    const parsed = JSON.parse(e.target.result);
                    if (Array.isArray(parsed)) {
                        for (const report of parsed) {
                            await saveReportData(report);
                        }
                        showToast("นำเข้าชุดข้อมูลรายงานเข้าสู่ฐานข้อมูลสำเร็จเรียบร้อย");
                        document.getElementById('import-file').value = '';
                    } else {
                        showToast("โครงสร้างไฟล์อัปโหลดไม่ถูกต้อง");
                    }
                } catch (err) {
                    showToast("ไม่สามารถอ่านไฟล์ JSON ได้");
                }
            };
            reader.readAsText(file);
        }

        function exportToCSV() {
            if (reports.length === 0) {
                showToast("ไม่มีข้อมูลให้ดาวน์โหลด");
                return;
            }

            let csvContent = "\uFEFF";
            csvContent += "ปี (พ.ศ.),เดือน,ผู้บันทึก,";
            csvContent += EQUIPMENT_LIST.map(e => `"${e.name} (${e.unit})"`).join(",") + ",รวมยอดชำรุด\n";

            const sorted = [...reports].sort((a, b) => {
                if (a.year !== b.year) return b.year - a.year;
                return b.month - a.month;
            });

            sorted.forEach(r => {
                const row = [
                    r.year,
                    `"${MONTHS[r.month - 1]}"`,
                    `"${r.reporter || 'ไม่ระบุ'}"`,
                    ...EQUIPMENT_LIST.map(item => r.data[item.id] || 0),
                    r.total
                ];
                csvContent += row.join(",") + "\n";
            });

            const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
            const url = URL.createObjectURL(blob);
            const a = document.createElement("a");
            a.href = url;
            a.download = `รายงานอุปกรณ์ชำรุดรายเดือน_export_${new Date().getFullYear() + 543}.csv`;
            a.click();
            URL.revokeObjectURL(url);
            showToast("ดาวน์โหลดรายงานความเสียหาย CSV เรียบร้อย");
        }

        // Insert Dummy Sandbox Data
        async function injectMockData() {
            const currentYear = new Date().getFullYear() + 543;
            const mockReports = [
                {
                    id: `${currentYear}-1`,
                    reporter: 'ห้องคลอด',
                    month: 1,
                    year: currentYear,
                    data: { 1: 5, 2: 12, 3: 4, 4: 8, 5: 15, 6: 22, 7: 3 },
                    total: 69,
                    timestamp: Date.now() - 5000000
                },
                {
                    id: `${currentYear}-2`,
                    reporter: 'แผนกฉุกเฉิน (ER)',
                    month: 2,
                    year: currentYear,
                    data: { 1: 3, 2: 8, 3: 2, 4: 5, 5: 10, 6: 18, 7: 1 },
                    total: 47,
                    timestamp: Date.now() - 4000000
                },
                {
                    id: `${currentYear}-3`,
                    reporter: 'ผู้ป่วยหนัก (ICU)',
                    month: 3,
                    year: currentYear,
                    data: { 1: 8, 2: 15, 3: 6, 4: 12, 5: 25, 6: 30, 7: 6 },
                    total: 102,
                    timestamp: Date.now() - 3000000
                },
                {
                    id: `${currentYear}-4`,
                    reporter: 'หอผู้ป่วยชาย',
                    month: 4,
                    year: currentYear,
                    data: { 1: 4, 2: 10, 3: 3, 4: 7, 5: 12, 6: 15, 7: 4 },
                    total: 55,
                    timestamp: Date.now() - 2000000
                },
                {
                    id: `${currentYear}-5`,
                    reporter: 'หอผู้ป่วยหญิง',
                    month: 5,
                    year: currentYear,
                    data: { 1: 6, 2: 9, 3: 5, 4: 11, 5: 18, 6: 25, 7: 5 },
                    total: 79,
                    timestamp: Date.now() - 1000000
                }
            ];

            for (const report of mockReports) {
                await saveReportData(report);
            }
            showToast("สร้างข้อมูลรายงานจำลองส่งเข้าสู่ระบบแล้ว");
        }

        function showToast(message) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = message;
            toast.classList.remove('hidden', 'translate-y-5', 'opacity-0');
            toast.classList.add('flex');
            
            setTimeout(() => {
                toast.classList.add('translate-y-5', 'opacity-0');
                setTimeout(() => {
                    toast.classList.add('hidden');
                    toast.classList.remove('translate-y-5', 'opacity-0');
                }, 300);
            }, 3000);
        }
    </script>
</body>
</html>
