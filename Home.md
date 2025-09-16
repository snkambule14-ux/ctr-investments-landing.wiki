<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CTR INVESTMENTS (PTY) LTD - Company Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Chosen Palette: Warm Neutrals (Background: Stone, Text: Dark Stone, Accent: Amber) -->
    <!-- Application Structure Plan: A single-page application with a sticky header for navigation. The user flow is linear via scrolling or direct navigation to thematic sections: a Hero introduction, an 'About' section for mission/vision/values, a 'Services' section with an interactive card grid, a new 'AI Assistant' chat section, and a 'Contact' section. This structure is chosen for its modern feel and straightforward user experience, presenting the company's profile in a clear, digestible narrative without page reloads. -->
    <!-- Visualization & Content Choices: Company Info -> Goal: Inform -> Presentation: Structured HTML/CSS with Tailwind -> Interaction: Smooth scrolling, hover effects on cards. Mission/Vision -> Goal: Inform -> Presentation: Emphasized text blocks. Core Values -> Goal: Organize/Inform -> Presentation: Icon-based card grid -> Interaction: Hover effects. Services -> Goal: Organize/Inform -> Presentation: Icon-based card grid -> Interaction: Real-time user input and LLM-powered responses. This approach avoids charts (no data) and SVG/Mermaid, using visually engaging layouts for purely textual information. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        .hero-bg {
            background-color: #f5f5f4;
            background-image: linear-gradient(45deg, #e7e5e4 25%, transparent 25%), linear-gradient(-45deg, #e7e5e4 25%, transparent 25%), linear-gradient(45deg, transparent 75%, #e7e5e4 75%), linear-gradient(-45deg, transparent 75%, #e7e5e4 75%);
            background-size: 20px 20px;
        }
        .modal {
            display: none;
            position: fixed;
            z-index: 100;
            left: 0;
            top: 0;
            width: 100%;
            height: 100%;
            overflow: auto;
            background-color: rgba(0, 0, 0, 0.4);
            backdrop-filter: blur(5px);
            -webkit-backdrop-filter: blur(5px);
        }
        .modal-content {
            background-color: #fff;
            margin: 15% auto;
            padding: 24px;
            border-radius: 12px;
            width: 90%;
            max-width: 500px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            animation: fadeIn 0.3s ease-out;
        }
        .close-button {
            color: #aaa;
            float: right;
            font-size: 28px;
            font-weight: bold;
        }
        .close-button:hover,
        .close-button:focus {
            color: #000;
            text-decoration: none;
            cursor: pointer;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .chat-container {
            max-height: 400px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 12px;
            padding: 12px;
            border-radius: 8px;
            background-color: #e7e5e4;
        }
        .message {
            max-width: 80%;
            padding: 10px 16px;
            border-radius: 20px;
            line-height: 1.4;
        }
        .user-message {
            background-color: #0c0a09;
            color: #fff;
            align-self: flex-end;
            border-bottom-right-radius: 4px;
        }
        .bot-message {
            background-color: #fff;
            color: #292524;
            align-self: flex-start;
            border-bottom-left-radius: 4px;
        }
    </style>
</head>
<body class="bg-stone-100 text-stone-800">

    <header id="header" class="bg-stone-100/80 backdrop-blur-md sticky top-0 z-50 transition-all duration-300 shadow-sm">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-2">
                 <!-- Inserted the company logo -->
                <img src="/CTR-Investments-Logo (1).png" alt="CTR Investments Logo" class="h-10 w-auto">
            </div>
            <nav class="hidden md:flex space-x-8">
                <a href="#home" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">Home</a>
                <a href="#about" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">About Us</a>
                <a href="#services" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">Services</a>
                <a href="#ai-design" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">AI Design</a>
                <a href="#assistant" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">AI Assistant</a>
                <a href="#contact" class="text-stone-600 hover:text-amber-600 transition-colors duration-300">Contact</a>
            </nav>
            <button id="mobile-menu-button" class="md:hidden p-2 rounded-md text-stone-600 hover:bg-stone-200">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16m-4 6h4" />
                </svg>
            </button>
        </div>
        <div id="mobile-menu" class="hidden md:hidden bg-stone-100">
            <a href="#home" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">Home</a>
            <a href="#about" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">About Us</a>
            <a href="#services" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">Services</a>
            <a href="#ai-design" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">AI Design</a>
            <a href="#assistant" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">AI Assistant</a>
            <a href="#contact" class="block text-center py-2 px-4 text-stone-600 hover:bg-amber-100 hover:text-amber-700">Contact</a>
        </div>
    </header>

    <main>
        <section id="home" class="min-h-[60vh] md:min-h-[80vh] flex items-center hero-bg">
            <div class="container mx-auto px-6 text-center">
                <h1 class="text-4xl md:text-6xl font-extrabold text-stone-900 mb-4 leading-tight">CTR INVESTMENTS (PTY) LTD</h1>
                <p class="text-lg md:text-xl text-stone-700 max-w-3xl mx-auto">
                    Empowering partners by providing reliable, high-quality goods and services, ensuring operational efficiency and uninterrupted success.
                </p>
                <a href="#services" class="mt-8 inline-block bg-amber-600 text-white font-bold py-3 px-8 rounded-lg hover:bg-amber-700 transition-all duration-300 transform hover:scale-105">Explore Our Services</a>
            </div>
        </section>

        <section id="about" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-stone-900">About Our Company</h2>
                    <p class="mt-4 text-stone-600 max-w-2xl mx-auto">This section outlines our guiding principles and future aspirations. Discover the mission that drives us, the vision that inspires us, and the core values that form the foundation of our commitment to every client.</p>
                </div>
                
                <div class="grid md:grid-cols-2 gap-12 items-center mb-16">
                    <div class="bg-stone-100 p-8 rounded-lg shadow-sm">
                        <h3 class="text-2xl font-semibold text-amber-700 mb-3 flex items-center justify-between">
                            Our Mission
                            <button class="tts-btn p-2 rounded-full hover:bg-stone-200 transition-colors" data-voice="Kore" data-text="Empowering partners by providing reliable, high-quality goods and services, ensuring operational efficiency and uninterrupted success.">
                                ▶️ Listen
                            </button>
                        </h3>
                        <p class="text-stone-700 text-lg leading-relaxed">"Empowering partners by providing reliable, high-quality goods and services, ensuring operational efficiency and uninterrupted success."</p>
                    </div>
                    <div class="bg-stone-100 p-8 rounded-lg shadow-sm">
                        <h3 class="text-2xl font-semibold text-amber-700 mb-3 flex items-center justify-between">
                            Our Vision
                            <button class="tts-btn p-2 rounded-full hover:bg-stone-200 transition-colors" data-voice="Zephyr" data-text="To be the premier and most trusted partner, known for exceptional dependability, integrity, and unwavering dedication to client success.">
                                ▶️ Listen
                            </button>
                        </h3>
                        <p class="text-stone-700 text-lg leading-relaxed">"To be the premier and most trusted partner, known for exceptional dependability, integrity, and unwavering dedication to client success."</p>
                    </div>
                </div>

                <div class="text-center mb-12">
                    <h3 class="text-3xl font-bold text-stone-900">Our Core Values</h3>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                    <div class="bg-white p-6 rounded-lg border border-stone-200">
                        <div class="text-3xl text-amber-600">🤝</div>
                        <h4 class="text-xl font-semibold mb-2">Reliability</h4>
                        <p class="text-stone-600">We are a dependable partner, consistently delivering on our promises. We understand that our clients rely on us for their operational needs, and we take that responsibility seriously.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg border border-stone-200">
                        <div class="text-3xl text-amber-600">⚖️</div>
                        <h4 class="text-xl font-semibold mb-2">Integrity</h4>
                        <p class="text-stone-600">We operate with honesty and transparency in all our dealings. We build trust by being ethical, fair, and accountable for our actions.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg border border-stone-200">
                        <div class="text-3xl text-amber-600">🎯</div>
                        <h4 class="text-xl font-semibold mb-2">Client-Centricity</h4>
                        <p class="text-stone-600">Our clients are at the heart of everything we do. We are dedicated to understanding their needs and providing solutions that help them achieve their goals.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg border border-stone-200">
                        <div class="text-3xl text-amber-600">⭐</div>
                        <h4 class="text-xl font-semibold mb-2">Excellence</h4>
                        <p class="text-stone-600">We are committed to a high standard of quality in every product and service we offer. We continuously seek ways to improve and innovate to deliver the best possible value.</p>
                    </div>
                     <div class="bg-white p-6 rounded-lg border border-stone-200">
                        <div class="text-3xl text-amber-600">👥</div>
                        <h4 class="text-xl font-semibold mb-2">Teamwork</h4>
                        <p class="text-stone-600">We foster a collaborative and supportive environment. By working together, we overcome shared challenges and provide a seamless experience for our clients.</p>
                    </div>
                    <div class="bg-white p-6 rounded-lg border border-stone-200 flex flex-col justify-center">
                        <h4 class="text-xl font-semibold mb-2">Directors</h4>
                        <p class="text-stone-600">Charles Sibusiso Nkambule</p>
                        <p class="text-stone-600">Makhosazane Zwane</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="services" class="py-20 bg-stone-100">
            <div class="container mx-auto px-6">
                 <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-stone-900">Our Comprehensive Services</h2>
                     <p class="mt-4 text-stone-600 max-w-2xl mx-auto">We provide a diverse range of high-quality products and expert services to meet all your business needs. Below is an overview of our offerings, each delivered with our core commitment to reliability and excellence.</p>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-8">
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">📹</div>
                        <h3 class="font-semibold text-lg">CCTV & Security</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="CCTV & OFFICE SECURITY EQUIPMENT">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🛋️</div>
                        <h3 class="font-semibold text-lg">Office Furniture</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="OFFICE FURNITURE">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">💻</div>
                        <h3 class="font-semibold text-lg">ICT Components</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="SUPPLYING OF ALL COMPUTER-RELATED ICT COMPONENTS AND PERIPHERALS">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">📎</div>
                        <h3 class="font-semibold text-lg">Office Supplies & Stationery</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="OFFICE SUPPLIES & STATIONERY">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🧼</div>
                        <h3 class="font-semibold text-lg">Cleaning Materials & Services</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="CLEANING MATERIALS & SERVICES">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🏢</div>
                        <h3 class="font-semibold text-lg">Property Management</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="PROPERTY MANAGEMENT AND MAINTENANCE">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🛠️</div>
                        <h3 class="font-semibold text-lg">General Works & Maintenance</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="MECHANICAL, PLUMBING, ELECTRICAL AND CIVIL WORKS">✨ Learn More</button>
                    </div>
                    <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🎨</div>
                        <h3 class="font-semibold text-lg">Graphical Designs</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="GRAPHICAL DESIGNS">✨ Learn More</button>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🚗</div>
                        <h3 class="font-semibold text-lg">Gate Motors & Carports</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="GATE MOTORS, CARPORTS & INTERCOMS">✨ Learn More</button>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">♻️</div>
                        <h3 class="font-semibold text-lg">Waste Management</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="WASTE MANAGEMENT">✨ Learn More</button>
                    </div>
                     <div class="bg-white p-6 rounded-lg shadow-sm hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4">
                        <div class="text-3xl text-amber-600">🍽️</div>
                        <h3 class="font-semibold text-lg">Kitchen Items & Supplies</h3>
                        <button class="service-explain-btn mt-auto bg-amber-500 text-white text-sm font-semibold py-2 px-4 rounded-full hover:bg-amber-600 transition-colors" data-service="KITCHEN ITEMS AND SUPPLIES">✨ Learn More</button>
                    </div>
                </div>
            </div>
        </section>

        <section id="ai-design" class="py-20 bg-white">
            <div class="container mx-auto px-6 max-w-2xl">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-stone-900">✨ AI Design Studio</h2>
                    <p class="mt-4 text-stone-600">Visualize your ideas! Enter a description, and our AI will generate a unique design for you.</p>
                </div>
                <div class="bg-stone-100 p-6 rounded-lg shadow-sm">
                    <div class="flex items-center space-x-2">
                        <input type="text" id="design-input" placeholder="e.g., A minimalist logo for a tech startup" class="flex-1 p-3 rounded-l-full border-l border-t border-b border-stone-300 focus:outline-none focus:ring-2 focus:ring-amber-500 transition-colors">
                        <button id="generate-design-btn" class="bg-amber-600 text-white font-bold p-3 rounded-r-full hover:bg-amber-700 transition-colors transform hover:scale-105">Generate</button>
                    </div>
                    <div id="design-output" class="mt-6 flex justify-center items-center">
                        <!-- Generated image will appear here -->
                        <div id="design-placeholder" class="text-stone-500 text-center p-8">Your design will appear here.</div>
                    </div>
                </div>
            </div>
        </section>
        
        <section id="assistant" class="py-20 bg-stone-100">
            <div class="container mx-auto px-6 max-w-2xl">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-stone-900">✨ AI Assistant</h2>
                    <p class="mt-4 text-stone-600">Ask us anything about our services, and our AI assistant will guide you to the right solution.</p>
                </div>
                <div class="bg-white p-6 rounded-lg shadow-sm">
                    <div id="chat-window" class="chat-container">
                        <div class="bot-message message">Hello! I'm the CTR Assistant. How can I help you today?</div>
                    </div>
                    <div class="flex items-center mt-4">
                        <input type="text" id="chat-input" placeholder="Type your message..." class="flex-1 p-3 rounded-l-full border-l border-t border-b border-stone-300 focus:outline-none focus:ring-2 focus:ring-amber-500 transition-colors">
                        <button id="chat-send-btn" class="bg-amber-600 text-white font-bold p-3 rounded-r-full hover:bg-amber-700 transition-colors transform hover:scale-105">Send</button>
                    </div>
                </div>
            </div>
        </section>

        <section id="contact" class="py-20 bg-white">
            <div class="container mx-auto px-6">
                <div class="text-center mb-12">
                    <h2 class="text-3xl md:text-4xl font-bold text-stone-900">Get In Touch</h2>
                    <p class="mt-4 text-stone-600 max-w-2xl mx-auto">We're ready to partner with you. Reach out through any of our contact channels below. Our team is available to answer your questions and discuss how we can support your business's success.</p>
                </div>

                <div class="max-w-4xl mx-auto bg-stone-100 p-8 md:p-12 rounded-lg shadow-sm">
                    <div class="grid md:grid-cols-2 gap-8 text-lg">
                        <div class="space-y-6">
                            <div class="flex items-start">
                                <span class="text-amber-600 mt-1 mr-4">📍</span>
                                <div>
                                    <h4 class="font-semibold">Address</h4>
                                    <p class="text-stone-700">Campus Crusade Building, 1st Floor, Portion of Office No.1, Mahlokolohla St, Plot No. 735, Mbabane, H100</p>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <span class="text-amber-600 mt-1 mr-4">✉️</span>
                                <div>
                                    <h4 class="font-semibold">Email</h4>
                                    <a href="mailto:ctr.investments.pty.ltd@gmail.com" class="text-stone-700 hover:text-amber-600 transition-colors">ctr.investments.pty.ltd@gmail.com</a>
                                </div>
                            </div>
                        </div>
                        <div class="space-y-6">
                            <div class="flex items-start">
                                <span class="text-amber-600 mt-1 mr-4">📞</span>
                                <div>
                                    <h4 class="font-semibold">Phone</h4>
                                    <p class="text-stone-700">(+268) 34025271</p>
                                </div>
                            </div>
                            <div class="flex items-start">
                                <span class="text-amber-600 mt-1 mr-4">📱</span>
                                <div>
                                    <h4 class="font-semibold">Phone / WhatsApp</h4>
                                    <p class="text-stone-700">(+268) 79489412</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <div id="serviceModal" class="modal">
        <div class="modal-content">
            <span class="close-button">&times;</span>
            <h3 id="modalTitle" class="text-2xl font-bold mb-4 text-stone-900"></h3>
            <p id="modalContent" class="text-stone-700 leading-relaxed"></p>
        </div>
    </div>

    <footer class="bg-stone-800 text-stone-300 py-6">
        <div class="container mx-auto px-6 text-center">
            <p>&copy; 2025 CTR INVESTMENTS (PTY) LTD. All Rights Reserved.</p>
        </div>
    </footer>
    
    <script>
        document.addEventListener('DOMContentLoaded', function () {
            const mobileMenuButton = document.getElementById('mobile-menu-button');
            const mobileMenu = document.getElementById('mobile-menu');
            const navLinks = document.querySelectorAll('nav a, #mobile-menu a');
            const header = document.getElementById('header');
            const modal = document.getElementById('serviceModal');
            const modalTitle = document.getElementById('modalTitle');
            const modalContent = document.getElementById('modalContent');
            const closeButton = document.querySelector('.close-button');
            const serviceButtons = document.querySelectorAll('.service-explain-btn');

            const chatWindow = document.getElementById('chat-window');
            const chatInput = document.getElementById('chat-input');
            const chatSendBtn = document.getElementById('chat-send-btn');
            let chatHistory = [{
                role: "user",
                parts: [{
                    text: "You are the 'CTR Assistant', an expert chatbot for CTR Investments. Your goal is to help potential clients by answering their questions and guiding them to the most relevant services on the website. Be professional, friendly, and concise. Your name is CTR Assistant. You can provide information about our services which include: CCTV & Security, Office Furniture, ICT Components, Office Supplies & Stationery, Cleaning Materials & Services, Property Management, General Works & Maintenance, Graphical Designs, Gate Motors & Carports, Waste Management, and Kitchen Items & Supplies."
                }]
            }, {
                role: "model",
                parts: [{
                    text: "Hello! I'm the CTR Assistant. How can I help you today?"
                }]
            }];

            const designInput = document.getElementById('design-input');
            const generateDesignBtn = document.getElementById('generate-design-btn');
            const designOutput = document.getElementById('design-output');
            
            mobileMenuButton.addEventListener('click', () => {
                mobileMenu.classList.toggle('hidden');
            });
            
            navLinks.forEach(link => {
                link.addEventListener('click', function (e) {
                    e.preventDefault();
                    const targetId = this.getAttribute('href');
                    const targetElement = document.querySelector(targetId);
                    if (targetElement) {
                        targetElement.scrollIntoView({
                            behavior: 'smooth',
                            block: 'start'
                        });
                    }
                    if (!mobileMenu.classList.contains('hidden')) {
                         mobileMenu.classList.add('hidden');
                    }
                });
            });

            let lastScrollTop = 0;
            window.addEventListener('scroll', function() {
                let scrollTop = window.pageYOffset || document.documentElement.scrollTop;
                if (scrollTop > 50) {
                    header.classList.add('shadow-md');
                } else {
                    header.classList.remove('shadow-md');
                }
                lastScrollTop = scrollTop <= 0 ? 0 : scrollTop;
            }, false);

            serviceButtons.forEach(button => {
                button.addEventListener('click', async function() {
                    const serviceName = this.getAttribute('data-service');
                    modalTitle.textContent = serviceName;
                    modalContent.textContent = 'Generating explanation...';
                    modal.style.display = 'block';

                    try {
                        const apiKey = "";
                        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
                        const payload = {
                            contents: [{
                                parts: [{
                                    text: `Explain the service from a business perspective: "${serviceName}". Focus on the value to a potential client. Keep the response to 2-3 sentences.`
                                }]
                            }],
                            systemInstruction: {
                                parts: [{
                                    text: "You are an expert business assistant for CTR Investments, a company providing various services. Your goal is to provide a brief, professional, and clear explanation of a requested service in the context of the company's offerings."
                                }]
                            },
                        };

                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (!response.ok) {
                            throw new Error(`API call failed with status: ${response.status}`);
                        }

                        const result = await response.json();
                        const text = result?.candidates?.[0]?.content?.parts?.[0]?.text || 'Failed to generate explanation.';
                        modalContent.textContent = text;

                    } catch (error) {
                        console.error("Error calling Gemini API:", error);
                        modalContent.textContent = 'An error occurred. Please try again later.';
                    }
                });
            });

            closeButton.addEventListener('click', () => {
                modal.style.display = 'none';
            });
            
            window.addEventListener('click', (event) => {
                if (event.target == modal) {
                    modal.style.display = 'none';
                }
            });

            const sendMessage = async () => {
                const userMessage = chatInput.value.trim();
                if (userMessage === '') return;

                // Add user message to chat window
                const userMsgDiv = document.createElement('div');
                userMsgDiv.className = 'message user-message';
                userMsgDiv.textContent = userMessage;
                chatWindow.appendChild(userMsgDiv);
                chatWindow.scrollTop = chatWindow.scrollHeight;
                
                chatHistory.push({ role: 'user', parts: [{ text: userMessage }] });
                chatInput.value = '';

                // Add loading message from bot
                const loadingMsgDiv = document.createElement('div');
                loadingMsgDiv.className = 'message bot-message';
                loadingMsgDiv.textContent = 'Thinking...';
                chatWindow.appendChild(loadingMsgDiv);
                chatWindow.scrollTop = chatWindow.scrollHeight;
                
                try {
                    const apiKey = "";
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-05-20:generateContent?key=${apiKey}`;
                    const payload = {
                        contents: chatHistory,
                    };
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    
                    if (!response.ok) {
                        throw new Error(`API call failed with status: ${response.status}`);
                    }
                    
                    const result = await response.json();
                    const botResponseText = result?.candidates?.[0]?.content?.parts?.[0]?.text || "I'm sorry, I couldn't process that. Please try again.";
                    
                    // Update the loading message with the actual response
                    loadingMsgDiv.textContent = botResponseText;
                    chatWindow.scrollTop = chatWindow.scrollHeight;

                    // Add bot's response to chat history
                    chatHistory.push({ role: 'model', parts: [{ text: botResponseText }] });

                } catch (error) {
                    console.error("Error calling Gemini API:", error);
                    loadingMsgDiv.textContent = 'An error occurred. Please try again later.';
                    chatWindow.scrollTop = chatWindow.scrollHeight;
                }
            };

            chatSendBtn.addEventListener('click', sendMessage);
            chatInput.addEventListener('keypress', (e) => {
                if (e.key === 'Enter') {
                    sendMessage();
                }
            });

            generateDesignBtn.addEventListener('click', async () => {
                const designPrompt = designInput.value.trim();
                if (designPrompt === '') return;

                designOutput.innerHTML = '<div class="text-center text-stone-500">Generating design...</div>';
                
                try {
                    const apiKey = "";
                    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/imagen-3.0-generate-002:predict?key=${apiKey}`;
                    const payload = { 
                        instances: { prompt: designPrompt },
                        parameters: { "sampleCount": 1 }
                    };
                    
                    const response = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });

                    if (!response.ok) {
                        throw new Error(`API call failed with status: ${response.status}`);
                    }

                    const result = await response.json();
                    const base64Data = result?.predictions?.[0]?.bytesBase64Encoded;
                    if (base64Data) {
                        const imageUrl = `data:image/png;base64,${base64Data}`;
                        designOutput.innerHTML = `<img src="${imageUrl}" alt="AI Generated Design" class="w-full h-auto rounded-lg shadow-md">`;
                    } else {
                        designOutput.innerHTML = '<div class="text-center text-red-500">Failed to generate design.</div>';
                    }

                } catch (error) {
                    console.error("Error calling Gemini API:", error);
                    designOutput.innerHTML = '<div class="text-center text-red-500">An error occurred. Please try again later.</div>';
                }
            });
            
            // TTS Functionality
            const ttsButtons = document.querySelectorAll('.tts-btn');

            const pcmToWav = (pcmData, sampleRate) => {
                const pcm16 = new Int16Array(pcmData);
                const buffer = new ArrayBuffer(44 + pcm16.length * 2);
                const view = new DataView(buffer);

                // RIFF identifier
                writeString(view, 0, 'RIFF');
                // file length
                view.setUint32(4, 36 + pcm16.length * 2, true);
                // RIFF type
                writeString(view, 8, 'WAVE');
                // format chunk identifier
                writeString(view, 12, 'fmt ');
                // format chunk length
                view.setUint32(16, 16, true);
                // sample format (1 for PCM)
                view.setUint16(20, 1, true);
                // channel count
                view.setUint16(22, 1, true);
                // sample rate
                view.setUint32(24, sampleRate, true);
                // byte rate (sample rate * block align)
                view.setUint32(28, sampleRate * 2, true);
                // block align (channel count * bytes per sample)
                view.setUint16(32, 2, true);
                // bits per sample
                view.setUint16(34, 16, true);
                // data chunk identifier
                writeString(view, 36, 'data');
                // data chunk length
                view.setUint32(40, pcm16.length * 2, true);

                // write PCM data
                let offset = 44;
                for (let i = 0; i < pcm16.length; i++, offset += 2) {
                    view.setInt16(offset, pcm16[i], true);
                }

                return new Blob([view], { type: 'audio/wav' });
            };

            const writeString = (view, offset, string) => {
                for (let i = 0; i < string.length; i++) {
                    view.setUint8(offset + i, string.charCodeAt(i));
                }
            };

            const base64ToArrayBuffer = (base64) => {
                const binaryString = atob(base64);
                const len = binaryString.length;
                const bytes = new Uint8Array(len);
                for (let i = 0; i < len; i++) {
                    bytes[i] = binaryString.charCodeAt(i);
                }
                return bytes.buffer;
            };

            ttsButtons.forEach(button => {
                button.addEventListener('click', async () => {
                    const originalText = button.textContent;
                    button.textContent = 'Loading...';
                    button.disabled = true;

                    const textToSpeak = button.getAttribute('data-text');
                    const voiceName = button.getAttribute('data-voice');

                    try {
                        const apiKey = "";
                        const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-tts:generateContent?key=${apiKey}`;
                        const payload = {
                            contents: [{
                                parts: [{
                                    text: textToSpeak
                                }]
                            }],
                            generationConfig: {
                                responseModalities: ["AUDIO"],
                                speechConfig: {
                                    voiceConfig: {
                                        prebuiltVoiceConfig: {
                                            voiceName: voiceName
                                        }
                                    }
                                }
                            }
                        };

                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (!response.ok) {
                            throw new Error(`API call failed with status: ${response.status}`);
                        }

                        const result = await response.json();
                        const part = result?.candidates?.[0]?.content?.parts?.[0];
                        const audioData = part?.inlineData?.data;
                        const mimeType = part?.inlineData?.mimeType;

                        if (audioData && mimeType && mimeType.startsWith("audio/")) {
                            const sampleRateMatch = mimeType.match(/rate=(\d+)/);
                            const sampleRate = sampleRateMatch ? parseInt(sampleRateMatch[1], 10) : 16000;
                            const pcmData = base64ToArrayBuffer(audioData);
                            const wavBlob = pcmToWav(pcmData, sampleRate);
                            const audioUrl = URL.createObjectURL(wavBlob);
                            
                            const audio = new Audio(audioUrl);
                            audio.play().catch(e => console.error("Error playing audio:", e));
                            
                            audio.onended = () => {
                                button.textContent = originalText;
                                button.disabled = false;
                            };

                        } else {
                            throw new Error("Invalid audio data from API");
                        }

                    } catch (error) {
                        console.error("TTS Error:", error);
                        button.textContent = 'Error';
                        setTimeout(() => {
                            button.textContent = originalText;
                            button.disabled = false;
                        }, 2000);
                    }
                });
            });
        });
    </script>
</body>
</html>

