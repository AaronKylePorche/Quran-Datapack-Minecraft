# Quran Datapack for Minecraft

**Read the complete Quran in Minecraft!** This datapack adds all 114 chapters (6,236 verses) of the Quran as readable written books in your Minecraft world.

![Minecraft Version](https://img.shields.io/badge/Minecraft-1.20.5+-green.svg)
![Translation](https://img.shields.io/badge/Translation-Talal%20Itani-blue.svg)
![License](https://img.shields.io/badge/License-CC%20BY--NC--ND-orange.svg)

## ✨ Features

- 📖 **All 114 Surahs (Chapters)** of the Quran in English
- 🎯 **133 Written Books** with pixel-perfect formatting
- 📦 **5 Color-Coded Shulker Boxes** organized by chapter range
- ✅ **100% Complete** - all 6,236 verses included
- 🌍 **Translation:** Talal Itani's "Clear Quran"
- 🎮 **Easy to Use** - single command to place the chest

## 🚀 Quick Start (5 Minutes)

### Step 1: Download the Datapack

Click the green **"Code"** button above → **Download ZIP** → Extract the `QuranDataPack` folder

### Step 2: Install in Minecraft

1. **Open your Minecraft world folder:**
   - **Windows:** Press `Win + R`, type `%appdata%\.minecraft\saves`, press Enter
   - **macOS:** `~/Library/Application Support/minecraft/saves/`
   - **Linux:** `~/.minecraft/saves/`

2. **Navigate to your world:**
   - Open the folder for the world you want to add this to
   - Go into the `datapacks` folder (create it if it doesn't exist)

3. **Copy the datapack:**
   - Place the `QuranDataPack` folder inside the `datapacks` folder
   - Final path should look like: `saves/[YourWorld]/datapacks/QuranDataPack/`

### Step 3: Load and Use

1. **Start Minecraft** and open your world
2. **Reload datapacks** by running: `/reload`
3. **Stand where you want the chest** and run: `/function quran:placequran`

**Done!** A chest will appear in front of you with all the Quran books. 📚

## 📦 What's Inside the Chest?

When you run the command, you'll get a chest containing 5 shulker boxes:

| Shulker Color | Contains | Chapters |
|--------------|----------|----------|
| **🖤 Black** | Surahs 1-12 | Al-Fatiha through Yusuf |
| **🔴 Red** | Surahs 13-35 | Ar-Ra'd through Fatir |
| **⚪ White** | Surahs 36-62 | Ya-Sin through Al-Mumtahina |
| **⚫ Gray** | Surahs 63-89 | Al-Munafiqun through Al-Fajr |
| **🟤 Brown** | Surahs 90-114 | Al-Balad through An-Nas |

Each shulker contains written books you can read, copy, or share!

## 🎮 Requirements

- **Minecraft Java Edition 1.20.5 or newer**
- **Creative mode or OP permissions** (to run commands)
- That's it! No mods or plugins needed.

## 📖 How to Read

1. Right-click the chest to open it
2. Take out any shulker box
3. Place it down and open it
4. Click on any book to read
5. Use Previous/Next buttons to navigate pages
6. Press ESC when done

**Tip:** You can make copies of books using a Book & Quill and Crafting Table!

## 🌟 Features in Detail

### Pixel-Perfect Formatting
- Text is calculated pixel-by-pixel to fit Minecraft's book display
- Long verses are split with `(continued)` markers
- No cut-off text or overflow

### Multi-Volume Chapters
Some long chapters (like Al-Baqara) are split into multiple volumes:
- Each volume labeled (e.g., "2. Al-Baqara Vol 1/4")
- Volumes kept together in the same shulker box
- Verse numbering continues across volumes

### Complete Metadata
Each book includes:
- Chapter name (Arabic and English)
- Chapter number
- Total verse count
- Revelation location (Mecca or Medina)
- Translator credit

## ❓ Troubleshooting

**"Unknown or incomplete command" when running `/function quran:placequran`**
- Make sure you ran `/reload` after installing the datapack
- Check that the datapack is in the correct folder
- Verify your Minecraft version is 1.20.5+

**"Datapack not showing up"**
- Ensure the folder structure is: `datapacks/QuranDataPack/pack.mcmeta`
- Try running `/datapack list` to see all installed packs
- Make sure you extracted the ZIP file completely

**"Nothing happens when I run the command"**
- Check you're in Creative mode or have OP permissions
- Make sure you're standing in a location with space for a chest
- Try running the command again

**"Incompatible pack format"**
- You need Minecraft 1.20.5 or newer
- Update your Minecraft version

## 🔧 Customization

Want to modify the books or create your own version? Check out the **[Quran in Minecraft Toolset](https://github.com/AaronKylePorche/Quran-in-Minecraft)** repository for Python scripts that generate these books.

## 📜 Translation & License

**Translation:** Talal Itani's "Clear Quran"
- Source: https://github.com/semarketir/quranjson
- Website: www.ClearQuran.com

**License:** Creative Commons Attribution-NonCommercial-NoDerivs
- ✅ You can share and distribute this datapack
- ✅ You can use it in public servers
- ❌ You cannot sell it or use it commercially
- ❌ You cannot modify the Quranic text

## 🙏 Credits

- **Translation:** Talal Itani
- **Quran Data:** semarketir/quranjson
- **Datapack Creation:** Generated using pixel-based text calculation tools
- **License:** Creative Commons BY-NC-ND

## 🤝 Support & Feedback

- Found a bug? [Open an issue](https://github.com/AaronKylePorche/Quran-Datapack-Minecraft/issues)
- Have suggestions? Start a discussion!
- Want to contribute? Feel free to fork and improve!

## 📚 Learn More

- [How the books are generated](https://github.com/AaronKylePorche/Quran-in-Minecraft)
- [Clear Quran Translation](https://www.clearquran.com)
- [Original Quran JSON Data](https://github.com/semarketir/quranjson)

---

**Enjoy reading the Quran in Minecraft!** 📖✨

*This datapack is provided as an educational tool for learning and reflection.*
