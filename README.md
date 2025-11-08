# THOUFIK PROJECT - Canteen Management System

A comprehensive React-based canteen management system with admin controls, billing, and transaction tracking.

## Features

- **Menu Management**: Organize items by categories (Breakfast, Lunch, Snacks)
- **Shopping Cart**: Add items, adjust quantities, add custom amounts
- **Billing System**: Print bills and process payments with UPI integration
- **Admin Panel**: Full customization of site appearance, menu items, and settings
- **Transaction History**: Track monthly sales and all transactions
- **Responsive Design**: Works on desktop, tablet, and mobile devices

## Tech Stack

- React 18
- Vite
- TailwindCSS
- react-draggable
- html2canvas & jspdf (for printing)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Admin Access

- **Password**: `thoufik`
- Click the "Admin" button in the top-right corner to access admin features

## Admin Features

- Customize site title, fonts, and colors
- Upload and position SVCE logo
- Set background image
- Configure UPI payment details (ID and QR code)
- Add, edit, and delete menu items
- View transaction history and monthly sales

## Usage

1. **Adding Items to Cart**: Click "Add" on any menu item
2. **Custom Amount**: Enter description and amount, then click "Add"
3. **Print Bill**: Generates a printable bill without payment details
4. **Pay Now**: Shows bill with UPI payment information
5. **Admin Settings**: Only accessible after admin login

## Data Storage

All data is stored in browser localStorage:
- Menu items
- Admin settings
- Transaction history
- Cart state

## Browser Compatibility

Works best on modern browsers (Chrome, Firefox, Safari, Edge)

## License

Private project - All rights reserved
