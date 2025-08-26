## Setup
1. Clone the repo
2. Run `flutter pub get`
3. Copy `.env.example` → `.env` and fill in your Firebase credentials
4. Add your own `google-services.json` in `android/app/`
API_KEY=your_api_key_here
APP_ID=your_app_id_here
MESSAGING_SENDER_ID=your_messaging_sender_id_here
PROJECT_ID=your_project_id_here
STORAGE_BUCKET=your_storage_bucket_here
#you can find this in your google_services.json put them in root/.env
6. Run the app with `flutter run`
