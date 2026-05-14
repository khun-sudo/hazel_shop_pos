
# HAZEL SHOP POS – FULL DOCUMENT & STARTER

---

## ၁. Brand & App Overview

- **Brand Name:** HAZEL SHOP POS
- **Logo (Idea):** Hazel leaf or H logo + shopping bag glyph
- **Primary Color:** #26B878 (Hazel Green)
- **Accent Colors:** #FF8C42 (Orange), #B2DFDB (Mint), #333333 (Dark), #FFFFFF (White)
- **Font:** Manrope, Pyidaungsu, Inter
- **Platform:** Android/iOS (Flutter)
- **Description:** User-friendly POS system for retail/mini-mart, supports Myanmar font, multi-branch, loyalty, multi-payment, offline support, modern UI.

---

## ၂. Core Features

- Mobile POS (Phone/Tablet)
- Item/Variant/Modifier, Barcode
- Quick Search/Scan
- Open tickets/draft sales
- Multi-payment (Cash/Card/E-wallet: WavePay, KBZPay)
- Printed/e-Receipt (PDF/Email/Viber/QR)
- Loyalty Program (Points, Birthday Redemption)
- Customer/Staff/Inventory Management
- Promotions (Buy one get one / Event-based discount)
- Shift management
- Advanced Reports (Daily/Monthly, Category, Staff, Customer)
- Low stock/sales alert, auto notification

---

## ၃. Technical Stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Frontend | Flutter (Dart), Provider/Block/Riverpod |
| Backend  | Firebase (Firestore, Auth, Storage, Functions) |
| CI/CD    | GitHub Actions                      |
| Printer  | esc_pos_printer + Flutter plugin    |
| Barcode  | barcode_scan2 (Camera/Scanner)      |
| Others   | Figma UI, Excel Import/Export, Email/Push Notification |

---

## ၄. Folder & Codebase Structure

```
hazel_shop_pos/
├─ lib/
│   ├─ main.dart
│   ├─ screens/
│   │    ├─ login_screen.dart
│   │    ├─ home_screen.dart
│   │    ├─ pos_screen.dart
│   │    ├─ inventory_screen.dart
│   │    ├─ report_screen.dart
│   │    ├─ customer_screen.dart
│   │    ├─ staff_screen.dart
│   │    ├─ settings_screen.dart
│   │    └─ ...
│   ├─ widgets/
│   ├─ models/
│   │    ├─ item.dart
│   │    ├─ sale.dart
│   │    ├─ customer.dart
│   │    ├─ employee.dart
│   │    ��─ ...
│   ├─ services/
│   │    ├─ firebase_service.dart
│   │    ├─ pos_service.dart
│   │    ├─ inventory_service.dart
│   │    ├─ customer_service.dart
│   │    └─ ...
│   └─ utils/
├─ assets/
│   ├─ images/
│   ├─ fonts/
│   └─ logo/
├─ README.md
├─ pubspec.yaml
└─ ...
```

---

## ၅. Cloud Setup (Firebase)

1. **Create Firebase Project:** https://console.firebase.google.com/
2. **Enable:**
   - Authentication (Email, Google)
   - Firestore Database (production mode)
   - Cloud Storage (for item photos, receipts)
   - Cloud Functions (for reports & shift summary)
3. **Add Android/iOS app from Firebase console**
4. Download `google-services.json`(Android) & `GoogleService-Info.plist`(iOS).
5. Add to `/android/app/` & `/ios/Runner/` in your project.
6. Setup rules (in Firebase console):
    - Firestore Security (roles: admin/cashier/staff)
    - Storage rules: Only logged-in users

---

## ၆. ERD Diagram (HAZEL SHOP POS)

```mermaid
erDiagram
  User ||--o{ Sale : makes
  User ||--o{ Shift : works
  Sale ||--o{ SaleItem : has
  Item ||--o{ SaleItem : included_in
  InventoryLocation ||--|{ Item : stocks
  Item ||--o{ Variant : has
  Item ||--o{ Modifier : has
  SaleItem |o--|{ ModifierSelection : uses
  Customer ||--o{ Sale : buys
  Sale ||--|{ Payment : paid_by
  Vendor ||--o{ PurchaseOrder : supplies
  Customer ||--o{ LoyaltyPoint : earns
```

- **Main Entities:** User, Customer, Sale, SaleItem, Item, Shift, LoyaltyPoint, Variant, Modifier, Vendor, Payment, Location

---

## ၇. UI/UX Sample (Figma Link)

