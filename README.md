<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tida | 沖縄の自然と若者がつくるソーシャルコスメ</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Kiwi+Maru:wght@400;500&family=Patrick+Hand&family=Zen+Maru+Gothic:wght@400;700&display=swap" rel="stylesheet">
    <!-- Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        /* カスタムフォント設定 */
        body {
            font-family: 'Zen Maru Gothic', sans-serif;
            color: #4A4A4A;
            background-color: #FDFBF7;
        }
        .font-hand {
            font-family: 'Patrick Hand', cursive;
        }
        .font-serif-jp {
            font-family: 'Kiwi Maru', serif;
        }
        
        /* ヒーローセクション：太陽と海のグラデーション */
        .hero-bg {
            background: linear-gradient(135deg, #FF9966 0%, #FF5E62 100%); /* 太陽の赤オレンジ */
            position: relative;
            overflow: hidden;
        }
        /* 海のオーバーレイ */
        .hero-bg::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 50%;
            background: linear-gradient(to top, rgba(45, 189, 182, 0.4) 0%, transparent 100%);
            pointer-events: none;
        }

        /* 琉球紅型風の背景パターン */
        .bingata-bg {
            background-color: #ffffff;
            opacity: 0.8;
            background-image:  radial-gradient(#F59E0B 0.5px, transparent 0.5px), radial-gradient(#F59E0B 0.5px, #ffffff 0.5px);
            background-size: 20px 20px;
            background-position: 0 0, 10px 10px;
        }

        /* ふわっと現れるアニメーション */
        .fade-in-up {
            animation: fadeInUp 1s ease-out forwards;
            opacity: 0;
            transform: translateY(20px);
        }
        @keyframes fadeInUp {
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        
        /* テキストの強調色（沖縄の空と海） */
        .text-okinawa-blue {
            color: #008B8B; /* Dark Cyan */
        }
        
        /* ハイビスカス装飾 */
        .hibiscus-icon {
            position: absolute;
            opacity: 0.15;
            pointer-events: none;
            z-index: 0;
        }
    </style>
</head>
<body class="antialiased leading-relaxed overflow-x-hidden">

    <!-- ナビゲーション -->
    <nav class="fixed w-full z-50 bg-white/90 backdrop-blur-md shadow-sm border-b border-orange-100">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <div class="flex items-center gap-2">
                    <!-- ロゴ横の小さな花 -->
                    <span class="text-red-500"><i data-lucide="flower" class="w-6 h-6"></i></span>
                    <a href="#" class="font-hand text-3xl font-bold text-orange-500 tracking-wider">Tida</a>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#concept" class="text-gray-600 hover:text-orange-500 transition-colors font-medium">Concept</a>
                    <a href="#products" class="text-gray-600 hover:text-orange-500 transition-colors font-medium">Items</a>
                    <a href="#youth" class="text-gray-600 hover:text-orange-500 transition-colors font-medium">Project</a>
                </div>
                <div>
                    <a href="#shop" class="bg-gradient-to-r from-orange-400 to-red-400 hover:from-orange-500 hover:to-red-500 text-white px-5 py-2 rounded-full font-bold transition-all shadow-md transform hover:-translate-y-0.5 text-sm flex items-center gap-1">
                        <i data-lucide="shopping-bag" class="w-4 h-4"></i> Shop
                    </a>
                </div>
            </div>
        </div>
    </nav>

    <!-- ヒーローセクション -->
    <header class="hero-bg min-h-screen flex items-center justify-center pt-16 relative">
        <div class="absolute inset-0 z-0">
            <!-- 背景画像：人物（若者）と海 -->
            <img src="https://images.unsplash.com/photo-1515238152791-8216bfdf89a7?q=80&w=2000&auto=format&fit=crop" alt="Beach Girl" class="w-full h-full object-cover opacity-60 mix-blend-multiply">
        </div>

        <!-- 装飾：大きなハイビスカス（右下） -->
        <svg class="absolute bottom-10 right-0 w-64 h-64 text-white opacity-20 transform translate-x-1/4 translate-y-1/4 pointer-events-none" viewBox="0 0 24 24" fill="currentColor">
             <path d="M12 2C9.5 2 7.5 4 7.5 6.5C7.5 8.5 8.8 10.2 10.6 10.8C10.2 11.8 10 12.9 10 14C10 18.4 13.6 22 18 22C19.1 22 20.2 21.8 21.2 21.4C21.8 19.6 22 17.9 22 16.5C22 14 20 12 17.5 12C16 12 14.7 12.8 14 14C13.8 13.4 13.8 12.8 13.8 12.2C15.8 11.4 17.5 9.7 17.5 6.5C17.5 4 15.5 2 13 2H12M12 4H13C14.4 4 15.5 5.1 15.5 6.5C15.5 8.8 14.1 10.2 12.5 10.8C12.5 10.7 12.5 10.6 12.5 10.5C12.5 7.5 10.5 5.5 9.5 4.5C10.2 4.2 11.1 4 12 4M10.8 12.5C10.9 12.5 11 12.5 11.1 12.5C11.5 13.6 12 14.9 12 16.5C12 17.9 12.2 19.6 12.8 21.4C12.5 21.3 12.3 21.3 12 21.3C8.1 21.3 5 18.1 5 14.2C5 12.6 5.6 11.1 6.5 9.9C7.4 11.1 8.9 11.9 10.8 12.5Z"/>
        </svg>

        <div class="container mx-auto px-4 text-center relative z-10">
            <div class="fade-in-up bg-black/10 backdrop-blur-sm p-8 rounded-3xl inline-block border border-white/20">
                <span class="inline-block bg-white/95 text-okinawa-blue px-4 py-1 rounded-full text-sm font-bold mb-4 shadow-sm border border-teal-100">
                    <span class="text-red-400 mr-1">🌺</span> 沖縄の自然 × 学生のチカラ
                </span>
                <h1 class="font-serif-jp text-4xl md:text-7xl font-medium text-white mb-6 leading-tight drop-shadow-lg">
                    めんそーれ、<br>
                    太陽(てぃだ)の島へ。
                </h1>
                <p class="text-white text-lg md:text-xl mb-8 max-w-2xl mx-auto drop-shadow-md font-medium">
                    あなたの笑顔が、沖縄の未来を咲かせる。<br>
                    若者がつくる、”手の届く”ソーシャルコスメ。
                </p>
                <div class="flex flex-col sm:flex-row justify-center gap-4">
                    <a href="#products" class="bg-white text-orange-500 px-8 py-3 rounded-full font-bold shadow-lg hover:bg-orange-50 transition-all transform hover:scale-105 flex items-center justify-center gap-2">
                        <i data-lucide="sparkles" class="w-4 h-4"></i> 商品を見る
                    </a>
                    <a href="#concept" class="bg-transparent border-2 border-white text-white px-8 py-3 rounded-full font-bold hover:bg-white/20 transition-all">
                        ちむぐくる（想い）
                    </a>
                </div>
            </div>
        </div>
        
        <!-- 波のアニメーション -->
        <div class="absolute bottom-0 w-full">
            <svg class="block w-full h-[60px] text-[#FDFBF7]" viewBox="0 0 1200 120" preserveAspectRatio="none" fill="currentColor">
                <path d="M321.39,56.44c58-10.79,114.16-30.13,172-41.86,82.39-16.72,168.19-17.73,250.45-.39C823.78,31,906.67,72,985.66,92.83c70.05,18.48,146.53,26.09,214.34,3V0H0V27.35A600.21,600.21,0,0,0,321.39,56.44Z"></path>
            </svg>
        </div>
    </header>

    <!-- コンセプトセクション -->
    <section id="concept" class="py-20 bg-[#FDFBF7] relative overflow-hidden">
        <!-- 装飾：左上のハイビスカス -->
        <div class="hibiscus-icon top-0 left-0 text-red-300 transform -translate-x-1/4 -translate-y-1/4">
            <i data-lucide="flower-2" class="w-48 h-48"></i>
        </div>

        <div class="container mx-auto px-4 relative z-10">
            <div class="text-center mb-16">
                <div class="flex justify-center items-center gap-2 mb-2">
                    <span class="h-px w-8 bg-orange-300"></span>
                    <h2 class="font-hand text-4xl text-orange-500">Chimugukuru</h2>
                    <span class="h-px w-8 bg-orange-300"></span>
                </div>
                <p class="text-xl font-serif-jp text-gray-600">真心こめた、3つの約束</p>
            </div>

            <div class="grid md:grid-cols-3 gap-10">
                <!-- Card 1 -->
                <div class="bg-white p-8 rounded-t-full rounded-b-3xl shadow-sm hover:shadow-xl transition-shadow border-b-8 border-green-300 relative overflow-hidden group">
                    <div class="absolute top-0 left-0 w-full h-2 bg-green-300"></div>
                    <div class="w-20 h-20 bg-green-100 rounded-full flex items-center justify-center mx-auto mb-6 text-green-600 group-hover:scale-110 transition-transform">
                        <i data-lucide="leaf" class="w-10 h-10"></i>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-4 text-gray-800">島の恵みを守る</h3>
                    <p class="text-gray-600 text-sm leading-7 text-center">
                        農家さんから直接受け取る「月桃」。
                        捨てられるはずだった命を<span class="font-bold text-green-600 border-b border-green-300">アップサイクル</span>し、沖縄の自然環境を守る循環を作ります。
                    </p>
                </div>

                <!-- Card 2 -->
                <div class="bg-white p-8 rounded-t-full rounded-b-3xl shadow-sm hover:shadow-xl transition-shadow border-b-8 border-orange-300 relative overflow-hidden group">
                    <div class="absolute top-0 left-0 w-full h-2 bg-orange-300"></div>
                    <div class="w-20 h-20 bg-orange-100 rounded-full flex items-center justify-center mx-auto mb-6 text-orange-500 group-hover:scale-110 transition-transform">
                        <i data-lucide="users" class="w-10 h-10"></i>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-4 text-gray-800">若者がつくる未来</h3>
                    <p class="text-gray-600 text-sm leading-7 text-center">
                        <span class="font-bold text-orange-500 border-b border-orange-300">ウチナーンチュの学生</span>が企画・運営。
                        同世代だからわかる感性で、沖縄の新しい魅力を発信します。
                    </p>
                </div>

                <!-- Card 3 -->
                <div class="bg-white p-8 rounded-t-full rounded-b-3xl shadow-sm hover:shadow-xl transition-shadow border-b-8 border-blue-300 relative overflow-hidden group">
                    <div class="absolute top-0 left-0 w-full h-2 bg-blue-300"></div>
                    <div class="w-20 h-20 bg-blue-100 rounded-full flex items-center justify-center mx-auto mb-6 text-blue-500 group-hover:scale-110 transition-transform">
                        <i data-lucide="smile" class="w-10 h-10"></i>
                    </div>
                    <h3 class="text-xl font-bold text-center mb-4 text-gray-800">手の届くエシカル</h3>
                    <p class="text-gray-600 text-sm leading-7 text-center">
                        「環境に良い」を無理なく。
                        学生のお小遣いでも続けられる<span class="font-bold text-blue-500 border-b border-blue-300">シマ価格</span>で、ずっと愛せるコスメを届けます。
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- ミンサー柄の区切り線 -->
    <div class="w-full h-4 bg-orange-50 flex justify-center items-center gap-2 overflow-hidden py-6">
        <div class="flex gap-4 opacity-30">
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■■</span>
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■</span>
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■■</span>
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■</span>
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■■</span>
            <span class="text-red-400 font-bold text-xs tracking-[0.5em]">■■■■</span>
        </div>
    </div>

    <!-- 商品セクション -->
    <section id="products" class="py-20 bg-gradient-to-b from-teal-50 to-white relative overflow-hidden">
        <!-- 装飾：右側のハイビスカス -->
        <div class="hibiscus-icon bottom-20 right-0 text-teal-200 transform translate-x-1/4 rotate-12">
            <i data-lucide="flower" class="w-64 h-64"></i>
        </div>

        <div class="container mx-auto px-4 relative z-10">
            <div class="text-center mb-16">
                <span class="text-okinawa-blue font-bold tracking-widest text-sm uppercase bg-white px-3 py-1 rounded-full shadow-sm border border-teal-100">
                    <span class="text-red-400">🌺</span> Island Lineup
                </span>
                <h2 class="font-hand text-4xl text-gray-800 mt-3">Daily Care Items</h2>
                <p class="mt-4 text-gray-600">沖縄の風と水を、あなたの肌へ。</p>
            </div>

            <div class="grid md:grid-cols-3 gap-8 max-w-5xl mx-auto">
                <!-- 商品 1 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-md group hover:shadow-xl transition-all duration-300 border border-gray-100">
                    <div class="h-64 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1544367563-12123d832d34?q=80&w=1000&auto=format&fit=crop" alt="月桃化粧水" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute top-4 left-4 bg-red-400 text-white text-xs font-bold px-3 py-1 rounded-full shadow-md">
                            <i data-lucide="crown" class="w-3 h-3 inline mr-1"></i>人気No.1
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg text-gray-800 mb-1">月桃バランシングローション</h3>
                        <p class="text-xs text-gray-500 mb-4">さっぱり潤う、沖縄の朝の香り。</p>
                        
                        <div class="flex flex-col gap-2">
                            <div class="flex justify-between items-center bg-gray-50 p-3 rounded-lg border border-gray-100">
                                <span class="text-sm font-medium text-gray-600">ボトル (150ml)</span>
                                <span class="font-bold text-lg text-gray-800 font-hand">¥1,200</span>
                            </div>
                            <div class="flex justify-between items-center bg-green-50 p-3 rounded-lg border border-green-100">
                                <span class="text-sm font-medium text-green-700 flex items-center gap-1">
                                    <i data-lucide="recycle" class="w-3 h-3"></i> 詰め替え
                                </span>
                                <span class="font-bold text-lg text-green-700 font-hand">¥900</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 商品 2 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-md group hover:shadow-xl transition-all duration-300 border border-gray-100">
                    <div class="h-64 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1507525428034-b723cf961d3e?q=80&w=1000&auto=format&fit=crop" alt="モイスチャーミルク" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg text-gray-800 mb-1">とろりモイスチャーミルク</h3>
                        <p class="text-xs text-gray-500 mb-4">海風に負けない、ふっくら肌へ。</p>
                        
                        <div class="flex flex-col gap-2">
                            <div class="flex justify-between items-center bg-gray-50 p-3 rounded-lg border border-gray-100">
                                <span class="text-sm font-medium text-gray-600">ボトル (120ml)</span>
                                <span class="font-bold text-lg text-gray-800 font-hand">¥1,400</span>
                            </div>
                            <div class="flex justify-between items-center bg-green-50 p-3 rounded-lg border border-green-100">
                                <span class="text-sm font-medium text-green-700 flex items-center gap-1">
                                    <i data-lucide="recycle" class="w-3 h-3"></i> 詰め替え
                                </span>
                                <span class="font-bold text-lg text-green-700 font-hand">¥1,000</span>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- 商品 3 -->
                <div class="bg-white rounded-2xl overflow-hidden shadow-md group hover:shadow-xl transition-all duration-300 border border-gray-100">
                    <div class="h-64 bg-gray-200 relative overflow-hidden">
                        <img src="https://images.unsplash.com/photo-1600607686527-6fb886090705?q=80&w=1000&auto=format&fit=crop" alt="ネイチャーソープ" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500">
                        <div class="absolute bottom-0 right-0 p-2">
                             <span class="bg-white/80 backdrop-blur text-xs px-2 py-1 rounded text-gray-600">海泥(クチャ)配合</span>
                        </div>
                    </div>
                    <div class="p-6">
                        <h3 class="font-bold text-lg text-gray-800 mb-1">ピュアネイチャーソープ</h3>
                        <p class="text-xs text-gray-500 mb-4">余計なものは入れない、やさしい泡。</p>
                        
                        <div class="flex flex-col gap-2">
                            <div class="flex justify-between items-center bg-gray-50 p-3 rounded-lg border border-gray-100">
                                <span class="text-sm font-medium text-gray-600">標準サイズ</span>
                                <span class="font-bold text-lg text-gray-800 font-hand">¥600</span>
                            </div>
                            <div class="flex justify-between items-center p-3 rounded-lg border border-transparent">
                                <span class="text-xs text-gray-400">※パッケージレス販売もあり</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="text-center mt-12">
                <a href="#shop" class="inline-flex items-center gap-2 bg-gradient-to-r from-orange-400 to-red-400 hover:from-orange-500 hover:to-red-500 text-white px-8 py-4 rounded-full font-bold shadow-lg transition-all transform hover:scale-105">
                    オンラインショップへ
                    <i data-lucide="arrow-right" class="w-5 h-5"></i>
                </a>
            </div>
        </div>
    </section>

    <!-- 若者・コラボセクション (背景を紅型風に) -->
    <section id="youth" class="py-20 relative overflow-hidden bingata-bg">
        <div class="container mx-auto px-4 relative z-10">
            <div class="bg-white/95 backdrop-blur-sm rounded-[3rem] p-8 md:p-16 shadow-xl border-2 border-orange-100 flex flex-col md:flex-row items-center gap-10">
                <div class="md:w-1/2 relative">
                    <!-- 写真フレームを琉球瓦風の色味に -->
                    <div class="absolute inset-0 bg-red-400 rounded-3xl transform rotate-3 scale-105 opacity-20"></div>
                    <!-- 若者・学生の楽しげな写真に変更 -->
                    <img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?q=80&w=1000&auto=format&fit=crop" alt="学生たちの活動風景" class="rounded-3xl shadow-lg relative z-10 transform -rotate-2 hover:rotate-0 transition-transform duration-500">
                    
                    <!-- 写真に重ねるステッカー風要素 -->
                    <div class="absolute -bottom-4 -left-4 bg-yellow-400 text-yellow-900 font-hand font-bold px-4 py-2 rounded-full transform -rotate-6 shadow-md z-20">
                        Smile & Ethical!
                    </div>
                </div>
                <div class="md:w-1/2 text-left">
                    <span class="text-orange-500 font-bold text-sm tracking-wider flex items-center gap-2">
                        <i data-lucide="sun" class="w-4 h-4"></i> PROJECT & EDUCATION
                    </span>
                    <h2 class="font-serif-jp text-3xl font-bold mt-2 mb-6 text-gray-800">
                        「使う」だけじゃない。<br>
                        一緒に「ゆいまーる」。
                    </h2>
                    <p class="text-gray-600 leading-8 mb-6">
                        Tidaは、地元の高校生・大学生と一緒に創るブランドです。<br>
                        「ゆいまーる（助け合い）」の精神で、農業体験から商品開発まで、沖縄の未来を担う若者たちと活動しています。
                    </p>
                    <ul class="space-y-3 mb-8">
                        <li class="flex items-center gap-3 text-gray-700 bg-orange-50 p-2 rounded-lg">
                            <span class="text-orange-500"><i data-lucide="sprout" class="w-5 h-5"></i></span>
                            農業体験・素材の収穫（ハルサー体験）
                        </li>
                        <li class="flex items-center gap-3 text-gray-700 bg-orange-50 p-2 rounded-lg">
                            <span class="text-orange-500"><i data-lucide="users" class="w-5 h-5"></i></span>
                            学生による新商品企画会議
                        </li>
                    </ul>
                    <button class="text-orange-500 font-bold border-b-2 border-orange-500 hover:text-red-500 hover:border-red-500 transition-colors">
                        活動レポートを見る
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- フッター -->
    <footer class="bg-gray-800 text-white py-12 border-t-4 border-orange-400 relative overflow-hidden">
        <!-- フッター背景装飾 -->
        <div class="hibiscus-icon bottom-0 left-0 text-gray-700 transform -translate-x-1/4 translate-y-1/4">
             <i data-lucide="flower-2" class="w-64 h-64"></i>
        </div>

        <div class="container mx-auto px-4 relative z-10">
            <div class="flex flex-col md:flex-row justify-between items-center mb-10">
                <div class="text-center md:text-left mb-6 md:mb-0">
                    <div class="flex items-center gap-2 justify-center md:justify-start">
                        <span class="font-hand text-4xl font-bold text-orange-400">Tida</span>
                    </div>
                    <p class="text-gray-400 text-sm mt-2">Okinawa Social Cosmetic Brand</p>
                    <p class="text-orange-200 text-sm mt-1 font-serif-jp">にふぇーでーびる（ありがとうございます）</p>
                </div>
                <div class="flex gap-6">
                    <a href="#" class="w-10 h-10 bg-gray-700 rounded-full flex items-center justify-center hover:bg-gradient-to-tr hover:from-yellow-400 hover:to-purple-600 transition-all">
                        <i data-lucide="instagram" class="w-5 h-5"></i>
                    </a>
                    <a href="#" class="w-10 h-10 bg-gray-700 rounded-full flex items-center justify-center hover:bg-black transition-colors">
                        <img src="https://cdn.simpleicons.org/tiktok/white" class="w-4 h-4" alt="TikTok">
                    </a>
                </div>
            </div>
            
            <div class="border-t border-gray-700 pt-8 flex flex-col md:flex-row justify-between items-center text-sm text-gray-400">
                <div class="flex gap-4 mb-4 md:mb-0">
                    <a href="#" class="hover:text-white">特定商取引法に基づく表記</a>
                    <a href="#" class="hover:text-white">プライバシーポリシー</a>
                    <a href="#" class="hover:text-white">お問い合わせ</a>
                </div>
                <p>&copy; 2025 Tida Project. All Rights Reserved.</p>
            </div>
        </div>
    </footer>

    <!-- アイコンの初期化 -->
    <script>
        lucide.createIcons();
    </script>
</body>
</html>
