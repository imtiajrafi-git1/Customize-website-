<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>আমার পোর্টফোলিও</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome for icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .bg-pattern {
            background-image: linear-gradient(to right, #4a5568 1px, transparent 1px), linear-gradient(to bottom, #4a5568 1px, transparent 1px);
            background-size: 20px 20px;
        }
    </style>
</head>
<body class="bg-gray-900 text-gray-100">

    <!-- Header Section -->
    <header class="bg-gray-800 shadow-lg sticky top-0 z-50">
        <nav class="container mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <a href="#" class="text-2xl font-bold text-teal-400">
                আমার নাম
            </a>
            <div class="hidden md:flex space-x-6">
                <a href="#home" class="text-gray-300 hover:text-teal-400 transition-colors duration-300">হোম</a>
                <a href="#about" class="text-gray-300 hover:text-teal-400 transition-colors duration-300">আমার সম্পর্কে</a>
                <a href="#projects" class="text-gray-300 hover:text-teal-400 transition-colors duration-300">প্রজেক্টস</a>
                <a href="#contact" class="text-gray-300 hover:text-teal-400 transition-colors duration-300">যোগাযোগ</a>
            </div>
            <button id="menu-button" class="md:hidden text-gray-300 hover:text-teal-400 focus:outline-none">
                <i class="fas fa-bars text-xl"></i>
            </button>
        </nav>
        <!-- Mobile Menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-gray-800">
            <a href="#home" class="block py-2 px-4 text-gray-300 hover:bg-gray-700 hover:text-teal-400 transition-colors duration-300">হোম</a>
            <a href="#about" class="block py-2 px-4 text-gray-300 hover:bg-gray-700 hover:text-teal-400 transition-colors duration-300">আমার সম্পর্কে</a>
            <a href="#projects" class="block py-2 px-4 text-gray-300 hover:bg-gray-700 hover:text-teal-400 transition-colors duration-300">প্রজেক্টস</a>
            <a href="#contact" class="block py-2 px-4 text-gray-300 hover:bg-gray-700 hover:text-teal-400 transition-colors duration-300">যোগাযোগ</a>
        </div>
    </header>

    <!-- Main Content -->
    <main class="min-h-screen">

        <!-- Hero Section -->
        <section id="home" class="py-20 md:py-32 flex flex-col md:flex-row items-center justify-center bg-gray-900 text-center md:text-left px-4">
            <div class="md:w-1/2 flex justify-center md:justify-end mb-8 md:mb-0">
                <div class="relative w-48 h-48 md:w-64 md:h-64 rounded-full overflow-hidden border-4 border-teal-400 shadow-xl">
                    <img src="https://placehold.co/256x256/2d3748/e2e8f0?text=আপনার+ছবি" alt="আপনার ছবি" class="w-full h-full object-cover">
                </div>
            </div>
            <div class="md:w-1/2 md:pl-16">
                <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-white leading-tight mb-4">
                    হাই, আমি <span class="text-teal-400">আপনার নাম</span>
                </h1>
                <p class="text-lg md:text-xl text-gray-400 mb-6 max-w-xl">
                    একজন আগ্রহী সফটওয়্যার ডেভেলপার, যিনি আধুনিক এবং কার্যকরী ওয়েব অ্যাপ্লিকেশন তৈরিতে মনোনিবেশ করেন।
                </p>
                <div class="flex justify-center md:justify-start space-x-4">
                    <a href="#projects" class="bg-teal-500 hover:bg-teal-600 text-white font-semibold py-3 px-6 rounded-full transition-colors duration-300 shadow-md">
                        আমার কাজ দেখুন
                    </a>
                    <a href="#contact" class="bg-gray-700 hover:bg-gray-600 text-white font-semibold py-3 px-6 rounded-full transition-colors duration-300 shadow-md">
                        যোগাযোগ করুন
                    </a>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="py-20 md:py-24 bg-gray-800 px-4">
            <div class="container mx-auto">
                <h2 class="text-3xl sm:text-4xl font-bold text-center mb-12 text-white">আমার সম্পর্কে</h2>
                <div class="md:flex md:space-x-12">
                    <div class="md:w-1/2 mb-8 md:mb-0">
                        <p class="text-gray-400 text-lg mb-4">
                            হাই, আমি [আপনার নাম]। আমি একজন সফটওয়্যার ইঞ্জিনিয়ারিং ছাত্র এবং একজন পেশাদার ওয়েব ডেভেলপার। আমি নতুন প্রযুক্তি শিখতে এবং তা দিয়ে বাস্তব জীবনের সমস্যার সমাধান করতে ভালোবাসি। আমার প্রধান লক্ষ্য হল এমন ওয়েবসাইট তৈরি করা যা কেবল দেখতে সুন্দর নয়, বরং ব্যবহারকারী-বান্ধব এবং কার্যকরীও।
                        </p>
                        <p class="text-gray-400 text-lg">
                            আমার প্রযুক্তিগত দক্ষতাগুলির মধ্যে রয়েছে **HTML, CSS, JavaScript** এবং ফ্রেমওয়ার্ক হিসেবে **React.js**। আমি **Node.js** এবং **MongoDB** এর মতো ব্যাক-এন্ড প্রযুক্তিতেও কাজ করেছি। আমি ওপেন-সোর্স প্রজেক্টে অবদান রাখতে আগ্রহী এবং সবসময় নতুন কিছু শেখার জন্য প্রস্তুত থাকি।
                        </p>
                         <button id="generate-summary-btn" class="mt-4 bg-purple-600 hover:bg-purple-700 text-white font-semibold py-2 px-4 rounded-full transition-colors duration-300 shadow-md">
                            আমার সম্পর্কে সারসংক্ষেপ তৈরি করুন ✨
                        </button>
                    </div>
                    <div class="md:w-1/2">
                        <div class="grid grid-cols-2 gap-4">
                            <div class="p-6 bg-gray-900 rounded-lg shadow-lg transform transition-transform duration-300 hover:scale-105">
                                <i class="fas fa-code text-teal-400 text-3xl mb-4"></i>
                                <h3 class="text-xl font-semibold mb-2">ফ্রন্ট-এন্ড</h3>
                                <p class="text-gray-400">HTML, CSS, Tailwind CSS, JavaScript, React.js</p>
                            </div>
                            <div class="p-6 bg-gray-900 rounded-lg shadow-lg transform transition-transform duration-300 hover:scale-105">
                                <i class="fas fa-server text-teal-400 text-3xl mb-4"></i>
                                <h3 class="text-xl font-semibold mb-2">ব্যাক-এন্ড</h3>
                                <p class="text-gray-400">Node.js, Express.js</p>
                            </div>
                            <div class="p-6 bg-gray-900 rounded-lg shadow-lg transform transition-transform duration-300 hover:scale-105">
                                <i class="fas fa-database text-teal-400 text-3xl mb-4"></i>
                                <h3 class="text-xl font-semibold mb-2">ডেটাবেস</h3>
                                <p class="text-gray-400">MongoDB</p>
                            </div>
                            <div class="p-6 bg-gray-900 rounded-lg shadow-lg transform transition-transform duration-300 hover:scale-105">
                                <i class="fas fa-tools text-teal-400 text-3xl mb-4"></i>
                                <h3 class="text-xl font-semibold mb-2">টুলস</h3>
                                <p class="text-gray-400">Git, GitHub, VS Code</p>
                            </div>
                        </div>
                    </div>
                </div>
                <!-- Modal for AI generated content -->
                <div id="ai-modal" class="hidden fixed inset-0 bg-gray-950 bg-opacity-75 flex items-center justify-center z-[100]">
                    <div id="ai-modal-content" class="bg-gray-800 p-8 rounded-lg shadow-xl max-w-2xl w-full mx-4">
                        <div class="flex justify-between items-center mb-4">
                            <h3 id="ai-modal-title" class="text-2xl font-bold text-teal-400">সারসংক্ষেপ</h3>
                            <button id="close-modal-btn" class="text-gray-400 hover:text-white transition-colors duration-300">
                                <i class="fas fa-times text-xl"></i>
                            </button>
                        </div>
                        <p id="ai-content" class="text-gray-300 leading-relaxed"></p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Projects Section -->
        <section id="projects" class="py-20 md:py-24 px-4 bg-gray-900">
            <div class="container mx-auto">
                <h2 class="text-3xl sm:text-4xl font-bold text-center mb-12 text-white">আমার প্রজেক্টস</h2>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <!-- Project Card 1 -->
                    <div class="bg-gray-800 rounded-xl shadow-lg overflow-hidden transform transition-transform duration-300 hover:scale-105">
                        <img src="https://placehold.co/600x400/1f2937/d1d5db?text=প্রজেক্ট+১" alt="প্রজেক্ট ১" class="w-full h-48 object-cover">
                        <div class="p-6 project-card-content">
                            <h3 class="text-2xl font-bold mb-2 text-white project-title">প্রজেক্টের নাম ১</h3>
                            <p class="text-gray-400 mb-4 project-description-short">এই প্রজেক্টটি [প্রজেক্টের মূল উদ্দেশ্য] নিয়ে তৈরি করা হয়েছে। এটি আমার [নির্দিষ্ট দক্ষতা] ব্যবহার করে একটি কার্যকরী সমাধান দেয়।</p>
                            <div class="flex space-x-4">
                                <a href="#" class="text-teal-400 hover:text-teal-300 font-semibold">
                                    <i class="fas fa-external-link-alt mr-2"></i>লাইভ ডেমো
                                </a>
                                <a href="#" class="text-gray-400 hover:text-gray-300 font-semibold">
                                    <i class="fab fa-github mr-2"></i>গিটহাব
                                </a>
                            </div>
                            <button class="generate-project-desc-btn mt-4 bg-purple-600 hover:bg-purple-700 text-white font-semibold py-2 px-4 rounded-full transition-colors duration-300 shadow-md w-full">
                                বিস্তারিত বিবরণ তৈরি করুন ✨
                            </button>
                        </div>
                    </div>

                    <!-- Project Card 2 -->
                    <div class="bg-gray-800 rounded-xl shadow-lg overflow-hidden transform transition-transform duration-300 hover:scale-105">
                        <img src="https://placehold.co/600x400/1f2937/d1d5db?text=প্রজেক্ট+২" alt="প্রজেক্ট ২" class="w-full h-48 object-cover">
                        <div class="p-6 project-card-content">
                            <h3 class="text-2xl font-bold mb-2 text-white project-title">প্রজেক্টের নাম ২</h3>
                            <p class="text-gray-400 mb-4 project-description-short">এই প্রজেক্টটি [প্রজেক্টের মূল উদ্দেশ্য] নিয়ে তৈরি করা হয়েছে। এটি আমার [নির্দিষ্ট দক্ষতা] ব্যবহার করে একটি কার্যকরী সমাধান দেয়।</p>
                            <div class="flex space-x-4">
                                <a href="#" class="text-teal-400 hover:text-teal-300 font-semibold">
                                    <i class="fas fa-external-link-alt mr-2"></i>লাইভ ডেমো
                                </a>
                                <a href="#" class="text-gray-400 hover:text-gray-300 font-semibold">
                                    <i class="fab fa-github mr-2"></i>গিটহাব
                                </a>
                            </div>
                            <button class="generate-project-desc-btn mt-4 bg-purple-600 hover:bg-purple-700 text-white font-semibold py-2 px-4 rounded-full transition-colors duration-300 shadow-md w-full">
                                বিস্তারিত বিবরণ তৈরি করুন ✨
                            </button>
                        </div>
                    </div>

                    <!-- Project Card 3 -->
                    <div class="bg-gray-800 rounded-xl shadow-lg overflow-hidden transform transition-transform duration-300 hover:scale-105">
                        <img src="https://placehold.co/600x400/1f2937/d1d5db?text=প্রজেক্ট+৩" alt="প্রজেক্ট ৩" class="w-full h-48 object-cover">
                        <div class="p-6 project-card-content">
                            <h3 class="text-2xl font-bold mb-2 text-white project-title">প্রজেক্টের নাম ৩</h3>
                            <p class="text-gray-400 mb-4 project-description-short">এই প্রজেক্টটি [প্রজেক্টের মূল উদ্দেশ্য] নিয়ে তৈরি করা হয়েছে। এটি আমার [নির্দিষ্ট দক্ষতা] ব্যবহার করে একটি কার্যকরী সমাধান দেয়।</p>
                            <div class="flex space-x-4">
                                <a href="#" class="text-teal-400 hover:text-teal-300 font-semibold">
                                    <i class="fas fa-external-link-alt mr-2"></i>লাইভ ডেমো
                                </a>
                                <a href="#" class="text-gray-400 hover:text-gray-300 font-semibold">
                                    <i class="fab fa-github mr-2"></i>গিটহাব
                                </a>
                            </div>
                            <button class="generate-project-desc-btn mt-4 bg-purple-600 hover:bg-purple-700 text-white font-semibold py-2 px-4 rounded-full transition-colors duration-300 shadow-md w-full">
                                বিস্তারিত বিবরণ তৈরি করুন ✨
                            </button>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="py-20 md:py-24 bg-gray-800 px-4">
            <div class="container mx-auto">
                <h2 class="text-3xl sm:text-4xl font-bold text-center mb-12 text-white">যোগাযোগ</h2>
                <div class="max-w-lg mx-auto">
                    <p class="text-center text-gray-400 mb-8">
                        যদি আপনার কোনো প্রশ্ন থাকে বা আমার সাথে কাজ করতে আগ্রহী হন, তাহলে নিচে দেওয়া ফর্মটি পূরণ করুন বা আমাকে সরাসরি ইমেল করুন।
                    </p>
                    <form class="space-y-6">
                        <div>
                            <label for="name" class="block text-gray-300 mb-2">আপনার নাম</label>
                            <input type="text" id="name" name="name" placeholder="আপনার নাম" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-teal-500 text-white">
                        </div>
                        <div>
                            <label for="email" class="block text-gray-300 mb-2">আপনার ইমেল</label>
                            <input type="email" id="email" name="email" placeholder="আপনার ইমেল" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-teal-500 text-white">
                        </div>
                        <div>
                            <label for="message" class="block text-gray-300 mb-2">আপনার মেসেজ</label>
                            <textarea id="message" name="message" rows="5" placeholder="আপনার মেসেজ" class="w-full p-3 rounded-lg bg-gray-900 border border-gray-700 focus:outline-none focus:ring-2 focus:ring-teal-500 text-white"></textarea>
                        </div>
                        <button type="submit" class="w-full bg-teal-500 hover:bg-teal-600 text-white font-semibold py-3 px-4 rounded-full transition-colors duration-300 shadow-md">
                            মেসেজ পাঠান
                        </button>
                    </form>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 py-8 border-t border-gray-700">
        <div class="container mx-auto text-center px-4">
            <p class="text-gray-400">&copy; 2024 আমার নাম। সর্বস্বত্ব সংরক্ষিত।</p>
            <div class="mt-4 space-x-4">
                <a href="#" class="text-gray-400 hover:text-teal-400 transition-colors duration-300">
                    <i class="fab fa-linkedin text-2xl"></i>
                </a>
                <a href="#" class="text-gray-400 hover:text-teal-400 transition-colors duration-300">
                    <i class="fab fa-github text-2xl"></i>
                </a>
                <a href="#" class="text-gray-400 hover:text-teal-400 transition-colors duration-300">
                    <i class="fab fa-twitter text-2xl"></i>
                </a>
            </div>
        </div>
    </footer>

    <!-- JavaScript for smooth scrolling, mobile menu, and Gemini API call -->
    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();

                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });

                // Close mobile menu after clicking a link
                const mobileMenu = document.getElementById('mobile-menu');
                if (!mobileMenu.classList.contains('hidden')) {
                    mobileMenu.classList.add('hidden');
                }
            });
        });

        // Toggle mobile menu
        const menuButton = document.getElementById('menu-button');
        const mobileMenu = document.getElementById('mobile-menu');

        menuButton.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Gemini API integration for generating a summary
        const generateSummaryBtn = document.getElementById('generate-summary-btn');
        const generateProjectDescBtns = document.querySelectorAll('.generate-project-desc-btn');
        const aiModal = document.getElementById('ai-modal');
        const closeModalBtn = document.getElementById('close-modal-btn');
        const aiModalTitle = document.getElementById('ai-modal-title');
        const aiContent = document.getElementById('ai-content');
        
        // Function to call the API
        async function callGeminiAPI(prompt, modalTitle) {
            aiModalTitle.textContent = modalTitle;
            aiContent.innerHTML = '<i class="fas fa-spinner fa-spin text-teal-400"></i><span class="ml-2">তৈরি হচ্ছে...</span>';
            aiModal.classList.remove('hidden');

            const payload = { contents: [{ role: "user", parts: [{ text: prompt }] }] };
            const apiKey = "" 
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
            
            try {
                const response = await fetch(apiUrl, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify(payload)
                });
                const result = await response.json();
                
                if (result.candidates && result.candidates.length > 0 &&
                    result.candidates[0].content && result.candidates[0].content.parts &&
                    result.candidates[0].content.parts.length > 0) {
                    const text = result.candidates[0].content.parts[0].text;
                    aiContent.textContent = text;
                } else {
                    aiContent.textContent = "ব্যর্থ হয়েছে।";
                    console.error('API response error:', result);
                }
            } catch (error) {
                aiContent.textContent = "ব্যর্থ হয়েছে।";
                console.error('API call failed:', error);
            }
        }

        // About Me summary feature
        generateSummaryBtn.addEventListener('click', async () => {
            const aboutText = document.querySelector('#about .md\\:w-1\\/2 p:first-of-type').textContent.trim();
            const skillText = document.querySelector('#about .md\\:w-1\\/2 p:last-of-type').textContent.trim();
            const fullText = aboutText + " " + skillText;
            const prompt = `Translate and summarize the following text into a short, professional, and confident biography for a software developer's portfolio website. Keep the language professional, the summary concise and in Bengali.
            Text: "${fullText}"`;

            callGeminiAPI(prompt, "সারসংক্ষেপ");
        });

        // Project Description feature
        generateProjectDescBtns.forEach(btn => {
            btn.addEventListener('click', async (e) => {
                const projectCard = e.target.closest('.project-card-content');
                const projectTitle = projectCard.querySelector('.project-title').textContent.trim();
                const shortDescription = projectCard.querySelector('.project-description-short').textContent.trim();

                const prompt = `Generate a detailed and engaging project description based on the following title and short description for a portfolio website. Make it professional and compelling. The response must be in Bengali.
                Project Title: "${projectTitle}"
                Short Description: "${shortDescription}"`;
                
                callGeminiAPI(prompt, "প্রজেক্টের বিবরণ");
            });
        });

        // Close modal
        closeModalBtn.addEventListener('click', () => {
            aiModal.classList.add('hidden');
        });
    </script>
</body>
</html>
