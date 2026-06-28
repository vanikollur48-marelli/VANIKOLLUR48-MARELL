<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KV | Kolluru Vani - Embedded Software Engineer</title>
    <!-- Tailwind CSS 4.0 CDN -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body class="bg-[#030712] text-slate-100 font-sans antialiased selection:bg-blue-600 selection:text-white">

    <!-- Glowing Tech Grid Background Decor -->
    <div class="absolute top-0 left-0 w-full h-[600px] bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))] from-blue-950/40 via-transparent to-transparent pointer-events-none z-0"></div>

    <!-- Sticky Navigation Bar -->
    <header class="sticky top-0 z-50 bg-[#030712]/90 backdrop-blur-md border-b border-slate-900">
        <div class="max-w-6xl mx-auto px-6 py-4 flex justify-between items-center">
            <a href="#" class="text-xl font-black tracking-wider text-white"><span class="text-blue-500">KV</span> Kolluru Vani</a>
            <nav class="hidden md:flex space-x-6 text-sm font-medium text-slate-400">
                <a href="#home" class="text-blue-400 border-b-2 border-blue-500 pb-1">Home</a>
                <a href="#about" class="hover:text-blue-400 transition">About</a>
                <a href="#experience" class="hover:text-blue-400 transition">Experience</a>
                <a href="#skills" class="hover:text-blue-400 transition">Skills</a>
                <a href="#projects" class="hover:text-blue-400 transition">Projects</a>
                <a href="#education" class="hover:text-blue-400 transition">Education</a>
                <a href="#contact" class="hover:text-blue-400 transition">Contact</a>
            </nav>
            <a href="https://www.linkedin.com/in/kolluru-vani-031ba82aa" target="_blank" class="px-4 py-2 text-xs font-semibold text-blue-400 bg-blue-500/10 border border-blue-500/30 rounded-lg hover:bg-blue-500 hover:text-white transition-all">
                <i class="fa-brands fa-linkedin mr-1.5"></i> LinkedIn Profile
            </a>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="relative max-w-6xl mx-auto px-6 pt-12 pb-20 flex flex-col md:flex-row items-center gap-8 z-10">
        <div class="flex-1 space-y-6">
            <span class="text-xs font-bold uppercase tracking-widest text-blue-500">Embedded Software Engineer</span>
            <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-white leading-tight">
                Kolluru <span class="text-blue-500">Vani</span>
            </h1>
            <h3 class="text-lg md:text-xl font-medium text-slate-300">Embedded Software Engineer</h3>
            <p class="text-sm md:text-base text-blue-400 font-medium">4+ Years of Experience in Automotive Embedded Systems</p>
            <p class="text-slate-400 text-sm leading-relaxed max-w-xl">
                Passionate about designing, developing, and testing reliable embedded software for next-generation automotive systems.
            </p>
            
            <!-- Action Buttons -->
            <div class="flex flex-wrap gap-4 pt-2">
                <a href="https://www.linkedin.com/in/kolluru-vani-031ba82aa" target="_blank" class="px-5 py-2.5 text-xs font-bold bg-blue-600 hover:bg-blue-700 text-white rounded-lg flex items-center gap-2 transition shadow-lg shadow-blue-600/20">
                    <i class="fa-brands fa-linkedin"></i> Connect on LinkedIn
                </a>
                <a href="#experience" class="px-5 py-2.5 text-xs font-bold bg-slate-900 border border-slate-800 text-slate-300 rounded-lg flex items-center gap-2 hover:bg-slate-800 transition">
                    <i class="fa-solid fa-briefcase"></i> View Experience
                </a>
                <a href="#contact" class="px-5 py-2.5 text-xs font-bold bg-slate-900 border border-slate-800 text-slate-300 rounded-lg flex items-center gap-2 hover:bg-slate-800 transition">
                    <i class="fa-solid fa-paper-plane"></i> Contact Me
                </a>
            </div>

            <!-- Stats Grid Box -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 pt-8 max-w-2xl">
                <div class="bg-[#0b1329] border border-slate-800/80 rounded-xl p-3 flex items-center gap-3">
                    <i class="fa-solid fa-calendar-check text-blue-500 text-lg"></i>
                    <div><p class="text-sm font-bold text-white">4+</p><p class="text-[10px] text-slate-500 uppercase tracking-wider">Years Exp</p></div>
                </div>
                <div class="bg-[#0b1329] border border-slate-800/80 rounded-xl p-3 flex items-center gap-3">
                    <i class="fa-solid fa-building text-blue-500 text-lg"></i>
                    <div><p class="text-sm font-bold text-white">2</p><p class="text-[10px] text-slate-500 uppercase tracking-wider">Companies</p></div>
                </div>
                <div class="bg-[#0b1329] border border-slate-800/80 rounded-xl p-3 flex items-center gap-3">
                    <i class="fa-solid fa-code text-blue-500 text-lg"></i>
                    <div><p class="text-sm font-bold text-white">Multiple</p><p class="text-[10px] text-slate-500 uppercase tracking-wider">Projects</p></div>
                </div>
                <div class="bg-[#0b1329] border border-slate-800/80 rounded-xl p-3 flex items-center gap-3">
                    <i class="fa-solid fa-car text-blue-500 text-lg"></i>
                    <div><p class="text-sm font-bold text-white">Automotive</p><p class="text-[10px] text-slate-500 uppercase tracking-wider">Domain</p></div>
                </div>
            </div>
        </div>

        <!-- Right Side Headshot Image Layer -->
        <div class="w-72 h-72 md:w-[400px] md:h-[400px] relative flex-shrink-0">
            <div class="absolute inset-0 bg-blue-500/10 rounded-full blur-2xl"></div>
            <div class="w-full h-full rounded-2xl border border-blue-500/30 overflow-hidden bg-[#0b1329] shadow-2xl shadow-blue-500/5 relative z-10">
                <!-- Looks for profile.jpg in your folder -->
                <img src="profile.jpg" alt="Kolluru Vani" class="w-full h-full object-cover object-top filter contrast-[1.05]">
            </div>
            <div class="absolute -right-2 top-1/4 bg-[#030712] border border-blue-500/40 px-3 py-1.5 text-[10px] font-mono text-blue-400 rounded-md shadow-lg z-20">
                ECU Architecture
            </div>
        </div>
    </section>

    <!-- About Me Section -->
    <section id="about" class="max-w-6xl mx-auto px-6 py-16 border-t border-slate-900">
        <h2 class="text-lg font-bold tracking-widest uppercase text-white mb-6 flex items-center gap-2">
            <i class="fa-solid fa-user text-blue-500 text-sm"></i> About Me
        </h2>
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <div class="lg:col-span-7 space-y-4">
                <p class="text-slate-400 text-sm leading-relaxed">
                    I am an Embedded Software Engineer with over 4 years of experience in automotive embedded systems[cite: 1, 2]. I have worked with leading organizations like Bosch and am currently working at Marelli India, contributing to the development of ECU software for automotive lighting and sensing systems[cite: 1, 2].
                </p>
                <p class="text-slate-400 text-sm leading-relaxed">
                    I specialize in Embedded C programming, ECU software development, CAN communication, software testing, and validation[cite: 1, 2]. I am passionate about quality code, continuous learning, and delivering innovative solutions in the automotive domain[cite: 1, 2].
                </p>
            </div>
            
            <!-- Attribute Cards Block Grid -->
            <div class="lg:col-span-5 bg-[#0b1329]/50 border border-slate-800/80 rounded-2xl p-6 grid grid-cols-1 gap-5">
                <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-blue-500/10 text-blue-400"><i class="fa-solid fa-car-side"></i></div>
                    <div>
                        <h4 class="text-sm font-bold text-white">Automotive Focused</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Working on automotive lighting, sensing and communication systems[cite: 1, 2].</p>
                    </div>
                </div>
                <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-blue-500/10 text-blue-400"><i class="fa-solid fa-code"></i></div>
                    <div>
                        <h4 class="text-sm font-bold text-white">Strong in Embedded C</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Writing efficient, reliable and optimized embedded software[cite: 1, 2].</p>
                    </div>
                </div>
                <div class="flex items-start gap-4">
                    <div class="p-2 rounded-lg bg-blue-500/10 text-blue-400"><i class="fa-solid fa-check-double"></i></div>
                    <div>
                        <h4 class="text-sm font-bold text-white">Quality & Testing</h4>
                        <p class="text-xs text-slate-500 mt-0.5">Experience in unit testing and validation using industry standard tools[cite: 1, 2].</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Experience Timeline Section -->
    <section id="experience" class="max-w-6xl mx-auto px-6 py-16 border-t border-slate-900">
        <h2 class="text-lg font-bold tracking-widest uppercase text-white mb-10 flex items-center gap-2">
            <i class="fa-solid fa-briefcase text-blue-500 text-sm"></i> Experience
        </h2>
        
        <div class="space-y-10 max-w-4xl">
            <!-- Marelli Card -->
            <div class="bg-[#0b1329]/30 border border-slate-800/80 rounded-2xl p-6 flex flex-col sm:flex-row gap-6 relative group hover:border-blue-500/20 transition duration-300">
                <div class="w-14 h-14 bg-white rounded-xl flex items-center justify-center p-2 flex-shrink-0 shadow-inner">
                    <span class="font-black text-xs text-blue-900 tracking-tighter">MARELLI</span>
                </div>
                <div class="flex-1 space-y-3">
                    <div class="flex flex-wrap items-start justify-between gap-2">
                        <div>
                            <h3 class="text-lg font-bold text-white">Marelli India</h3>
                            <p class="text-xs font-semibold text-blue-400">Embedded Software Engineer</p>
                        </div>
                        <span class="text-[11px] font-mono text-slate-500 flex items-center gap-1.5 bg-slate-900 px-2.5 py-1 rounded-md border border-slate-800"><i class="fa-regular fa-calendar"></i> May 2024 - Present[cite: 1, 2]</span>
                    </div>
                    <ul class="space-y-2 text-xs text-slate-400 list-disc list-outside pl-4 leading-relaxed">
                        <li>Developing and maintaining ECU software for automotive lighting and sensing systems[cite: 1, 2].</li>
                        <li>Implementing features using Embedded C and optimized for performance[cite: 1, 2].</li>
                        <li>Performing unit testing using Cantata and ensuring code quality[cite: 1, 2].</li>
                        <li>Involved in integration testing, validation and issue resolution[cite: 1, 2].</li>
                        <li>Participated in code reviews, debugging and system testing[cite: 1, 2].</li>
                    </ul>
                </div>
            </div>

            <!-- Bosch Card -->
            <div class="bg-[#0b1329]/30 border border-slate-800/80 rounded-2xl p-6 flex flex-col sm:flex-row gap-6 relative group hover:border-blue-500/20 transition duration-300">
                <div class="w-14 h-14 bg-white rounded-xl flex items-center justify-center p-1 flex-shrink-0 shadow-inner">
                    <span class="font-black text-xs text-red-600 tracking-tighter">BOSCH</span>
                </div>
                <div class="flex-1 space-y-3">
                    <div class="flex flex-wrap items-start justify-between gap-2">
                        <div>
                            <h3 class="text-lg font-bold text-white">Bosch</h3>
                            <p class="text-xs font-semibold text-blue-400">Associate Software Engineer</p>
                        </div>
                        <span class="text-[11px] font-mono text-slate-500 flex items-center gap-1.5 bg-slate-900 px-2.5 py-1 rounded-md border border-slate-800"><i class="fa-regular fa-calendar"></i> July 2022 - May 2024[cite: 1, 2]</span>
                    </div>
                    <ul class="space-y-2 text-xs text-slate-400 list-disc list-outside pl-4 leading-relaxed">
                        <li>Developed and maintained ECU software for automotive applications[cite: 1, 2].</li>
                        <li>Worked on CAN communication and diagnostics using CANoe[cite: 1, 2].</li>
                        <li>Involved in requirement analysis, design, coding and testing[cite: 1, 2].</li>
                        <li>Collaborated with cross-functional teams for integration and validation[cite: 1, 2].</li>
                        <li>Resolved defects and improved software performance[cite: 1, 2].</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- Technical Skills Section -->
    <section id="skills" class="max-w-6xl mx-auto px-6 py-16 border-t border-slate-900">
        <h2 class="text-lg font-bold tracking-widest uppercase text-white mb-10 flex items-center gap-2">
            <i class="fa-solid fa-gear text-blue-500 text-sm"></i> Technical Skills
        </h2>
        
        <div class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-8 gap-4">
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400 font-black">C</div>
                <span class="text-xs font-medium text-slate-400">C Language[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400"><i class="fa-solid fa-microchip"></i></div>
                <span class="text-xs font-medium text-slate-400">Embedded C[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-xs font-mono font-bold bg-blue-500/10 text-blue-400 px-2 py-1 rounded">AUTOSAR</div>
                <span class="text-xs font-medium text-slate-400">AUTOSAR[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-xs font-mono font-bold bg-blue-500/10 text-blue-400 px-2 py-1 rounded">CAN</div>
                <span class="text-xs font-medium text-slate-400">CAN Protocol[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400"><i class="fa-solid fa-terminal"></i></div>
                <span class="text-xs font-medium text-slate-400">CANoe[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400"><i class="fa-solid fa-vial"></i></div>
                <span class="text-xs font-medium text-slate-400">Cantata[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400"><i class="fa-brands fa-linux"></i></div>
                <span class="text-xs font-medium text-slate-400">Linux[cite: 1, 2]</span>
            </div>
            <div class="bg-[#0b1329]/40 border border-slate-800/80 p-4 rounded-xl flex flex-col items-center justify-center text-center gap-3">
                <div class="text-2xl text-blue-400"><i class="fa-solid fa-shield-halved"></i></div>
                <span class="text-xs font-medium text-slate-400">Software Testing[cite: 1, 2]</span>
            </div>
        </div>
    </section>

    <!-- Featured Projects Section -->
    <section id="projects" class="max-w-6xl mx-auto px-6 py-16 border-t border-slate-900">
        <h2 class="text-lg font-bold tracking-widest uppercase text-white flex items-center gap-2 mb-10">
            <i class="fa-solid fa-folder-open text-blue-500 text-sm"></i> Featured Projects
        </h2>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-[#0b1329]/30 border border-slate-800/80 p-5 rounded-xl flex flex-col justify-between space-y-4">
                <div class="space-y-2">
                    <div class="text-slate-600 text-xl"><i class="fa-solid fa-car"></i></div>
                    <h4 class="font-bold text-white text-sm">Automotive Lighting ECU</h4>
                    <p class="text-[11px] text-slate-500 leading-relaxed">Developed and maintained ECU software for automotive lighting applications including diagnostics and calibration[cite: 1, 2].</p>
                </div>
                <div class="flex gap-2 font-mono text-[9px]">
                    <span class="px-2 py-0.5 bg-blue-500/10 border border-blue-500/25 text-blue-400 rounded">Embedded C</span>
                </div>
            </div>

            <div class="bg-[#0b1329]/30 border border-slate-800/80 p-5 rounded-xl flex flex-col justify-between space-y-4">
                <div class="space-y-2">
                    <div class="text-slate-600 text-xl"><i class="fa-solid fa-network-wired"></i></div>
                    <h4 class="font-bold text-white text-sm">CAN Communication Framework</h4>
                    <p class="text-[11px] text-slate-500 leading-relaxed">Implemented CAN communication stack and diagnostics services using CANoe for validation and testing[cite: 1, 2].</p>
                </div>
                <div class="flex gap-2 font-mono text-[9px]">
                    <span class="px-2 py-0.5 bg-blue-500/10 border border-blue-500/25 text-blue-400 rounded">CANoe</span>
                </div>
            </div>

            <div class="bg-[#0b1329]/30 border border-slate-800/80 p-5 rounded-xl flex flex-col justify-between space-y-4">
                <div class="space-y-2">
                    <div class="text-slate-600 text-xl"><i class="fa-solid fa-microchip"></i></div>
                    <h4 class="font-bold text-white text-sm">Embedded Driver Development</h4>
                    <p class="text-[11px] text-slate-500 leading-relaxed">Developed and optimized drivers for MCU peripherals ensuring performance and reliability[cite: 1, 2].</p>
                </div>
                <div class="flex gap-2 font-mono text-[9px]">
                    <span class="px-2 py-0.5 bg-blue-500/10 border border-blue-500/25 text-blue-400 rounded">MCU Drivers</span>
                </div>
            </div>

            <div class="bg-[#0b1329]/30 border border-slate-800/80 p-5 rounded-xl flex flex-col justify-between space-y-4">
                <div class="space-y-2">
                    <div class="text-slate-600 text-xl"><i class="fa-solid fa-square-check"></i></div>
                    <h4 class="font-bold text-white text-sm">ECU Software Testing</h4>
                    <p class="text-[11px] text-slate-500 leading-relaxed">Performed unit testing using Cantata and validated software modules to ensure high quality and coverage[cite: 1, 2].</p>
                </div>
                <div class="flex gap-2 font-mono text-[9px]">
                    <span class="px-2 py-0.5 bg-blue-500/10 border border-blue-500/25 text-blue-400 rounded">Cantata</span>
                </div>
            </div>
        </div>
    </section>

    <!-- Education & Footer Grid Section -->
    <footer class="bg-[#010409] border-t border-slate-900 pt-16 pb-12 text-xs text-slate-500">
        <div class="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-3 gap-8 pb-12 border-b border-slate-900/60">
            
            <div id="education" class="space-y-2">
                <h4 class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-4 flex items-center gap-1.5">
                    <i class="fa-solid fa-graduation-cap text-blue-500"></i> Education
                </h4>
                <p class="font-bold text-slate-300">Bachelor of Technology (B.Tech) in Electronics & Communication Engineering[cite: 1, 2]</p>
                <p class="text-slate-500">Mother Theresa College of Engineering & Technology[cite: 1, 2]</p>
            </div>

            <div id="contact" class="space-y-2">
                <h4 class="text-xs font-bold uppercase tracking-widest text-slate-400 mb-4 flex items-center gap-1.5">
                    <i class="fa-solid fa-link text-blue-500"></i> Let's Connect
                </h4>
                <p class="flex items-center gap-2"><i class="fa-solid fa-envelope text-blue-400"></i> <span class="text-slate-300">vanikollur48@gmail.com</span>[cite: 1, 2]</p>
                <p class="flex items-center gap-2"><i class="fa-brands fa-linkedin text-blue-400"></i> <a href="https://www.linkedin.com/in/kolluru-vani-031ba82aa" target="_blank" class="text-slate-300 hover:underline">linkedin.com/in/kolluru-vani-031ba82aa</a>[cite: 1, 2]</p>
                <p class="flex items-center gap-2"><i class="fa-solid fa-location-dot text-blue-400"></i> <span class="text-slate-300">Bengaluru, India</span>[cite: 1, 2]</p>
            </div>

            <div class="flex flex-col items-start md:items-end justify-between space-y-4">
                <div class="text-left md:text-right">
                    <h3 class="text-sm font-bold text-white"><span class="text-blue-500">KV</span> Kolluru Vani</h3>
                    <p class="text-[10px] text-slate-600 mt-0.5">Automotive Systems Developer</p>
                </div>
            </div>
        </div>
        <p class="text-center text-[10px] text-slate-600 font-mono mt-6">© 2026 Kolluru Vani. All rights reserved.</p>
    </footer>

</body>
</html>
