[code_artifact.html](https://github.com/user-attachments/files/35564793/code_artifact.html)<!DOCTYPE html>
<html lang="zh-Hant" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- TODO: 修改網頁標題與描述 -->
    <title>陳小明 | 全端工程師 & 產品設計師</title>
    <meta name="description" content="劉桂光個人作品集與介紹網站，專注於打造直覺、高效能的數位產品體驗。">

    <!-- 引入 Google Fonts: Inter 與 思源黑體 (Noto Sans TC) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Noto+Sans+TC:wght@300;400;500;700&display=swap" rel="stylesheet">

    <!-- 引入 Tailwind CSS (CDN) -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Tailwind 自訂設定 (字體與深色模式) -->
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Noto Sans TC', 'sans-serif'],
                    },
                    colors: {
                        primary: {
                            50: '#eff6ff',
                            100: '#dbeafe',
                            500: '#3b82f6',
                            600: '#2563eb',
                            700: '#1d4ed8',
                        }
                    }
                }
            }
        }
    </script>

    <!-- 頁面載入前立即檢查主題偏好，避免畫面閃爍 -->
    <script>
        if (localStorage.getItem('color-theme') === 'dark' || (!('color-theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
            document.documentElement.classList.add('dark');
        } else {
            document.documentElement.classList.remove('dark');
        }
    </script>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 transition-colors duration-300 antialiased selection:bg-blue-500 selection:text-white">

    <!-- ================= 導覽列 (Navigation Bar) ================= -->
    <header class="sticky top-0 z-50 backdrop-blur-md bg-white/80 dark:bg-slate-950/80 border-b border-slate-200/80 dark:border-slate-800/80 transition-colors duration-300">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- Logo / 個人品牌名稱 -->
                <!-- TODO: 修改這裡的顯示名稱或縮寫 -->
                <a href="#" class="text-xl font-bold tracking-tight bg-gradient-to-r from-blue-600 to-indigo-500 dark:from-blue-400 dark:to-indigo-400 bg-clip-text text-transparent">
                    JUSTINLAWRENCE.COM
                </a>

                <!-- 桌面版導覽連結 -->
                <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-slate-600 dark:text-slate-300">
                    <a href="#about" class="hover:text-blue-600 dark:hover:text-blue-400 transition-colors">關於我</a>
                    <a href="#skills" class="hover:text-blue-600 dark:hover:text-blue-400 transition-colors">技能專長</a>
                    <a href="#projects" class="hover:text-blue-600 dark:hover:text-blue-400 transition-colors">精選專案</a>
                    <a href="#experience" class="hover:text-blue-600 dark:hover:text-blue-400 transition-colors">經歷與學歷</a>
                    <a href="#contact" class="hover:text-blue-600 dark:hover:text-blue-400 transition-colors">聯絡方式</a>
                </nav>

                <!-- 右側操作按鈕：深淺色切換 & 手機版選單按鈕 -->
                <div class="flex items-center space-x-2">
                    <button id="theme-toggle" type="button" aria-label="切換深色或淺色模式" class="p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 focus:outline-none focus:ring-2 focus:ring-blue-500/40 transition-all">
                        <!-- 太陽圖示 (深色模式時顯示) -->
                        <svg id="theme-toggle-light-icon" class="hidden w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M10 2a1 1 0 011 1v1a1 1 0 11-2 0V3a1 1 0 011-1zm4 8a4 4 0 11-8 0 4 4 0 018 0zm-.464 4.95l.707.707a1 1 0 001.414-1.414l-.707-.707a1 1 0 00-1.414 1.414zm2.12-10.607a1 1 0 010 1.414l-.706.707a1 1 0 11-1.414-1.414l.707-.707a1 1 0 011.414 0zM17 11a1 1 0 100-2h-1a1 1 0 100 2h1zm-7 4a1 1 0 011 1v1a1 1 0 11-2 0v-1a1 1 0 011-1zM5.05 6.464A1 1 0 106.465 5.05l-.708-.707a1 1 0 00-1.414 1.414l.707.707zm1.414 8.486l-.707.707a1 1 0 01-1.414-1.414l.707-.707a1 1 0 011.414 1.414zM4 11a1 1 0 100-2H3a1 1 0 000 2h1z" fill-rule="evenodd" clip-rule="evenodd"></path>
                        </svg>
                        <!-- 月亮圖示 (淺色模式時顯示) -->
                        <svg id="theme-toggle-dark-icon" class="hidden w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                            <path d="M17.293 13.293A8 8 0 016.707 2.707a8.001 8.001 0 1010.586 10.586z"></path>
                        </svg>
                    </button>

                    <!-- 手機版選單展開按鈕 -->
                    <button id="mobile-menu-btn" type="button" aria-label="開啟導覽選單" class="md:hidden p-2.5 rounded-xl text-slate-500 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-800 transition-colors">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                        </svg>
                    </button>
                </div>
            </div>
        </div>

        <!-- 手機版下拉導覽選單 -->
        <div id="mobile-menu" class="hidden md:hidden border-t border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-950 px-4 pt-2 pb-4 space-y-1">
            <a href="#about" class="mobile-link block px-3 py-2.5 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">關於我</a>
            <a href="#skills" class="mobile-link block px-3 py-2.5 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">技能專長</a>
            <a href="#projects" class="mobile-link block px-3 py-2.5 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">精選專案</a>
            <a href="#experience" class="mobile-link block px-3 py-2.5 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">經歷與學歷</a>
            <a href="#contact" class="mobile-link block px-3 py-2.5 rounded-xl text-base font-medium text-slate-700 dark:text-slate-200 hover:bg-slate-100 dark:hover:bg-slate-800">聯絡方式</a>
        </div>
    </header>

    <main class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 space-y-24 py-12 sm:py-20">

        <!-- ================= 1. 首頁主視覺 (Hero Section) ================= -->
        <section class="pt-4 sm:pt-8 flex flex-col items-start justify-center">
            <!-- 問候徽章 -->
            <!-- TODO: 修改你的名字 -->
            <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-sm font-medium bg-blue-50 text-blue-700 dark:bg-blue-950/60 dark:text-blue-300 border border-blue-200/60 dark:border-blue-800/60 mb-6">
                <span>👋</span>
                <span>你好，我是劉桂光 (justin lawrence)</span>
            </div>

            <!-- 主標題 -->
            <!-- TODO: 修改你的職業定位與標語 -->
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 dark:text-white leading-[1.15] mb-6">
                熱愛創造與解決問題的<br class="hidden sm:inline">
                <span class="bg-gradient-to-r from-blue-600 via-indigo-500 to-purple-500 dark:from-blue-400 dark:via-indigo-400 dark:to-purple-400 bg-clip-text text-transparent">
                    全端工程師 & 產品設計師
                </span>
            </h1>

            <!-- 簡短自我介紹 (Elevator Pitch) -->
            <!-- TODO: 修改這段個人簡介 -->
            <p class="text-lg sm:text-xl text-slate-600 dark:text-slate-400 max-w-2xl leading-relaxed mb-8">
                擁有 4 年以上軟體開發與介面設計經驗，專注於將複雜的商業需求轉化為直覺、高效且具備美感的網頁應用程式。喜歡探索新技術、開源貢獻與咖啡。
            </p>

            <!-- 行動呼籲按鈕 (CTA) -->
            <div class="flex flex-wrap items-center gap-4 mb-10 w-full sm:w-auto">
                <a href="#projects" class="w-full sm:w-auto text-center px-6 py-3.5 rounded-xl font-medium bg-blue-600 hover:bg-blue-700 text-white shadow-lg shadow-blue-600/20 transition-all hover:-translate-y-0.5">
                    查看精選作品
                </a>
                <a href="#contact" class="w-full sm:w-auto text-center px-6 py-3.5 rounded-xl font-medium bg-white dark:bg-slate-900 text-slate-800 dark:text-slate-200 border border-slate-200 dark:border-slate-800 hover:border-slate-300 dark:hover:border-slate-700 transition-all hover:-translate-y-0.5">
                    與我聯絡
                </a>
            </div>

            <!-- 社群連結圖示 -->
            <!-- TODO: 替換為你的個人社群網址 -->
            <div class="flex items-center space-x-5 text-slate-500 dark:text-slate-400">
                <a href="https://github.com" target="_blank" rel="noopener noreferrer" aria-label="GitHub" class="p-2 rounded-lg hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-colors">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path fill-rule="evenodd" d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" clip-rule="evenodd"></path></svg>
                </a>
                <a href="https://linkedin.com" target="_blank" rel="noopener noreferrer" aria-label="LinkedIn" class="p-2 rounded-lg hover:text-blue-600 dark:hover:text-blue-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-colors">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M19 0h-14c-2.761 0-5 2.239-5 5v14c0 2.761 2.239 5 5 5h14c2.762 0 5-2.239 5-5v-14c0-2.761-2.238-5-5-5zm-11 19h-3v-11h3v11zm-1.5-12.268c-.966 0-1.75-.79-1.75-1.764s.784-1.764 1.75-1.764 1.75.79 1.75 1.764-.783 1.764-1.75 1.764zm13.5 12.268h-3v-5.604c0-3.368-4-3.113-4 0v5.604h-3v-11h3v1.765c1.396-2.586 7-2.777 7 2.476v6.759z"/></svg>
                </a>
                <a href="https://twitter.com" target="_blank" rel="noopener noreferrer" aria-label="X (Twitter)" class="p-2 rounded-lg hover:text-slate-900 dark:hover:text-white hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-colors">
                    <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
                </a>
                <a href="mailto:alex.chen@example.com" aria-label="Email" class="p-2 rounded-lg hover:text-emerald-600 dark:hover:text-emerald-400 hover:bg-slate-100 dark:hover:bg-slate-800/60 transition-colors">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
                </a>
            </div>
        </section>

        <!-- ================= 2. 關於我 (About Me - Bento Grid) ================= -->
        <section id="about" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-8">
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white">關於我</h2>
                <div class="h-px bg-slate-200 dark:bg-slate-800 flex-grow"></div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- 左側：個人故事與核心理念卡片 -->
                <div class="md:col-span-2 p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col justify-between">
                    <div>
                        <h3 class="text-xl font-semibold text-slate-900 dark:text-white mb-4">打造有溫度的科技體驗</h3>
                        <!-- TODO: 修改你的詳細自我介紹 -->
                        <div class="space-y-4 text-slate-600 dark:text-slate-300 leading-relaxed">
                            <p>
                                我相信優秀的軟體不僅需要穩健的後端架構與流暢的前端效能，更需要站在使用者的角度思考每一個互動細節。
                            </p>
                            <p>
                                過去幾年，我曾參與過電商平台重構、SaaS 數據儀表板開發以及多項獨立開發者專案。無論是在團隊中擔任技術橋樑，或是從零到一實現產品原型，我都保持著持續學習與追求卓越的熱情。
                            </p>
                        </div>
                    </div>

                    <!-- 興趣標籤 -->
                    <!-- TODO: 修改你的個人興趣 -->
                    <div class="mt-6 pt-6 border-t border-slate-100 dark:border-slate-800">
                        <span class="text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-3">工作之外的興趣</span>
                        <div class="flex flex-wrap gap-2">
                            <span class="px-3 py-1 rounded-lg text-sm bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">☕ 手沖咖啡</span>
                            <span class="px-3 py-1 rounded-lg text-sm bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">⛰️ 週末百岳健行</span>
                            <span class="px-3 py-1 rounded-lg text-sm bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">📷 街頭攝影</span>
                            <span class="px-3 py-1 rounded-lg text-sm bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">📚 科技與設計閱讀</span>
                        </div>
                    </div>
                </div>

                <!-- 右側：大頭照與快速資訊卡片 -->
                <div class="p-6 sm:p-8 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-sm flex flex-col items-center text-center justify-between">
                    <!-- 頭像框 -->
                    <!-- TODO: 將 src 替換為你的個人照片網址 (例如上傳至 GitHub 的 avatar.jpg) -->
                    <div class="relative mb-5">
                        <div class="w-28 h-28 rounded-2xl overflow-hidden ring-4 ring-blue-50 dark:ring-slate-800 shadow-md">
                            <img src="https://placehold.co/300x300/2563eb/ffffff?text=Alex" 
                                 onerror="this.src='https://placehold.co/300x300/334155/ffffff?text=Avatar'" 
                                 alt="個人大頭照" 
                                 class="w-full h-full object-cover">
                        </div>
                        <!-- 狀態綠點 -->
                        <span class="absolute -bottom-1 -right-1 flex h-5 w-5" title="開放合作中">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-5 w-5 bg-emerald-500 border-2 border-white dark:border-slate-900"></span>
                        </span>
                    </div>

                    <!-- 快速檔案資訊 -->
                    <!-- TODO: 修改你的所在城市與目前狀態 -->
                    <div class="w-full space-y-3 text-left text-sm bg-slate-50 dark:bg-slate-800/50 p-4 rounded-xl">
                        <div class="flex justify-between items-center">
                            <span class="text-slate-500 dark:text-slate-400">📍 所在地</span>
                            <span class="font-medium text-slate-800 dark:text-slate-200">台灣，台北</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-500 dark:text-slate-400">💼 目前狀態</span>
                            <span class="font-medium text-emerald-600 dark:text-emerald-400">開放專案合作</span>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-500 dark:text-slate-400">🌐 語言能力</span>
                            <span class="font-medium text-slate-800 dark:text-slate-200">中文 / 英文</span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= 3. 技能專長 (Skills & Tech Stack) ================= -->
        <section id="skills" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-8">
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white">技能專長</h2>
                <div class="h-px bg-slate-200 dark:bg-slate-800 flex-grow"></div>
            </div>

            <!-- TODO: 根據你的專業領域增減技能標籤 -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                <!-- 類別 1：前端開發 -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-sm">
                    <div class="w-10 h-10 rounded-xl bg-blue-50 dark:bg-blue-950/60 text-blue-600 dark:text-blue-400 flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"></path></svg>
                    </div>
                    <h3 class="text-lg font-semibold text-slate-900 dark:text-white mb-4">前端開發</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">HTML5 / CSS3</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">JavaScript (ES6+)</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">TypeScript</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">React / Next.js</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Tailwind CSS</span>
                    </div>
                </div>

                <!-- 類別 2：後端與資料庫 -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-sm">
                    <div class="w-10 h-10 rounded-xl bg-indigo-50 dark:bg-indigo-950/60 text-indigo-600 dark:text-indigo-400 flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01"></path></svg>
                    </div>
                    <h3 class="text-lg font-semibold text-slate-900 dark:text-white mb-4">後端與資料庫</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Node.js / Express</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Python / FastAPI</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">PostgreSQL</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">MongoDB</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">RESTful API</span>
                    </div>
                </div>

                <!-- 類別 3：工具與設計 -->
                <div class="p-6 rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 shadow-sm">
                    <div class="w-10 h-10 rounded-xl bg-purple-50 dark:bg-purple-950/60 text-purple-600 dark:text-purple-400 flex items-center justify-center mb-4">
                        <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M7 21a4 4 0 01-4-4V5a2 2 0 012-2h4a2 2 0 012 2v12a4 4 0 01-4 4zm0 0h12a2 2 0 002-2v-4a2 2 0 00-2-2h-2.343M11 7.343l1.657-1.657a2 2 0 012.828 0l2.829 2.829a2 2 0 010 2.828l-8.486 8.485M7 17h.01"></path></svg>
                    </div>
                    <h3 class="text-lg font-semibold text-slate-900 dark:text-white mb-4">工具與設計</h3>
                    <div class="flex flex-wrap gap-2">
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Git / GitHub</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Docker</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Figma UI/UX</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">CI/CD 自動化</span>
                        <span class="px-3 py-1.5 rounded-lg text-sm font-medium bg-slate-100 dark:bg-slate-800 text-slate-700 dark:text-slate-300">Vercel / AWS</span>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= 4. 精選專案 (Featured Projects) ================= -->
        <section id="projects" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-8">
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white">精選專案</h2>
                <div class="h-px bg-slate-200 dark:bg-slate-800 flex-grow"></div>
            </div>

            <!-- TODO: 替換為你的 3 個代表性作品 -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
                
                <!-- 專案卡片 1 -->
                <article class="group rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <!-- 專案預覽圖 -->
                        <div class="aspect-video w-full overflow-hidden bg-slate-100 dark:bg-slate-800">
                            <img src="https://placehold.co/600x360/1e293b/38bdf8?text=TaskFlow+Dashboard" 
                                 onerror="this.src='https://placehold.co/600x360/334155/ffffff?text=Project+1'" 
                                 alt="TaskFlow 專案預覽" 
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-6">
                            <!-- 技術標籤 -->
                            <div class="flex flex-wrap gap-2 mb-3">
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-blue-50 text-blue-600 dark:bg-blue-950/60 dark:text-blue-400">React</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-blue-50 text-blue-600 dark:bg-blue-950/60 dark:text-blue-400">TypeScript</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-blue-50 text-blue-600 dark:bg-blue-950/60 dark:text-blue-400">Tailwind</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white mb-2">TaskFlow 團隊協作看板</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                                支援即時多人同步、拖放排序與自動化工作流的敏捷任務管理工具，提升遠端團隊 30% 溝通效率。
                            </p>
                        </div>
                    </div>
                    <!-- 專案連結按鈕 -->
                    <div class="px-6 pb-6 pt-2 flex items-center gap-3">
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium bg-slate-900 dark:bg-white text-white dark:text-slate-900 hover:opacity-90 transition-opacity">
                            線上預覽
                        </a>
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors">
                            原始碼
                        </a>
                    </div>
                </article>

                <!-- 專案卡片 2 -->
                <article class="group rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="aspect-video w-full overflow-hidden bg-slate-100 dark:bg-slate-800">
                            <img src="https://placehold.co/600x360/0f172a/34d399?text=EcoTrack+Analytics" 
                                 onerror="this.src='https://placehold.co/600x360/334155/ffffff?text=Project+2'" 
                                 alt="EcoTrack 專案預覽" 
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-6">
                            <div class="flex flex-wrap gap-2 mb-3">
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-emerald-50 text-emerald-600 dark:bg-emerald-950/60 dark:text-emerald-400">Next.js</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-emerald-50 text-emerald-600 dark:bg-emerald-950/60 dark:text-emerald-400">Python</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-emerald-50 text-emerald-600 dark:bg-emerald-950/60 dark:text-emerald-400">D3.js</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white mb-2">EcoTrack 碳足跡視覺化平台</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                                結合互動式數據圖表與 AI 減碳建議，協助中小企業快速盤查與追蹤日常營運的碳排放數據。
                            </p>
                        </div>
                    </div>
                    <div class="px-6 pb-6 pt-2 flex items-center gap-3">
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium bg-slate-900 dark:bg-white text-white dark:text-slate-900 hover:opacity-90 transition-opacity">
                            線上預覽
                        </a>
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors">
                            原始碼
                        </a>
                    </div>
                </article>

                <!-- 專案卡片 3 -->
                <article class="group rounded-2xl bg-white dark:bg-slate-900 border border-slate-200/80 dark:border-slate-800 overflow-hidden shadow-sm hover:shadow-md transition-all flex flex-col justify-between">
                    <div>
                        <div class="aspect-video w-full overflow-hidden bg-slate-100 dark:bg-slate-800">
                            <img src="https://placehold.co/600x360/1e1b4b/a78bfa?text=NoteMind+AI" 
                                 onerror="this.src='https://placehold.co/600x360/334155/ffffff?text=Project+3'" 
                                 alt="NoteMind 專案預覽" 
                                 class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300">
                        </div>
                        <div class="p-6">
                            <div class="flex flex-wrap gap-2 mb-3">
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-purple-50 text-purple-600 dark:bg-purple-950/60 dark:text-purple-400">Markdown</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-purple-50 text-purple-600 dark:bg-purple-950/60 dark:text-purple-400">Node.js</span>
                                <span class="text-xs font-medium px-2.5 py-0.5 rounded-md bg-purple-50 text-purple-600 dark:bg-purple-950/60 dark:text-purple-400">OpenAI API</span>
                            </div>
                            <h3 class="text-lg font-bold text-slate-900 dark:text-white mb-2">NoteMind 智慧知識庫筆記</h3>
                            <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed">
                                支援雙向連結與語意搜尋的極簡筆記應用，能自動為長篇文章生成重點摘要與心智圖大綱。
                            </p>
                        </div>
                    </div>
                    <div class="px-6 pb-6 pt-2 flex items-center gap-3">
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium bg-slate-900 dark:bg-white text-white dark:text-slate-900 hover:opacity-90 transition-opacity">
                            線上預覽
                        </a>
                        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="flex-1 text-center py-2 px-3 rounded-xl text-sm font-medium border border-slate-200 dark:border-slate-700 text-slate-700 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800 transition-colors">
                            原始碼
                        </a>
                    </div>
                </article>

            </div>
        </section>

        <!-- ================= 5. 經歷與學歷 (Experience & Education) ================= -->
        <section id="experience" class="scroll-mt-24">
            <div class="flex items-center gap-3 mb-8">
                <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 dark:text-white">經歷與學歷</h2>
                <div class="h-px bg-slate-200 dark:bg-slate-800 flex-grow"></div>
            </div>

            <!-- TODO: 修改你的工作與學歷時間軸 -->
            <div class="relative border-l-2 border-slate-200 dark:border-slate-800 ml-3 sm:ml-4 space-y-10">
                
                <!-- 經歷 1 -->
                <div class="relative pl-6 sm:pl-8">
                    <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-blue-600 ring-4 ring-slate-50 dark:ring-slate-950"></span>
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-1">
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white">資深前端工程師 · 雲端創新科技</h3>
                        <span class="text-sm font-medium text-blue-600 dark:text-blue-400">2023 年 6 月 — 現在</span>
                    </div>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed mt-2">
                        主導核心 SaaS 產品前端架構升級至 React 18 與 TypeScript，建立公司內部 Design System 元件庫，使跨團隊開發效率提升 40%，並將首屏載入速度優化 50%。
                    </p>
                </div>

                <!-- 經歷 2 -->
                <div class="relative pl-6 sm:pl-8">
                    <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-300 dark:bg-slate-700 ring-4 ring-slate-50 dark:ring-slate-950"></span>
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-1">
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white">全端網頁開發工程師 · 星辰數位設計</h3>
                        <span class="text-sm font-medium text-slate-500 dark:text-slate-400">2021 年 7 月 — 2023 年 5 月</span>
                    </div>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed mt-2">
                        負責企業品牌官網與電子商務平台開發，整合第三方金流與物流 API，並與 UI/UX 設計師密切合作，確保所有頁面在行動裝置與桌機上皆具備流暢體驗。
                    </p>
                </div>

                <!-- 學歷 -->
                <div class="relative pl-6 sm:pl-8">
                    <span class="absolute -left-[9px] top-1.5 w-4 h-4 rounded-full bg-slate-300 dark:bg-slate-700 ring-4 ring-slate-50 dark:ring-slate-950"></span>
                    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-1">
                        <h3 class="text-lg font-bold text-slate-900 dark:text-white">國立台灣科技大學 · 資訊工程學系 學士</h3>
                        <span class="text-sm font-medium text-slate-500 dark:text-slate-400">2017 年 9 月 — 2021 年 6 月</span>
                    </div>
                    <p class="text-sm text-slate-600 dark:text-slate-400 leading-relaxed mt-2">
                        主修軟體工程與人機互動設計，曾擔任資訊研究社幹部並參與多次黑客松競賽獲得佳作。
                    </p>
                </div>

            </div>
        </section>

        <!-- ================= 6. 聯絡方式 (Contact Section) ================= -->
        <section id="contact" class="scroll-mt-24">
            <div class="p-8 sm:p-12 rounded-3xl bg-gradient-to-br from-slate-900 to-slate-800 dark:from-slate-900 dark:to-slate-900/90 text-white border border-slate-800 text-center shadow-xl">
                <h2 class="text-2xl sm:text-3xl font-bold mb-4">想一起合作或聊聊嗎？</h2>
                <p class="text-slate-300 max-w-xl mx-auto mb-8 leading-relaxed">
                    無論是工作機會、專案外包合作，或是單純想交流技術與設計想法，都歡迎隨時寫信給我，我會在 24 小時內回覆！
                </p>

                <!-- Email 顯示與一鍵複製按鈕 -->
                <!-- TODO: 修改為你的真實 Email 信箱 -->
                <div class="flex flex-col sm:flex-row items-center justify-center gap-3 max-w-md mx-auto">
                    <div class="w-full sm:w-auto flex-1 px-4 py-3.5 rounded-xl bg-slate-800/80 border border-slate-700 text-slate-200 font-mono text-sm select-all" id="email-text">
                        alex.chen@example.com
                    </div>
                    <button id="copy-email-btn" type="button" class="w-full sm:w-auto px-6 py-3.5 rounded-xl font-medium bg-blue-600 hover:bg-blue-500 text-white transition-colors flex items-center justify-center gap-2 shrink-0 cursor-pointer">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"></path></svg>
                        <span>複製信箱</span>
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- ================= 頁尾 (Footer) ================= -->
    <footer class="border-t border-slate-200 dark:border-slate-800/80 py-8 mt-12">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-between items-center gap-4 text-sm text-slate-500 dark:text-slate-400">
            <!-- TODO: 修改版權宣告名稱 -->
            <p>© 2026 陳小明 (Alex Chen). All rights reserved.</p>
            <p>Hosted on GitHub Pages · Built with Tailwind CSS</p>
        </div>
    </footer>

    <!-- ================= 複製成功提示氣泡 (Toast Notification) ================= -->
    <div id="toast" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="flex items-center gap-2.5 px-4 py-3 rounded-xl bg-slate-900 dark:bg-white text-white dark:text-slate-900 shadow-lg text-sm font-medium">
            <svg class="w-5 h-5 text-emerald-400 dark:text-emerald-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
            <span>已複製 Email 到剪貼簿！</span>
        </div>
    </div>

    <!-- ================= 互動功能腳本 (JavaScript) ================= -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // 1. 深色/淺色模式切換邏輯
            const themeToggleBtn = document.getElementById('theme-toggle');
            const darkIcon = document.getElementById('theme-toggle-dark-icon');
            const lightIcon = document.getElementById('theme-toggle-light-icon');

            // 初始化圖示狀態
            if (document.documentElement.classList.contains('dark')) {
                lightIcon.classList.remove('hidden');
            } else {
                darkIcon.classList.remove('hidden');
            }

            themeToggleBtn.addEventListener('click', () => {
                darkIcon.classList.toggle('hidden');
                lightIcon.classList.toggle('hidden');

                if (document.documentElement.classList.contains('dark')) {
                    document.documentElement.classList.remove('dark');
                    localStorage.setItem('color-theme', 'light');
                } else {
                    document.documentElement.classList.add('dark');
                    localStorage.setItem('color-theme', 'dark');
                }
            });

            // 2. 手機版漢堡選單切換邏輯
            const mobileMenuBtn = document.getElementById('mobile-menu-btn');
            const mobileMenu = document.getElementById('mobile-menu');
            const mobileLinks = document.querySelectorAll('.mobile-link');

            mobileMenuBtn.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });

            // 點擊手機版選單連結後自動收合選單
            mobileLinks.forEach(link => {
                link.addEventListener('click', () => {
                    mobileMenu.classList.add('hidden');
                });
            });

            // 3. 一鍵複製 Email 與 Toast 提示
            const copyBtn = document.getElementById('copy-email-btn');
            const emailText = document.getElementById('email-text').innerText.trim();
            const toast = document.getElementById('toast');
            let toastTimeout;

            copyBtn.addEventListener('click', () => {
                // 建立臨時 textarea 以相容各種瀏覽器與 iframe 環境
                const tempInput = document.createElement('textarea');
                tempInput.value = emailText;
                document.body.appendChild(tempInput);
                tempInput.select();
                try {
                    document.execCommand('copy');
                    showToast();
                } catch (err) {
                    console.error('複製失敗:', err);
                }
                document.body.removeChild(tempInput);
            });

            function showToast() {
                clearTimeout(toastTimeout);
                toast.classList.remove('translate-y-20', 'opacity-0');
                toastTimeout = setTimeout(() => {
                    toast.classList.add('translate-y-20', 'opacity-0');
                }, 2500);
            }
        });
    </script>
</body>
</html>
