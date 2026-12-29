# Quiro (beta)

A Flutter quiz app for practising Bahasa Indonesia, made by Group 6 for a Mobile Programming course. You sign in, pick a quiz, choose mods that change the timer and the score, and climb a leaderboard. Accounts, quizzes and scores are stored in Firebase.

This repo is the December 2025 beta, uploaded in one go. The code is the same as in [Deeeezw/UKBI2](https://github.com/Deeeezw/UKBI2) apart from comments. That repo has the commit history, and its README covers the Firestore setup and the parts that aren't finished. Multiplayer is the main one: the lobby works, but the other players' scores are random.

## Running it

You need Flutter with Dart 3.9 or newer, and an Android device or emulator. There's no iOS project.

```bash
git clone https://github.com/Deeeezw/Quiro.git
cd Quiro
flutter pub get
flutter run
```

The app is set up for our own Firebase project. Google sign-in only works in builds signed with a key registered there, so use email sign-in.
