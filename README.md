# Vijler-Treats
Vijler Treats
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vijler Treats - School Snack Delivery</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap');
        
        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f8fafc;
        }
        
        .snack-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
        }
        
        .gradient-bg {
            background: linear-gradient(135deg, #f9fafb 0%, #e5e7eb 100%);
        }
    </style>
</head>
<body class="gradient-bg">
    <!-- Navigation -->
    <nav class="bg-white shadow-sm sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16">
                <div class="flex items-center">
                    <div class="flex-shrink-0 flex items-center">
                        <i data-feather="shopping-bag" class="h-8 w-8 text-purple-600"></i>
                        <span class="ml-2 text-xl font-bold text-gray-900">Vijler Treats</span>
                    </div>
                </div>
                <div class="hidden md:ml-6 md:flex md:items-center md:space-x-8">
                    <a href="#products" class="text-gray-900 hover:text-purple-600 px-3 py-2 text-sm font-medium">Products</a>
                    <a href="#about" class="text-gray-900 hover:text-purple-600 px-3 py-2 text-sm font-medium">About</a>
                    <a href="#order" class="text-gray-900 hover:text-purple-600 px-3 py-2 text-sm font-medium">How to Order</a>
                </div>
                <div class="flex items-center">
                    <a href="https://instagram.com/YOUR_INSTAGRAM_HERE" target="_blank" class="inline-flex items-center px-4 py-2 border border-transparent text-sm font-medium rounded-md shadow-sm text-white bg-purple-600 hover:bg-purple-700">
                        <i data-feather="instagram" class="mr-2"></i> Order Now
                    </a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <div class="relative overflow-hidden">
        <div class="max-w-7xl mx-auto">
            <div class="relative z-10 pb-8 sm:pb-16 md:pb-20 lg:max-w-2xl lg:w-full lg:pb-28 xl:pb-32">
                <main class="mt-10 mx-auto max-w-7xl px-4 sm:mt-12 sm:px-6 md:mt-16 lg:mt-20 lg:px-8 xl:mt-28">
                    <div class="sm:text-center lg:text-left">
                        <h1 class="text-4xl tracking-tight font-extrabold text-gray-900 sm:text-5xl md:text-6xl">
                            <span class="block">Fuel Your School Day</span>
                            <span class="block text-purple-600">With Vijler Sweets</span>
                        </h1>
                        <p class="mt-3 text-base text-gray-500 sm:mt-5 sm:text-lg sm:max-w-xl sm:mx-auto md:mt-5 md:text-xl lg:mx-0">
                            The best snack selection delivered straight to your classroom. Mini drinks, energy boosts, and tasty treats to power through your day.
                        </p>
                        <div class="mt-5 sm:mt-8 sm:flex sm:justify-center lg:justify-start">
                            <div class="rounded-md shadow">
                                <a href="#products" class="w-full flex items-center justify-center px-8 py-3 border border-transparent text-base font-medium rounded-md text-white bg-purple-600 hover:bg-purple-700 md:py-4 md:text-lg md:px-10">
                                    See Our Snacks
                                </a>
                            </div>
                            <div class="mt-3 sm:mt-0 sm:ml-3">
                                <a href="https://instagram.com/YOUR_INSTAGRAM_HERE" target="_blank" class="w-full flex items-center justify-center px-8 py-3 border border-transparent text-base font-medium rounded-md text-purple-700 bg-purple-100 hover:bg-purple-200 md:py-4 md:text-lg md:px-10">
                                    <i data-feather="instagram" class="mr-2"></i> DM to Order
                                </a>
                            </div>
                        </div>
                    </div>
                </main>
            </div>
        </div>
        <div class="lg:absolute lg:inset-y-0 lg:right-0 lg:w-1/2 flex items-center justify-center bg-purple-100">
            <i data-feather="shopping-bag" class="h-32 w-32 text-purple-600"></i>
        </div>
</div>

    <!-- Products Section -->
    <section id="products" class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center">
                <h2 class="text-3xl font-extrabold text-gray-900 sm:text-4xl">
                    Our Snack Selection
                </h2>
                <p class="mt-3 max-w-2xl mx-auto text-xl text-gray-500 sm:mt-4">
                    All your favorite treats, delivered to your classroom
                </p>
            </div>

            <div class="mt-12 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
                <!-- Drink 1 -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="coffee" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Mini Diet Pepsi</h3>
                        <p class="mt-2 text-gray-600">Perfectly portioned 7.5oz cans</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$1.00</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Drink 2 -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="droplet" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Regular Coke</h3>
                        <p class="mt-2 text-gray-600">Classic 12oz cans</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$1.50</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Candy -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="heart" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Sour Patch Kids (315 g)</h3>
                        <p class="mt-2 text-gray-600">Sweet yummy candy</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$5.50</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Energy Drink 1 -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="zap" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Monster White</h3>
                        <p class="mt-2 text-gray-600">16oz energy boost</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$2.75</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Energy Drink 2 -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="battery-charging" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Monster Original</h3>
                        <p class="mt-2 text-gray-600">Classic 16oz energy</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$2.75</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>
                <!-- Chips -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="fire" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Flaming Hot Cheetos</h3>
                        <p class="mt-2 text-gray-600">Spicy crunchy goodness</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$5.00</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>
                <!-- Gatorade -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="droplet" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">Gatorade</h3>
                        <p class="mt-2 text-gray-600">DM for available flavors</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">$2.50</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Order Now
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Coming Soon -->
                <div class="snack-card bg-white rounded-lg overflow-hidden shadow-md transition-all duration-300">
                    <div class="h-48 bg-gray-100 flex items-center justify-center">
                        <i data-feather="clock" class="h-16 w-16 text-gray-400"></i>
                    </div>
<div class="p-6">
                        <h3 class="text-xl font-bold text-gray-900">More Snacks Coming Soon!</h3>
                        <p class="mt-2 text-gray-600">New products being added regularly</p>
                        <div class="mt-4 flex items-center justify-between">
                            <span class="text-lg font-bold text-purple-600">Stay Tuned</span>
                            <button class="px-4 py-2 bg-purple-100 text-purple-700 rounded-md hover:bg-purple-200 transition-colors">
                                Follow Us
                            </button>
                        </div>
                    </div>
                </div>
</div>
        </div>
    </section>

    

    <!-- How to Order Section -->
    <section id="order" class="py-12 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="lg:text-center">
                <h2 class="text-3xl font-extrabold text-gray-900 sm:text-4xl">
                    How to Order
                </h2>
                <p class="mt-4 max-w-2xl text-xl text-gray-500 lg:mx-auto">
                    Getting your snacks is quick and easy
                </p>
            </div>

            <div class="mt-10">
                <div class="space-y-10 md:space-y-0 md:grid md:grid-cols-3 md:gap-x-8 md:gap-y-10">
                    <div class="relative">
                        <div class="absolute flex items-center justify-center h-12 w-12 rounded-md bg-purple-500 text-white">
                            <i data-feather="message-square"></i>
                        </div>
                        <p class="ml-16 text-lg leading-6 font-medium text-gray-900">1. DM us on Instagram</p>
                        <p class="mt-2 ml-16 text-base text-gray-500">
                            Send us a direct message with what you want to order
                        </p>
                    </div>

                    <div class="relative">
                        <div class="absolute flex items-center justify-center h-12 w-12 rounded-md bg-purple-500 text-white">
                            <i data-feather="dollar-sign"></i>
                        </div>
                        <p class="ml-16 text-lg leading-6 font-medium text-gray-900">2. Confirm your order</p>
                        <p class="mt-2 ml-16 text-base text-gray-500">
                            We'll confirm availability and total price
                        </p>
                    </div>

                    <div class="relative">
                        <div class="absolute flex items-center justify-center h-12 w-12 rounded-md bg-purple-500 text-white">
                            <i data-feather="truck"></i>
                        </div>
                        <p class="ml-16 text-lg leading-6 font-medium text-gray-900">3. Get your snacks</p>
                        <p class="mt-2 ml-16 text-base text-gray-500">
                            We'll deliver to your classroom the next day
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-12 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="lg:text-center">
                <h2 class="text-3xl font-extrabold text-gray-900 sm:text-4xl">
                    About Vijler Treats
                </h2>
                <p class="mt-4 max-w-2xl text-xl text-gray-500 lg:mx-auto">
                    Fueling students one snack at a time
                </p>
            </div>

            <div class="mt-10 flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0 md:pr-8">
                    <p class="text-lg text-gray-500 mb-4">
                        Started by students, for students, Snack Vijler Treats brings your favorite snacks right to your classroom. No more vending machine runs or waiting until lunch!
                    </p>
                    <p class="text-lg text-gray-500 mb-4">
                        We carefully select our products to offer the best quality at affordable prices. Perfect for when you need a quick energy boost between classes.
                    </p>
                    <p class="text-lg text-gray-500">
                        Follow us on Instagram for daily specials and new product announcements!
                    </p>
                </div>
                <div class="md:w-1/2">
                    
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-800">
        <div class="max-w-7xl mx-auto py-12 px-4 sm:px-6 lg:px-8">
            <div class="xl:grid xl:grid-cols-3 xl:gap-8">
                <div class="space-y-8 xl:col-span-1">
                    <div class="flex items-center">
                        <i data-feather="shopping-bag" class="h-8 w-8 text-purple-400"></i>
                        <span class="ml-2 text-xl font-bold text-white">Vijler Treats</span>
                    </div>
                    <p class="text-gray-300 text-base">
                        The best school snack delivery service
                    </p>
                    <div class="flex space-x-6">
                        <a href="https://instagram.com/YOUR_INSTAGRAM_HERE" target="_blank" class="text-gray-400 hover:text-white">
                            <i data-feather="instagram"></i>
                        </a>
                    </div>
                </div>
                <div class="mt-12 grid grid-cols-2 gap-8 xl:mt-0 xl:col-span-2">
                    <div class="md:grid md:grid-cols-2 md:gap-8">
                        <div>
                            <h3 class="text-sm font-semibold text-gray-300 tracking-wider uppercase">
                                Quick Links
                            </h3>
                            <ul class="mt-4 space-y-4">
                                <li>
                                    <a href="#products" class="text-base text-gray-400 hover:text-white">
                                        Products
                                    </a>
                                </li>
                                <li>
                                    <a href="#order" class="text-base text-gray-400 hover:text-white">
                                        How to Order
                                    </a>
                                </li>
                                <li>
                                    <a href="#about" class="text-base text-gray-400 hover:text-white">
                                        About Us
                                    </a>
                                </li>
                            </ul>
                        </div>
                        <div class="mt-12 md:mt-0">
                            <h3 class="text-sm font-semibold text-gray-300 tracking-wider uppercase">
                                Contact
                            </h3>
                            <ul class="mt-4 space-y-4">
                                <li>
                                    <a href="https://instagram.com/YOUR_INSTAGRAM_HERE" target="_blank" class="text-base text-gray-400 hover:text-white">
                                        Instagram DM
                                    </a>
                                </li>
                                <li>
                                    <span class="text-base text-gray-400">
                                        St Augustine
                                    </span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
            <div class="mt-12 border-t border-gray-700 pt-8">
                <p class="text-base text-gray-400 text-center">
                    &copy; 2025 Snack Attack Express. All rights reserved.
                </p>
            </div>
        </div>
    </footer>

    <script>
        feather.replace();
        
        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
