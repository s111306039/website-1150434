<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>臺北市政府警察局</title>
    <!-- 載入 Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- 載入 Font Awesome 圖示 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- 載入 Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;700;900&family=JetBrains+Mono:wght@400;600;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans TC"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    }
                }
            }
        }
    </script>

    <style>
        * { box-sizing: border-box; user-select: none; -webkit-user-select: none; }
        body, html { margin: 0; padding: 0; width: 100%; height: 100%; overflow: hidden; background: #070b14; }

        /* 擬真警用夜間科技桌布 */
        .desktop-wallpaper {
            background:
                radial-gradient(circle at 75% 25%, rgba(14, 116, 144, 0.28) 0%, transparent 45%),
                radial-gradient(circle at 20% 80%, rgba(30, 58, 138, 0.32) 0%, transparent 50%),
                linear-gradient(135deg, #070c17 0%, #0d1526 50%, #0a101d 100%);
            position: relative;
        }
        .desktop-wallpaper::before {
            content: "";
            position: absolute;
            inset: 0;
            background-image:
                linear-gradient(rgba(56, 189, 248, 0.04) 1px, transparent 1px),
                linear-gradient(90deg, rgba(56, 189, 248, 0.04) 1px, transparent 1px);
            background-size: 40px 40px;
            pointer-events: none;
        }

        /* 桌面圖示樣式 */
        .desktop-icon {
            width: 96px;
            padding: 8px 4px;
            border-radius: 6px;
            border: 1px solid transparent;
            cursor: pointer;
            transition: background 0.12s, border-color 0.12s;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }
        .desktop-icon:hover {
            background: rgba(56, 189, 248, 0.15);
            border-color: rgba(56, 189, 248, 0.4);
        }
        .desktop-icon:active {
            background: rgba(56, 189, 248, 0.28);
        }
        .desktop-icon span {
            text-shadow: 0 1px 3px rgba(0, 0, 0, 0.95), 0 0 6px rgba(0, 0, 0, 0.8);
            line-height: 1.25;
        }

        /* Windows 視窗陰影與樣式 */
        .os-window {
            position: absolute;
            background: #111827;
            border: 1px solid #334155;
            border-radius: 8px;
            box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75), 0 0 0 1px rgba(255,255,255,0.04);
            display: flex;
            flex-direction: column;
            overflow: hidden;
            min-width: 300px;
            min-height: 200px;
        }
        .os-window.minimized { display: none !important; }
        .os-window.maximized {
            top: 32px !important;
            left: 0 !important;
            width: 100% !important;
            height: calc(100% - 80px) !important;
            border-radius: 0;
        }
        .win-titlebar {
            background: #0f172a;
            border-bottom: 1px solid #1e293b;
            height: 36px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-left: 12px;
            cursor: move;
            flex-shrink: 0;
        }
        .win-controls button {
            width: 42px;
            height: 35px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            color: #cbd5e1;
            transition: background 0.15s;
        }
        .win-controls button:hover { background: #334155; color: #fff; }
        .win-controls button.btn-close:hover { background: #dc2626; color: #fff; }

        /* 捲軸美化 */
        .allow-select { user-select: text; -webkit-user-select: text; }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #0f172a; }
        ::-webkit-scrollbar-thumb { background: #334155; border-radius: 3px; }
        ::-webkit-scrollbar-thumb:hover { background: #0ea5e9; }

        /* 監視器掃描線與雜訊感 */
        .cctv-overlay {
            background: repeating-linear-gradient(
                0deg,
                rgba(0, 0, 0, 0.16),
                rgba(0, 0, 0, 0.16) 1px,
                transparent 1px,
                transparent 3px
            );
            pointer-events: none;
        }
        /* 真實監視器微弱色偏與暗角 */
        .cctv-vignette {
            box-shadow: inset 0 0 60px rgba(0, 0, 0, 0.85);
            pointer-events: none;
        }
        /* 衛星底圖微調：強化真實空拍色調與對比 */
        .satellite-photo-bg {
            filter: contrast(1.08) saturate(0.88) brightness(0.82);
        }

        /* 路線動畫 */
        @keyframes dash-flow { to { stroke-dashoffset: -40; } }
        .route-animated { stroke-dasharray: 12 8; animation: dash-flow 1.2s linear infinite; }
        @keyframes pulse-ring {
            0% { transform: scale(0.8); opacity: 0.9; }
            100% { transform: scale(2.0); opacity: 0; }
        }
        .pulse-node { transform-box: fill-box; transform-origin: center; animation: pulse-ring 1.8s infinite; }

        .map-node { cursor: pointer; transition: filter 0.15s ease, opacity 0.15s ease; }
        .map-node:hover { filter: brightness(1.25) drop-shadow(0 0 6px rgba(255, 255, 255, 0.55)); }
        #map-container { touch-action: none; cursor: grab; background: #0f1715; }
        #map-container:active { cursor: grabbing; }
    </style>
</head>
<body class="font-sans text-slate-200">

    <!-- ==================== 頂部系統狀態列 ==================== -->
    <div id="top-status-bar" class="fixed top-0 left-0 right-0 h-8 bg-slate-950/90 border-b border-cyan-500/30 backdrop-blur-md z-[900] px-4 flex items-center justify-between text-xs font-mono">
        <div class="flex items-center gap-3 overflow-hidden whitespace-nowrap">
            <span class="text-cyan-400 font-bold flex items-center gap-1.5">
                <i class="fa-solid fa-shield-halved"></i> 臺北市政府警察局｜刑事鑑識中心
            </span>
            <span class="hidden sm:inline text-slate-600">|</span>
            <span class="hidden sm:inline text-slate-300">案件編號：<strong class="text-amber-400">CASE-2208</strong></span>
            <span class="hidden md:inline text-slate-600">|</span>
            <span class="hidden md:inline text-slate-300">案件名稱：<strong class="text-white">微光工作室失蹤案</strong></span>
        </div>
        <div class="flex items-center gap-2 shrink-0">
            <span class="w-2 h-2 rounded-full bg-red-500 animate-pulse"></span>
            <span class="text-red-300 font-bold">系統狀態：調查中</span>
        </div>
    </div>

    <!-- ==================== 桌面區域 ==================== -->
    <div id="desktop" class="desktop-wallpaper fixed inset-0 top-8 bottom-12 overflow-hidden">

        <!-- 桌面中央浮水印 -->
        <div class="pointer-events-none absolute inset-0 flex flex-col items-center justify-center opacity-[0.06] select-none">
            <i class="fa-solid fa-fingerprint text-[180px] text-cyan-300 mb-4"></i>
            <div class="text-3xl md:text-5xl font-black tracking-[0.25em] text-white">CRIMINAL FORENSICS</div>
            <div class="text-lg font-mono tracking-widest mt-2 text-cyan-200">TAIPEI CITY POLICE DEPARTMENT</div>
        </div>

        <!-- 左側桌面圖示欄（主要證物 + 其他案件資料夾） -->
        <div class="relative z-10 p-3 grid grid-flow-col grid-rows-5 sm:grid-rows-6 gap-x-2 gap-y-2 w-fit">
            
            <!-- 1. 主要案件資料夾 -->
            <div class="desktop-icon" ondblclick="openWindow('win-case-2208')" onclick="selectIcon(this)" data-win="win-case-2208">
                <i class="fa-solid fa-folder-open text-4xl text-amber-400 drop-shadow"></i>
                <span class="text-[11px] text-center text-white font-medium break-all">CASE-2208｜微光工作室失蹤案</span>
            </div>

            <!-- 2. 錄音檔 -->
            <div class="desktop-icon" ondblclick="openWindow('win-audio')" onclick="selectIcon(this)" data-win="win-audio">
                <div class="relative">
                    <i class="fa-solid fa-file-audio text-4xl text-cyan-400 drop-shadow"></i>
                    <span class="absolute -bottom-1 -right-2 text-[9px] bg-cyan-900 text-cyan-200 border border-cyan-500 px-1 rounded font-mono">MP3</span>
                </div>
                <span class="text-[11px] text-center text-white font-medium break-all">VOICE-2208_被害人求救錄音.mp3</span>
            </div>

            <!-- 3. 監視器 1 -->
            <div class="desktop-icon" ondblclick="openWindow('win-cctv1')" onclick="selectIcon(this)" data-win="win-cctv1">
                <div class="relative">
                    <i class="fa-solid fa-video text-4xl text-emerald-400 drop-shadow"></i>
                    <span class="absolute -bottom-1 -right-2 text-[9px] bg-emerald-900 text-emerald-200 border border-emerald-500 px-1 rounded font-mono">MP4</span>
                </div>
                <span class="text-[11px] text-center text-white font-medium break-all">CCTV-01_光復西路.mp4</span>
            </div>

            <!-- 4. 監視器 2 -->
            <div class="desktop-icon" ondblclick="openWindow('win-cctv2')" onclick="selectIcon(this)" data-win="win-cctv2">
                <div class="relative">
                    <i class="fa-solid fa-video text-4xl text-emerald-400 drop-shadow"></i>
                    <span class="absolute -bottom-1 -right-2 text-[9px] bg-emerald-900 text-emerald-200 border border-emerald-500 px-1 rounded font-mono">MP4</span>
                </div>
                <span class="text-[11px] text-center text-white font-medium break-all">CCTV-02_河堤南路.mp4</span>
            </div>

            <!-- 5. 地圖 APP -->
            <div class="desktop-icon" ondblclick="openWindow('win-map')" onclick="selectIcon(this)" data-win="win-map">
                <div class="relative">
                    <i class="fa-solid fa-map-location-dot text-4xl text-sky-400 drop-shadow"></i>
                    <span class="absolute -bottom-1 -right-2 text-[9px] bg-blue-900 text-sky-200 border border-sky-400 px-1 rounded font-mono">APP</span>
                </div>
                <span class="text-[11px] text-center text-white font-medium">MAP-TRACK｜區域道路追蹤系統</span>
            </div>

            <!-- 6~10. 五個其他案件資料夾 -->
            <div class="desktop-icon" ondblclick="openOtherCase('CASE-2201')" onclick="selectIcon(this)">
                <i class="fa-solid fa-folder text-4xl text-yellow-500/85 drop-shadow"></i>
                <span class="text-[11px] text-center text-slate-200 font-medium">CASE-2201｜信義區珠寶失竊案</span>
            </div>
            <div class="desktop-icon" ondblclick="openOtherCase('CASE-2203')" onclick="selectIcon(this)">
                <i class="fa-solid fa-folder text-4xl text-yellow-500/85 drop-shadow"></i>
                <span class="text-[11px] text-center text-slate-200 font-medium">CASE-2203｜大安區住宅竊盜案</span>
            </div>
            <div class="desktop-icon" ondblclick="openOtherCase('CASE-2205')" onclick="selectIcon(this)">
                <i class="fa-solid fa-folder text-4xl text-yellow-500/85 drop-shadow"></i>
                <span class="text-[11px] text-center text-slate-200 font-medium">CASE-2205｜中山區車輛失竊案</span>
            </div>
            <div class="desktop-icon" ondblclick="openOtherCase('CASE-2206')" onclick="selectIcon(this)">
                <i class="fa-solid fa-folder text-4xl text-yellow-500/85 drop-shadow"></i>
                <span class="text-[11px] text-center text-slate-200 font-medium">CASE-2206｜萬華區不明縱火案</span>
            </div>
            <div class="desktop-icon" ondblclick="openOtherCase('CASE-2207')" onclick="selectIcon(this)">
                <i class="fa-solid fa-folder text-4xl text-yellow-500/85 drop-shadow"></i>
                <span class="text-[11px] text-center text-slate-200 font-medium">CASE-2207｜松山區人口失蹤案</span>
            </div>
        </div>

        <!-- ==================== 視窗 1：主要案件資料夾 CASE-2208 ==================== -->
        <div id="win-case-2208" class="os-window hidden" style="top: 60px; left: 160px; width: 520px; height: 390px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-case-2208')" ontouchstart="startDrag(event, 'win-case-2208')">
                <div class="flex items-center gap-2 text-xs font-bold text-amber-300">
                    <i class="fa-solid fa-folder-open"></i> CASE-2208｜微光工作室失蹤案 - 檔案總管
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-case-2208')" title="縮小"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="toggleMaximize('win-case-2208')" title="最大化"><i class="fa-regular fa-square text-xs"></i></button>
                    <button onclick="closeWindow('win-case-2208')" class="btn-close" title="關閉"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>
            <div class="p-4 flex-1 overflow-y-auto space-y-4 bg-slate-900/95 allow-select text-sm">
                <div class="border-l-4 border-amber-400 pl-3">
                    <div class="text-xs font-mono text-slate-400">案件編號：CASE-2208｜狀態：偵查中</div>
                    <h2 class="text-lg font-bold text-white">微光工作室失蹤案｜調查簡報</h2>
                </div>
                <div class="bg-slate-950/80 border border-slate-800 rounded-lg p-3.5 space-y-2 leading-relaxed text-slate-300">
                    <p>警方已鎖定嫌疑犯駕駛一輛銀色掀背車，於昨晚 22:05 從東邊的「微光工作室」往西郊方向離開。</p>
                    <p>鑑識科已將還原的求救錄音檔、兩處關鍵路口監視器畫面及區域追蹤地圖置於桌面，請比對所有證物，鎖定嫌疑車輛最後停靠的案發現場。</p>
                </div>
                <div class="grid grid-cols-2 gap-2 text-xs">
                    <button onclick="openWindow('win-audio')" class="p-2.5 bg-slate-800 hover:bg-slate-700 rounded border border-slate-700 flex items-center gap-2 text-left transition">
                        <i class="fa-solid fa-file-audio text-cyan-400 text-lg"></i>
                        <div><div class="font-bold text-white">開啟求救錄音</div><div class="text-slate-400">VOICE-2208.mp3</div></div>
                    </button>
                    <button onclick="openWindow('win-map')" class="p-2.5 bg-slate-800 hover:bg-slate-700 rounded border border-slate-700 flex items-center gap-2 text-left transition">
                        <i class="fa-solid fa-map-location-dot text-sky-400 text-lg"></i>
                        <div><div class="font-bold text-white">開啟追蹤地圖</div><div class="text-slate-400">MAP-TRACK APP</div></div>
                    </button>
                </div>
            </div>
        </div>

        <!-- ==================== 視窗 2：其他案件共用資料夾視窗 ==================== -->
        <div id="win-other-case" class="os-window hidden" style="top: 90px; left: 220px; width: 440px; height: 270px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-other-case')" ontouchstart="startDrag(event, 'win-other-case')">
                <div class="flex items-center gap-2 text-xs font-bold text-slate-200">
                    <i class="fa-solid fa-folder text-yellow-500"></i> <span id="other-case-title">案件資料夾</span>
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-other-case')"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="closeWindow('win-other-case')" class="btn-close"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>
            <div class="p-5 flex-1 overflow-y-auto bg-slate-900/95 space-y-3 allow-select text-sm">
                <div class="flex items-center justify-between border-b border-slate-800 pb-2">
                    <span id="other-case-id" class="font-mono text-cyan-400 font-bold">CASE-XXXX</span>
                    <span id="other-case-status" class="text-xs px-2 py-0.5 rounded bg-slate-800 text-slate-300 border border-slate-700">已結案</span>
                </div>
                <h3 id="other-case-name" class="text-base font-bold text-white">案件名稱</h3>
                <p id="other-case-summary" class="text-slate-300 leading-relaxed text-xs md:text-sm">案件摘要內容。</p>
            </div>
        </div>

        <!-- ==================== 視窗 3：音訊播放器 VOICE-2208 ==================== -->
        <div id="win-audio" class="os-window hidden" style="top: 70px; left: 130px; width: 420px; height: 215px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-audio')" ontouchstart="startDrag(event, 'win-audio')">
                <div class="flex items-center gap-2 text-xs font-bold text-cyan-300">
                    <i class="fa-solid fa-file-audio"></i> 鑑識音訊播放器 - VOICE-2208_被害人求救錄音.mp3
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-audio')"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="toggleMaximize('win-audio')"><i class="fa-regular fa-square text-xs"></i></button>
                    <button onclick="closeWindow('win-audio')" class="btn-close"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>
            <div class="p-4 flex-1 flex flex-col justify-center bg-slate-950 overflow-hidden">
                <!-- 播放器介面 -->
                <div class="bg-slate-900 border border-slate-800 rounded-lg p-3.5 space-y-3 shrink-0">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-bold text-white truncate">VOICE-2208_被害人求救錄音.mp3</span>
                        <span class="font-mono text-cyan-400 shrink-0">22:08｜約 42 秒</span>
                    </div>
                    <!-- 進度條 -->
                    <div class="space-y-1">
                        <div class="w-full h-2 bg-slate-800 rounded-full overflow-hidden">
                            <div id="audio-progress" class="h-full bg-cyan-500 w-0 transition-all duration-300"></div>
                        </div>
                        <div class="flex justify-between text-[10px] font-mono text-slate-400">
                            <span id="audio-time-current">00:00</span>
                            <span>00:42</span>
                        </div>
                    </div>
                    <!-- 控制按鈕 -->
                    <div class="flex items-center justify-center gap-3">
                        <button id="btn-audio-play" class="w-10 h-10 rounded-full bg-cyan-600 hover:bg-cyan-500 text-white flex items-center justify-center transition" title="播放 (語音合成)">
                            <i class="fa-solid fa-play ml-0.5"></i>
                        </button>
                        <button id="btn-audio-pause" class="w-9 h-9 rounded-full bg-slate-800 hover:bg-amber-600 text-white flex items-center justify-center transition" title="暫停">
                            <i class="fa-solid fa-pause text-xs"></i>
                        </button>
                        <button id="btn-audio-stop" class="w-9 h-9 rounded-full bg-slate-800 hover:bg-red-600 text-white flex items-center justify-center transition" title="停止">
                            <i class="fa-solid fa-stop text-xs"></i>
                        </button>
                    </div>
                    <div id="audio-status" class="text-[11px] text-center text-slate-400"></div>
                </div>
            </div>
        </div>

        <!-- ==================== 視窗 4：監視器 CCTV-01 光復西路 ==================== -->
        <div id="win-cctv1" class="os-window hidden" style="top: 85px; left: 260px; width: 520px; height: 370px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-cctv1')" ontouchstart="startDrag(event, 'win-cctv1')">
                <div class="flex items-center gap-2 text-xs font-bold text-emerald-300">
                    <i class="fa-solid fa-video"></i> CCTV-01_光復西路.mp4 - 警用監視系統播放器
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-cctv1')"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="toggleMaximize('win-cctv1')"><i class="fa-regular fa-square text-xs"></i></button>
                    <button onclick="closeWindow('win-cctv1')" class="btn-close"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>
            <div class="relative flex-1 bg-black overflow-hidden flex flex-col">
                <div class="relative flex-1 overflow-hidden">
                    <!-- ========================================================================= -->
                    <!-- ★ [檔案位置 1/3] CAM 01 監視器影片                                         -->
                    <!-- 請將影片放在與此 HTML 相同的資料夾，並將下方 src="CAM01.mp4" 改為您的檔名 -->
                    <!-- ========================================================================= -->
                    <video id="video-cctv1" src="Silver_hatchback_driving_rainy_s…_4f99fbda.mp4" autoplay loop muted playsinline controls
                           onerror="document.getElementById('fallback-cctv1').classList.remove('hidden')"
                           class="w-full h-full object-cover bg-black"></video>
                    <!-- 找不到檔案時顯示本機上傳按鈕 -->
                    <div id="fallback-cctv1" class="hidden absolute inset-0 z-30 bg-slate-950/95 flex flex-col items-center justify-center gap-3 p-4 text-center">
                        <i class="fa-solid fa-video-slash text-3xl text-slate-500"></i>
                        <div class="text-xs text-slate-300">無法自動讀取 CAM01.mp4，請直接選取影片檔：</div>
                        <label class="px-4 py-1.5 bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold rounded cursor-pointer transition">
                            <i class="fa-solid fa-upload mr-1"></i>選擇 CAM 01 影片
                            <input type="file" accept="video/*" class="hidden" onchange="loadLocalVideo(this, 'video-cctv1', 'fallback-cctv1')">
                        </label>
                    </div>
                    <div class="cctv-overlay absolute inset-0 z-20 pointer-events-none"></div>
                    <div class="cctv-vignette absolute inset-0 z-20 pointer-events-none"></div>
                </div>
                <div class="bg-slate-900 border-t border-slate-800 px-3 py-2 text-xs flex items-center justify-end text-slate-300">
                    <button onclick="replayCCTV1()" class="px-2 py-0.5 bg-slate-700 hover:bg-slate-600 rounded text-white text-[11px]">重播畫面</button>
                </div>
            </div>
        </div>

        <!-- ==================== 視窗 5：監視器 CCTV-02 河堤南路 ==================== -->
        <div id="win-cctv2" class="os-window hidden" style="top: 120px; left: 320px; width: 520px; height: 370px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-cctv2')" ontouchstart="startDrag(event, 'win-cctv2')">
                <div class="flex items-center gap-2 text-xs font-bold text-emerald-300">
                    <i class="fa-solid fa-video"></i> CCTV-02_河堤南路.mp4 - 警用監視系統播放器
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-cctv2')"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="toggleMaximize('win-cctv2')"><i class="fa-regular fa-square text-xs"></i></button>
                    <button onclick="closeWindow('win-cctv2')" class="btn-close"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>
            <div class="relative flex-1 bg-black overflow-hidden flex flex-col">
                <div class="relative flex-1 overflow-hidden">
                    <!-- ========================================================================= -->
                    <!-- ★ [檔案位置 2/3] CAM 02 監視器影片                                         -->
                    <!-- 請將影片放在與此 HTML 相同的資料夾，並將下方 src="CAM02.mp4" 改為您的檔名 -->
                    <!-- ========================================================================= -->
                    <video id="video-cctv2" src="Empty_road_surveillance_footage_cbab9b89.mp4" autoplay loop muted playsinline controls
                           onerror="document.getElementById('fallback-cctv2').classList.remove('hidden')"
                           class="w-full h-full object-cover bg-black"></video>
                    <!-- 找不到檔案時顯示本機上傳按鈕 -->
                    <div id="fallback-cctv2" class="hidden absolute inset-0 z-30 bg-slate-950/95 flex flex-col items-center justify-center gap-3 p-4 text-center">
                        <i class="fa-solid fa-video-slash text-3xl text-slate-500"></i>
                        <div class="text-xs text-slate-300">無法自動讀取 CAM02.mp4，請直接選取影片檔：</div>
                        <label class="px-4 py-1.5 bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-bold rounded cursor-pointer transition">
                            <i class="fa-solid fa-upload mr-1"></i>選擇 CAM 02 影片
                            <input type="file" accept="video/*" class="hidden" onchange="loadLocalVideo(this, 'video-cctv2', 'fallback-cctv2')">
                        </label>
                    </div>
                    <div class="cctv-overlay absolute inset-0 z-20 pointer-events-none"></div>
                    <div class="cctv-vignette absolute inset-0 z-20 pointer-events-none"></div>
                </div>
                <div class="bg-slate-900 border-t border-slate-800 px-3 py-2 text-xs flex items-center justify-end text-slate-300">
                    <span class="font-mono text-[10px] text-slate-400">REC 25FPS</span>
                </div>
            </div>
        </div>

        <!-- ==================== 視窗 6：MAP-TRACK 衛星地圖 APP ==================== -->
        <div id="win-map" class="os-window hidden" style="top: 48px; left: 190px; width: 920px; height: 610px;">
            <div class="win-titlebar" onmousedown="startDrag(event, 'win-map')" ontouchstart="startDrag(event, 'win-map')">
                <div class="flex items-center gap-2 text-xs font-bold text-sky-300">
                    <i class="fa-solid fa-map-location-dot"></i> MAP-TRACK｜區域道路追蹤系統 (衛星空拍模式)
                </div>
                <div class="win-controls flex">
                    <button onclick="minimizeWindow('win-map')"><i class="fa-solid fa-minus text-xs"></i></button>
                    <button onclick="toggleMaximize('win-map')"><i class="fa-regular fa-square text-xs"></i></button>
                    <button onclick="closeWindow('win-map')" class="btn-close"><i class="fa-solid fa-xmark text-sm"></i></button>
                </div>
            </div>

            <!-- 地圖工具列 -->
            <div class="bg-slate-900 border-b border-slate-800 px-3 py-2 flex flex-wrap items-center justify-between gap-2 text-xs shrink-0">
                <div class="flex items-center gap-2 text-slate-200 font-medium">
                    <span class="px-2 py-0.5 rounded bg-sky-500/20 text-sky-300 border border-sky-500/40 font-mono">衛星圖層</span>
                    <label class="px-2 py-0.5 rounded bg-slate-800 hover:bg-slate-700 text-cyan-300 border border-slate-600 cursor-pointer transition">
                        <i class="fa-solid fa-image mr-1"></i>載入地圖圖檔
                        <input type="file" accept="image/*" class="hidden" onchange="loadLocalMap(this)">
                    </label>
                </div>
                <div class="flex items-center gap-1.5">
                    <button id="btn-zoom-in" class="w-7 h-7 bg-slate-800 hover:bg-slate-700 text-white rounded border border-slate-600"><i class="fa-solid fa-plus"></i></button>
                    <button id="btn-zoom-out" class="w-7 h-7 bg-slate-800 hover:bg-slate-700 text-white rounded border border-slate-600"><i class="fa-solid fa-minus"></i></button>
                    <button id="btn-zoom-reset" class="px-2 h-7 bg-slate-800 hover:bg-slate-700 text-cyan-300 rounded border border-slate-600">置中</button>
                </div>
            </div>

            <!-- 地圖主畫面 -->
            <div class="flex-1 flex flex-col md:flex-row overflow-hidden">
                <!-- 地圖視窗 -->
                <div id="map-container" class="relative flex-1 overflow-hidden">
                    <svg id="satellite-map" viewBox="0 0 1000 660" class="w-full h-full">
                        <defs>
                            <radialGradient id="east-urban" cx="76%" cy="50%" r="42%">
                                <stop offset="0%" stop-color="#353b3c" />
                                <stop offset="100%" stop-color="#1e2722" />
                            </radialGradient>
                            <radialGradient id="west-ind" cx="25%" cy="48%" r="40%">
                                <stop offset="0%" stop-color="#2e3430" />
                                <stop offset="100%" stop-color="#19241c" />
                            </radialGradient>
                            <linearGradient id="river-grad" x1="0%" y1="0%" x2="100%" y2="0%">
                                <stop offset="0%" stop-color="#1a3436" />
                                <stop offset="50%" stop-color="#284c4e" />
                                <stop offset="100%" stop-color="#1a3436" />
                            </linearGradient>
                            <pattern id="gravel-pattern" width="8" height="8" patternUnits="userSpaceOnUse">
                                <rect width="8" height="8" fill="#635847"/>
                                <circle cx="2" cy="2" r="1.2" fill="#8c7d65"/>
                                <circle cx="6" cy="5" r="1.1" fill="#463e32"/>
                            </pattern>
                            <pattern id="iron-truss" width="14" height="14" patternUnits="userSpaceOnUse">
                                <path d="M0 14 L14 0 M0 0 L14 14" stroke="#cbd5e1" stroke-width="1.3" opacity="0.65"/>
                            </pattern>
                        </defs>

                        <g id="map-viewport">
                            <!-- ========================================================================= -->
                            <!-- ★ [檔案位置 3/3] 衛星空拍地圖圖片                                         -->
                            <!-- 請將圖片放在與此 HTML 相同的資料夾，並修改下方 href="圖片檔名"            -->
                            <!-- ========================================================================= -->
                            <image id="map-bg-image" href="Gemini_Generated_Image_d91bd2682f676420.jpeg" x="0" y="0" width="1000" height="660" preserveAspectRatio="xMidYMid slice" />

                            <!-- 可點擊的透明熱區：直接對應圖片上的 CAM 01 與 CAM 02 -->
                            <rect class="map-node" onclick="openWindow('win-cctv1')" x="802" y="380" width="76" height="32" rx="6" fill="transparent" />
                            <rect class="map-node" onclick="openWindow('win-cctv2')" x="625" y="518" width="76" height="32" rx="6" fill="transparent" />
                        </g>
                    </svg>

                    <!-- 找不到地圖圖檔時顯示 -->
                    <div id="fallback-map" class="hidden absolute inset-0 z-10 bg-slate-950/90 flex flex-col items-center justify-center gap-3 p-4 text-center">
                        <i class="fa-solid fa-map text-4xl text-slate-500"></i>
                        <div class="text-xs text-slate-300">找不到預設地圖圖片，請從電腦選取地圖圖檔：</div>
                        <label class="px-4 py-2 bg-sky-600 hover:bg-sky-500 text-white text-xs font-bold rounded cursor-pointer transition">
                            <i class="fa-solid fa-upload mr-1"></i>選擇地圖圖片
                            <input type="file" accept="image/*" class="hidden" onchange="loadLocalMap(this)">
                        </label>
                    </div>
                </div>
            </div>
        </div>

    </div>

    <!-- ==================== 底部 Windows 風格工作列 ==================== -->
    <footer class="fixed bottom-0 left-0 right-0 h-12 bg-slate-950/95 border-t border-slate-800 backdrop-blur-xl z-[900] flex items-center justify-between px-2">
        <div class="flex items-center gap-2 h-full overflow-x-auto">
            <!-- 開始按鈕 -->
            <button onclick="toggleStartMenu()" class="h-9 px-3 rounded hover:bg-slate-800 flex items-center gap-2 text-cyan-400 transition shrink-0">
                <i class="fa-brands fa-windows text-lg"></i>
                <span class="hidden sm:inline text-xs font-bold text-white">開始</span>
            </button>
            <!-- 搜尋框 -->
            <div class="hidden md:flex items-center bg-slate-900 border border-slate-700 rounded-full px-3 h-8 w-44 text-xs text-slate-400">
                <i class="fa-solid fa-magnifying-glass mr-2"></i>
                <span>搜尋案件檔案...</span>
            </div>
            <div class="h-6 w-px bg-slate-800 mx-1 shrink-0"></div>
            <!-- 已開啟視窗標籤區 -->
            <div id="taskbar-apps" class="flex items-center gap-1.5 h-full"></div>
        </div>

        <!-- 右側系統匣時間日期 -->
        <div class="flex items-center gap-3 px-2 shrink-0 text-right leading-tight font-mono">
            <div class="hidden sm:flex items-center gap-2 text-slate-400 text-xs">
                <i class="fa-solid fa-wifi"></i>
                <i class="fa-solid fa-volume-high"></i>
            </div>
            <div>
                <div id="sys-time" class="text-xs text-white font-bold">22:10</div>
                <div id="sys-date" class="text-[10px] text-slate-400">2026/12/18</div>
            </div>
        </div>
    </footer>

    <!-- 開始選單彈窗 -->
    <div id="start-menu" class="hidden fixed bottom-13 left-2 mb-12 w-64 bg-slate-900/95 border border-slate-700 rounded-xl shadow-2xl z-[950] p-3 space-y-2 backdrop-blur-xl">
        <div class="text-xs font-bold text-cyan-400 px-2 pb-1 border-b border-slate-800">刑事鑑識工作站快捷選單</div>
        <button onclick="openWindow('win-case-2208'); toggleStartMenu()" class="w-full text-left px-2.5 py-2 rounded hover:bg-slate-800 text-xs flex items-center gap-2"><i class="fa-solid fa-folder-open text-amber-400 w-4"></i>CASE-2208 案件簡報</button>
        <button onclick="openWindow('win-audio'); toggleStartMenu()" class="w-full text-left px-2.5 py-2 rounded hover:bg-slate-800 text-xs flex items-center gap-2"><i class="fa-solid fa-file-audio text-cyan-400 w-4"></i>求救錄音播放器</button>
        <button onclick="openWindow('win-cctv1'); toggleStartMenu()" class="w-full text-left px-2.5 py-2 rounded hover:bg-slate-800 text-xs flex items-center gap-2"><i class="fa-solid fa-video text-emerald-400 w-4"></i>CAM 01 光復西路監視器</button>
        <button onclick="openWindow('win-cctv2'); toggleStartMenu()" class="w-full text-left px-2.5 py-2 rounded hover:bg-slate-800 text-xs flex items-center gap-2"><i class="fa-solid fa-video text-emerald-400 w-4"></i>CAM 02 河堤南路監視器</button>
        <button onclick="openWindow('win-map'); toggleStartMenu()" class="w-full text-left px-2.5 py-2 rounded hover:bg-slate-800 text-xs flex items-center gap-2"><i class="fa-solid fa-map-location-dot text-sky-400 w-4"></i>MAP-TRACK 衛星地圖</button>
        <div class="border-t border-slate-800 pt-2 mt-2 flex items-center justify-between gap-1">
            <button onclick="lockSystem()" class="flex-1 py-1.5 px-2 rounded hover:bg-slate-800 text-xs text-slate-300 flex items-center justify-center gap-1.5 transition" title="鎖定">
                <i class="fa-solid fa-lock"></i> 鎖定
            </button>
            <button onclick="restartSystem()" class="flex-1 py-1.5 px-2 rounded hover:bg-amber-900/50 text-xs text-amber-300 flex items-center justify-center gap-1.5 transition" title="重新啟動">
                <i class="fa-solid fa-rotate-right"></i> 重啟
            </button>
            <button onclick="shutdownSystem()" class="flex-1 py-1.5 px-2 rounded hover:bg-red-900/60 text-xs text-red-400 flex items-center justify-center gap-1.5 transition" title="關機">
                <i class="fa-solid fa-power-off"></i> 關機
            </button>
        </div>
    </div>

    <!-- 系統電源狀態遮罩（關機／重啟／鎖定） -->
    <div id="power-overlay" class="hidden fixed inset-0 z-[2000] bg-slate-950 flex flex-col items-center justify-center text-center p-6">
        <div id="power-content" class="space-y-4"></div>
    </div>

    <script>
        // ==================== 1. 視窗管理系統 ====================
        let zIndexCounter = 100;
        const winMeta = {
            'win-case-2208': { title: 'CASE-2208', icon: 'fa-folder-open text-amber-400' },
            'win-other-case': { title: '分案資料夾', icon: 'fa-folder text-yellow-500' },
            'win-audio': { title: 'VOICE-2208', icon: 'fa-file-audio text-cyan-400' },
            'win-cctv1': { title: 'CAM 01', icon: 'fa-video text-emerald-400' },
            'win-cctv2': { title: 'CAM 02', icon: 'fa-video text-emerald-400' },
            'win-map': { title: 'MAP-TRACK', icon: 'fa-map-location-dot text-sky-400' }
        };

        function focusWindow(id) {
            const win = document.getElementById(id);
            if (!win) return;
            zIndexCounter++;
            win.style.zIndex = zIndexCounter;
            updateTaskbar();
        }

        function openWindow(id) {
            const win = document.getElementById(id);
            if (!win) return;
            win.classList.remove('hidden', 'minimized');
            focusWindow(id);
            if (id === 'win-cctv1') replayCCTV1();
            if (id === 'win-cctv2') drawCCTV2();
        }

        function minimizeWindow(id) {
            document.getElementById(id).classList.add('minimized');
            updateTaskbar();
        }

        function toggleMaximize(id) {
            document.getElementById(id).classList.toggle('maximized');
            focusWindow(id);
        }

        function closeWindow(id) {
            const win = document.getElementById(id);
            win.classList.add('hidden');
            win.classList.remove('minimized', 'maximized');
            if (id === 'win-audio') stopSpeech();
            updateTaskbar();
        }

        function updateTaskbar() {
            const bar = document.getElementById('taskbar-apps');
            bar.innerHTML = '';
            Object.keys(winMeta).forEach(id => {
                const win = document.getElementById(id);
                if (!win.classList.contains('hidden')) {
                    const isMin = win.classList.contains('minimized');
                    const btn = document.createElement('button');
                    btn.className = `h-9 px-2.5 rounded text-xs flex items-center gap-1.5 border transition shrink-0 ${isMin ? 'bg-slate-900 border-slate-800 text-slate-400' : 'bg-slate-800 border-cyan-500/50 text-white'}`;
                    btn.innerHTML = `<i class="fa-solid ${winMeta[id].icon}"></i><span class="hidden sm:inline">${winMeta[id].title}</span>`;
                    btn.onclick = () => {
                        if (isMin) openWindow(id);
                        else focusWindow(id);
                    };
                    bar.appendChild(btn);
                }
            });
        }

        // 視窗拖曳
        let dragTarget = null, dragOffsetX = 0, dragOffsetY = 0;
        function startDrag(e, id) {
            const win = document.getElementById(id);
            if (win.classList.contains('maximized')) return;
            focusWindow(id);
            dragTarget = win;
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;
            dragOffsetX = clientX - win.offsetLeft;
            dragOffsetY = clientY - win.offsetTop;
        }
        window.addEventListener('mousemove', (e) => {
            if (!dragTarget) return;
            dragTarget.style.left = Math.max(0, e.clientX - dragOffsetX) + 'px';
            dragTarget.style.top = Math.max(32, e.clientY - dragOffsetY) + 'px';
        });
        window.addEventListener('mouseup', () => dragTarget = null);
        document.querySelectorAll('.os-window').forEach(w => w.addEventListener('mousedown', () => focusWindow(w.id)));

        // 桌面圖示點擊選取（手機單擊輔助）
        function selectIcon(el) {
            document.querySelectorAll('.desktop-icon').forEach(i => i.classList.remove('bg-cyan-500/20'));
            el.classList.add('bg-cyan-500/20');
        }
        function toggleStartMenu() {
            document.getElementById('start-menu').classList.toggle('hidden');
        }

        // 系統電源操作：鎖定、重新啟動、關機
        function lockSystem() {
            toggleStartMenu();
            const overlay = document.getElementById('power-overlay');
            const content = document.getElementById('power-content');
            overlay.classList.remove('hidden');
            content.innerHTML = `
                <i class="fa-solid fa-user-shield text-5xl text-cyan-400"></i>
                <div class="text-xl font-bold text-white tracking-wider">刑事鑑識工作站已鎖定</div>
                <div class="text-xs font-mono text-slate-400">TAIPEI CITY POLICE DEPT.</div>
                <button onclick="unlockSystem()" class="mt-4 px-6 py-2 bg-cyan-600 hover:bg-cyan-500 text-white text-sm font-bold rounded-lg transition">解除鎖定</button>
            `;
        }
        function unlockSystem() {
            document.getElementById('power-overlay').classList.add('hidden');
        }
        function restartSystem() {
            toggleStartMenu();
            stopSpeech();
            const overlay = document.getElementById('power-overlay');
            const content = document.getElementById('power-content');
            overlay.classList.remove('hidden');
            content.innerHTML = `
                <i class="fa-solid fa-circle-notch fa-spin text-4xl text-amber-400"></i>
                <div class="text-lg font-bold text-white">系統正在重新啟動...</div>
            `;
            setTimeout(() => location.reload(), 1600);
        }
        function shutdownSystem() {
            toggleStartMenu();
            stopSpeech();
            const overlay = document.getElementById('power-overlay');
            const content = document.getElementById('power-content');
            overlay.classList.remove('hidden');
            content.innerHTML = `
                <i class="fa-solid fa-power-off text-5xl text-slate-600"></i>
                <div class="text-lg font-bold text-slate-400">工作站已安全關機</div>
                <button onclick="location.reload()" class="mt-4 px-5 py-2 bg-slate-800 hover:bg-slate-700 text-cyan-300 text-xs font-bold rounded-lg border border-slate-600 transition">重新開機</button>
            `;
        }

        // 五個其他案件資料
        const otherCases = {
            'CASE-2201': { name: '信義區珠寶失竊案', status: '偵結移送', summary: '百貨專櫃於凌晨遭破窗竊取展示珠寶，已於調閱周邊監視器後鎖定兩名涉案男子並移送地檢署。' },
            'CASE-2203': { name: '大安區住宅竊盜案', status: '已結案', summary: '屋主返家發現陽台門鎖遭破壞，遺失現金與筆電。鑑識科採獲指紋比對相符，嫌犯已落網。' },
            'CASE-2205': { name: '中山區車輛失竊案', status: '追蹤中', summary: '一輛黑色休旅車於路邊停車格遭竊，目前持續比對國道 ETC 紀錄。與本案銀色掀背車特徵不符。' },
            'CASE-2206': { name: '萬華區不明縱火案', status: '調查中', summary: '老舊倉庫深夜發生火警，火調科已採集殘餘物送驗，初步排除人為連環犯案可能。' },
            'CASE-2207': { name: '松山區人口失蹤案', status: '已尋獲', summary: '七旬長者外出散步未歸，經派出所協尋後已於河濱公園平安尋獲並通知家屬帶回。' }
        };
        function openOtherCase(id) {
            const c = otherCases[id];
            document.getElementById('other-case-title').textContent = `${id}｜${c.name}`;
            document.getElementById('other-case-id').textContent = id;
            document.getElementById('other-case-status').textContent = c.status;
            document.getElementById('other-case-name').textContent = c.name;
            document.getElementById('other-case-summary').textContent = c.summary;
            openWindow('win-other-case');
        }

        // 系統時鐘
        function updateClock() {
            const now = new Date();
            document.getElementById('sys-time').textContent = now.toTimeString().slice(0, 5);
            document.getElementById('sys-date').textContent = `${now.getFullYear()}/${String(now.getMonth()+1).padStart(2,'0')}/${String(now.getDate()).padStart(2,'0')}`;
        }
        updateClock();
        setInterval(updateClock, 10000);

        // ==================== 2. 音訊播放 (TTS) ====================
        const speechText = "咳、好黑……我在後車廂裡……不知道誰把我打暈載走了，外面雨好大……剛過一個平交道，車子還在筆直往前衝……唔！車子突然猛地向右轉，我整個人被甩到左邊車壁！接著車頭明顯往上抬，我整個人往尾門方向滑，引擎爬坡的聲音好大，輪胎還連續壓過三個減速帶！爬坡結束了，車子馬上向左轉。底盤下突然出現空曠的回音跟金屬接縫聲，旁邊風聲跟水聲很大，應該正在過一座鐵橋……剛下橋沒幾秒，車子又再次向右轉！柏油路突然沒了，車身劇烈上下亂跳，一堆碎石子一直打在底盤上……大概顛了兩分鐘……等等，打在車頂上的大雨聲突然變悶了，變成頭頂上方很空曠、很響亮的鐵皮屋頂敲雨聲！車子停下來了……它在倒車停進去……引擎熄火了，有人走過來開後車廂了，拜託誰聽到快報警！";
        const synth = window.speechSynthesis;
        let progTimer = null, progSec = 0;

        function stopSpeech() {
            if (synth) synth.cancel();
            clearInterval(progTimer);
            progSec = 0;
            document.getElementById('audio-progress').style.width = '0%';
            document.getElementById('audio-time-current').textContent = '00:00';
            document.getElementById('audio-status').textContent = '已停止播放';
        }
        document.getElementById('btn-audio-play').onclick = () => {
            if (!synth) return;
            if (synth.paused) { synth.resume(); return; }
            stopSpeech();
            const utter = new SpeechSynthesisUtterance(speechText);
            utter.lang = 'zh-TW';
            utter.rate = 0.85;
            utter.onstart = () => {
                document.getElementById('audio-status').textContent = '正在播放證物音檔...';
                progTimer = setInterval(() => {
                    if (progSec < 42) progSec++;
                    document.getElementById('audio-progress').style.width = `${(progSec/42)*100}%`;
                    document.getElementById('audio-time-current').textContent = `00:${String(progSec).padStart(2,'0')}`;
                }, 1000);
            };
            utter.onend = () => {
                clearInterval(progTimer);
                document.getElementById('audio-status').textContent = '播放結束';
            };
            synth.speak(utter);
        };
        document.getElementById('btn-audio-pause').onclick = () => {
            if (synth && synth.speaking) synth.pause();
            document.getElementById('audio-status').textContent = '已暫停';
        };
        document.getElementById('btn-audio-stop').onclick = stopSpeech;

        // ==================== 3. 監視器影片控制 ====================
        function loadLocalVideo(input, videoId, fallbackId) {
            const file = input.files && input.files[0];
            if (!file) return;
            const url = URL.createObjectURL(file);
            const v = document.getElementById(videoId);
            v.src = url;
            v.load();
            v.play().catch(() => {});
            const fb = document.getElementById(fallbackId);
            if (fb) fb.classList.add('hidden');
        }

        function loadLocalMap(input) {
            const file = input.files && input.files[0];
            if (!file) return;
            const url = URL.createObjectURL(file);
            const img = document.getElementById('map-bg-image');
            if (img) img.setAttribute('href', url);
            const fb = document.getElementById('fallback-map');
            if (fb) fb.classList.add('hidden');
        }

        // 偵測預設地圖圖片是否載入失敗
        (function checkMapImage() {
            const probe = new Image();
            probe.onerror = () => {
                const fb = document.getElementById('fallback-map');
                if (fb) fb.classList.remove('hidden');
            };
            // ★ 若您修改了上方 [檔案位置 3/3] 的地圖圖片檔名，這裡的檔名也要同步修改：
            probe.src = 'Gemini_Generated_Image_d91bd2682f676420.jpeg';
        })();

        function replayCCTV1() {
            const v = document.getElementById('video-cctv1');
            if (!v) return;
            v.currentTime = 0;
            v.play().catch(() => {});
        }

        function drawCCTV2() {
            const v = document.getElementById('video-cctv2');
            if (!v) return;
            v.play().catch(() => {});
        }

        // ==================== 4. 地圖縮放與拖曳互動 ====================
        const mapContainer = document.getElementById('map-container');
        const mapViewport = document.getElementById('map-viewport');
        let scale = 1, panX = 0, panY = 0, isDragging = false, startX = 0, startY = 0;

        function applyTransform() {
            mapViewport.setAttribute('transform', `translate(${panX}, ${panY}) scale(${scale})`);
        }
        document.getElementById('btn-zoom-in').onclick = () => { scale = Math.min(2.6, scale + 0.25); applyTransform(); };
        document.getElementById('btn-zoom-out').onclick = () => { scale = Math.max(0.75, scale - 0.25); applyTransform(); };
        document.getElementById('btn-zoom-reset').onclick = () => { scale = 1; panX = 0; panY = 0; applyTransform(); };

        mapContainer.addEventListener('pointerdown', (e) => {
            if (e.target.closest('.map-node')) return;
            isDragging = true; startX = e.clientX - panX; startY = e.clientY - panY;
        });
        window.addEventListener('pointermove', (e) => {
            if (!isDragging) return;
            panX = e.clientX - startX; panY = e.clientY - startY; applyTransform();
        });
        window.addEventListener('pointerup', () => isDragging = false);
    </script>
</body>
</html>
