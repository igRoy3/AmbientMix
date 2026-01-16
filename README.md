# 🌿 AmbientMix – A Noisely-Style Ambient Sound Mixer App (Flutter)

AmbientMix is a modern ambience-generation app inspired by Noisely / Noisli, built using Flutter + just_audio.
It helps users focus, relax, sleep, study, and meditate by mixing high-quality ambient sounds and custom imported music.

⸻

🎧 Features

🔊 1. Ambient Sound Library (Built-in Sounds)

A diverse library of looping ambience tracks:
	•	Rain, Thunder, Storm
	•	Forest, Birds, Jungle
	•	Ocean Waves, Stream, Waterfall
	•	Campfire, Night Crickets
	•	Wind, Cold Breeze
	•	Coffee Shop, Restaurant Hum, Train
	•	White Noise / Brown Noise / Pink Noise
	•	Space Ambience, Mystery Drone

Each sound includes:
	•	ON/OFF toggle
	•	Individual volume slider
	•	Perfect loop support
	•	Smooth fade-in & fade-out

⸻

🎚️ 2. Multi-Sound Mixer

Users can:
	•	Combine unlimited sound layers
	•	Control each layer’s volume
	•	Create deep ambience combinations
	•	Mix ambient sounds + custom music
	•	Play continuously in background

Exactly like Noisely, but more flexible.

⸻

⭐ 3. Special Pre-Set Mixes (Built-in Themes)

The app comes with professionally curated sound combinations for different moods and tasks.

📘 Focus Mixes
	•	“Deep Focus” → Rain + Brown Noise + Keyboard
	•	“Crisp Morning Work” → Wind + Birds + Light Coffee Shop
	•	“Coding Zone” → White Noise + Fan + Soft Electronic Hum

📚 Study Mixes
	•	“Library Calm” → Paper Rustle + Keyboard + Brown Noise
	•	“Exam Mode” → Soft Rain + Ocean Waves
	•	“Zero Distractions” → Pure Pink Noise

🧘 Meditation Mixes
	•	“Mind Stillness” → Wind + Tibetan Bowl
	•	“Nature Meditation” → Forest + Water Stream
	•	“Breath Alignment” → Soft Drone + Slow Ocean

😌 Relaxation Mixes
	•	“Calm Evening” → Campfire + Crickets
	•	“Gentle Breeze” → Wind + Light Chimes
	•	“Peaceful Retreat” → Forest + Waterfall

🌙 Sleep Mixes
	•	“Deep Sleep” → Rain + Brown Noise
	•	“Ocean Sleep” → Waves + Wind
	•	“Cosmic Sleep” → Space Ambience + Low Drone

Users can use them or create their own.

⸻

🎵 4. Custom Music Import

Users can import MP3 / WAV files from their device, including:
	•	Genshin Impact OST
	•	Anime music
	•	Lo-fi beats
	•	Meditation tracks

Features:
	•	Volume control
	•	Loop mode
	•	Mix with ambient layers
	•	Save as part of custom mix

(This avoids copyright issues.)

⸻

💾 5. Save & Load Custom Mixes

Users can create:
	•	“My Study Mix”
	•	“Relax Vibe”
	•	“Sleep Mode with OST”

Stored locally with Hive / SharedPrefs.

⸻

🕒 6. Focus Timer & Sleep Timer

Includes:
	•	Pomodoro mode
	•	Custom countdown
	•	Study cycles
	•	Sleep fade-out timer

When the timer ends:
	•	Stop all sounds
OR
	•	Fade out gently

⸻

🎨 7. Clean, Beautiful UI
	•	Noisely-style minimalist themes
	•	Grid icons for each sound
	•	Smooth sliders
	•	Dark/Light mode
	•	Animated buttons (optional)
	•	Web-responsive layout

⸻

📱 8. Background Audio Support

Audio keeps playing even when:
	•	App is minimized
	•	Screen is off
	•	Phone is locked

⸻

🌐 9. Multi-Platform

Runs on:
	•	Android
	•	iOS/ipad (very important)
	•	Web

⸻

🏗️ Tech Stack
	•	Flutter
	•	just_audio
	•	audio_service
	•	file_picker
	•	Hive / SharedPreferences

⸻

📂 Folder Structure

lib/
  controllers/
    sound_controller.dart
    preset_controller.dart
    mix_controller.dart
  screens/
    home_screen.dart
    presets_screen.dart
    mixer_screen.dart
    timer_screen.dart
    settings_screen.dart
  widgets/
    sound_tile.dart
    preset_tile.dart
    slider_control.dart
  models/
    sound_model.dart
    preset_model.dart
    mix_model.dart
assets/
  sounds/
    rain.mp3
    thunder.mp3
    forest.mp3
    ocean.mp3
    ...


⸻

🚀 Installation

git clone https://github.com/yourusername/ambientmix.git
cd ambientmix
flutter pub get
flutter run


⸻

📃 License

This project is for educational & personal use.
Do NOT distribute copyrighted music inside the app.
Users may import their own music.

⸻
🔥 Preset icons + minimal logo
🔥 JSON file for all preset mixes
