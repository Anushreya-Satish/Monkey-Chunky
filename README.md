# 🐵 Monkey Chunky (React Native & Expo AV)

Monkey Chunky App is designed to help early stage readers practice reading words. The user can enter any word and the app will break it down into phonic chunks. User can tap on the phonic chunks to hear the corresponding sound of the phones that make the word.
A phonics learning app built with **React Native**, `react-native-elements`, and **Expo AV**. Users enter a word, tap **GO** to split it into chunks from `localdb`, and tap each chunk button to hear its phonic sound.

## ✨ How It Works
* **Word Chunk Lookup (`App.js`):** Normalizes input with `.toLowerCase().trim()`, looks up matching `chunks` and `phones` in `./localdb`, and shows an alert if the word is not found.
* **Phonic Audio Buttons (`PhonicSoundButton.js`):** Renders a button for each word chunk and uses `Audio.Sound.createAsync` to stream the corresponding `.mp3` pronunciation clip.
* **Header & Artwork:** Displays a custom `Header` (`Monkey Chunky`), header icon, input box, and `GO` action button.

## 💡 What I Practiced
* Breaking words into chunks and rendering dynamic lists of custom components in React Native.
* Playing remote audio files asynchronously with `expo-av` (`Audio.Sound.createAsync` with `{ shouldPlay: true }`).
* Managing component state, conditional styling, and user alerts (`Alert.alert`) across screens and components.

## 🚀 How to Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/Anushreya-Satish/Monkey-Chunky.git](https://github.com/Anushreya-Satish/Monkey-Chunky.git)
2. Install dependencies and start the app:
   ```bash
   npm install
   npx expo start
