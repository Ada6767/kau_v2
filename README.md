# KAU Cafeteria System

A smart ordering system for King Abdulaziz University (KAU) cafeteria built with React and Tailwind CSS.

## Features

- **Student & Staff Accounts**: Sign up as a student or staff member
- **Worker Dashboard**: QR code scanning for order fulfillment
- **Weekly Menu**: Browse the cafeteria menu for each day of the week
- **Shopping Cart**: Add items to cart and manage quantities
- **Student Discount**: Automatic 50% discount for verified students
- **Order History**: View past orders and receipts
- **QR Code Generation**: Each order gets a unique QR code for verification
- **Local Storage**: All data is saved locally in your browser

## Demo Accounts

You can test the application with these demo accounts:

### Student Account
- **Email**: student@stu.kau.edu.sa
- **Password**: demo123
- *Benefits*: 50% discount on all items

### Staff Account
- **Email**: staff@kau.edu.sa
- **Password**: demo123

### Worker Account
- **Email**: worker@kau.edu.sa
- **Password**: worker123
- *Access*: QR code scanner and order management

## How to Use

1. Visit the live site: [YourUsername.github.io/kau-cafeteria](https://yourusername.github.io/kau-cafeteria)
2. Click "Login" to sign in with a demo account or "Sign Up" to create a new account
3. Browse the daily menu and add items to your cart
4. Proceed to payment to confirm your order
5. Workers can scan the QR code from the receipt to mark orders as complete

## Technologies Used

- **React 18**: UI framework
- **Tailwind CSS**: Styling
- **Babel**: JSX transpilation
- **QRCode.js**: QR code generation
- **Html5-QRCode**: QR code scanner
- **LocalStorage API**: Data persistence

## File Structure

```
.
├── index.html          # Main application file
├── README.md           # This file
└── LICENSE             # MIT License
```

## Installation & Deployment

### Deploy to GitHub Pages

1. Create a new repository on GitHub named `kau-cafeteria`
2. Clone the repository to your local machine
3. Copy the `index.html` file into the repository root
4. Push to GitHub:
   ```bash
   git add .
   git commit -m "Initial commit: Add KAU Cafeteria System"
   git push origin main
   ```
5. In GitHub repository settings, enable GitHub Pages and select "main" branch
6. Your site will be live at: `https://yourusername.github.io/kau-cafeteria`

### Local Development

Simply open `index.html` in your web browser. The application will work offline with localStorage support.

## Features Explained

### Customer View
- Browse the weekly menu organized by day
- Add items to cart
- View prices and student discounts
- Complete orders with payment confirmation
- View order history and receipts
- Generate QR codes for each receipt

### Worker View
- Scan QR codes from order receipts
- Mark orders as completed
- View order history and status
- Real-time order management

### Account Management
- Sign up with name, email, and password
- Specify if you're a worker (requires Employee ID)
- Login with email and password
- Logout and clear cart

## Data Storage

All data is stored in your browser's localStorage:
- `kau_accounts`: User account information
- `kau_orders`: Order history and receipts

Data persists between sessions but is local to your device/browser.

## Future Enhancements

- Backend integration with a server
- Real payment processing
- Push notifications for order status
- Mobile app version
- Menu management for staff
- Analytics dashboard

## License

MIT License - Feel free to use this project for educational and personal purposes.

## Support

For issues or questions, please create an issue in the repository.

---

**Note**: This is a demonstration project. For production use, implement proper backend authentication, payment processing, and data security measures.
