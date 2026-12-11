# cashkada

Flutter app + PHP API + MySQL. This is a school demo: no real money moves.

    database/cashkada.sql   database schema and sample data
    api/index.php           login, register, dashboard, pay, send, logout
    .env                    database settings
    mobileapp/              Flutter app

## Setup
1. Put the `cashkada` folder inside `C:\xampp\htdocs\`.
2. In the XAMPP Control Panel, start **Apache** and **MySQL**.
3. Open http://localhost/phpmyadmin, open the **SQL** tab, paste all of
   `database/cashkada.sql`, and click **Go**.
4. Run `ipconfig` and copy your laptop's IPv4 address into
   `mobileapp/lib/config.dart`.
5. On the phone's browser open
   `http://YOUR-IP/cashkada/api/index.php?action=dashboard`.
   Seeing "Please log in again." means the phone can reach the server.
6. In a terminal:

       cd C:\xampp\htdocs\cashkada\mobileapp
       flutter create . --project-name cashkada --platforms=android
       flutter pub get
       flutter run

Demo login: **9171234567** / **password123**
New accounts start with a ₱1,000 demo balance.

## Building an APK
Before `flutter build apk`, edit `android/app/src/main/AndroidManifest.xml`:
add `<uses-permission android:name="android.permission.INTERNET"/>` above
`<application`, and add `android:usesCleartextTraffic="true"` inside the
`<application` tag.

## Troubleshooting
- **Cannot reach the server:** same Wi-Fi on both (not mobile data), correct IP,
  and allow Apache through Windows Firewall.
- **Server error:** MySQL is stopped, the SQL was not imported, or `.env` does
  not match your MySQL user and password.
