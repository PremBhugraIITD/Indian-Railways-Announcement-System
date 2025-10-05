# 🚂 Indian Railways Announcement System

An automated railway announcement system that generates natural-sounding Hindi audio announcements for train arrivals. This system combines pre-recorded audio templates with dynamic text-to-speech to create professional railway station announcements.

## 📋 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Excel File Format](#excel-file-format)
- [Example Announcement](#example-announcement)
- [Dependencies](#dependencies)
- [Technical Details](#technical-details)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This Python-based system automates the generation of railway announcements in Hindi. It's designed to mimic the authentic announcement style used at Indian railway stations by combining:
- **Static skeleton phrases** (extracted from a master audio file)
- **Dynamic content** (generated using Google Text-to-Speech)

The result is a natural-sounding announcement that includes train details, station information, and platform numbers.

## ✨ Features

- 🎙️ **Hindi Audio Announcements**: Generates announcements in Hindi language
- 📊 **Excel-Driven**: Read train data from Excel spreadsheets
- 🔄 **Batch Processing**: Generate announcements for multiple trains at once
- 🎵 **Audio Splicing**: Combines pre-recorded and generated audio seamlessly
- 💾 **Automated Export**: Saves individual announcement files for each train
- 🌐 **Google TTS Integration**: Uses Google Text-to-Speech for natural pronunciation

## 🔧 How It Works

### The Announcement Template

Every announcement follows this 11-part structure:

1. **"Kripya dhyan dijiye"** _(Please pay attention)_ - Static
2. **[Source Station]** - Dynamic
3. **"Se chalkar"** _(Coming from)_ - Static
4. **[Via Station]** - Dynamic
5. **"Ke raaste"** _(Via)_ - Static
6. **[Destination]** - Dynamic
7. **"Ko jaane vaali gaadi sankhya"** _(Train number going to)_ - Static
8. **[Train Number + Name]** - Dynamic
9. **"Kuch hi samay me platform sankhya"** _(In a few moments on platform number)_ - Static
10. **[Platform Number]** - Dynamic
11. **"Par aa rahi hai dhanyavaad"** _(Is arriving, thank you)_ - Static

### Processing Pipeline

```
Excel File → Read Train Data → Generate TTS Audio → Merge with Skeleton → Export Announcement
```

1. **Skeleton Extraction**: The `break_audio()` function slices the master `Announcement.mp3` into 6 static phrase components
2. **Dynamic Generation**: For each train, the system generates 5 audio files using Google TTS
3. **Audio Merging**: All 11 components are merged in sequence
4. **Export**: Final announcement saved as `Announcement_N.mp3`

## 📦 Installation

### Prerequisites
- Python 3.x
- pip (Python package manager)

### Install Required Packages

```bash
pip install pandas
pip install pydub
pip install gtts
pip install openpyxl
```

### Additional Requirements
- **FFmpeg**: Required by pydub for audio processing
  - Windows: Download from [ffmpeg.org](https://ffmpeg.org/download.html)
  - Add to system PATH

## 🚀 Usage

### Step 1: Prepare Your Data
Create an Excel file (`Announcement.xlsx`) with the following columns:
- From
- Via
- To
- Train No.
- Train Name
- Platform

### Step 2: Prepare Master Audio
Ensure you have `Announcement.mp3` (the master audio file containing skeleton phrases)

### Step 3: Run the Script

```bash
python Code.py
```

### Output
The system will generate:
- Skeleton audio files: `1.mp3`, `3.mp3`, `5.mp3`, `7.mp3`, `9.mp3`, `11.mp3`
- Dynamic audio files: `2.mp3`, `4.mp3`, `6.mp3`, `8.mp3`, `10.mp3` (temporary)
- Final announcements: `Announcement_1.mp3`, `Announcement_2.mp3`, etc.

## 📁 Project Structure

```
Indian Railways Announcement System/
│
├── Code.py                 # Main Python script
├── Announcement.mp3        # Master audio with skeleton phrases
├── Announcement.xlsx       # Train data in Excel format
├── README.md              # Project documentation
│
└── Generated Files:
    ├── 1.mp3, 3.mp3, 5.mp3, 7.mp3, 9.mp3, 11.mp3  # Skeleton phrases
    ├── 2.mp3, 4.mp3, 6.mp3, 8.mp3, 10.mp3         # Dynamic content (temporary)
    └── Announcement_1.mp3, Announcement_2.mp3...   # Final announcements
```

## 📊 Excel File Format

Your `Announcement.xlsx` should look like this:

| From      | Via       | To        | Train No. | Train Name        | Platform |
|-----------|-----------|-----------|-----------|-------------------|----------|
| Delhi     | Kanpur    | Lucknow   | 12345     | Shatabdi Express  | 5        |
| Mumbai    | Pune      | Bangalore | 67890     | Rajdhani Express  | 3        |
| Kolkata   | Patna     | Delhi     | 54321     | Duronto Express   | 7        |

## 🎤 Example Announcement

**Input Data:**
- From: Delhi
- Via: Kanpur
- To: Lucknow
- Train No.: 12345
- Train Name: Shatabdi Express
- Platform: 5

**Generated Announcement (Hindi):**
> "Kripya dhyan dijiye, Delhi se chalkar Kanpur ke raaste Lucknow ko jaane vaali gaadi sankhya 12345 Shatabdi Express kuch hi samay me platform sankhya 5 par aa rahi hai dhanyavaad."

**Translation:**
> "Please pay attention, coming from Delhi via Kanpur to Lucknow, train number 12345 Shatabdi Express is arriving in a few moments on platform number 5, thank you."

## 🔗 Dependencies

| Package | Purpose | Documentation |
|---------|---------|---------------|
| **pandas** | Excel file reading and data manipulation | [pandas.pydata.org](https://pandas.pydata.org/) |
| **pydub** | Audio file manipulation (slicing, merging) | [github.com/jiaaro/pydub](https://github.com/jiaaro/pydub) |
| **gTTS** | Google Text-to-Speech conversion | [gtts.readthedocs.io](https://gtts.readthedocs.io/) |
| **openpyxl** | Excel file engine for pandas | [openpyxl.readthedocs.io](https://openpyxl.readthedocs.io/) |

## 🔬 Technical Details

### Audio Slicing Timestamps

The `break_audio()` function extracts skeleton phrases at these precise timestamps:

| Audio File | Time Range (ms) | Duration | Content |
|------------|-----------------|----------|---------|
| 1.mp3 | 0 - 1500 | 1.5s | "Kripya dhyan dijiye" |
| 3.mp3 | 2750 - 4300 | 1.55s | "Se chalkar" |
| 5.mp3 | 5500 - 6500 | 1.0s | "Ke raaste" |
| 7.mp3 | 7500 - 10500 | 3.0s | "Ko jaane vaali gaadi sankhya" |
| 9.mp3 | 15500 - 18000 | 2.5s | "Kuch hi samay me platform sankhya" |
| 11.mp3 | 18500 - 21500 | 3.0s | "Par aa rahi hai dhanyavaad" |

### Functions Overview

#### `textToSpeech(text, filename)`
Converts text to Hindi audio using Google TTS and saves as MP3.

#### `merge_audios(audios)`
Takes a list of audio filenames and merges them into a single AudioSegment.

#### `break_audio()`
Extracts static skeleton phrases from the master `Announcement.mp3` file.

#### `generate_announcement(filename)`
Main function that reads Excel data and generates complete announcements for each train.

## ⚠️ Limitations

- **Internet Required**: Google TTS needs active internet connection
- **Hardcoded Timestamps**: Audio slicing positions are fixed; master audio changes require code updates
- **No Error Handling**: Missing Excel columns or invalid data may cause crashes
- **File Overwrites**: Temporary dynamic files (2, 4, 6, 8, 10) are overwritten for each train
- **Language Fixed**: Currently only supports Hindi announcements
- **No Audio Validation**: Doesn't verify if skeleton audio exists before merging

## 🚀 Future Enhancements

- [ ] Add error handling and data validation
- [ ] Support for multiple languages (English, Tamil, Bengali, etc.)
- [ ] GUI interface for easier operation
- [ ] Automatic timestamp detection for skeleton extraction
- [ ] Audio quality settings and format options
- [ ] Preview functionality before generating all announcements
- [ ] Cleanup temporary files after processing
- [ ] Support for custom announcement templates
- [ ] Real-time announcement playback
- [ ] Integration with railway APIs for live train data

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Areas for Contribution
- Error handling improvements
- Multi-language support
- GUI development
- Audio processing optimizations
- Documentation enhancements

## 📄 License

This project is open-source and available for educational and personal use.

## 👨‍💻 Author

Created with ❤️ for Indian Railways automation

---

## 📞 Support

For issues, questions, or suggestions, please open an issue in the repository.

---

**Note**: This system is for educational and demonstration purposes. For production use in actual railway stations, additional quality assurance, redundancy, and regulatory compliance would be required.
