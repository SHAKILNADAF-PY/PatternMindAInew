PatternMind AI - Android Studio project

This project wraps the offline PatternMind AI web app in an Android WebView.

Build APK:
1. Install Android Studio (Giraffe or newer) and Android SDK Platform 35.
2. Open this folder (PatternMindAI) in Android Studio.
3. Allow Gradle sync to finish.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at app/build/outputs/apk/debug/app-debug.apk.

The app includes the 3 supplied chart sequences as initial training samples. New chart images can be uploaded and the extracted letters corrected before saving. The sequence reader uses left-to-right order within each row, then top-to-bottom across rows.

Prediction method: a small variable-order pattern lookup over the stored sequences. Displayed scores are empirical continuation frequencies, not calibrated probabilities. This is a college-project demonstration and cannot guarantee future HOME/AWAY/DRAW outcomes.
