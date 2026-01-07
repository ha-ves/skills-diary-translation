<div align="center">
<a href="https://projectzomboid.com/" style="text-decoration:none;">
  <img src="https://projectzomboid.com/blog/content/themes/rw-project-zomboid/assets/images/logo.png" alt="Project Zomboid" height="200"/>
</a>
<a href="https://steamcommunity.com/sharedfiles/filedetails/?id=2861537047" style="text-decoration:none;">
<img src="https://images.steamusercontent.com/ugc/16021245916505020979/5D2023846E39343D966F34147DA1356CAC436A57/?imw=5000&imh=5000&ima=fit&impolicy=Letterbox&imcolor=%23000000&letterbox=false" alt="Skills Diary Banner" height="200"/>
</a>
<br/>

# 🌍 [Skills Diary](https://steamcommunity.com/sharedfiles/filedetails/?id=2861537047) — Translation Guide

**Help make [Skills Diary](https://steamcommunity.com/sharedfiles/filedetails/?id=2861537047) accessible to players around the world!**

[![Steam Workshop](https://img.shields.io/badge/Steam_Workshop-2861537047-1b2838?logo=steam&logoColor=white)](https://steamcommunity.com/sharedfiles/filedetails/?id=2861537047)
[![Translations Welcome](https://img.shields.io/badge/translations-welcome-brightgreen.svg)](.)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](.)

</div>

> This is a mod for Project Zomboid and complies with the
> [Project Zomboid Modding Policy](https://projectzomboid.com/blog/modding-policy/)

---

## 📊 Translation Progress

| Language | Code | IG_UI | Sandbox | Overall |
|----------|------|-------|---------|---------|
| 🇬🇧 English | `EN` | ✅ 100% | ✅ 100% | ✅ 100% |
| 🇫🇷 French | `FR` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇩🇪 German | `DE` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇪🇸 Spanish | `ES` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇮🇹 Italian | `IT` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇵🇹 Portuguese | `PT` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇷🇺 Russian | `RU` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇯🇵 Japanese | `JP` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇰🇷 Korean | `KO` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇨🇳 Chinese (Simplified) | `CN` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇹🇼 Chinese (Traditional) | `CH` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇵🇱 Polish | `PL` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇧🇷 Portuguese (Brazil) | `BR` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇹🇭 Thai | `TH` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇳🇱 Dutch | `NL` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇩🇰 Danish | `DA` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇳🇴 Norwegian | `NO` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇸🇪 Swedish | `SE` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇹🇷 Turkish | `TR` | ⬜ 0% | ⬜ 0% | ⬜ 0% |
| 🇸🇦 Arabic | `AR` | ⬜ 0% | ⬜ 0% | ⬜ 0% |

> [!NOTE]
> Want to help complete a translation? Check out the [How to Contribute](#-how-to-contribute-a-translation) section below!

---

## 📁 File Structure

Translations are organized by language code in separate folders:

```
Translate/
├── EN/                 # English (default)
│   ├── IG_UI_EN.txt
│   └── Sandbox_EN.txt
└── [LANGUAGE]/         # Your language folder
    ├── IG_UI_[CODE].txt
    └── Sandbox_[CODE].txt
```

## 🚀 How to Contribute a Translation

### Step 1️⃣: Create Your Language Folder

Create a new folder using your language code (e.g., `FR` for French, `ES` for Spanish).

### Step 2️⃣: Copy the English Files

Copy the files from the `EN` folder to your new language folder and rename them:
- `IG_UI_EN.txt` → `IG_UI_[CODE].txt`
- `Sandbox_EN.txt` → `Sandbox_[CODE].txt`

### Step 3️⃣: Update the File Header

Update the variable names in each file:

**IG_UI_[CODE].txt:**
```lua
IG_UI_[CODE] = {
    -- Your translations here
}
```

**Sandbox_[CODE].txt:**
```lua
Sandbox_[CODE] = {
    -- Your translations here
}
```

### Step 4️⃣: Test Your Translation

1. Place your translated files in the correct folder
2. Launch Project Zomboid with your language selected
3. Check that all text appears correctly in-game
4. Verify sandbox options display properly

## 📝 What to Translate

### 🎮 IG_UI Files
- In-game UI text
- Item categories
- Context menu options
- Notifications

### ⚙️ Sandbox Files
- Sandbox option names
- Sandbox option descriptions (tooltips)
- Option categories

## 💡 Translation Tips

> [!TIP]
> - **Keep it concise** — UI space is limited
> - **Match the tone** — Keep the same casual/formal style as English
> - **Context matters** — If unsure, check how similar mods translate terms
> - **Test thoroughly** — Always test in-game before submitting

## 📤 Submitting Your Translation

**Via Pull Request:**
1. **Test** your translation in-game
2. **Fork** this repository
3. **Create** a new branch for your translation
4. **Add** your translated files
5. **Submit** a pull request

**Via Direct Submission:**
- If you prefer not to use Git, you can contact the author directly

**Please include:**
- ✅ Language name and code
- ✅ Your preferred credit notice (name/username)
- ✅ Any notes about regional variations or alternatives

---

## 📜 License & Copyright

By contributing translations to Skills Diary (unless requested otherwise via direct submission), you agree that:

- **You retain copyright** of your contributions and your credit notice.
- You grant the mod author a **perpetual, irrevocable, worldwide, royalty-free license** to use, modify, distribute, sublicense, and **relicense** your contributions under different terms
- Your contributions are provided voluntarily and without expectation of compensation

All contributions must comply with the [Project Zomboid Modding Policy](https://projectzomboid.com/blog/modding-policy/).

---

<div align="center">

**Thank you for helping make Skills Diary accessible to more players!** ❤️

[![Steam Workshop](https://img.shields.io/badge/Steam-Workshop-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=2861537047)

</div>
