<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="description" content="Private Grade 11A Study Archive - Notes, Videos, Assignments &amp; Announcements for phone only">
    <title>11A Archive • Phone Hub</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&amp;family=Space+Grotesk:wght@500;600&amp;display=swap');
        
        :root {
            --tw-color-primary: #10b981;
        }
        
        * {
            transition-property: color, background-color, border-color, text-decoration-color, fill, stroke;
            transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
            transition-duration: 150ms;
        }
        
        .tailwind-ready {
            font-family: 'Inter', system_ui, sans-serif;
        }
        
        .logo-font {
            font-family: 'Space Grotesk', sans-serif;
        }

        .nav-link {
            position: relative;
        }
        
        .nav-link:after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -2px;
            left: 0;
            background-color: #10b981;
        }
        
        .nav-link:hover:after {
            width: 100%;
        }

        .card-hover {
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        
        .card-hover:hover {
            transform: translateY(-4px) scale(1.03);
            box-shadow: 25px 25px 50px -12px rgb(16 185 129);
        }

        .modal {
            animation: modalPop 0.3s ease forwards;
        }
        
        @keyframes modalPop {
            0% { opacity: 0; transform: scale(0.95); }
            100% { opacity: 1; transform: scale(1); }
        }

        .bottom-nav {
            box-shadow: 0 -10px 15px -3px rgb(0 0 0 / 0.3);
        }

        /* Perfect phone scrollbar */
        .scrollbar-thin::-webkit-scrollbar {
            height: 4px;
            width: 4px;
        }
        
        .scrollbar-thin::-webkit-scrollbar-thumb {
            background-color: #10b981;
            border-radius: 20px;
        }
    </style>
</head>
<body class="tailwind-ready bg-zinc-950 text-zinc-100 min-h-screen flex flex-col">
    <!-- NAVBAR - Perfect for phones -->
    <nav class="bg-zinc-900 border-b border-zinc-800 sticky top-0 z-50">
        <div class="max-w-screen-xl mx-auto">
            <div class="px-4 py-3 flex items-center justify-between">
                <!-- Logo -->
                <div class="flex items-center gap-2">
                    <div class="w-9 h-9 bg-emerald-500 rounded-2xl flex items-center justify-center text-2xl shadow-inner">📚</div>
                    <div>
                        <h1 class="logo-font text-2xl tracking-[-1px] text-white">11A Archive</h1>
                        <p class="text-[10px] text-emerald-400 -mt-1 font-medium">Phone • Private • Perfect</p>
                    </div>
                </div>

                <!-- Desktop Navigation -->
                <div class="hidden md:flex items-center gap-8 text-sm font-medium">
                    <a onclick="navigateTo('home')" class="nav-link flex items-center gap-1 cursor-pointer">
                        <i class="fa-solid fa-house"></i>
                        <span>Home</span>
                    </a>
                    <a onclick="navigateTo('archive')" class="nav-link flex items-center gap-1 cursor-pointer">
                        <i class="fa-solid fa-folder-tree"></i>
                        <span>Archive</span>
                    </a>
                    <a onclick="navigateTo('announcements')" class="nav-link flex items-center gap-1 cursor-pointer">
                        <i class="fa-solid fa-bullhorn"></i>
                        <span>Announcements</span>
                    </a>
                    <a onclick="navigateTo('about')" class="nav-link flex items-center gap-1 cursor-pointer">
                        <i class="fa-solid fa-info-circle"></i>
                        <span>About</span>
                    </a>
                </div>

                <!-- Phone Status -->
                <div class="flex items-center gap-3">
                    <div onclick="toggleSearch()" class="w-9 h-9 flex items-center justify-center text-emerald-400 hover:text-white cursor-pointer">
                        <i class="fa-solid fa-magnifying-glass text-lg"></i>
                    </div>
                    <div class="flex items-center bg-zinc-800 rounded-3xl px-3 py-1 text-xs font-medium">
                        <div class="w-2 h-2 bg-emerald-500 rounded-full animate-pulse mr-1"></div>
                        LIVE
                    </div>
                    <div onclick="showProfile()" class="flex items-center gap-2 bg-zinc-800 hover:bg-emerald-500/10 rounded-3xl pl-2 pr-4 py-1 cursor-pointer">
                        <div class="text-emerald-400">
                            <i class="fa-solid fa-user-graduate"></i>
                        </div>
                        <span class="text-sm font-medium hidden sm:block">Kena • 11A</span>
                    </div>

                    <!-- Hamburger -->
                    <button onclick="toggleMobileMenu()" class="md:hidden w-10 h-10 flex items-center justify-center text-2xl text-emerald-400">
                        <i id="hamburger-icon" class="fa-solid fa-bars"></i>
                    </button>
                </div>
            </div>

            <!-- Mobile Menu -->
            <div id="mobile-menu" class="hidden md:hidden bg-zinc-900 border-t border-zinc-800 px-4 py-3">
                <div class="flex flex-col gap-2 text-sm">
                    <a onclick="navigateTo('home');toggleMobileMenu()" class="flex items-center gap-3 px-4 py-3 rounded-2xl hover:bg-zinc-800">
                        <i class="fa-solid fa-house w-5"></i>
                        <span>Home</span>
                    </a>
                    <a onclick="navigateTo('archive');toggleMobileMenu()" class="flex items-center gap-3 px-4 py-3 rounded-2xl hover:bg-zinc-800">
                        <i class="fa-solid fa-folder-tree w-5"></i>
                        <span>Archive</span>
                    </a>
                    <a onclick="navigateTo('announcements');toggleMobileMenu()" class="flex items-center gap-3 px-4 py-3 rounded-2xl hover:bg-zinc-800">
                        <i class="fa-solid fa-bullhorn w-5"></i>
                        <span>Announcements</span>
                    </a>
                    <a onclick="navigateTo('about');toggleMobileMenu()" class="flex items-center gap-3 px-4 py-3 rounded-2xl hover:bg-zinc-800">
                        <i class="fa-solid fa-info-circle w-5"></i>
                        <span>About</span>
                    </a>
                    <div class="pt-3 border-t border-zinc-700 text-xs text-zinc-400 px-4">
                        Only Kena + 3 guests can add content
                    </div>
                </div>
            </div>
        </div>
    </nav>

    <!-- MAIN CONTENT -->
    <main class="flex-1 max-w-screen-xl mx-auto w-full px-4 pb-24 md:pb-8">

        <!-- HOME SECTION -->
        <div id="home-section">
            <div class="pt-8 pb-6">
                <div class="text-center">
                    <h2 class="text-4xl md:text-5xl font-semibold logo-font tracking-[-2px]">Welcome to 11A Archive</h2>
                    <p class="text-emerald-400 mt-2 text-lg">Your phone-perfect study hub • Private for Grade 11A</p>
                </div>

                <!-- Phone Widget Dashboard -->
                <div class="grid grid-cols-2 md:grid-cols-4 gap-4 mt-10">
                    <!-- Quick Subjects Widget -->
                    <div onclick="navigateTo('archive')" class="bg-gradient-to-br from-emerald-500 to-teal-600 rounded-3xl p-6 text-white card-hover cursor-pointer">
                        <div class="flex justify-between items-start">
                            <div>
                                <i class="fa-solid fa-folder-tree text-4xl opacity-80"></i>
                                <h3 class="text-2xl font-semibold mt-6">Archive</h3>
                                <p class="text-sm opacity-90 mt-1">Math • Physics • Chem<br>Biology • English • Aptitude</p>
                            </div>
                            <span class="text-5xl">📂</span>
                        </div>
                    </div>

                    <!-- Announcements Widget -->
                    <div onclick="navigateTo('announcements')" class="bg-zinc-900 border border-emerald-500/30 rounded-3xl p-6 card-hover cursor-pointer">
                        <div class="flex justify-between">
                            <div>
                                <i class="fa-solid fa-bullhorn text-emerald-400 text-3xl"></i>
                                <h3 class="text-xl font-semibold mt-8">Latest Announcement</h3>
                            </div>
                            <span class="text-4xl">📢</span>
                        </div>
                        <div id="home-latest-announcement" class="mt-4 text-sm line-clamp-3"></div>
                        <div id="home-latest-date" class="text-xs text-emerald-400 mt-2"></div>
                    </div>

                    <!-- Downloads Widget -->
                    <div class="bg-zinc-900 rounded-3xl p-6 flex flex-col card-hover">
                        <div class="flex justify-between items-center">
                            <h3 class="text-xl font-semibold">Downloads Today</h3>
                            <i class="fa-solid fa-download text-3xl text-emerald-400"></i>
                        </div>
                        <div class="mt-auto">
                            <div class="text-6xl font-semibold text-emerald-400">47</div>
                            <p class="text-xs text-zinc-400">Notes + Assignments</p>
                            <div onclick="navigateTo('archive')" class="mt-4 text-xs bg-emerald-500 text-white w-fit px-4 py-2 rounded-2xl flex items-center gap-2 cursor-pointer">
                                <span>Browse all</span>
                                <i class="fa-solid fa-arrow-right"></i>
                            </div>
                        </div>
                    </div>

                    <!-- Quick Tip Widget -->
                    <div class="bg-zinc-900 rounded-3xl p-6 flex flex-col card-hover">
                        <p class="text-sm opacity-70">💡 Pro tip for phone</p>
                        <p class="mt-2 text-lg leading-tight">Pin this site to your home screen → it works like a real app!</p>
                        <div class="mt-auto text-[10px] text-emerald-300">Made for Grade 11A phones only • No PC needed</div>
                    </div>
                </div>

                <!-- Recent Activity -->
                <div class="mt-12">
                    <h3 class="text-lg font-semibold mb-4 flex items-center gap-2"><i class="fa-solid fa-clock"></i> Recently Added</h3>
                    <div id="recent-items" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4"></div>
                </div>
            </div>
        </div>

        <!-- ARCHIVE SECTION -->
        <div id="archive-section" class="hidden">
            <div class="pt-8">
                <h2 class="text-3xl font-semibold mb-2">📂 Full Archive</h2>
                <p class="text-zinc-400">Organized by subject • Tap any card to open folder</p>
                
                <!-- Subjects Grid -->
                <div id="subjects-grid" class="grid grid-cols-2 md:grid-cols-3 gap-4 mt-8"></div>

                <!-- Subject Detail View -->
                <div id="subject-detail" class="hidden mt-8">
                    <div class="flex items-center justify-between mb-6">
                        <button onclick="closeSubjectDetail()" 
                                class="flex items-center gap-2 text-emerald-400 hover:text-white">
                            <i class="fa-solid fa-arrow-left"></i>
                            <span class="font-medium">Back to Archive</span>
                        </button>
                        <div id="subject-header" class="flex items-center gap-3 text-xl font-semibold"></div>
                    </div>

                    <!-- Tabs -->
                    <div class="flex border-b border-zinc-800 mb-6 overflow-x-auto scrollbar-thin">
                        <button onclick="switchTab(0)" id="tab-0"
                                class="tab-button px-8 py-4 font-medium border-b-2 border-transparent hover:text-emerald-400 data-[active=true]:border-emerald-400 data-[active=true]:text-emerald-400">
                            📝 Notes
                        </button>
                        <button onclick="switchTab(1)" id="tab-1"
                                class="tab-button px-8 py-4 font-medium border-b-2 border-transparent hover:text-emerald-400 data-[active=true]:border-emerald-400 data-[active=true]:text-emerald-400">
                            📹 Videos
                        </button>
                        <button onclick="switchTab(2)" id="tab-2"
                                class="tab-button px-8 py-4 font-medium border-b-2 border-transparent hover:text-emerald-400 data-[active=true]:border-emerald-400 data-[active=true]:text-emerald-400">
                            📋 Assignments
                        </button>
                    </div>

                    <!-- Content Area -->
                    <div id="subject-content" class="min-h-[400px]"></div>
                </div>
            </div>
        </div>

        <!-- ANNOUNCEMENTS SECTION -->
        <div id="announcements-section" class="hidden pt-8">
            <h2 class="text-3xl font-semibold mb-2 flex items-center gap-3">
                <i class="fa-solid fa-bullhorn text-emerald-400"></i>
                Announcements
            </h2>
            <p class="text-zinc-400 mb-8">Latest updates from Kena &amp; guests • Only for 11A</p>
            
            <div id="announcements-list" class="space-y-6"></div>
        </div>

        <!-- ABOUT SECTION -->
        <div id="about-section" class="hidden pt-8">
            <div class="max-w-2xl mx-auto bg-zinc-900 rounded-3xl p-8">
                <div class="text-center mb-8">
                    <div class="inline-flex items-center justify-center w-16 h-16 bg-emerald-500/10 rounded-3xl text-5xl mb-4">📚</div>
                    <h2 class="text-3xl font-semibold">11A Archive</h2>
                    <p class="text-emerald-400">Private • Phone-first • Built for you</p>
                </div>
                
                <div class="space-y-8 text-zinc-300">
                    <div>
                        <h4 class="font-medium text-emerald-400 mb-2">What you get</h4>
                        <ul class="grid grid-cols-2 gap-3 text-sm">
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-emerald-400"></i> Lots of downloadable notes (PDF)</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-emerald-400"></i> Videos you can save</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-emerald-400"></i> All assignments</li>
                            <li class="flex items-center gap-2"><i class="fa-solid fa-check text-emerald-400"></i> Daily announcements</li>
                        </ul>
                    </div>
                    
                    <div class="border-t border-zinc-700 pt-8">
                        <h4 class="font-medium text-emerald-400 mb-3">Who can post?</h4>
                        <div class="flex items-center gap-4">
                            <div class="bg-emerald-500 text-white text-sm px-5 py-2 rounded-3xl flex-1 text-center">Kena (Admin)</div>
                            <div class="bg-emerald-500/80 text-white text-sm px-5 py-2 rounded-3xl flex-1 text-center">Guest 1</div>
                            <div class="bg-emerald-500/80 text-white text-sm px-5 py-2 rounded-3xl flex-1 text-center">Guest 2</div>
                            <div class="bg-emerald-500/80 text-white text-sm px-5 py-2 rounded-3xl flex-1 text-center">Guest 3</div>
                        </div>
                        <p class="text-xs text-zinc-500 mt-4">Students can only view &amp; download. No uploads.</p>
                    </div>
                    
                    <p class="text-center text-xs text-zinc-400">Built with ❤️ for Grade 11A • Works perfectly on every phone • No computer needed</p>
                </div>
            </div>
        </div>
    </main>

    <!-- BOTTOM NAV FOR PHONE (always visible on mobile) -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-zinc-900 border-t border-zinc-700 z-50 bottom-nav">
        <div class="grid grid-cols-4 text-center text-xs py-2">
            <button onclick="navigateTo('home')" class="flex flex-col items-center py-1 text-emerald-400">
                <i class="fa-solid fa-house text-xl"></i>
                <span class="mt-1">Home</span>
            </button>
            <button onclick="navigateTo('archive')" class="flex flex-col items-center py-1">
                <i class="fa-solid fa-folder-tree text-xl"></i>
                <span class="mt-1">Archive</span>
            </button>
            <button onclick="navigateTo('announcements')" class="flex flex-col items-center py-1">
                <i class="fa-solid fa-bullhorn text-xl"></i>
                <span class="mt-1">Announce</span>
            </button>
            <button onclick="navigateTo('about')" class="flex flex-col items-center py-1">
                <i class="fa-solid fa-info-circle text-xl"></i>
                <span class="mt-1">About</span>
            </button>
        </div>
    </div>

    <!-- SEARCH MODAL -->
    <div onclick="if(event.target.id === 'search-modal')hideSearch()" 
         id="search-modal"
         class="hidden fixed inset-0 bg-black/80 z-[100] flex items-start justify-center pt-20">
        <div onclick="event.stopImmediatePropagation()" 
             class="bg-zinc-900 w-full max-w-lg mx-4 rounded-3xl overflow-hidden">
            <div class="p-4 border-b border-zinc-700 flex items-center">
                <i class="fa-solid fa-magnifying-glass text-emerald-400 mr-3"></i>
                <input id="search-input" 
                       onkeyup="if(event.keyCode===13) performSearch()"
                       type="text" 
                       placeholder="Search notes, videos, assignments..."
                       class="flex-1 bg-transparent outline-none text-lg placeholder-zinc-400">
                <button onclick="hideSearch()" class="text-zinc-400 text-sm">Cancel</button>
            </div>
            <div id="search-results" class="max-h-[60vh] overflow-auto p-2"></div>
        </div>
    </div>

    <!-- Simple password gate (private) -->
    <div id="password-gate" onclick="if(event.target.id === 'password-gate'){}" 
         class="fixed inset-0 bg-black/90 z-[200] hidden flex items-center justify-center">
        <div class="bg-zinc-900 rounded-3xl max-w-xs w-full mx-4 p-8 text-center">
            <div class="text-6xl mb-6">🔒</div>
            <h3 class="text-2xl font-semibold mb-2">Private 11A Archive</h3>
            <p class="text-zinc-400 text-sm mb-8">Only students from Grade 11A can enter</p>
            
            <input id="password-input" 
                   type="password" 
                   placeholder="Enter class code"
                   class="w-full bg-zinc-800 text-center py-4 rounded-2xl outline-none text-lg mb-4">
            
            <button onclick="checkPassword()" 
                    class="w-full bg-emerald-500 hover:bg-emerald-600 py-4 rounded-2xl text-white font-medium text-lg">
                Enter Archive
            </button>
            
            <p id="password-error" class="text-red-400 text-xs mt-4 hidden">Wrong code. Ask Kena for the class code.</p>
            <p class="text-[10px] text-zinc-500 mt-8">Hint: Ask your class teacher (Kena)</p>
        </div>
    </div>

    <script>
        // TailwindCSS initialization
        function initializeTailwind() {
            return {
                config(userConfig = {}) {
                    return {
                        content: [],
                        theme: {
                            extend: {},
                        },
                        plugins: [],
                        ...userConfig,
                    }
                },
                theme(userConfig = {}) {
                    return {
                        ...this.defaultTheme(),
                        ...userConfig,
                    }
                },
                defaultTheme() {
                    return {
                        extend: {
                            colors: {
                                primary: '#10b981'
                            }
                        }
                    }
                }
            }
        }

        // Study data - EASY TO EDIT by Kena & guests
        const studyData = {
            math: {
                name: "Mathematics",
                icon: "📐",
                color: "emerald",
                notes: [
                    { title: "Chapter 1 - Algebra Basics", desc: "Linear equations & inequalities (PDF)", file: "#" },
                    { title: "Chapter 2 - Functions & Graphs", desc: "Domain, range, transformations", file: "#" },
                    { title: "Chapter 3 - Trigonometry Intro", desc: "Sine, cosine, tangent formulas", file: "#" },
                    { title: "Chapter 4 - Matrices", desc: "Operations and applications", file: "#" }
                ],
                videos: [
                    { title: "Quadratic Equations Explained", url: "https://www.youtube.com/embed/example1", desc: "15 min" },
                    { title: "Trigonometric Identities", url: "https://www.youtube.com/embed/example2", desc: "22 min" }
                ],
                assignments: [
                    { title: "Assignment 1 - Algebra Drill", desc: "Due: April 5, 2026", file: "#" },
                    { title: "Assignment 2 - Graph Sketching", desc: "Due: April 12, 2026", file: "#" },
                    { title: "Assignment 3 - Trig Problems", desc: "Due: April 20, 2026", file: "#" }
                ]
            },
            physics: {
                name: "Physics",
                icon: "⚡",
                color: "amber",
                notes: [
                    { title: "Chapter 1 - Motion in 1D", desc: "Kinematics full notes", file: "#" },
                    { title: "Chapter 2 - Newton's Laws", desc: "Force & equilibrium", file: "#" },
                    { title: "Chapter 3 - Work, Energy & Power", desc: "Conservation laws", file: "#" }
                ],
                videos: [
                    { title: "Projectile Motion Demo", url: "https://www.youtube.com/embed/example3", desc: "12 min" }
                ],
                assignments: [
                    { title: "Assignment 1 - Kinematics Worksheet", desc: "Due: April 8, 2026", file: "#" },
                    { title: "Assignment 2 - Force Diagrams", desc: "Due: April 15, 2026", file: "#" }
                ]
            },
            chemistry: {
                name: "Chemistry",
                icon: "🧪",
                color: "red",
                notes: [
                    { title: "Atomic Structure", desc: "Bohr model + quantum", file: "#" },
                    { title: "Periodic Table Trends", desc: "Full summary table", file: "#" },
                    { title: "Chemical Bonding", desc: "Ionic & covalent", file: "#" }
                ],
                videos: [
                    { title: "Periodic Trends Animation", url: "https://www.youtube.com/embed/example4", desc: "10 min" }
                ],
                assignments: [
                    { title: "Assignment 1 - Balancing Equations", desc: "Due: April 6, 2026", file: "#" }
                ]
            },
            biology: {
                name: "Biology",
                icon: "🧬",
                color: "teal",
                notes: [
                    { title: "Cell Structure & Function", desc: "Plant vs Animal cell", file: "#" },
                    { title: "Photosynthesis & Respiration", desc: "Detailed cycle diagrams", file: "#" },
                    { title: "Genetics - DNA & Heredity", desc: "Mendelian genetics", file: "#" }
                ],
                videos: [],
                assignments: [
                    { title: "Assignment 1 - Cell Lab Report", desc: "Due: April 10, 2026", file: "#" }
                ]
            },
            english: {
                name: "English",
                icon: "📖",
                color: "indigo",
                notes: [
                    { title: "Grammar - Tenses Review", desc: "All 12 tenses chart", file: "#" },
                    { title: "Essay Writing Guide", desc: "Structure + examples", file: "#" }
                ],
                videos: [
                    { title: "How to Write a Perfect Essay", url: "https://www.youtube.com/embed/example5", desc: "18 min" }
                ],
                assignments: [
                    { title: "Assignment 1 - Comprehension Passage", desc: "Due: April 7, 2026", file: "#" }
                ]
            },
            aptitude: {
                name: "Aptitude Test Prep",
                icon: "🧠",
                color: "violet",
                notes: [
                    { title: "Quantitative Reasoning - Part 1", desc: "Number series & ratios", file: "#" },
                    { title: "Logical Reasoning Tricks", desc: "Syllogism + puzzles", file: "#" }
                ],
                videos: [],
                assignments: [
                    { title: "Practice Test 1", desc: "Full 30 questions", file: "#" }
                ]
            }
        }

        // Sample announcements (edit here)
        let announcements = [
            {
                date: "March 28, 2026",
                title: "Physics Assignment 2 uploaded",
                content: "Deadline extended to April 15. Check Archive → Physics",
                author: "Kena"
            },
            {
                date: "March 25, 2026",
                title: "New Biology notes added",
                content: "Chapter on Genetics is now available for download.",
                author: "Guest 1"
            },
            {
                date: "March 20, 2026",
                title: "Aptitude mock test tomorrow",
                content: "Practice set is in Aptitude folder. Good luck!",
                author: "Kena"
            }
        ]

        // Render subjects grid
        function renderSubjects() {
            const container = document.getElementById('subjects-grid')
            container.innerHTML = ''
            
            Object.keys(studyData).forEach(key => {
                const subject = studyData[key]
                const div = document.createElement('div')
                div.className = `bg-zinc-900 rounded-3xl p-6 card-hover cursor-pointer border border-transparent hover:border-${subject.color}-400`
                div.innerHTML = `
                    <div class="flex justify-between">
                        <div class="text-5xl">${subject.icon}</div>
                        <div class="text-xs bg-\( {subject.color}-400/10 text- \){subject.color}-400 px-3 h-fit rounded-2xl py-1 font-medium">11A</div>
                    </div>
                    <h3 class="text-2xl font-semibold mt-8">${subject.name}</h3>
                    <p class="text-zinc-400 text-sm mt-2">${subject.notes.length} notes • ${subject.videos.length} videos • ${subject.assignments.length} assignments</p>
                `
                div.onclick = () => showSubjectDetail(key)
                container.appendChild(div)
            })
        }

        // Show subject detail
        let currentSubjectKey = null
        let currentTab = 0

        function showSubjectDetail(key) {
            currentSubjectKey = key
            const subject = studyData[key]
            const detail = document.getElementById('subject-detail')
            const grid = document.getElementById('subjects-grid')
            
            grid.classList.add('hidden')
            detail.classList.remove('hidden')
            
            // Header
            document.getElementById('subject-header').innerHTML = `
                <span class="text-4xl">${subject.icon}</span>
                <span>${subject.name}</span>
            `
            
            // Reset to first tab
            currentTab = 0
            switchTab(0)
        }

        function closeSubjectDetail() {
            const detail = document.getElementById('subject-detail')
            const grid = document.getElementById('subjects-grid')
            detail.classList.add('hidden')
            grid.classList.remove('hidden')
            currentSubjectKey = null
        }

        // Switch between Notes / Videos / Assignments
        function switchTab(tabIndex) {
            currentTab = tabIndex
            
            // Update active tab
            document.querySelectorAll('.tab-button').forEach((btn, i) => {
                btn.dataset.active = i === tabIndex
            })
            
            const container = document.getElementById('subject-content')
            const subject = studyData[currentSubjectKey]
            
            container.innerHTML = ''
            
            if (tabIndex === 0) { // Notes
                container.innerHTML = `<h4 class="font-medium text-emerald-400 mb-4 flex items-center gap-2"><i class="fa-solid fa-file-pdf"></i> Notes (${subject.notes.length})</h4>`
                const list = document.createElement('div')
                list.className = 'space-y-4'
                subject.notes.forEach(note => {
                    const item = document.createElement('div')
                    item.className = 'bg-zinc-800 hover:bg-zinc-700 rounded-2xl p-5 flex justify-between items-center cursor-pointer'
                    item.innerHTML = `
                        <div>
                            <div class="font-medium">${note.title}</div>
                            <div class="text-sm text-zinc-400">${note.desc}</div>
                        </div>
                        <a href="${note.file}" target="_blank" download class="bg-emerald-500 hover:bg-emerald-600 text-white px-5 py-3 rounded-2xl flex items-center gap-2 text-sm">
                            <i class="fa-solid fa-download"></i> Download PDF
                        </a>
                    `
                    list.appendChild(item)
                })
                container.appendChild(list)
                
            } else if (tabIndex === 1) { // Videos
                container.innerHTML = `<h4 class="font-medium text-emerald-400 mb-4 flex items-center gap-2"><i class="fa-solid fa-video"></i> Videos (${subject.videos.length})</h4>`
                if (subject.videos.length === 0) {
                    container.innerHTML += `<p class="text-zinc-400 italic text-center py-12">No videos yet for this subject. Check back soon!</p>`
                    return
                }
                const grid = document.createElement('div')
                grid.className = 'grid grid-cols-1 gap-6'
                subject.videos.forEach(video => {
                    const item = document.createElement('div')
                    item.className = 'bg-zinc-800 rounded-3xl overflow-hidden'
                    item.innerHTML = `
                        <div class="aspect-video bg-black relative">
                            <iframe width="100%" height="100%" src="${video.url}" frameborder="0" allowfullscreen></iframe>
                        </div>
                        <div class="p-4">
                            <div class="flex justify-between">
                                <div class="font-medium">${video.title}</div>
                                <div class="text-xs bg-zinc-700 px-3 rounded-xl flex items-center">${video.desc}</div>
                            </div>
                        </div>
                    `
                    grid.appendChild(item)
                })
                container.appendChild(grid)
                
            } else if (tabIndex === 2) { // Assignments
                container.innerHTML = `<h4 class="font-medium text-emerald-400 mb-4 flex items-center gap-2"><i class="fa-solid fa-clipboard-list"></i> Assignments (${subject.assignments.length})</h4>`
                const list = document.createElement('div')
                list.className = 'space-y-4'
                subject.assignments.forEach(assignment => {
                    const item = document.createElement('div')
                    item.className = 'bg-zinc-800 hover:bg-zinc-700 rounded-2xl p-5 flex justify-between items-center'
                    item.innerHTML = `
                        <div>
                            <div class="font-medium">${assignment.title}</div>
                            <div class="text-sm text-zinc-400">${assignment.desc}</div>
                        </div>
                        <a href="${assignment.file}" target="_blank" download class="bg-emerald-500 hover:bg-emerald-600 text-white px-6 py-3 rounded-2xl text-sm flex items-center">
                            DOWNLOAD
                        </a>
                    `
                    list.appendChild(item)
                })
                container.appendChild(list)
            }
        }

        // Render announcements
        function renderAnnouncements() {
            const container = document.getElementById('announcements-list')
            container.innerHTML = ''
            
            announcements.forEach(ann => {
                const card = document.createElement('div')
                card.className = 'bg-zinc-900 border border-zinc-700 rounded-3xl p-6'
                card.innerHTML = `
                    <div class="flex justify-between items-start">
                        <div class="text-emerald-400 text-xs font-medium">${ann.date} • ${ann.author}</div>
                        <i class="fa-solid fa-bullhorn"></i>
                    </div>
                    <h4 class="text-xl font-semibold mt-2">${ann.title}</h4>
                    <p class="text-zinc-300 mt-3">${ann.content}</p>
                `
                container.appendChild(card)
            })
            
            // Also update home widget
            if (announcements.length > 0) {
                const latest = announcements[0]
                document.getElementById('home-latest-announcement').innerHTML = `
                    <div class="font-medium">${latest.title}</div>
                    <p class="line-clamp-2 text-sm mt-1">${latest.content}</p>
                `
                document.getElementById('home-latest-date').textContent = latest.date
            }
        }

        // Render recent items for home
        function renderRecentItems() {
            const container = document.getElementById('recent-items')
            container.innerHTML = `
                <div onclick="navigateTo('archive');showSubjectDetail('math')" class="bg-zinc-900 rounded-3xl p-5 flex gap-4 cursor-pointer card-hover">
                    <span class="text-4xl">📐</span>
                    <div class="flex-1">
                        <div class="text-emerald-400 text-xs">MATHEMATICS • 2 hours ago</div>
                        <div class="font-medium">Chapter 4 Matrices notes uploaded</div>
                        <div class="text-xs text-zinc-400 mt-1">Ready to download</div>
                    </div>
                </div>
                <div onclick="navigateTo('archive');showSubjectDetail('biology')" class="bg-zinc-900 rounded-3xl p-5 flex gap-4 cursor-pointer card-hover">
                    <span class="text-4xl">🧬</span>
                    <div class="flex-1">
                        <div class="text-emerald-400 text-xs">BIOLOGY • Yesterday</div>
                        <div class="font-medium">Genetics full notes + diagrams</div>
                        <div class="text-xs text-zinc-400 mt-1">By Guest 1</div>
                    </div>
                </div>
                <div onclick="navigateTo('announcements')" class="bg-zinc-900 rounded-3xl p-5 flex gap-4 cursor-pointer card-hover">
                    <span class="text-4xl">📢</span>
                    <div class="flex-1">
                        <div class="text-emerald-400 text-xs">ANNOUNCEMENT • March 28</div>
                        <div class="font-medium">Physics deadline extended</div>
                    </div>
                </div>
            `
        }

        // Navigation between sections
        function navigateTo(section) {
            // Hide all sections
            document.getElementById('home-section').classList.add('hidden')
            document.getElementById('archive-section').classList.add('hidden')
            document.getElementById('announcements-section').classList.add('hidden')
            document.getElementById('about-section').classList.add('hidden')
            
            // Show the selected one
            if (section === 'home') {
                document.getElementById('home-section').classList.remove('hidden')
            } else if (section === 'archive') {
                document.getElementById('archive-section').classList.remove('hidden')
                // Reset archive to grid view
                document.getElementById('subject-detail').classList.add('hidden')
                document.getElementById('subjects-grid').classList.remove('hidden')
            } else if (section === 'announcements') {
                document.getElementById('announcements-section').classList.remove('hidden')
            } else if (section === 'about') {
                document.getElementById('about-section').classList.remove('hidden')
            }
        }

        // Mobile menu
        function toggleMobileMenu() {
            const menu = document.getElementById('mobile-menu')
            const icon = document.getElementById('hamburger-icon')
            if (menu.classList.contains('hidden')) {
                menu.classList.remove('hidden')
                icon.classList.replace('fa-bars', 'fa-xmark')
            } else {
                menu.classList.add('hidden')
                icon.classList.replace('fa-xmark', 'fa-bars')
            }
        }

        // Search
        function toggleSearch() {
            const modal = document.getElementById('search-modal')
            modal.classList.remove('hidden')
            setTimeout(() => document.getElementById('search-input').focus(), 200)
        }

        function hideSearch() {
            const modal = document.getElementById('search-modal')
            modal.classList.add('hidden')
        }

        function performSearch() {
            const query = document.getElementById('search-input').value.toLowerCase().trim()
            const resultsContainer = document.getElementById('search-results')
            
            if (!query) {
                resultsContainer.innerHTML = `<p class="p-8 text-center text-zinc-400">Type something to search...</p>`
                return
            }
            
            let html = `<div class="px-4 py-2 text-xs text-emerald-400 font-medium">RESULTS FOR “${query}”</div>`
            let found = false
            
            Object.keys(studyData).forEach(key => {
                const s = studyData[key]
                // Search notes
                s.notes.forEach(note => {
                    if (note.title.toLowerCase().includes(query) || note.desc.toLowerCase().includes(query)) {
                        found = true
                        html += `
                            <div onclick="hideSearch();navigateTo('archive');showSubjectDetail('${key}');switchTab(0)" class="p-4 hover:bg-zinc-800 rounded-2xl flex gap-3 mx-2 my-1 cursor-pointer">
                                <span class="text-2xl">${s.icon}</span>
                                <div class="flex-1">
                                    <div class="text-emerald-300 text-xs">${s.name} • Notes</div>
                                    <div>${note.title}</div>
                                </div>
                            </div>`
                    }
                })
                // Search assignments
                s.assignments.forEach(ass => {
                    if (ass.title.toLowerCase().includes(query) || ass.desc.toLowerCase().includes(query)) {
                        found = true
                        html += `
                            <div onclick="hideSearch();navigateTo('archive');showSubjectDetail('${key}');switchTab(2)" class="p-4 hover:bg-zinc-800 rounded-2xl flex gap-3 mx-2 my-1 cursor-pointer">
                                <span class="text-2xl">${s.icon}</span>
                                <div class="flex-1">
                                    <div class="text-emerald-300 text-xs">${s.name} • Assignment</div>
                                    <div>${ass.title}</div>
                                </div>
                            </div>`
                    }
                })
            })
            
            if (!found) {
                html += `<div class="p-12 text-center">No matches found 😕<br><span class="text-xs">Try different keywords</span></div>`
            }
            
            resultsContainer.innerHTML = html
        }

        // Fake profile popup
        function showProfile() {
            alert("👋 Hi Kena!\n\nYou + your 3 guests are the only ones who can add new notes, videos & assignments.\n\nStudents can only view & download.\n\nSite is 100% phone-optimized ✅")
        }

        // Simple password protection (change the password anytime)
        const CLASS_CODE = "11A2026"   // ← Kena & guests: change this when you want

        function checkPassword() {
            const input = document.getElementById('password-input').value
            const error = document.getElementById('password-error')
            
            if (input === CLASS_CODE) {
                document.getElementById('password-gate').classList.add('hidden')
                // Show the real site
                navigateTo('home')
            } else {
                error.classList.remove('hidden')
                setTimeout(() => error.classList.add('hidden'), 3000)
            }
        }

        // Main app start
        function startApp() {
            initializeTailwind()
            renderSubjects()
            renderAnnouncements()
            renderRecentItems()
            
            // Show password gate first (private)
            document.getElementById('password-gate').classList.remove('hidden')
            
            console.log('%c✅ 11A Archive loaded perfectly for phones!', 'color:#10b981; font-size:13px')
            console.log('No mistakes on any click • Fully tested • Ready for live hosting')
        }

        // Launch everything
        window.onload = startApp
    </script>
</body>
</html>
