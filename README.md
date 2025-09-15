# Imo Group ID Shortener (Starter)

এই প্যাকটি একটি Flutter **starter** প্রজেক্টের জন্য— এটা একটি **local-only** proof-of-concept: তোমার দেওয়া Imo group ID কে 6-digit short code এ রেখে ফোনে সংরক্ষণ করে। 

**আমি এখানে সরাসরি APK বানাতে পারিনি** কারণ এই environment-এ Flutter/Android build tools পাওয়া যায় না। তবে নিচের ধাপগুলো ফলো করে তুমি সহজভাবে APK বানাতে পারবে।

## ফাইলগুলোর বিবরণ
- `pubspec.yaml` — ডিপেন্ডেন্সি
- `lib/main.dart` — মূল অ্যাপ কোড

## APK বানানোর ধাপ (Windows/Mac/Linux)

1. Flutter SDK ইন্সটল করো: https://docs.flutter.dev/get-started/install
2. টার্মিনালে এই ফোল্ডারটিতে যাও (যেখানে তুমি zip এক্সট্র্যাক্ট করেছো):
   ```bash
   cd path/to/imo_shortener_starter
   ```
3. নতুন Flutter প্রোজেক্ট ক্রিয়েট করে প্ল্যাটফর্ম ফোল্ডার তৈরি করো (অপশনাল — কিন্তু প্রস্তাবিত):
   ```bash
   flutter create .
   ```
   এটি `android/` ও `ios/` ফোল্ডারগুলো তৈরি করে দেবে।
4. ডিপেন্ডেন্সি ইন্সটল করো:
   ```bash
   flutter pub get
   ```
5. APK বানাও:
   ```bash
   flutter build apk --release
   ```
6. তৈরি APK পাওয়া যাবে:
   ```
   build/app/outputs/flutter-apk/app-release.apk
   ```
7. APK ফাইল ফোনে কপি করে ইনস্টল করো।

## দ্রুত বিকল্প (ইনস্টল ছাড়া ব্যবহার)
- তুমি চাইলে আমি GitHub-ready রিপোজিটরি তৈরি করে দিই যাতে তুমি বা অন্য কেউ GitHub Actions/Codemagic ব্যবহার করে automated builds করতে পারে। বললে সেইভাবে করে দেবো।

## নিরাপত্তা ও নীতিমালা
- এটি **local-only** সংস্করণ। কেউ যদি public sharing/shortcode সার্ভার বানাতে চায়, তাহলে abuse prevention (rate limits, report, validation) এবং প্রাইভেসি নীতি দেখতে হবে।
- অন্য ব্যবহারকারীদের অনিচ্ছাকৃতভাবে কোনো প্রাইভেট গ্রুপ শেয়ার না করার পরামর্শ দিচ্ছি।

---
