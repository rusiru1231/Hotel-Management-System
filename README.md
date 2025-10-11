# 🏨 SUNRISE Hotel Management System

A comprehensive web-based hotel management system built with PHP and MySQL, featuring both customer-facing website and administrative dashboard for managing hotel operations.

## 📋 Table of Contents
- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Installation](#installation)
- [Database Setup](#database-setup)
- [Usage](#usage)
- [Admin Panel Features](#admin-panel-features)
- [Room Types & Pricing](#room-types--pricing)
- [File Structure](#file-structure)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

### Customer Features
- 🏠 **Modern Homepage** with hotel information and gallery
- 📅 **Room Reservation System** with date selection
- 🏨 **Room Types Display** with pricing and ratings
- 📧 **Newsletter Subscription** for updates and offers
- 📱 **Responsive Design** for mobile and desktop
- ⭐ **Customer Reviews** and testimonials section
- 📞 **Contact Information** and social media integration

### Administrative Features
- 🔐 **Secure Admin Login** with session management
- 📊 **Dashboard** with booking statistics and overview
- 🏨 **Room Management** (Add, Edit, Delete rooms)
- 📋 **Booking Management** with confirmation system
- 💰 **Payment Processing** and invoice generation
- 📈 **Profit Analysis** and financial reporting
- 📧 **Newsletter Management** for customer communications
- 👥 **User Management** and settings
- 🖨️ **Invoice Printing** functionality

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap
- **Backend**: PHP
- **Database**: MySQL
- **Server**: Apache (XAMPP)
- **Additional Libraries**:
  - jQuery
  - Font Awesome
  - Morris.js (for charts)
  - DataTables
  - Flexslider
  - Swipebox (gallery)

## 💻 System Requirements

- **Web Server**: Apache 2.4+
- **PHP**: 7.0+
- **MySQL**: 5.6+
- **Browser**: Modern browsers (Chrome, Firefox, Safari, Edge)
- **XAMPP**: Recommended for local development

## 🚀 Installation

1. **Download and Install XAMPP**
   ```bash
   # Download XAMPP from https://www.apachefriends.org/
   # Install and start Apache and MySQL services
   ```

2. **Clone/Download the Project**
   ```bash
   # Place the project folder in XAMPP's htdocs directory
   # Path should be: C:\xampp\htdocs\Web App\Hotel\
   ```

3. **Database Configuration**
   - Create a MySQL database named `hotel`
   - Import the database schema
   - Update database credentials in `db.php` if needed

4. **Start Services**
   ```bash
   # Start Apache and MySQL from XAMPP Control Panel
   ```

5. **Access the Application**
   ```
   Frontend: http://localhost/Web%20App/Hotel/
   Admin Panel: http://localhost/Web%20App/Hotel/admin/
   ```

## 🗄️ Database Setup

Create a MySQL database named `hotel` and create the following tables:

## 🎯 Usage

### For Customers:
1. Visit the homepage to explore hotel information
2. View available room types and pricing
3. Click "Book Now" or "ROOM RESERVATION" to make a booking
4. Fill in personal details and booking preferences
5. Submit the reservation request

### For Administrators:
1. Access admin panel: `/admin/`
2. Login with credentials (default: admin/admin)
3. Manage rooms, bookings, and payments
4. Generate reports and invoices
5. Send newsletters to customers

## 🔧 Admin Panel Features

| Feature | Description |
|---------|-------------|
| **Dashboard** | Overview of bookings, room status, and statistics |
| **Room Status** | View all available rooms and their current status |
| **Add Room** | Create new room entries with type and bedding |
| **Delete Room** | Remove rooms from the system |
| **Room Booking** | Confirm pending reservations |
| **Payment** | Process payments and view transaction history |
| **Profit** | Generate financial reports and profit analysis |
| **News Letters** | Manage customer newsletter subscriptions |
| **Settings** | User profile and system settings |

## 🏨 Room Types & Pricing

| Room Type | Price/Night | Features | Star Rating |
|-----------|-------------|----------|-------------|
| **Superior Room** | $320 | Premium amenities, city view | ⭐⭐⭐⭐⭐ |
| **Deluxe Room** | $220 | Luxury accommodations | ⭐⭐⭐⭐ |
| **Guest House** | $180 | Comfortable stay | ⭐⭐⭐ |
| **Single Room** | $150 | Budget-friendly option | ⭐⭐ |

### Bedding Options:
- Single Bed
- Double Bed  
- Triple Bed
- Quad Bed

### Meal Plans:
- Room Only
- Breakfast
- Half Board
- Full Board

## 📁 File Structure

```
Hotel/
├── index.php                 # Main homepage
├── db.php                   # Database connection
├── README.md                # This file
├── admin/                   # Administrative panel
│   ├── index.php           # Admin login
│   ├── home.php            # Admin dashboard
│   ├── room.php            # Room management
│   ├── roombook.php        # Booking management
│   ├── payment.php         # Payment processing
│   ├── settings.php        # Room status overview
│   ├── messages.php        # Newsletter management
│   ├── profit.php          # Financial reports
│   ├── print.php           # Invoice printing
│   ├── reservation.php     # New reservations
│   └── assets/             # Admin CSS, JS, fonts
├── css/                    # Frontend stylesheets
├── js/                     # JavaScript files
├── images/                 # Image assets
├── fonts/                  # Font files
└── admin/assets/           # Admin panel assets
```

## 🖼️ Screenshots

### Homepage
- Modern responsive design with hotel information
- Image slider showcasing hotel amenities
- Room types and pricing display
- Customer testimonials section

### Admin Dashboard
- Booking statistics and overview
- Quick access to all management features
- Pending booking notifications
- System status indicators

### Room Management
- Add/Edit/Delete room functionality
- Room availability tracking
- Bedding and amenity configuration

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 TODO / Future Enhancements

- [ ] Add email confirmation for bookings
- [ ] Implement online payment gateway integration
- [ ] Add room availability calendar
- [ ] Mobile app development
- [ ] Multi-language support
- [ ] Advanced reporting and analytics
- [ ] Customer loyalty program
- [ ] Room service management
- [ ] Staff management system
- [ ] Inventory management

## ⚠️ Security Notes

- Change default admin credentials after installation
- Use strong passwords for database and admin accounts
- Implement HTTPS in production environment
- Regular backup of database and files
- Keep PHP and MySQL updated
- Sanitize user inputs to prevent SQL injection

## 🐛 Troubleshooting

### Common Issues:

1. **Database Connection Error**
   - Check MySQL service is running
   - Verify database credentials in `db.php`
   - Ensure database exists

2. **Admin Login Issues**
   - Check if admin user exists in database
   - Verify session configuration
   - Clear browser cache and cookies

3. **File Permission Issues**
   - Ensure proper read/write permissions
   - Check XAMPP directory permissions


## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**© 2023 SUNRISE Hotel Management System. All Rights Reserved.**
