# Peanech Real Estate Platform

[![Symfony](https://img.shields.io/badge/Symfony-7.0-black.svg)](https://symfony.com/)
[![PHP](https://img.shields.io/badge/PHP-8.4-blue.svg)](https://php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-orange.svg)](https://mysql.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-38B2AC.svg)](https://tailwindcss.com/)

A modern, full-stack real estate platform built with Symfony, PDO MySQL, and Tailwind CSS v4. Peanech provides a comprehensive solution for property browsing, listing management, agent workflows, and administrative oversight in Cambodia's real estate market.

![Peanech Home Page](templates/images/HomePage.png)

## 🌟 Features

### 🏠 Frontend Website
- **Property Listings**: Advanced search and filtering capabilities
- **Property Details**: Image galleries, virtual tours, and agent contact forms
- **User Dashboard**: Favorites management and profile settings
- **Responsive Design**: Mobile-first approach with Tailwind CSS v4
- **Real Estate Content**: News, guides, and market insights
- **Partner Network**: Agency logos and partnerships display

### 👨‍💼 Admin Panel
- **Analytics Dashboard**: Comprehensive metrics and KPIs
- **User Management**: CRUD operations with role-based access
- **Property Management**: Listing approval and moderation
- **Agent Management**: Agency profiles and performance tracking
- **Content Management**: CMS for news and guides
- **Communication Tools**: Message handling and inquiry management
- **Financial Management**: Billing, payments, and transaction tracking
- **Reporting System**: Advanced analytics and export capabilities
- **Media Library**: Centralized image and document management

### 🔌 Optional Integrations
- **ABA PayWay**: Secure payment processing (Card, Cash, QR)
- **REST API**: JWT-authenticated endpoints for mobile apps
- **Third-party Services**: Email notifications, SMS, and CRM integrations

## 🛠️ Technology Stack

| Component | Technology | Version |
|-----------|------------|---------|
| **Framework** | Symfony | 7.0+ |
| **Database** | MySQL | 8.0+ |
| **Frontend** | HTML5, JavaScript (ES6+) | - |
| **Styling** | Tailwind CSS | v4 |
| **Authentication** | Symfony Security | - |
| **ORM** | Doctrine | - |
| **API** | REST with JWT | Optional |
| **Payments** | ABA PayWay | Optional |

## 📁 Project Structure

```
symfony-peanech.com/
├── config/                 # Symfony configuration files
├── src/                    # Application source code
│   ├── Controller/         # MVC controllers (Frontend, Admin, API)
│   ├── Entity/             # Doctrine entities (Users, Properties, Agents)
│   ├── Repository/         # Data access layer with PDO
│   ├── Service/            # Business logic services
│   ├── Security/           # Authentication & authorization
│   └── Form/               # Symfony forms
├── templates/              # Twig templates
│   ├── home/               # Frontend pages
│   ├── admin/              # Admin panel templates
│   └── base.html.twig      # Layout templates
├── public/                 # Web root directory
│   ├── assets/             # Static assets (CSS, JS, images)
│   └── index.php           # Application entry point
├── migrations/             # Database migrations
├── seeds/                  # Database seed data
├── vendor/                 # Composer dependencies
├── package.json            # Node.js dependencies
├── tailwind.config.js      # Tailwind CSS configuration
└── README.md              # This file
```

## 🗄️ Database Schema

### Core Tables
- **`users`**: User accounts with role-based access
- **`properties`**: Property listings with detailed information
- **`agents`**: Real estate agents and agencies
- **`images`**: Media library for property photos
- **`favorites`**: User property bookmarks
- **`messages`**: Communication system
- **`payments`**: Transaction records (optional)

### Relationships
- Users → Properties (One-to-Many)
- Properties → Images (One-to-Many)
- Users → Favorites (One-to-Many)
- Users → Messages (Many-to-Many)

## 🚀 Installation & Setup

### Prerequisites
- **PHP**: 8.2 or higher
- **MySQL**: 8.0 or higher
- **Composer**: PHP dependency manager
- **Node.js**: For Tailwind CSS compilation
- **Git**: Version control

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/sisovin/symfony-peanech.com.git
   cd symfony-peanech.com
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment configuration**
   ```bash
   cp .env.example .env
   # Edit .env with your database credentials
   ```

5. **Database setup**
   ```bash
   php bin/console doctrine:database:create
   php bin/console doctrine:migrations:migrate
   php bin/console doctrine:fixtures:load
   ```

6. **Build assets**
   ```bash
   npm run build
   # or for development
   npm run dev
   ```

7. **Start the development server**
   ```bash
   php bin/console cache:clear
   php -S localhost:8000 -t public
   ```

8. **Access the application**
   - Frontend: http://localhost:8000
   - Admin Panel: http://localhost:8000/admin

## 🎨 UI/UX Design

### Color Palette
- **Primary**: `#2563eb` (Blue)
- **Primary Dark**: `#1d4ed8`
- **Secondary**: `#059669` (Green)
- **Light**: `#f8fafc`
- **Dark**: `#1e293b`
- **Gray**: `#64748b`
- **Border**: `#e2e8f0`

### Key Pages
- **Home Page**: Hero search, featured properties, market insights
- **Property Details**: Gallery, specifications, agent contact
- **User Dashboard**: Personalized property recommendations
- **Admin Dashboard**: Analytics widgets and management tools
- **Search Results**: Advanced filtering and sorting

## 🔐 Security Features

- **Authentication**: Symfony Security with bcrypt password hashing
- **Authorization**: Role-based access control (User, Agent, Admin)
- **Input Validation**: Comprehensive form validation
- **CSRF Protection**: Built-in Symfony security measures
- **SQL Injection Prevention**: PDO prepared statements
- **XSS Protection**: Twig template escaping

## 📱 API Endpoints (Optional)

When enabled, the REST API provides:

```
GET    /api/properties          # List properties
GET    /api/properties/{id}     # Property details
POST   /api/auth/login          # User authentication
GET    /api/user/favorites      # User favorites
POST   /api/properties/{id}/favorite  # Add to favorites
```

## 🧪 Testing

```bash
# Run PHP tests
php bin/phpunit

# Run frontend tests (if configured)
npm test
```

## 🚀 Deployment

### Production Setup
1. Configure web server (Apache/Nginx) to point to `public/` directory
2. Set up environment variables for production
3. Configure database connection
4. Set up SSL certificates
5. Enable caching and optimization

### Docker Deployment (Optional)
```bash
docker-compose up -d
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow PSR-12 coding standards
- Write comprehensive tests
- Maintain responsive design principles
- Optimize images and assets
- Use meaningful commit messages

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Symfony Framework**: For the robust PHP framework
- **Tailwind CSS**: For the utility-first CSS framework
- **FontAwesome**: For the comprehensive icon library
- **Cambodian Real Estate Community**: For inspiration and requirements

## 📞 Support

For support, email info@peanech.com or create an issue in this repository.

---

**Built with ❤️ for Cambodia's Real Estate Market**