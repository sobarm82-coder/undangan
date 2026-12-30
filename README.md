[undangan_pernikahan_ala_whatsapp_raka_nadia.html](https://github.com/user-attachments/files/37018439/undangan_pernikahan_ala_whatsapp_raka_nadia.html)
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Undangan Pernikahan — Raka & Nadia</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter / Roboto (Mirip WhatsApp) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'Helvetica Neue', 'Arial', 'sans-serif'],
                    },
                    colors: {
                        wa: {
                            teal: '#075E54',
                            darkTeal: '#054c44',
                            green: '#25D366',
                            send: '#00A884',
                            bubbleOut: '#DCF8C6',
                            bubbleIn: '#FFFFFF',
                            bg: '#ECE5DD',
                            blueCheck: '#53BDEB',
                            meta: '#667781',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        /* Background pattern doodle khas WhatsApp menggunakan SVG Data URI ringan */
        .wa-wallpaper {
            background-color: #EFEAE2;
            background-image: url("data:image/svg+xml,%3Csvg width='120' height='120' viewBox='0 0 120 120' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' stroke='%23d4cbc1' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round' opacity='0.65'%3E%3Cpath d='M25 22c0-3 2.5-5 5-5s5 2 5 5c0 4-5 8-5 8s-5-4-5-8z'/%3E%3Ccircle cx='85' cy='25' r='8'/%3E%3Cpath d='M85 21v4l3 2'/%3E%3Cpath d='M20 80l8-8 8 8-8 8z'/%3E%3Cpath d='M75 78c4-6 14-6 18 0-4 6-14 6-18 0z'/%3E%3Ccircle cx='84' cy='78' r='2'/%3E%3Cpath d='M52 48l3 6 6 1-4.5 4 1 6-5.5-3-5.5 3 1-6-4.5-4 6-1z'/%3E%3Cpath d='M15 50h12M21 44v12'/%3E%3Cpath d='M95 52c2-3 6-3 8 0s-2 7-4 9c-2-2-6-6-4-9z'/%3E%3Ccircle cx='50' cy='100' r='5'/%3E%3Ccircle cx='60' cy='100' r='5'/%3E%3C/g%3E%3C/svg%3E");
            background-repeat: repeat;
        }

        /* Ekor (tail) bubble chat masuk & keluar */
        .bubble-in {
            position: relative;
            border-top-left-radius: 0 !important;
        }
        .bubble-in::before {
            content: "";
            position: absolute;
            top: 0;
            left: -8px;
            width: 0;
            height: 0;
            border-top: 10px solid #FFFFFF;
            border-left: 10px solid transparent;
        }

        .bubble-out {
            position: relative;
            border-top-right-radius: 0 !important;
        }
        .bubble-out::before {
            content: "";
            position: absolute;
            top: 0;
            right: -8px;
            width: 0;
            height: 0;
            border-top: 10px solid #DCF8C6;
            border-right: 10px solid transparent;
        }

        /* Animasi masuk pesan */
        @keyframes msgPop {
            0% {
                opacity: 0;
                transform: translateY(12px) scale(0.97);
            }
            100% {
                opacity: 1;
                transform: translateY(0) scale(1);
            }
        }
        .animate-msg {
            animation: msgPop 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
        }

        /* Animasi titik tiga mengetik */
        @keyframes typingBounce {
            0%, 60%, 100% {
                transform: translateY(0);
                opacity: 0.45;
            }
            30% {
                transform: translateY(-4px);
                opacity: 1;
            }
        }
        .typing-dot {
            animation: typingBounce 1.2s infinite ease-in-out;
        }
        .typing-dot:nth-child(2) {
            animation-delay: 0.18s;
        }
        .typing-dot:nth-child(3) {
            animation-delay: 0.36s;
        }

        /* Scrollbar halus di dalam area chat */
        .chat-scroll::-webkit-scrollbar {
            width: 4px;
        }
        .chat-scroll::-webkit-scrollbar-track {
            background: transparent;
        }
        .chat-scroll::-webkit-scrollbar-thumb {
            background-color: rgba(0, 0, 0, 0.18);
            border-radius: 9999px;
        }

        /* Tinggi layar dinamis aman untuk browser mobile */
        .app-shell {
            height: 100vh;
            height: 100dvh;
        }

        /* Animasi putar halus untuk ikon musik saat playing */
        @keyframes slowSpin {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        .music-playing {
            animation: slowSpin 4s linear infinite;
        }
    </style>
</head>
<body class="bg-slate-200 flex items-center justify-center min-h-screen antialiased selection:bg-wa-green/30">

    <!-- Audio Latar Romantis (Placeholder aman bebas error CORS) -->
    <audio id="bgMusic" loop preload="none">
        <source src="https://cdn.pixabay.com/download/audio/2022/05/27/audio_1808fbf07a.mp3?filename=lofi-study-112191.mp3" type="audio/mpeg">
    </audio>

    <!-- Frame Utama Smartphone (max-width: 480px di tengah desktop) -->
    <div class="app-shell w-full max-w-[480px] bg-wa-bg flex flex-col relative shadow-2xl overflow-hidden md:rounded-2xl md:h-[94dvh] md:my-auto border-x border-black/5">

        <!-- 1. HEADER WHATSAPP (Sticky Top) -->
        <header class="bg-wa-teal text-white px-2.5 py-2.5 flex items-center justify-between shadow-md z-30 shrink-0">
            <div class="flex items-center gap-2 min-w-0">
                <!-- Tombol Kembali -->
                <button type="button" onclick="window.scrollTo({top:0, behavior:'smooth'})" class="p-1.5 rounded-full hover:bg-white/10 active:bg-white/20 transition shrink-0" aria-label="Kembali">
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
                    </svg>
                </button>
                <!-- Foto Profil Bulat Pasangan -->
                <div class="w-10 h-10 rounded-full overflow-hidden border border-white/25 shrink-0 bg-wa-darkTeal">
                    <img id="headerAvatar" src="https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=400&q=80" alt="Foto Pasangan" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/200x200/075E54/FFFFFF?text=R%26N'">
                </div>
                <!-- Nama Pasangan & Status Online/Mengetik -->
                <div class="min-w-0 leading-tight">
                    <h1 id="headerTitle" class="font-semibold text-[15.5px] truncate">Raka & Nadia</h1>
                    <p id="headerStatus" class="text-[11.5px] text-white/80 truncate transition-colors">Online</p>
                </div>
            </div>

            <!-- Aksi Kanan Header: Tombol Telepon, Musik & Custom/Edit -->
            <div class="flex items-center gap-0.5 shrink-0">
                <!-- Tombol Telepon (Voice Call) -->
                <button id="callBtn" type="button" onclick="startVoiceCall()" class="w-9 h-9 rounded-full flex items-center justify-center hover:bg-white/10 active:bg-white/20 transition" title="Panggilan Suara" aria-label="Panggilan Suara">
                    <svg class="w-[19px] h-[19px]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
                    </svg>
                </button>
                <!-- Tombol Musik Play/Pause -->
                <button id="musicBtn" type="button" onclick="toggleMusic()" class="w-9 h-9 rounded-full flex items-center justify-center hover:bg-white/10 active:bg-white/20 transition relative" title="Putar / Jeda Musik" aria-label="Toggle Musik">
                    <!-- Ikon Musik Play -->
                    <svg id="musicIconOff" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zM9 10l12-3" />
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3l18 18" class="text-rose-200" />
                    </svg>
                    <!-- Ikon Musik Active -->
                    <svg id="musicIconOn" class="w-5 h-5 hidden music-playing text-wa-green" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 19V6l12-3v13M9 19c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2zm12-3c0 1.105-1.343 2-3 2s-3-.895-3-2 1.343-2 3-2 3 .895 3 2z" />
                    </svg>
                </button>
                <!-- Tombol Custom / Edit Undangan -->
                <button id="editBtn" type="button" onclick="openEditorModal()" class="w-9 h-9 rounded-full flex items-center justify-center hover:bg-white/10 active:bg-white/20 transition" title="Custom Undangan" aria-label="Custom Undangan">
                    <svg class="w-[19px] h-[19px]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                    </svg>
                </button>
            </div>
        </header>

        <!-- 2. AREA OBROLAN (Scrollable) -->
        <main id="chatContainer" class="flex-1 wa-wallpaper overflow-y-auto chat-scroll px-3.5 py-4 space-y-2.5 pb-6 scroll-smooth">
            <!-- Label Tanggal ala WhatsApp -->
            <div class="flex justify-center mb-2">
                <span class="bg-[#E1F3FB] text-[#54656F] text-[11px] font-medium px-3 py-1 rounded-lg shadow-sm uppercase tracking-wide">
                    Hari Ini
                </span>
            </div>

            <!-- Info Enkripsi ala WhatsApp -->
            <div class="flex justify-center mb-3">
                <div class="bg-[#FFEECD] text-[#54656F] text-[11px] text-center px-3 py-1.5 rounded-lg shadow-sm max-w-[92%] leading-snug">
                    🔒 Undangan digital ini bersifat pribadi untuk <strong id="guestLabelTop">Bapak/Ibu/Saudara/i</strong>. Terima kasih telah hadir di hari bahagia kami.
                </div>
            </div>

            <!-- Pesan-pesan dinamis akan dimasukkan oleh JavaScript di sini -->
            <div id="messagesList" class="space-y-2.5"></div>

            <!-- Area Quick Reply (Tombol Buka Undangan) -->
            <div id="quickReplyArea" class="hidden pt-2 flex justify-end animate-msg">
                <button id="openInvitationBtn" type="button" onclick="handleOpenInvitation()" class="bg-wa-green hover:bg-[#1ebe5a] active:scale-95 text-white font-semibold text-sm px-5 py-2.5 rounded-full shadow-md flex items-center gap-2 transition cursor-pointer">
                    <span>Buka Undangan</span>
                    <span class="text-base leading-none">✨</span>
                </button>
            </div>
        </main>

        <!-- 3. AREA INPUT RSVP & UCAPAN (Sticky Bottom) -->
        <footer id="rsvpFooter" class="bg-[#F0F2F5] px-2 pt-2 pb-2.5 border-t border-black/5 shrink-0 z-20">
            <!-- Toggle Status Kehadiran Ringkas -->
            <div class="flex items-center justify-between gap-2 mb-2 px-1">
                <span class="text-[11px] font-medium text-wa-meta">Konfirmasi Kehadiran:</span>
                <div class="flex items-center gap-1.5">
                    <button type="button" data-status="Hadir" onclick="setAttendance('Hadir')" class="attendance-btn text-[11px] font-semibold px-3 py-1 rounded-full border transition bg-wa-teal text-white border-wa-teal shadow-sm">
                        ✓ Hadir
                    </button>
                    <button type="button" data-status="Tidak Hadir" onclick="setAttendance('Tidak Hadir')" class="attendance-btn text-[11px] font-semibold px-3 py-1 rounded-full border transition bg-white text-wa-meta border-slate-300">
                        ✕ Tidak Hadir
                    </button>
                </div>
            </div>

            <!-- Bar Input Pesan ala WhatsApp -->
            <form id="rsvpForm" onsubmit="handleSendRSVP(event)" class="flex items-end gap-2">
                <div class="flex-1 bg-white rounded-3xl px-3.5 py-2 shadow-sm flex flex-col gap-1 border border-black/5">
                    <input id="rsvpName" type="text" placeholder="Nama Anda" class="text-[12px] font-semibold text-wa-teal focus:outline-none border-b border-slate-100 pb-0.5 bg-transparent" required>
                    <textarea id="rsvpMessage" rows="1" placeholder="Tulis ucapan & doa..." class="text-[14px] text-slate-800 placeholder:text-slate-400 focus:outline-none resize-none max-h-20 bg-transparent leading-snug" required></textarea>
                </div>
                <button type="submit" class="w-11 h-11 rounded-full bg-wa-send hover:bg-[#008f6f] active:scale-95 text-white flex items-center justify-center shadow-md transition shrink-0" aria-label="Kirim Ucapan">
                    <svg class="w-5 h-5 translate-x-0.5" fill="currentColor" viewBox="0 0 24 24">
                        <path d="M2.01 21L23 12 2.01 3 2 10l15 2-15 2z"/>
                    </svg>
                </button>
            </form>
        </footer>

        <!-- 4. MODAL LIGHTBOX GALERI FOTO -->
        <div id="lightboxModal" class="fixed inset-0 bg-black/95 z-50 hidden items-center justify-center p-4" onclick="closeLightbox()">
            <button type="button" onclick="closeLightbox()" class="absolute top-4 right-4 w-10 h-10 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center transition" aria-label="Tutup Preview">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
            <div class="max-w-full max-h-[85vh] flex flex-col items-center gap-3" onclick="event.stopPropagation()">
                <img id="lightboxImg" src="" alt="Preview Foto" class="max-w-full max-h-[75vh] rounded-lg object-contain shadow-2xl">
                <p id="lightboxCaption" class="text-white/90 text-sm font-medium text-center"></p>
            </div>
        </div>

        <!-- 5. NOTIFIKASI TOAST (Salin Rekening / RSVP Terkirim) -->
        <div id="toast" class="fixed bottom-24 left-1/2 -translate-x-1/2 bg-[#202C33] text-white text-[13px] font-medium px-4 py-2.5 rounded-full shadow-xl opacity-0 pointer-events-none transition-all duration-300 z-[70] whitespace-nowrap">
            Nomor rekening berhasil disalin!
        </div>

        <!-- 6. AUDIO ELEMENT UNTUK VOICE CALL CUSTOM -->
        <audio id="voiceAudio" preload="none"></audio>

        <!-- 7. OVERLAY PANGGILAN SUARA (VOICE CALL ALA WHATSAPP) -->
        <div id="callOverlay" class="fixed inset-0 z-[60] hidden flex-col items-center justify-between text-white overflow-hidden">
            <!-- Background Blur Foto Profil -->
            <div id="callBgBlur" class="absolute inset-0 bg-cover bg-center scale-110 blur-2xl opacity-45 bg-[#0b1f1c]"></div>
            <div class="absolute inset-0 bg-gradient-to-b from-[#075E54]/85 via-[#0b1f1c]/80 to-[#071412]/95"></div>

            <!-- Info Atas Panggilan -->
            <div class="relative z-10 w-full flex flex-col items-center pt-12 px-6 text-center">
                <div class="flex items-center gap-1.5 text-white/75 text-[12px] mb-5">
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <rect x="5" y="11" width="14" height="10" rx="2"/>
                        <path d="M8 11V7a4 4 0 118 0v4"/>
                    </svg>
                    <span>Panggilan Suara Undangan</span>
                </div>

                <h2 id="callCoupleName" class="text-[24px] font-semibold tracking-tight leading-tight">Raka & Nadia</h2>
                <p id="callStatusText" class="text-[15px] text-white/85 mt-1.5 font-medium">Memanggil...</p>
                <p id="callSourceBadge" class="text-[11px] text-emerald-200/90 mt-2 bg-white/10 px-3 py-0.5 rounded-full hidden"></p>
            </div>

            <!-- Foto Profil Bulat Besar di Tengah -->
            <div class="relative z-10 flex items-center justify-center my-auto">
                <div id="callPulseRing" class="absolute w-44 h-44 rounded-full bg-wa-green/25 animate-ping"></div>
                <div class="w-36 h-36 rounded-full overflow-hidden border-4 border-white/25 shadow-2xl relative z-10 bg-wa-teal">
                    <img id="callAvatarImg" src="" alt="Foto Pengantin" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/200x200/075E54/FFFFFF?text=R%26N'">
                </div>
            </div>

            <!-- Kontrol Bawah Panggilan -->
            <div class="relative z-10 w-full max-w-[360px] pb-12 px-6">
                <div class="bg-black/35 backdrop-blur-md rounded-3xl px-6 py-4 flex items-center justify-around shadow-xl border border-white/10">
                    <!-- Speaker Toggle -->
                    <button id="callSpeakerBtn" type="button" onclick="toggleCallSpeaker()" class="flex flex-col items-center gap-1.5 text-white/90 hover:text-white transition">
                        <span id="callSpeakerIconWrap" class="w-12 h-12 rounded-full bg-white/15 flex items-center justify-center transition">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5z"/>
                                <path stroke-linecap="round" stroke-linejoin="round" d="M15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"/>
                            </svg>
                        </span>
                        <span class="text-[11px]">Speaker</span>
                    </button>

                    <!-- Mute Toggle -->
                    <button id="callMuteBtn" type="button" onclick="toggleCallMute()" class="flex flex-col items-center gap-1.5 text-white/90 hover:text-white transition">
                        <span id="callMuteIconWrap" class="w-12 h-12 rounded-full bg-white/15 flex items-center justify-center transition">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 11a7 7 0 01-7 7m0 0a7 7 0 01-7-7m7 7v4m0 0H8m4 0h4m-4-8a3 3 0 01-3-3V5a3 3 0 116 0v6a3 3 0 01-3 3z"/>
                            </svg>
                        </span>
                        <span class="text-[11px]">Mute</span>
                    </button>

                    <!-- Tombol Merah Tutup Telepon -->
                    <button type="button" onclick="endVoiceCall()" class="flex flex-col items-center gap-1.5 text-white transition">
                        <span class="w-12 h-12 rounded-full bg-rose-600 hover:bg-rose-700 active:scale-95 flex items-center justify-center shadow-lg transition">
                            <svg class="w-6 h-6 rotate-[135deg]" fill="currentColor" viewBox="0 0 24 24">
                                <path d="M6.62 10.79a15.05 15.05 0 006.59 6.59l2.2-2.2a1 1 0 011.01-.24c1.12.37 2.33.57 3.58.57a1 1 0 011 1V20a1 1 0 01-1 1A17 17 0 013 4a1 1 0 011-1h3.5a1 1 0 011 1c0 1.25.2 2.46.57 3.58a1 1 0 01-.25 1.01l-2.2 2.2z"/>
                            </svg>
                        </span>
                        <span class="text-[11px]">Tutup</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- 8. MODAL / DRAWER CUSTOM EDITOR UNDANGAN -->
        <div id="editorModal" class="fixed inset-0 bg-black/60 z-[55] hidden items-end sm:items-center justify-center sm:p-4" onclick="closeEditorModal()">
            <div class="bg-white w-full max-w-[480px] h-[90dvh] sm:h-[85vh] rounded-t-2xl sm:rounded-2xl flex flex-col shadow-2xl overflow-hidden" onclick="event.stopPropagation()">
                <!-- Header Modal Editor -->
                <div class="bg-wa-teal text-white px-4 py-3 flex items-center justify-between shrink-0">
                    <div>
                        <h3 class="font-semibold text-[15px] leading-tight">Custom Undangan</h3>
                        <p class="text-[11px] text-white/80">Ubah seluruh data, foto, rekening & voice call</p>
                    </div>
                    <button type="button" onclick="closeEditorModal()" class="w-8 h-8 rounded-full hover:bg-white/15 flex items-center justify-center transition" aria-label="Tutup Editor">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                        </svg>
                    </button>
                </div>

                <!-- Tab Navigasi Editor -->
                <div class="flex overflow-x-auto border-b border-slate-200 bg-slate-50 px-2 py-1.5 gap-1 shrink-0">
                    <button type="button" data-tab="tamu" onclick="switchEditorTab('tamu')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap bg-wa-teal text-white">Tamu</button>
                    <button type="button" data-tab="mempelai" onclick="switchEditorTab('mempelai')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70">Mempelai</button>
                    <button type="button" data-tab="acara" onclick="switchEditorTab('acara')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70">Acara</button>
                    <button type="button" data-tab="galeri" onclick="switchEditorTab('galeri')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70">Galeri</button>
                    <button type="button" data-tab="amplop" onclick="switchEditorTab('amplop')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70">Amplop</button>
                    <button type="button" data-tab="audio" onclick="switchEditorTab('audio')" class="editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70">Audio & Voice</button>
                </div>

                <!-- Isi Form Editor (Scrollable) -->
                <div class="flex-1 overflow-y-auto p-4 space-y-4 text-[13px] chat-scroll">
                    <!-- TAB 1: TAMU & PESAN PEMBUKA -->
                    <div id="tab-tamu" class="editor-panel space-y-3">
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Nama Tamu Undangan</label>
                            <input id="edGuestName" type="text" placeholder="Contoh: Budi Santoso" class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal">
                            <p class="text-[11px] text-slate-500 mt-1">Otomatis sinkron dengan parameter URL <code>?to=Nama+Tamu</code>.</p>
                        </div>
                        <button type="button" onclick="copyInvitationLink()" class="w-full bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-wa-teal font-semibold py-2 rounded-lg text-[12.5px] transition">
                            🔗 Salin Link Undangan (?to=...)
                        </button>
                        <hr class="border-slate-200">
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Salam Pembuka</label>
                            <input id="edGreetingTitle" type="text" class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal">
                        </div>
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Isi Pesan Pembuka</label>
                            <textarea id="edOpeningText" rows="3" class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal"></textarea>
                        </div>
                    </div>

                    <!-- TAB 2: MEMPELAI -->
                    <div id="tab-mempelai" class="editor-panel hidden space-y-3">
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Judul Header (Nama Panggilan)</label>
                            <input id="edCoupleShort" type="text" placeholder="Raka & Nadia" class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal">
                        </div>
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Foto Profil Header (URL / Upload)</label>
                            <div class="flex gap-2">
                                <input id="edCoupleAvatar" type="text" placeholder="https://..." class="flex-1 border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal min-w-0">
                                <label class="bg-slate-100 hover:bg-slate-200 text-slate-700 px-3 py-2 rounded-lg text-[11.5px] font-semibold cursor-pointer shrink-0">
                                    Upload
                                    <input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edCoupleAvatar')">
                                </label>
                            </div>
                        </div>

                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2.5">
                            <p class="font-bold text-wa-teal text-[12px]">Mempelai Pria</p>
                            <input id="edGroomName" type="text" placeholder="Nama Lengkap Pria" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal">
                            <input id="edGroomParents" type="text" placeholder="Putra dari Bpk. ... & Ibu ..." class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal">
                            <div class="flex gap-2">
                                <input id="edGroomPhoto" type="text" placeholder="URL Foto Pria" class="flex-1 border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal min-w-0">
                                <label class="bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg text-[11.5px] font-semibold cursor-pointer shrink-0">
                                    Upload
                                    <input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edGroomPhoto')">
                                </label>
                            </div>
                        </div>

                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2.5">
                            <p class="font-bold text-wa-teal text-[12px]">Mempelai Wanita</p>
                            <input id="edBrideName" type="text" placeholder="Nama Lengkap Wanita" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal">
                            <input id="edBrideParents" type="text" placeholder="Putri dari Bpk. ... & Ibu ..." class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal">
                            <div class="flex gap-2">
                                <input id="edBridePhoto" type="text" placeholder="URL Foto Wanita" class="flex-1 border border-slate-300 rounded-lg px-3 py-1.5 bg-white focus:outline-none focus:border-wa-teal min-w-0">
                                <label class="bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg text-[11.5px] font-semibold cursor-pointer shrink-0">
                                    Upload
                                    <input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edBridePhoto')">
                                </label>
                            </div>
                        </div>
                    </div>

                    <!-- TAB 3: ACARA -->
                    <div id="tab-acara" class="editor-panel hidden space-y-3">
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">Akad Nikah</p>
                            <input id="edAkadDate" type="text" placeholder="Hari, Tanggal" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edAkadTime" type="text" placeholder="Jam" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edAkadPlace" type="text" placeholder="Tempat / Alamat" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                        </div>

                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">Resepsi</p>
                            <input id="edResepsiDate" type="text" placeholder="Hari, Tanggal" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edResepsiTime" type="text" placeholder="Jam" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edResepsiPlace" type="text" placeholder="Tempat / Alamat" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                        </div>

                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Target Countdown Timer</label>
                            <input id="edEventDateTime" type="datetime-local" class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal">
                        </div>
                        <div>
                            <label class="block text-[11.5px] font-semibold text-slate-700 mb-1">Link Google Maps</label>
                            <input id="edMapsUrl" type="url" placeholder="https://maps.google.com/..." class="w-full border border-slate-300 rounded-lg px-3 py-2 focus:outline-none focus:border-wa-teal">
                        </div>
                    </div>

                    <!-- TAB 4: GALERI FOTO -->
                    <div id="tab-galeri" class="editor-panel hidden space-y-2.5">
                        <p class="text-[11.5px] text-slate-500">Masukkan URL atau upload file foto lokal untuk 4 grid galeri prewedding.</p>
                        <div class="p-2.5 bg-slate-50 rounded-lg border border-slate-200 space-y-1.5">
                            <div class="flex gap-2">
                                <input id="edGal0" type="text" placeholder="URL Foto 1" class="flex-1 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-[12px] min-w-0">
                                <label class="bg-white border border-slate-300 px-2.5 py-1.5 rounded-lg text-[11px] font-semibold cursor-pointer shrink-0">Upload<input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edGal0')"></label>
                            </div>
                            <input id="edGalCap0" type="text" placeholder="Caption foto 1" class="w-full border border-slate-300 rounded-lg px-2.5 py-1 bg-white text-[11.5px]">
                        </div>
                        <div class="p-2.5 bg-slate-50 rounded-lg border border-slate-200 space-y-1.5">
                            <div class="flex gap-2">
                                <input id="edGal1" type="text" placeholder="URL Foto 2" class="flex-1 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-[12px] min-w-0">
                                <label class="bg-white border border-slate-300 px-2.5 py-1.5 rounded-lg text-[11px] font-semibold cursor-pointer shrink-0">Upload<input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edGal1')"></label>
                            </div>
                            <input id="edGalCap1" type="text" placeholder="Caption foto 2" class="w-full border border-slate-300 rounded-lg px-2.5 py-1 bg-white text-[11.5px]">
                        </div>
                        <div class="p-2.5 bg-slate-50 rounded-lg border border-slate-200 space-y-1.5">
                            <div class="flex gap-2">
                                <input id="edGal2" type="text" placeholder="URL Foto 3" class="flex-1 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-[12px] min-w-0">
                                <label class="bg-white border border-slate-300 px-2.5 py-1.5 rounded-lg text-[11px] font-semibold cursor-pointer shrink-0">Upload<input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edGal2')"></label>
                            </div>
                            <input id="edGalCap2" type="text" placeholder="Caption foto 3" class="w-full border border-slate-300 rounded-lg px-2.5 py-1 bg-white text-[11.5px]">
                        </div>
                        <div class="p-2.5 bg-slate-50 rounded-lg border border-slate-200 space-y-1.5">
                            <div class="flex gap-2">
                                <input id="edGal3" type="text" placeholder="URL Foto 4" class="flex-1 border border-slate-300 rounded-lg px-2.5 py-1.5 bg-white text-[12px] min-w-0">
                                <label class="bg-white border border-slate-300 px-2.5 py-1.5 rounded-lg text-[11px] font-semibold cursor-pointer shrink-0">Upload<input type="file" accept="image/*" class="hidden" onchange="handleImageUpload(this, 'edGal3')"></label>
                            </div>
                            <input id="edGalCap3" type="text" placeholder="Caption foto 4" class="w-full border border-slate-300 rounded-lg px-2.5 py-1 bg-white text-[11.5px]">
                        </div>
                    </div>

                    <!-- TAB 5: AMPLOP DIGITAL (2 REKENING) -->
                    <div id="tab-amplop" class="editor-panel hidden space-y-3">
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">Rekening 1 (Utama)</p>
                            <input id="edBank1" type="text" placeholder="Nama Bank / E-wallet" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edAcc1" type="text" placeholder="Nomor Rekening" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white font-mono">
                            <input id="edHolder1" type="text" placeholder="Atas Nama" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                        </div>
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">Rekening 2 (Opsional)</p>
                            <input id="edBank2" type="text" placeholder="Nama Bank / E-wallet (kosongkan jika tidak perlu)" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <input id="edAcc2" type="text" placeholder="Nomor Rekening" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white font-mono">
                            <input id="edHolder2" type="text" placeholder="Atas Nama" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                        </div>
                    </div>

                    <!-- TAB 6: AUDIO (MUSIK LATAR & VOICE CALL) -->
                    <div id="tab-audio" class="editor-panel hidden space-y-3">
                        <div class="p-3 bg-slate-50 rounded-xl border border-slate-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">🎵 Musik Latar (MP3)</p>
                            <input id="edMusicUrl" type="text" placeholder="https://.../lagu.mp3" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <label class="inline-block bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg text-[11.5px] font-semibold cursor-pointer">
                                📁 Upload File MP3 Lokal
                                <input type="file" accept="audio/*" class="hidden" onchange="handleAudioUpload(this, 'music')">
                            </label>
                            <p id="edMusicStatus" class="text-[11px] text-slate-500"></p>
                        </div>

                        <div class="p-3 bg-emerald-50/70 rounded-xl border border-emerald-200 space-y-2">
                            <p class="font-bold text-wa-teal text-[12px]">📞 Custom Voice Call (Suara Telepon)</p>
                            <input id="edVoiceUrl" type="text" placeholder="URL audio MP3/WAV/M4A/OGG (opsional)" class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white">
                            <label class="inline-block bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 px-3 py-1.5 rounded-lg text-[11.5px] font-semibold cursor-pointer">
                                🎙️ Upload Audio Voice Lokal
                                <input type="file" accept="audio/*" class="hidden" onchange="handleAudioUpload(this, 'voice')">
                            </label>
                            <p id="edVoiceStatus" class="text-[11px] text-slate-600"></p>
                            <hr class="border-emerald-200/80 my-1">
                            <label class="block text-[11.5px] font-semibold text-slate-700">Teks Sapaan Suara Otomatis (Fallback TTS Bahasa Indonesia)</label>
                            <textarea id="edVoiceTTSText" rows="3" placeholder="Teks yang akan dibacakan otomatis jika belum ada audio voice..." class="w-full border border-slate-300 rounded-lg px-3 py-1.5 bg-white text-[12px]"></textarea>
                            <p class="text-[10.5px] text-slate-500">Digunakan otomatis saat Anda menekan ikon Telepon jika belum mengunggah/memasukkan URL audio voice.</p>
                        </div>
                    </div>
                </div>

                <!-- Footer Tombol Simpan & Reset -->
                <div class="p-3 border-t border-slate-200 bg-slate-50 flex items-center gap-2 shrink-0">
                    <button type="button" onclick="resetToDefaultData()" class="px-3.5 py-2.5 rounded-lg border border-rose-200 bg-white hover:bg-rose-50 text-rose-600 text-[12.5px] font-semibold transition">
                        Reset Default
                    </button>
                    <button type="button" onclick="saveAndApplyCustomData()" class="flex-1 bg-wa-teal hover:bg-wa-darkTeal text-white text-[13px] font-semibold py-2.5 rounded-lg shadow transition">
                        Simpan & Terapkan
                    </button>
                </div>
            </div>
        </div>

    </div>

    <script>
        /**
         * =================================================================
         * KONSTANTA DATA DEFAULT UNDANGAN & STORAGE KEY
         * =================================================================
         */
        const STORAGE_KEY = "wa_wedding_custom_data_v2";

        const DEFAULT_WEDDING_DATA = {
            coupleShortName: "Raka & Nadia",
            coupleAvatar: "https://images.unsplash.com/photo-1519741497674-611481863552?auto=format&fit=crop&w=400&q=80",
            greetingTitle: "Assalamu’alaikum Warahmatullahi Wabarakatuh",
            openingText: "Dengan memohon rahmat dan ridho Allah SWT, kami mengundang Anda untuk hadir dan memberikan doa restu pada acara pernikahan kami:",
            groom: {
                fullName: "Raka Pratama",
                parents: "Putra dari Bpk. Hendra Pratama & Ibu Sari Dewi",
                photo: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=300&q=80"
            },
            bride: {
                fullName: "Nadia Putri",
                parents: "Putri dari Bpk. Budi Santoso & Ibu Rina Wijaya",
                photo: "https://images.unsplash.com/photo-1494790108377-be9c29b29330?auto=format&fit=crop&w=300&q=80"
            },
            eventDateISO: "2027-01-16T08:00",
            akad: {
                date: "Sabtu, 16 Januari 2027",
                time: "08.00 - 10.00 WIB",
                place: "Masjid Agung Al-Ikhlas, Bogor"
            },
            resepsi: {
                date: "Sabtu, 16 Januari 2027",
                time: "11.00 - 14.00 WIB",
                place: "Gedung Serbaguna Harmoni, Bogor"
            },
            mapsUrl: "https://maps.google.com/?q=Bogor+Indonesia",
            gallery: [
                {
                    url: "https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&w=700&q=80",
                    caption: "Momen bahagia menjelang hari pernikahan"
                },
                {
                    url: "https://images.unsplash.com/photo-1522673607200-164d1b6ce486?auto=format&fit=crop&w=700&q=80",
                    caption: "Dua hati dalam satu langkah"
                },
                {
                    url: "https://images.unsplash.com/photo-1583939003579-730e3918a45a?auto=format&fit=crop&w=700&q=80",
                    caption: "Menuju ikatan suci yang diridhai"
                },
                {
                    url: "https://images.unsplash.com/photo-1465495976277-4387d4b0b4c6?auto=format&fit=crop&w=700&q=80",
                    caption: "Raka & Nadia — Januari 2027"
                }
            ],
            gifts: [
                {
                    bankName: "Bank Central Asia (BCA)",
                    accountNumber: "1234567890",
                    accountHolder: "Raka Pratama & Nadia Putri"
                },
                {
                    bankName: "",
                    accountNumber: "",
                    accountHolder: ""
                }
            ],
            musicUrl: "https://cdn.pixabay.com/download/audio/2022/05/27/audio_1808fbf07a.mp3?filename=lofi-study-112191.mp3",
            voiceUrl: "",
            voiceTTSText: "Halo, terima kasih sudah membuka undangan pernikahan kami. Kami sangat berharap kehadiran dan doa restu Anda di hari bahagia kami. Sampai jumpa di lokasi acara ya!",
            customGuestName: ""
        };

        let WEDDING_DATA = loadWeddingData();
        let tempUploadedMusicDataUrl = null;
        let tempUploadedVoiceDataUrl = null;

        function loadWeddingData() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (!raw) return JSON.parse(JSON.stringify(DEFAULT_WEDDING_DATA));
                const parsed = JSON.parse(raw);
                return Object.assign(JSON.parse(JSON.stringify(DEFAULT_WEDDING_DATA)), parsed);
            } catch (e) {
                return JSON.parse(JSON.stringify(DEFAULT_WEDDING_DATA));
            }
        }

        // Variabel state aplikasi
        let guestName = "Bapak/Ibu/Saudara/i";
        let selectedAttendance = "Hadir";
        let isMusicPlaying = false;
        let invitationOpened = false;
        let countdownInterval = null;

        // Variabel state Voice Call
        let callTimerInterval = null;
        let callConnectTimeout = null;
        let callSeconds = 0;
        let isCallSpeakerOn = true;
        let isCallMuted = false;
        let wasMusicPlayingBeforeCall = false;

        // Referensi elemen DOM
        const chatContainer = document.getElementById("chatContainer");
        const messagesList = document.getElementById("messagesList");
        const headerStatus = document.getElementById("headerStatus");
        const quickReplyArea = document.getElementById("quickReplyArea");
        const bgMusic = document.getElementById("bgMusic");
        const voiceAudio = document.getElementById("voiceAudio");
        const rsvpNameInput = document.getElementById("rsvpName");
        const rsvpMessageInput = document.getElementById("rsvpMessage");

        /**
         * Mengambil parameter ?to= dari URL untuk personalisasi nama tamu
         */
        function getGuestNameFromURL() {
            const params = new URLSearchParams(window.location.search);
            const rawName = params.get("to");
            if (rawName && rawName.trim() !== "") {
                return rawName.replace(/\+/g, " ").trim();
            }
            if (WEDDING_DATA.customGuestName && WEDDING_DATA.customGuestName.trim() !== "") {
                return WEDDING_DATA.customGuestName.trim();
            }
            return "Bapak/Ibu/Saudara/i";
        }

        /**
         * Format jam saat ini menjadi HH:mm
         */
        function getCurrentTime() {
            const now = new Date();
            const hh = String(now.getHours()).padStart(2, "0");
            const mm = String(now.getMinutes()).padStart(2, "0");
            return `${hh}:${mm}`;
        }

        /**
         * Scroll halus ke bagian paling bawah ruang obrolan
         */
        function scrollToBottom() {
            setTimeout(() => {
                chatContainer.scrollTo({
                    top: chatContainer.scrollHeight,
                    behavior: "smooth"
                });
            }, 60);
        }

        /**
         * Menampilkan indikator mengetik di header & bubble titik tiga selama ms tertentu
         */
        function showTypingIndicator(durationMs = 1000) {
            return new Promise((resolve) => {
                headerStatus.textContent = "mengetik...";
                headerStatus.classList.add("text-[#A7F3D0]", "font-medium");

                const typingEl = document.createElement("div");
                typingEl.id = "activeTypingBubble";
                typingEl.className = "flex justify-start animate-msg";
                typingEl.innerHTML = `
                    <div class="bg-wa-bubbleIn bubble-in px-4 py-3 rounded-xl shadow-sm inline-flex items-center gap-1.5">
                        <span class="w-2 h-2 bg-slate-400 rounded-full typing-dot"></span>
                        <span class="w-2 h-2 bg-slate-400 rounded-full typing-dot"></span>
                        <span class="w-2 h-2 bg-slate-400 rounded-full typing-dot"></span>
                    </div>
                `;
                messagesList.appendChild(typingEl);
                scrollToBottom();

                setTimeout(() => {
                    typingEl.remove();
                    headerStatus.textContent = "Online";
                    headerStatus.classList.remove("text-[#A7F3D0]", "font-medium");
                    resolve();
                }, durationMs);
            });
        }

        /**
         * Ikon centang dua biru (#53BDEB)
         */
        function blueChecksSVG() {
            return `
                <svg class="w-[15px] h-[15px] text-wa-blueCheck inline-block shrink-0" viewBox="0 0 18 18" fill="currentColor">
                    <path d="M17.394 5.035l-.57-.444a.434.434 0 0 0-.609.076l-6.39 8.198a.38.38 0 0 1-.577.039l-.427-.388a.381.381 0 0 0-.578.038l-.451.576a.497.497 0 0 0 .043.645l1.575 1.51a.38.38 0 0 0 .577-.039l7.483-9.602a.436.436 0 0 0-.076-.609zm-4.892 0l-.57-.444a.434.434 0 0 0-.609.076l-6.39 8.198a.38.38 0 0 1-.577.039l-2.614-2.556a.435.435 0 0 0-.614.007l-.505.516a.435.435 0 0 0 .007.614l3.887 3.8a.38.38 0 0 0 .577-.039l7.483-9.602a.435.435 0 0 0-.075-.609z"/>
                </svg>
            `;
        }

        /**
         * Menambahkan bubble pesan masuk (kiri / putih)
         */
        function appendIncomingMessage(htmlContent, extraWidthClass = "max-w-[88%]") {
            const wrapper = document.createElement("div");
            wrapper.className = "flex justify-start animate-msg";
            wrapper.innerHTML = `
                <div class="bg-wa-bubbleIn bubble-in ${extraWidthClass} rounded-xl shadow-[0_1px_1.5px_rgba(0,0,0,0.12)] px-3 pt-2 pb-1.5 text-[14px] text-[#111B21] leading-relaxed">
                    ${htmlContent}
                    <div class="flex items-center justify-end gap-1 mt-1 -mb-0.5">
                        <span class="text-[10.5px] text-wa-meta leading-none">${getCurrentTime()}</span>
                        ${blueChecksSVG()}
                    </div>
                </div>
            `;
            messagesList.appendChild(wrapper);
            scrollToBottom();
        }

        /**
         * Menambahkan bubble pesan keluar (kanan / hijau pucat)
         */
        function appendOutgoingMessage(htmlContent) {
            const wrapper = document.createElement("div");
            wrapper.className = "flex justify-end animate-msg";
            wrapper.innerHTML = `
                <div class="bg-wa-bubbleOut bubble-out max-w-[85%] rounded-xl shadow-[0_1px_1.5px_rgba(0,0,0,0.12)] px-3 pt-2 pb-1.5 text-[14px] text-[#111B21] leading-relaxed">
                    ${htmlContent}
                    <div class="flex items-center justify-end gap-1 mt-1 -mb-0.5">
                        <span class="text-[10.5px] text-wa-meta leading-none">${getCurrentTime()}</span>
                        ${blueChecksSVG()}
                    </div>
                </div>
            `;
            messagesList.appendChild(wrapper);
            scrollToBottom();
        }

        /**
         * Mengirim pesan pembuka otomatis saat halaman dibuka
         */
        async function startOpeningChat() {
            await showTypingIndicator(950);
            const openingHTML = `
                <p class="font-semibold text-wa-teal mb-1">${escapeHTML(WEDDING_DATA.greetingTitle)}</p>
                <p class="mb-2">Kepada Yth. <strong>${escapeHTML(guestName)}</strong>,</p>
                <p>${escapeHTML(WEDDING_DATA.openingText)}</p>
                <div class="my-2.5 py-2 px-3 bg-[#F7F8FA] rounded-lg border-l-4 border-wa-green text-center">
                    <p class="font-bold text-[15px] text-wa-teal">${escapeHTML(WEDDING_DATA.groom.fullName)} & ${escapeHTML(WEDDING_DATA.bride.fullName)}</p>
                    <p class="text-[12px] text-wa-meta mt-0.5">${escapeHTML(WEDDING_DATA.akad.date)}</p>
                </div>
                <p class="text-[13px] text-slate-700">Silakan tekan tombol <strong>"Buka Undangan"</strong> di bawah untuk melihat detail acara.</p>
            `;
            appendIncomingMessage(openingHTML);

            // Munculkan tombol Quick Reply
            setTimeout(() => {
                quickReplyArea.classList.remove("hidden");
                scrollToBottom();
            }, 300);
        }

        /**
         * Dipanggil saat tombol "Buka Undangan" diklik
         */
        async function handleOpenInvitation() {
            if (invitationOpened) return;
            invitationOpened = true;

            // Sembunyikan tombol quick reply
            quickReplyArea.classList.add("hidden");

            // Tampilkan balasan hijau di kanan
            appendOutgoingMessage(`<span class="font-medium">Buka Undangan ✨</span>`);

            // Putar musik latar otomatis
            playMusic();

            // Pesan 3: Profil Mempelai
            await showTypingIndicator(900);
            appendIncomingMessage(`
                <p class="font-semibold text-wa-teal text-[13.5px] mb-2">💍 Profil Mempelai</p>
                <div class="space-y-2.5 text-[12.5px]">
                    <div class="flex items-center gap-3 bg-[#F7F8FA] p-2.5 rounded-lg border border-slate-100">
                        <img src="${WEDDING_DATA.groom.photo}" alt="${escapeHTML(WEDDING_DATA.groom.fullName)}" class="w-12 h-12 rounded-full object-cover shrink-0 border border-slate-200" onerror="this.src='https://placehold.co/200x200/075E54/FFFFFF?text=Pria'">
                        <div class="min-w-0">
                            <p class="font-bold text-slate-800 truncate">${escapeHTML(WEDDING_DATA.groom.fullName)}</p>
                            <p class="text-wa-meta leading-snug">${escapeHTML(WEDDING_DATA.groom.parents)}</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3 bg-[#F7F8FA] p-2.5 rounded-lg border border-slate-100">
                        <img src="${WEDDING_DATA.bride.photo}" alt="${escapeHTML(WEDDING_DATA.bride.fullName)}" class="w-12 h-12 rounded-full object-cover shrink-0 border border-slate-200" onerror="this.src='https://placehold.co/200x200/075E54/FFFFFF?text=Wanita'">
                        <div class="min-w-0">
                            <p class="font-bold text-slate-800 truncate">${escapeHTML(WEDDING_DATA.bride.fullName)}</p>
                            <p class="text-wa-meta leading-snug">${escapeHTML(WEDDING_DATA.bride.parents)}</p>
                        </div>
                    </div>
                </div>
            `);

            // Pesan 4: Detail Acara & Countdown Timer
            await showTypingIndicator(1100);
            appendIncomingMessage(`
                <p class="font-semibold text-wa-teal text-[13.5px] mb-2">📅 Detail Acara Pernikahan</p>
                <div class="space-y-2 text-[12.5px]">
                    <div class="bg-[#F7F8FA] p-2.5 rounded-lg border border-slate-100">
                        <p class="font-bold text-wa-teal uppercase text-[11px] tracking-wider mb-0.5">Akad Nikah</p>
                        <p class="font-medium text-slate-800">${WEDDING_DATA.akad.date}</p>
                        <p class="text-slate-600">${WEDDING_DATA.akad.time}</p>
                        <p class="text-wa-meta mt-0.5">📍 ${WEDDING_DATA.akad.place}</p>
                    </div>
                    <div class="bg-[#F7F8FA] p-2.5 rounded-lg border border-slate-100">
                        <p class="font-bold text-wa-teal uppercase text-[11px] tracking-wider mb-0.5">Resepsi</p>
                        <p class="font-medium text-slate-800">${WEDDING_DATA.resepsi.date}</p>
                        <p class="text-slate-600">${WEDDING_DATA.resepsi.time}</p>
                        <p class="text-wa-meta mt-0.5">📍 ${WEDDING_DATA.resepsi.place}</p>
                    </div>
                </div>

                <!-- Hitung Mundur -->
                <div class="mt-2.5 bg-wa-teal text-white rounded-lg p-2.5 text-center">
                    <p class="text-[10.5px] uppercase tracking-wider text-white/80 mb-1.5">Menuju Hari Bahagia</p>
                    <div id="countdownTimer" class="grid grid-cols-4 gap-1.5">
                        <div class="bg-white/15 rounded-md py-1"><div id="cdDays" class="font-bold text-[15px] leading-tight">00</div><div class="text-[9.5px] text-white/80">Hari</div></div>
                        <div class="bg-white/15 rounded-md py-1"><div id="cdHours" class="font-bold text-[15px] leading-tight">00</div><div class="text-[9.5px] text-white/80">Jam</div></div>
                        <div class="bg-white/15 rounded-md py-1"><div id="cdMins" class="font-bold text-[15px] leading-tight">00</div><div class="text-[9.5px] text-white/80">Menit</div></div>
                        <div class="bg-white/15 rounded-md py-1"><div id="cdSecs" class="font-bold text-[15px] leading-tight">00</div><div class="text-[9.5px] text-white/80">Detik</div></div>
                    </div>
                </div>

                <a href="${WEDDING_DATA.mapsUrl}" target="_blank" rel="noopener noreferrer" class="mt-2.5 w-full bg-wa-green/15 hover:bg-wa-green/25 text-wa-teal font-semibold text-[13px] py-2 rounded-lg flex items-center justify-center gap-1.5 transition">
                    <span>🗺️</span> Buka Google Maps
                </a>
            `);
            startCountdown();

            // Pesan 5: Galeri Foto 2x2 ala Album WhatsApp
            await showTypingIndicator(1000);
            const galleryHTML = WEDDING_DATA.gallery.map((item) => `
                <button type="button" onclick="openLightbox('${item.url}', '${item.caption}')" class="aspect-square rounded-md overflow-hidden bg-slate-200 focus:outline-none group relative">
                    <img src="${item.url}" alt="${item.caption}" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" onerror="this.src='https://placehold.co/400x400/ECE5DD/075E54?text=Foto'">
                </button>
            `).join("");

            appendIncomingMessage(`
                <p class="font-semibold text-wa-teal text-[13.5px] mb-2">📸 Galeri Prewedding</p>
                <div class="grid grid-cols-2 gap-1 rounded-lg overflow-hidden">
                    ${galleryHTML}
                </div>
                <p class="text-[11.5px] text-wa-meta mt-1.5">Ketuk foto untuk melihat layar penuh.</p>
            `, "max-w-[88%] w-[280px]");

            // Pesan 6: Amplop Digital / Tanda Kasih (mendukung 1 atau 2 rekening)
            await showTypingIndicator(950);
            const activeGifts = (WEDDING_DATA.gifts || []).filter(g => g.bankName && g.accountNumber);
            if (activeGifts.length > 0) {
                const giftsHTML = activeGifts.map(g => `
                    <div class="bg-[#F7F8FA] border border-slate-200 rounded-lg p-3">
                        <p class="text-[11px] font-bold text-wa-teal uppercase tracking-wider">${escapeHTML(g.bankName)}</p>
                        <p class="text-[17px] font-bold tracking-wider text-slate-800 my-1 font-mono">${escapeHTML(g.accountNumber)}</p>
                        <p class="text-[12px] text-slate-600 mb-2.5">a.n. ${escapeHTML(g.accountHolder)}</p>
                        <button type="button" onclick="copyAccountNumber('${escapeHTML(g.accountNumber)}')" class="w-full bg-wa-teal hover:bg-wa-darkTeal active:scale-[0.98] text-white text-[12.5px] font-semibold py-2 rounded-lg flex items-center justify-center gap-1.5 transition cursor-pointer">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                                <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                            </svg>
                            Salin Nomor
                        </button>
                    </div>
                `).join("");

                appendIncomingMessage(`
                    <p class="font-semibold text-wa-teal text-[13.5px] mb-1.5">🎁 Tanda Kasih (Amplop Digital)</p>
                    <p class="text-[12.5px] text-slate-600 mb-2.5">Doa restu Anda adalah karunia terindah bagi kami. Jika berkenan memberikan tanda kasih, dapat melalui:</p>
                    <div class="space-y-2.5">${giftsHTML}</div>
                `);
            }

            // Pesan 7: Ajakan RSVP
            await showTypingIndicator(850);
            appendIncomingMessage(`
                <p class="text-[13.5px]">Jangan lupa kirimkan <strong>konfirmasi kehadiran (RSVP)</strong> dan doa terbaik Anda melalui kolom pesan di bawah ini ya. Sampai bertemu di hari bahagia kami! 🤍</p>
            `);
        }

        /**
         * Hitung Mundur (Countdown Timer) aktif
         */
        function startCountdown() {
            if (countdownInterval) clearInterval(countdownInterval);
            const targetTime = new Date(WEDDING_DATA.eventDateISO).getTime();

            function update() {
                const now = new Date().getTime();
                const diff = targetTime - now;

                const dEl = document.getElementById("cdDays");
                const hEl = document.getElementById("cdHours");
                const mEl = document.getElementById("cdMins");
                const sEl = document.getElementById("cdSecs");
                if (!dEl) return;

                if (diff <= 0) {
                    dEl.textContent = "00";
                    hEl.textContent = "00";
                    mEl.textContent = "00";
                    sEl.textContent = "00";
                    return;
                }

                const days = Math.floor(diff / (1000 * 60 * 60 * 24));
                const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
                const mins = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                const secs = Math.floor((diff % (1000 * 60)) / 1000);

                dEl.textContent = String(days).padStart(2, "0");
                hEl.textContent = String(hours).padStart(2, "0");
                mEl.textContent = String(mins).padStart(2, "0");
                sEl.textContent = String(secs).padStart(2, "0");
            }

            update();
            countdownInterval = setInterval(update, 1000);
        }

        /**
         * Kontrol Musik Latar (Play / Pause)
         */
        function playMusic() {
            bgMusic.play().then(() => {
                isMusicPlaying = true;
                updateMusicUI();
            }).catch(() => {
                // Jika browser memblokir autoplay, status tetap non-aktif
                isMusicPlaying = false;
                updateMusicUI();
            });
        }

        function toggleMusic() {
            if (isMusicPlaying) {
                bgMusic.pause();
                isMusicPlaying = false;
            } else {
                bgMusic.play().catch(() => {});
                isMusicPlaying = true;
            }
            updateMusicUI();
        }

        function updateMusicUI() {
            const offIcon = document.getElementById("musicIconOff");
            const onIcon = document.getElementById("musicIconOn");
            if (isMusicPlaying) {
                offIcon.classList.add("hidden");
                onIcon.classList.remove("hidden");
            } else {
                offIcon.classList.remove("hidden");
                onIcon.classList.add("hidden");
            }
        }

        /**
         * Salin nomor rekening ke clipboard + Toast notifikasi
         */
        function copyAccountNumber(number) {
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(number).then(() => {
                    showToast("Nomor rekening berhasil disalin!");
                }).catch(() => fallbackCopy(number));
            } else {
                fallbackCopy(number);
            }
        }

        function fallbackCopy(text) {
            const textarea = document.createElement("textarea");
            textarea.value = text;
            textarea.style.position = "fixed";
            textarea.style.opacity = "0";
            document.body.appendChild(textarea);
            textarea.focus();
            textarea.select();
            try {
                document.execCommand("copy");
                showToast("Nomor rekening berhasil disalin!");
            } catch (err) {
                showToast("Gagal menyalin nomor.");
            }
            document.body.removeChild(textarea);
        }

        let toastTimer = null;
        function showToast(message) {
            const toast = document.getElementById("toast");
            toast.textContent = message;
            toast.classList.remove("opacity-0", "translate-y-2");
            toast.classList.add("opacity-100", "translate-y-0");

            if (toastTimer) clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add("opacity-0", "translate-y-2");
                toast.classList.remove("opacity-100", "translate-y-0");
            }, 2400);
        }

        /**
         * Lightbox Modal Galeri Foto
         */
        function openLightbox(imgSrc, caption = "") {
            const modal = document.getElementById("lightboxModal");
            document.getElementById("lightboxImg").src = imgSrc;
            document.getElementById("lightboxCaption").textContent = caption;
            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeLightbox() {
            const modal = document.getElementById("lightboxModal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        /**
         * Toggle Pilihan Status Kehadiran (Hadir / Tidak Hadir)
         */
        function setAttendance(status) {
            selectedAttendance = status;
            const buttons = document.querySelectorAll(".attendance-btn");
            buttons.forEach((btn) => {
                const isSelected = btn.dataset.status === status;
                if (isSelected) {
                    btn.className = status === "Hadir"
                        ? "attendance-btn text-[11px] font-semibold px-3 py-1 rounded-full border transition bg-wa-teal text-white border-wa-teal shadow-sm"
                        : "attendance-btn text-[11px] font-semibold px-3 py-1 rounded-full border transition bg-rose-600 text-white border-rose-600 shadow-sm";
                } else {
                    btn.className = "attendance-btn text-[11px] font-semibold px-3 py-1 rounded-full border transition bg-white text-wa-meta border-slate-300";
                }
            });
        }

        /**
         * Mengirim RSVP & Ucapan menjadi bubble chat keluar
         */
        function handleSendRSVP(event) {
            event.preventDefault();
            const name = rsvpNameInput.value.trim() || guestName;
            const message = rsvpMessageInput.value.trim();
            if (!message) return;

            const badgeClass = selectedAttendance === "Hadir"
                ? "bg-emerald-100 text-emerald-800"
                : "bg-rose-100 text-rose-700";
            const badgeIcon = selectedAttendance === "Hadir" ? "✓" : "✕";

            appendOutgoingMessage(`
                <div class="flex items-center justify-between gap-2 mb-1">
                    <span class="font-bold text-[12px] text-wa-teal">${escapeHTML(name)}</span>
                    <span class="${badgeClass} text-[10px] font-semibold px-2 py-0.5 rounded-full whitespace-nowrap">${badgeIcon} ${selectedAttendance}</span>
                </div>
                <p class="whitespace-pre-line break-words">${escapeHTML(message)}</p>
            `);

            rsvpMessageInput.value = "";
            rsvpMessageInput.style.height = "auto";
            showToast("Ucapan & RSVP berhasil dikirim!");
        }

        /**
         * Helper keamanan HTML sederhana untuk input pengguna
         */
        function escapeHTML(str) {
            return String(str).replace(/[&<>"']/g, function (m) {
                return {
                    "&": "&amp;",
                    "<": "&lt;",
                    ">": "&gt;",
                    '"': "&quot;",
                    "'": "&#39;"
                }[m];
            });
        }

        /**
         * =================================================================
         * FITUR 1: PANEL CUSTOM / EDITOR UNDANGAN
         * =================================================================
         */
        function openEditorModal() {
            const modal = document.getElementById("editorModal");
            tempUploadedMusicDataUrl = null;
            tempUploadedVoiceDataUrl = null;

            // Isi form dengan data saat ini
            document.getElementById("edGuestName").value = guestName === "Bapak/Ibu/Saudara/i" ? "" : guestName;
            document.getElementById("edGreetingTitle").value = WEDDING_DATA.greetingTitle || "";
            document.getElementById("edOpeningText").value = WEDDING_DATA.openingText || "";

            document.getElementById("edCoupleShort").value = WEDDING_DATA.coupleShortName || "";
            document.getElementById("edCoupleAvatar").value = WEDDING_DATA.coupleAvatar || "";
            document.getElementById("edGroomName").value = WEDDING_DATA.groom.fullName || "";
            document.getElementById("edGroomParents").value = WEDDING_DATA.groom.parents || "";
            document.getElementById("edGroomPhoto").value = WEDDING_DATA.groom.photo || "";
            document.getElementById("edBrideName").value = WEDDING_DATA.bride.fullName || "";
            document.getElementById("edBrideParents").value = WEDDING_DATA.bride.parents || "";
            document.getElementById("edBridePhoto").value = WEDDING_DATA.bride.photo || "";

            document.getElementById("edAkadDate").value = WEDDING_DATA.akad.date || "";
            document.getElementById("edAkadTime").value = WEDDING_DATA.akad.time || "";
            document.getElementById("edAkadPlace").value = WEDDING_DATA.akad.place || "";
            document.getElementById("edResepsiDate").value = WEDDING_DATA.resepsi.date || "";
            document.getElementById("edResepsiTime").value = WEDDING_DATA.resepsi.time || "";
            document.getElementById("edResepsiPlace").value = WEDDING_DATA.resepsi.place || "";
            document.getElementById("edEventDateTime").value = (WEDDING_DATA.eventDateISO || "").slice(0, 16);
            document.getElementById("edMapsUrl").value = WEDDING_DATA.mapsUrl || "";

            for (let i = 0; i < 4; i++) {
                document.getElementById("edGal" + i).value = (WEDDING_DATA.gallery[i] && WEDDING_DATA.gallery[i].url) || "";
                document.getElementById("edGalCap" + i).value = (WEDDING_DATA.gallery[i] && WEDDING_DATA.gallery[i].caption) || "";
            }

            const g1 = (WEDDING_DATA.gifts && WEDDING_DATA.gifts[0]) || {};
            const g2 = (WEDDING_DATA.gifts && WEDDING_DATA.gifts[1]) || {};
            document.getElementById("edBank1").value = g1.bankName || "";
            document.getElementById("edAcc1").value = g1.accountNumber || "";
            document.getElementById("edHolder1").value = g1.accountHolder || "";
            document.getElementById("edBank2").value = g2.bankName || "";
            document.getElementById("edAcc2").value = g2.accountNumber || "";
            document.getElementById("edHolder2").value = g2.accountHolder || "";

            document.getElementById("edMusicUrl").value = WEDDING_DATA.musicUrl && !WEDDING_DATA.musicUrl.startsWith("data:") ? WEDDING_DATA.musicUrl : "";
            document.getElementById("edMusicStatus").textContent = WEDDING_DATA.musicUrl && WEDDING_DATA.musicUrl.startsWith("data:") ? "File musik lokal tersimpan." : "";
            document.getElementById("edVoiceUrl").value = WEDDING_DATA.voiceUrl && !WEDDING_DATA.voiceUrl.startsWith("data:") ? WEDDING_DATA.voiceUrl : "";
            document.getElementById("edVoiceStatus").textContent = WEDDING_DATA.voiceUrl ? (WEDDING_DATA.voiceUrl.startsWith("data:") ? "File audio voice lokal tersimpan." : "URL audio voice aktif.") : "Belum ada audio voice (akan memakai suara TTS otomatis).";
            document.getElementById("edVoiceTTSText").value = WEDDING_DATA.voiceTTSText || "";

            modal.classList.remove("hidden");
            modal.classList.add("flex");
        }

        function closeEditorModal() {
            const modal = document.getElementById("editorModal");
            modal.classList.add("hidden");
            modal.classList.remove("flex");
        }

        function switchEditorTab(tabName) {
            document.querySelectorAll(".editor-panel").forEach(p => p.classList.add("hidden"));
            document.getElementById("tab-" + tabName).classList.remove("hidden");
            document.querySelectorAll(".editor-tab").forEach(btn => {
                if (btn.dataset.tab === tabName) {
                    btn.className = "editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap bg-wa-teal text-white";
                } else {
                    btn.className = "editor-tab px-3 py-1.5 rounded-lg text-[12px] font-semibold whitespace-nowrap text-slate-600 hover:bg-slate-200/70";
                }
            });
        }

        function handleImageUpload(input, targetInputId) {
            const file = input.files && input.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (e) {
                document.getElementById(targetInputId).value = e.target.result;
                showToast("Foto berhasil dimuat!");
            };
            reader.readAsDataURL(file);
        }

        function handleAudioUpload(input, type) {
            const file = input.files && input.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function (e) {
                if (type === "music") {
                    tempUploadedMusicDataUrl = e.target.result;
                    document.getElementById("edMusicStatus").textContent = "File dipilih: " + file.name;
                } else {
                    tempUploadedVoiceDataUrl = e.target.result;
                    document.getElementById("edVoiceStatus").textContent = "Voice dipilih: " + file.name;
                }
                showToast("Audio berhasil dimuat!");
            };
            reader.readAsDataURL(file);
        }

        function copyInvitationLink() {
            const nameVal = document.getElementById("edGuestName").value.trim() || "Tamu Undangan";
            const baseUrl = window.location.href.split("?")[0];
            const encoded = encodeURIComponent(nameVal).replace(/%20/g, "+");
            const fullUrl = `${baseUrl}?to=${encoded}`;
            copyAccountNumber(fullUrl);
            showToast("Link undangan berhasil disalin!");
        }

        function saveAndApplyCustomData() {
            const customGuest = document.getElementById("edGuestName").value.trim();

            WEDDING_DATA = {
                coupleShortName: document.getElementById("edCoupleShort").value.trim() || DEFAULT_WEDDING_DATA.coupleShortName,
                coupleAvatar: document.getElementById("edCoupleAvatar").value.trim() || DEFAULT_WEDDING_DATA.coupleAvatar,
                greetingTitle: document.getElementById("edGreetingTitle").value.trim() || DEFAULT_WEDDING_DATA.greetingTitle,
                openingText: document.getElementById("edOpeningText").value.trim() || DEFAULT_WEDDING_DATA.openingText,
                groom: {
                    fullName: document.getElementById("edGroomName").value.trim() || DEFAULT_WEDDING_DATA.groom.fullName,
                    parents: document.getElementById("edGroomParents").value.trim() || DEFAULT_WEDDING_DATA.groom.parents,
                    photo: document.getElementById("edGroomPhoto").value.trim() || DEFAULT_WEDDING_DATA.groom.photo
                },
                bride: {
                    fullName: document.getElementById("edBrideName").value.trim() || DEFAULT_WEDDING_DATA.bride.fullName,
                    parents: document.getElementById("edBrideParents").value.trim() || DEFAULT_WEDDING_DATA.bride.parents,
                    photo: document.getElementById("edBridePhoto").value.trim() || DEFAULT_WEDDING_DATA.bride.photo
                },
                eventDateISO: document.getElementById("edEventDateTime").value || DEFAULT_WEDDING_DATA.eventDateISO,
                akad: {
                    date: document.getElementById("edAkadDate").value.trim() || DEFAULT_WEDDING_DATA.akad.date,
                    time: document.getElementById("edAkadTime").value.trim() || DEFAULT_WEDDING_DATA.akad.time,
                    place: document.getElementById("edAkadPlace").value.trim() || DEFAULT_WEDDING_DATA.akad.place
                },
                resepsi: {
                    date: document.getElementById("edResepsiDate").value.trim() || DEFAULT_WEDDING_DATA.resepsi.date,
                    time: document.getElementById("edResepsiTime").value.trim() || DEFAULT_WEDDING_DATA.resepsi.time,
                    place: document.getElementById("edResepsiPlace").value.trim() || DEFAULT_WEDDING_DATA.resepsi.place
                },
                mapsUrl: document.getElementById("edMapsUrl").value.trim() || DEFAULT_WEDDING_DATA.mapsUrl,
                gallery: [0, 1, 2, 3].map(i => ({
                    url: document.getElementById("edGal" + i).value.trim() || DEFAULT_WEDDING_DATA.gallery[i].url,
                    caption: document.getElementById("edGalCap" + i).value.trim() || ""
                })),
                gifts: [
                    {
                        bankName: document.getElementById("edBank1").value.trim(),
                        accountNumber: document.getElementById("edAcc1").value.trim(),
                        accountHolder: document.getElementById("edHolder1").value.trim()
                    },
                    {
                        bankName: document.getElementById("edBank2").value.trim(),
                        accountNumber: document.getElementById("edAcc2").value.trim(),
                        accountHolder: document.getElementById("edHolder2").value.trim()
                    }
                ],
                musicUrl: tempUploadedMusicDataUrl || document.getElementById("edMusicUrl").value.trim() || (WEDDING_DATA.musicUrl && WEDDING_DATA.musicUrl.startsWith("data:") ? WEDDING_DATA.musicUrl : DEFAULT_WEDDING_DATA.musicUrl),
                voiceUrl: tempUploadedVoiceDataUrl !== null ? tempUploadedVoiceDataUrl : (document.getElementById("edVoiceUrl").value.trim() || (WEDDING_DATA.voiceUrl && WEDDING_DATA.voiceUrl.startsWith("data:") ? WEDDING_DATA.voiceUrl : "")),
                voiceTTSText: document.getElementById("edVoiceTTSText").value.trim() || DEFAULT_WEDDING_DATA.voiceTTSText,
                customGuestName: customGuest
            };

            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(WEDDING_DATA));
            } catch (e) {
                showToast("Tersimpan sementara (ukuran file terlalu besar untuk storage).");
            }

            guestName = customGuest || getGuestNameFromURL();
            applyHeaderAndAudio();

            // Reset & jalankan ulang alur chat dengan data baru
            messagesList.innerHTML = "";
            quickReplyArea.classList.add("hidden");
            invitationOpened = false;
            closeEditorModal();
            showToast("Undangan berhasil diperbarui!");
            startOpeningChat();
        }

        function resetToDefaultData() {
            localStorage.removeItem(STORAGE_KEY);
            WEDDING_DATA = JSON.parse(JSON.stringify(DEFAULT_WEDDING_DATA));
            guestName = getGuestNameFromURL();
            applyHeaderAndAudio();
            messagesList.innerHTML = "";
            quickReplyArea.classList.add("hidden");
            invitationOpened = false;
            closeEditorModal();
            showToast("Data dikembalikan ke default.");
            startOpeningChat();
        }

        function applyHeaderAndAudio() {
            document.getElementById("headerTitle").textContent = WEDDING_DATA.coupleShortName;
            document.getElementById("headerAvatar").src = WEDDING_DATA.coupleAvatar;
            document.getElementById("guestLabelTop").textContent = guestName;
            if (guestName !== "Bapak/Ibu/Saudara/i") {
                rsvpNameInput.value = guestName;
            }
            if (bgMusic.src !== WEDDING_DATA.musicUrl) {
                bgMusic.src = WEDDING_DATA.musicUrl;
            }
        }

        /**
         * =================================================================
         * FITUR 2: VOICE CALL (TELEPON) DENGAN CUSTOM VOICE AUDIO / TTS
         * =================================================================
         */
        function startVoiceCall() {
            const overlay = document.getElementById("callOverlay");
            const statusText = document.getElementById("callStatusText");
            const badge = document.getElementById("callSourceBadge");
            const pulseRing = document.getElementById("callPulseRing");

            // Jeda musik latar sementara jika sedang diputar
            wasMusicPlayingBeforeCall = isMusicPlaying;
            if (isMusicPlaying) {
                bgMusic.pause();
                isMusicPlaying = false;
                updateMusicUI();
            }

            // Set tampilan overlay
            document.getElementById("callCoupleName").textContent = WEDDING_DATA.coupleShortName;
            document.getElementById("callAvatarImg").src = WEDDING_DATA.coupleAvatar;
            document.getElementById("callBgBlur").style.backgroundImage = `url('${WEDDING_DATA.coupleAvatar}')`;
            statusText.textContent = "Memanggil...";
            badge.classList.add("hidden");
            pulseRing.classList.remove("hidden");

            isCallSpeakerOn = true;
            isCallMuted = false;
            updateCallControlUI();

            overlay.classList.remove("hidden");
            overlay.classList.add("flex");

            // Simulasi berdering 1.4 detik sebelum terhubung & memutar voice
            callConnectTimeout = setTimeout(() => {
                pulseRing.classList.add("hidden");
                callSeconds = 0;
                statusText.textContent = "00:00";
                callTimerInterval = setInterval(() => {
                    callSeconds++;
                    const mm = String(Math.floor(callSeconds / 60)).padStart(2, "0");
                    const ss = String(callSeconds % 60).padStart(2, "0");
                    statusText.textContent = `${mm}:${ss}`;
                }, 1000);

                playCustomVoice();
            }, 1400);
        }

        function playCustomVoice() {
            const badge = document.getElementById("callSourceBadge");
            badge.classList.remove("hidden");

            if (WEDDING_DATA.voiceUrl && WEDDING_DATA.voiceUrl.trim() !== "") {
                badge.textContent = "🎙️ Memutar Voice Custom";
                voiceAudio.src = WEDDING_DATA.voiceUrl;
                voiceAudio.muted = isCallMuted;
                voiceAudio.volume = isCallSpeakerOn ? 1 : 0.45;
                voiceAudio.play().catch(() => {
                    badge.textContent = "🔊 Memutar Sapaan Suara (TTS)";
                    speakTTSFallback();
                });
            } else {
                badge.textContent = "🔊 Sapaan Suara Otomatis (TTS)";
                speakTTSFallback();
            }
        }

        function speakTTSFallback() {
            if (!("speechSynthesis" in window)) return;
            window.speechSynthesis.cancel();
            const text = (WEDDING_DATA.voiceTTSText || DEFAULT_WEDDING_DATA.voiceTTSText)
                .replace(/\{tamu\}/gi, guestName);
            const utter = new SpeechSynthesisUtterance(text);
            utter.lang = "id-ID";
            utter.rate = 0.96;
            utter.volume = isCallMuted ? 0 : (isCallSpeakerOn ? 1 : 0.45);
            window.speechSynthesis.speak(utter);
        }

        function toggleCallSpeaker() {
            isCallSpeakerOn = !isCallSpeakerOn;
            voiceAudio.volume = isCallSpeakerOn ? 1 : 0.45;
            updateCallControlUI();
        }

        function toggleCallMute() {
            isCallMuted = !isCallMuted;
            voiceAudio.muted = isCallMuted;
            if (isCallMuted && "speechSynthesis" in window) {
                window.speechSynthesis.pause();
            } else if (!isCallMuted && "speechSynthesis" in window) {
                window.speechSynthesis.resume();
            }
            updateCallControlUI();
        }

        function updateCallControlUI() {
            const spWrap = document.getElementById("callSpeakerIconWrap");
            const mtWrap = document.getElementById("callMuteIconWrap");
            spWrap.className = isCallSpeakerOn
                ? "w-12 h-12 rounded-full bg-white text-wa-teal flex items-center justify-center transition"
                : "w-12 h-12 rounded-full bg-white/15 text-white flex items-center justify-center transition";
            mtWrap.className = isCallMuted
                ? "w-12 h-12 rounded-full bg-white text-rose-600 flex items-center justify-center transition"
                : "w-12 h-12 rounded-full bg-white/15 text-white flex items-center justify-center transition";
        }

        function endVoiceCall() {
            clearTimeout(callConnectTimeout);
            clearInterval(callTimerInterval);
            callConnectTimeout = null;
            callTimerInterval = null;

            voiceAudio.pause();
            voiceAudio.currentTime = 0;
            if ("speechSynthesis" in window) {
                window.speechSynthesis.cancel();
            }

            const overlay = document.getElementById("callOverlay");
            overlay.classList.add("hidden");
            overlay.classList.remove("flex");

            // Kembalikan musik latar jika sebelumnya menyala
            if (wasMusicPlayingBeforeCall) {
                playMusic();
            }
        }

        // Inisialisasi saat halaman selesai dimuat
        window.addEventListener("DOMContentLoaded", () => {
            guestName = getGuestNameFromURL();
            applyHeaderAndAudio();

            // Auto-resize textarea ucapan
            rsvpMessageInput.addEventListener("input", function () {
                this.style.height = "auto";
                this.style.height = Math.min(this.scrollHeight, 80) + "px";
            });

            // Mulai alur chat pembuka
            startOpeningChat();
        });
    </script>
</body>
</html>
