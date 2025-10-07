# Gym Management (Flutter)

A minimal Flutter prototype for Gym Member Management.

Requirements:
- Flutter SDK installed (stable channel)
- Windows PowerShell (commands below)

Quick start in PowerShell:

```powershell
cd "d:\SEM-5\INTERNAL MAD"
flutter pub get
flutter run
```

Notes:
- This prototype uses `shared_preferences` for local JSON persistence.
- Next steps: switch to `sqflite` or `hive` for robust storage, add membership plan management, add tests.

Payments / Fees
- You can record payments per member. Payments are stored locally and the member balance is updated when a payment is added.
 
Sample data
- On first run the app shows a demo member (John Doe) so you can see the UI without adding data.

Troubleshooting
- If `flutter pub get` fails, ensure Flutter SDK is installed and on PATH. Run `flutter doctor` to check.
- If packages like `shared_preferences` or `uuid` are missing, rerun `flutter pub get`.