- [POS App UI Prototype (Figma)](https://www.figma.com/community/file/1143611151900299185)
- [Retail POS Admin Dashboard (Figma)](https://www.figma.com/community/file/1131119983003906756)

**Custom Figma:**
- Duplicate one above and adapt Hazel branding/colors/fonts.
- Example structure:
  - Login
  - Home Dashboard
  - POS Entry
  - Current Cart
  - Customer Lookup
  - Payment Sheet
  - Receipt Print/Share
  - Inventory List/Edit
  - Shift/Summary
  - Settings

---

## ၈. GitHub Repo Starter

1. **Create repository** (e.g. `hazel_shop_pos`) on https://github.com/
2. Clone starter Flutter app:
   ```bash
   git clone https://github.com/flutter/flutter.git
   cd flutter
   flutter create hazel_shop_pos
   cd hazel_shop_pos
   ```
3. Connect remote repo:
   ```bash
   git remote add origin https://github.com/yourusername/hazel_shop_pos.git
   git push -u origin main
   ```

4. Add `.gitignore` (include `/build`, `*.lock`, `/android/.gradle`, etc.)

---

## ၉. Essential Packages (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^latest
  cloud_firestore: ^latest
  firebase_auth: ^latest
  provider: ^latest
  esc_pos_printer: ^latest
  barcode_scan2: ^latest
  intl: ^latest
  # ... add more as needed
```

---

## ၁၀. Sample POS Screen (Flutter)

```dart name=lib/screens/pos_screen.dart
import 'package:flutter/material.dart';

class POSScreen extends StatefulWidget {
  @override
  _POSScreenState createState() => _POSScreenState();
}

class _POSScreenState extends State<POSScreen> {
  List<Map<String, dynamic>> products = [
    {'name': 'Hazel Juice', 'price': 1700, 'stock': 20},
    {'name': 'Apple', 'price': 600, 'stock': 35},
    {'name': 'Cake Small', 'price': 1200, 'stock': 15},
  ];
  List<Map<String, dynamic>> cart = [];

  void addToCart(product) {
    setState(() {
      cart.add(product);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('HAZEL SHOP POS')),
      body: Row(
        children: [
          Expanded(
            child: ListView.builder(
              itemCount: products.length,
              itemBuilder: (ctx, i) => Card(
                margin: EdgeInsets.symmetric(vertical: 5, horizontal: 8),
                child: ListTile(
                  title: Text(products[i]['name']),
                  subtitle: Text('MMK ${products[i]['price']}'),
                  trailing: IconButton(
                    icon: Icon(Icons.add_shopping_cart, color: Colors.green),
                    onPressed: () => addToCart(products[i]),
                  ),
                ),
              ),
            ),
          ),
          VerticalDivider(width: 1),
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text('Cart', style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold)),
                Expanded(
                  child: ListView.builder(
                    itemCount: cart.length,
                    itemBuilder: (ctx, i) => ListTile(
                      title: Text(cart[i]['name']),
                      trailing: Text('MMK ${cart[i]['price']}'),
                    ),
                  ),
                ),
                ElevatedButton.icon(
                  icon: Icon(Icons.payment),
                  label: Text('Pay Now'),
                  onPressed: () {},
                  style: ElevatedButton.styleFrom(primary: Color(0xFF26B878)),
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

---

## ၁၁. Printer & Scanner Integration

- **Printing:** esc_pos_printer package, pairing & test from Settings page, receipt template (logo, date, items, total, QR for e-receipt)
- **Barcode:** barcode_scan2, camera or tethered scanner

---

## ၁၂. Startup ReadMe (~/README.md)

```
# HAZEL SHOP POS

Hazel Shop POS is a modern Point of Sale system for Myanmar shops.  
- **Platform:** Flutter (Mobile: Android/iOS)
- **Backend:** Firebase (Firestore)

## Features
- POS Screen, Inventory, Customer, Staff, Shift
- Item barcode/variant/discount/refund
- Print & e-Receipt (PDF/email/Viber/QR)
- Multi-payment (cash, e-wallet, card)
- Staff login & shift
- Loyalty points
- Sale analytics

## Quick Start

1. `flutter pub get`
2. Add Firebase config files ([see above])
3. Run: `flutter run`
4. Login or sign up (test with Firebase Auth)
5. Start selling! (scan/add items, checkout)

---

## ၁၃. Next Steps

- **Figma UI ပိုမိုထည့်လိုပါက:** Color/Logo customized Figma link ဖန်တီးပေးနိုင်သည်  
- **Cloud functions, Data export, Notification:** Step-by-step ဆောက်ပေးနိုင်သည်  
- **Multilingual UI လှည့်နိုင်စေသည်**  
- **GitHub Issue template:** Bug/feature/support

**---**

**တစ်ခါတည်း အသုံးပြုလို့ရနည်း:**
1.ဒီ Document ဖြင့် Flutter project scaffold, Firebase setup ကိုစစ်ပြီး  
2. Sample code (POS Screen) ကိုကူးထည့်ပါ  
3. pubspec.yaml packages ထည့်ပါ  
4. Figma UI နဲ့ page logic ဖန်တီးတိုးချဲ့  
5. Firebase Auth/Firestore လိုအပ်တဲ့ collection schema ကို အသီးသီး services ထဲရေးဖြည့်ပါ  
6. Printer/Scanner သက်သက် စမ်းသပ်ဖို့ Demo settings အသစ်ထည့်ပါ

**အမြန်ပေါ်အောင် လုပ်ကြည့်ပါ – မသိရင် ပြန်မေးလို့ရပါတယ်!  
(ဖိတ်ခေါ်တင်ပေးနိုင်သည် – GitHub Private repo, Custom Figma, Eng/Burmese doc)**
