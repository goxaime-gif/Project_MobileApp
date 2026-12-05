# មគ្គុទ្ទេសក៍ភ្ជាប់ Firebase ជាមួយ Flutter (ជំហានម្តងមួយៗ)

ឯកសារនេះណែនាំអ្នកអំពីរបៀបភ្ជាប់ **Flutter** ទៅកាន់ **Firebase** និងប្រើប្រាស់ **Cloud Firestore** ជាជំហានៗ។

---

## ជំហានទី ១៖ បង្កើត Project ក្នុង Firebase Console
1. ចូលទៅកាន់ [Firebase Console](https://console.firebase.google.com/) ហើយចូលគណនី Google របស់អ្នក។
2. ចុច **Create a new Firebase project** (ឬជ្រើសរើស Project ដែលមានស្រាប់ ដូចជា **Zotira**)។
3. បំពេញឈ្មោះ Project រួចចុច **Continue** រហូតដល់បង្កើតរួចរាល់។

---

## ជំហានទី ២៖ ដំឡើង Firebase CLI និង FlutterFire CLI
បើក Terminal (PowerShell) ហើយដំឡើងឧបករណ៍ទាំងនេះ (ធ្វើតែម្តងដំបូងប៉ុណ្ណោះ)៖

1. ដំឡើង **Firebase CLI** (ត្រូវការ Node.js)៖
   ```powershell
   npm install -g firebase-tools
   ```
2. ចូលគណនី Firebase តាម Terminal៖
   ```powershell
   firebase login
   ```
3. ដំឡើង **FlutterFire CLI**៖
   ```powershell
   dart pub global activate flutterfire_cli
   ```

---

## ជំហានទី ៣៖ ភ្ជាប់ Flutter Project ទៅកាន់ Firebase
ចូលទៅកាន់ Folder នៃ Flutter Project របស់អ្នក ហើយរត់ Command ខាងក្រោម៖

```powershell
cd "d:\Learn_PG-A_Year3_P2\Mobile App\Week 2\firebaseproject"
flutterfire configure
```

- ជ្រើសរើស Firebase Project របស់អ្នក (ឧទាហរណ៍៖ `zotira-8a2fc`)។
- ជ្រើសរើស Platform ដែលអ្នកចង់ប្រើ (Android, iOS, Web, Windows ។ល។)។
- Command នេះនឹងបង្កើត File `lib/firebase_options.dart` ដោយស្វ័យប្រវត្តិ។

---

## ជំហានទី ៤៖ បន្ថែម Package `firebase_core` និង `cloud_firestore`
ដំឡើង Package សម្រាប់ភ្ជាប់ Firebase និងប្រើ Database៖

```powershell
flutter pub add firebase_core
flutter pub add cloud_firestore
```

*(បើអ្នកត្រូវការមុខងារ Login/Register អាចបន្ថែម `flutter pub add firebase_auth` ផងដែរ។)*

---

## ជំហានទី ៥៖ កំណត់កូដចាប់ផ្តើមក្នុង `lib/main.dart`
នៅក្នុង File `lib/main.dart` ត្រូវប្រាកដថាមានការហៅ `Firebase.initializeApp(...)` មុនពេល `runApp(...)`៖

```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```

---

## ជំហានទី ៦៖ បើកដំណើរការ Firestore Database ក្នុង Firebase Console
1. ចូលទៅកាន់ [Firebase Console](https://console.firebase.google.com/) ហើយបើក Project របស់អ្នក។
2. នៅម៉ឺនុយខាងឆ្វេង ចុច **Build → Firestore Database**។
3. ចុច **Create database**។
4. ជ្រើសរើសទីតាំង (Location) រួចចុច **Next**។
5. ជ្រើសរើស **Start in test mode** (សម្រាប់ការសាកល្បងអភិវឌ្ឍន៍) ហើយចុច **Create**។

---

## ជំហានទី ៧៖ ឧទាហរណ៍កូដបញ្ជូន និងទាញទិន្នន័យពី Firestore
- **បន្ថែមទិន្នន័យ (Write):**
  ```dart
  await FirebaseFirestore.instance.collection('test_inputs').add({
    'name': 'Sokha',
    'message': 'សួស្តី Firebase!',
    'createdAt': FieldValue.serverTimestamp(),
  });
  ```

- **ទាញទិន្នន័យបង្ហាញភ្លាមៗ (Read / StreamBuilder):**
  ```dart
  StreamBuilder<QuerySnapshot>(
    stream: FirebaseFirestore.instance
        .collection('test_inputs')
        .orderBy('createdAt', descending: true)
        .snapshots(),
    builder: (context, snapshot) {
      if (!snapshot.hasData) return const CircularProgressIndicator();
      final docs = snapshot.data!.docs;
      return ListView.builder(
        itemCount: docs.length,
        itemBuilder: (context, index) {
          final data = docs[index].data() as Map<String, dynamic>;
          return ListTile(
            title: Text(data['name'] ?? ''),
            subtitle: Text(data['message'] ?? ''),
          );
        },
      );
    },
  )
  ```

---

## ជំហានទី ៨៖ ដំណើរការ និងសាកល្បង App
រត់ Command ខាងក្រោមដើម្បីបើក App របស់អ្នក៖

```powershell
flutter run
```

បន្ទាប់មកសាកល្បងបញ្ចូលទិន្នន័យក្នុង Form ហើយចុច **Submit to Firebase** — ទិន្នន័យនឹងបង្ហាញនៅលើអេក្រង់ App និងនៅក្នុង **Firestore Database** លើ Firebase Console ភ្លាមៗ។
