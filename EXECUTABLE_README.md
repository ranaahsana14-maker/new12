# Retail POS Application - Standalone Executables

## 📦 Available Executables

Your POS application has been successfully converted to standalone executables for different platforms:

- **Windows**: `pos-app.exe` or `pos-app-win.exe` (~36MB)
- **macOS**: `pos-app-macos` (~49MB)
- **Linux**: `pos-app-linux` (~45MB)

## 🚀 How to Run

### Windows

1. Double-click `pos-app.exe` or run from Command Prompt:
   ```cmd
   pos-app.exe
   ```

### macOS

1. Open Terminal and run:
   ```bash
   chmod +x pos-app-macos
   ./pos-app-macos
   ```

### Linux

1. Open Terminal and run:
   ```bash
   chmod +x pos-app-linux
   ./pos-app-linux
   ```

## 🌐 Accessing the Application

Once the executable is running:

1. The server will start on `http://localhost:8080`
2. Open your web browser and go to `http://localhost:8080`
3. You'll see the POS login screen

## 🔐 Demo Login Credentials

- **Admin**: username `admin`, password `admin`
- **Manager**: username `manager`, password `manager`
- **Cashier**: username `cashier`, password `cashier`

## ✨ Features

- **Complete POS System**: Fast checkout, inventory management, customer management
- **Offline Ready**: All data stored locally, no internet required
- **Receipt Printing**: Generate and print receipts
- **Reports & Analytics**: Sales reports with export functionality
- **Multi-user Roles**: Admin, Manager, and Cashier access levels

## 📁 Data Storage

All your data (products, customers, sales) is stored locally in the application's data folder. The data persists between application restarts.

## 🔧 Troubleshooting

- **Port Already in Use**: If port 8080 is busy, the app will try to use the next available port
- **Firewall Warning**: Windows may ask for firewall permission - click "Allow"
- **Browser Cache**: If you see old data, clear your browser cache or use incognito mode

## 📞 Support

The application includes:

- Complete demo data to get started immediately
- Built-in help and intuitive interface
- Export functionality for backups

Enjoy your new standalone POS application! 🎉
