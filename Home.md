📖 LivewireEventManager Wiki
Welcome to the LivewireEventManager wiki! This documentation will guide you through setting up, using, and contributing to this project.

📌 Table of Contents
[Introduction](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#introduction)
[Features](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#features)
[Installation Guide](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#installation-guide)
[Configuration](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#configuration)
[Bkash Payment Integration](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#bkash-payment-integration)
[SPA with Livewire](https://github.com/Jhimel101/LivewireEventManager/wiki/_new#spa-with-livewire)

🎯 Introduction
LivewireEventManager is a Laravel-based event management system built using Livewire SPA for smooth page transitions. It supports Bkash payment integration for event ticket purchases and includes a CI/CD pipeline for automated deployment.

🚀 Features
✔ Single Page Application (SPA) with Livewire
✔ Event Creation, Management, and Tracking
✔ User Authentication (Admin & Participants)
✔ Bkash Payment Gateway Integration
✔ Role-based Access Control
✔ Email Notifications for Event Updates
✔ Admin Dashboard 

🛠 Installation Guide
Follow these steps to set up the project locally:

1️⃣ Clone the Repository
bash
Copy
Edit
git clone git@github.com:Jhimel101/LivewireEventManager.git
cd LivewireEventManager
2️⃣ Install Dependencies
bash
Copy
Edit
composer install
npm install && npm run build
3️⃣ Configure Environment
bash
Copy
Edit
cp .env.example .env
php artisan key:generate
Update .env with your database details.

4️⃣ Run Migrations & Seeders
bash
Copy
Edit
php artisan migrate --seed
5️⃣ Start the Application
bash
Copy
Edit
php artisan serve
Now, visit http://127.0.0.1:8000 in your browser.

⚙️ Configuration
Database Configuration (.env)
makefile
Copy
Edit
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=livewire_event_manager
DB_USERNAME=root
DB_PASSWORD=
Bkash API Configuration (.env)
ini
Copy
Edit
BKASH_APP_KEY=your_bkash_app_key
BKASH_APP_SECRET=your_bkash_app_secret
BKASH_MERCHANT_NUMBER=your_bkash_merchant_number
💳 Bkash Payment Integration
Setup Process
Register for a Bkash Merchant Account.
Get API credentials from Bkash Developer Portal.
Add credentials to .env.
Bkash Payment Flow
Users select an event and make a payment via Bkash.
The system integrates with Bkash API to handle transactions securely.
Users receive a confirmation after successful payment.
⚡ SPA with Livewire
This project uses Livewire SPA for a seamless user experience.

Fast Page Transitions without full page reloads
Dynamic Components powered by Livewire
AJAX-based Rendering for improved performance