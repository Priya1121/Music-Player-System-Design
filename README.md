# 🎵 Music Player System Design

A simple Music Player System built in Python to practice Low-Level Design (LLD) concepts and Design Patterns.

## Overview

This project simulates a music player that can:

* Manage songs and playlists
* Play songs from a playlist
* Connect to different output devices (Bluetooth, Speaker, etc.)
* Support different playback behaviors such as Normal, Shuffle, and Repeat

The primary goal of this project is to learn how multiple design patterns can work together in a real-world system.

---

## Features

* Add songs to a playlist
* Play songs
* Navigate to the next song
* Support multiple playback modes
* Device abstraction through adapters
* Extensible architecture for future enhancements

---

## Design Patterns Used

### 1. Strategy Pattern

Used for selecting the next song behavior.

Examples:

* Shuffle Mode
* Repeat Mode
* Normal Mode

Benefits:

* Easy to add new playback strategies without modifying existing code.

---

### 2. Factory Pattern

Used for creating device instances.

Examples:

* Bluetooth Device
* Speaker Device

Benefits:

* Encapsulates object creation logic.
* Makes adding new device types easier.

---

### 3. Adapter Pattern

Used to integrate different device APIs through a common interface.

Benefits:

* Decouples the music player from device-specific implementations.
* Supports multiple device types seamlessly.

---

### 4. Singleton Pattern

Used for the Music Player.

Benefits:

* Ensures a single player instance manages playback state.

---

## Project Structure

```text
MusicPlayerSystem/
│
├── Song.py
├── Playlist.py
│
├── MusicPlayer/
│   ├── MusicPlayers.py
│   └── NextModes/
│       ├── ShuffleMode.py
│       ├── RepeatMode.py
│       ├── NormalMode.py
│       └── NextContext.py
│
├── Device/
│   ├── Bluetooth.py
│   ├── Speaker.py
│   ├── DeviceFactory.py
│   └── Adapters/
│
└── main.py
```

---

## Example Flow

1. Create songs.
2. Add songs to a playlist.
3. Select a playback strategy.
4. Create a device using the factory.
5. Initialize the music player.
6. Play and navigate songs.

---

## Running the Project

```bash
git clone <repository-url>
cd MusicPlayerSystem
python main.py
```

---

## Sample Output

```text
Player initialized successfully
Playing: As It Was
Playing on Bluetooth Device
Next Song: Calm Down
```

---

## Future Extensions

Possible enhancements:

* Pause / Resume
* Previous Song
* Queue Management
* Volume Controls
* User Profiles
* Multiple Playlists
* Recently Played Songs
* Favorites
* Observer Pattern for UI updates
* Command Pattern for player controls

---

## Learning Objective

This project was built as part of my System Design and Low-Level Design learning journey to understand how design patterns can be applied to build flexible and maintainable software systems.

```
```
