# AirPods Pro Manager (Android prototype)

កម្មវិធីដើមសម្រាប់ Android ដោយប្រើ Kotlin + Jetpack Compose។

## មុខងារដែលមានក្នុង Prototype
- UI រចនាបថ Dark Pro
- ពិនិត្យ Bluetooth ថាបើកឬបិទ
- ពិនិត្យបញ្ជីឧបករណ៍ដែលបាន Pair និងរកឈ្មោះ AirPods
- បង្ហាញផ្នែក Battery / ANC / Transparency / Find My ជាគ្រោង UI

## កម្រិតបច្ចេកទេសសំខាន់
- Battery: Android មិនមាន API សាធារណៈដែលអាចអានថ្ម L/R/Case របស់ AirPods Pro 2 បានទុកចិត្តបានគ្រប់ម៉ូដែលទេ។ ត្រូវសាកល្បងលើ AirPods និងទូរស័ព្ទពិត ហើយអាចត្រូវការស្រាវជ្រាវ BLE protocol។
- ANC / Transparency: ការប្ដូរមុខងារទាំងនេះត្រូវការពិធីការឯកជនរបស់ Apple; ប៊ូតុងក្នុង UI មិនទាន់បញ្ជាឧបករណ៍ពិតទេ។
- Find My: Android app មិនអាចចូលប្រើបណ្ដាញ Apple Find My ឬបង្ហាញទីតាំង AirPods ពី Find My ដោយផ្ទាល់បានទេ។
- Bluetooth status: Prototype បង្ហាញតែថាបាន Pair និង Bluetooth បើក/បិទ។ វាមិនធានាថា audio connection កំពុងដំណើរការទេ។

## របៀបបើក
1. ដំឡើង Android Studio។
2. បើកថត `AirPodsProManager` ជា project។
3. Sync Gradle។
4. ភ្ជាប់ Android phone ហើយចុច Run។

ត្រូវការកែសម្រួល/សាកល្បងបន្ថែមមុនចេញផ្សាយជា APK។
