# GroupDNA-WhatsApp-Analyzer
 Your WhatsApp group chat, decoded. Built with Python + NumPy only.
# GroupDNA 🧬
### *Your WhatsApp group chat, decoded.*
> "Spotify Wrapped, but for your friend group."

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NumPy](https://img.shields.io/badge/NumPy-Only-green)
![No Pandas](https://img.shields.io/badge/Pandas-Never-red)

---

## What is GroupDNA?
GroupDNA is a WhatsApp chat analytics tool that reads a raw 
chat export and produces a beautiful, formatted personality 
and activity report about your group.

Built using **only Python fundamentals + NumPy** — 
no pandas, no matplotlib, no regex.

---

## Sample Output
![GroupDNA Output](output1.png)
![GroupDNA Output](output2.png)
---

## Features
- Chat Parser — handles all edge cases
- Group Overview & Stats
- Busiest Day & Hour Analysis
- Activity Heatmap (NumPy 6×24 matrix)
- Top Words with bar chart
- Response Times & Silent Streaks
- Personality Archetype Detection (9 archetypes)

---

## Archetypes Detected
| Archetype | Detection Rule |
|-----------|---------------|
| THE SPAMMER | Avg burst > 3 consecutive msgs |
| THE GROUP MOM | Highest caring keywords |
| THE NIGHT OWL | 60%+ msgs between 23:00-04:59 |
| THE STORYTELLER | Avg words per msg > 30 |
| THE DRAMA QUEEN | 30%+ ALL CAPS messages |
| THE GHOST | Silent on 60%+ of days |
| THE PHILOSOPHER | Deep words after midnight |
| THE ASSIGNMENT ASKER | Notes/deadline keywords |
| THE OG | Nostalgia keywords |

---

## Constraints (The Whole Point)
### ✅ Allowed
- Python built-ins
- NumPy
- datetime (strptime + timedelta only)
- open() for file reading

### ❌ Forbidden
- pandas
- matplotlib / seaborn
- collections.Counter
- regex (re module)
- Any WhatsApp analyzer library

---

## 🚀 How to Run

### On Google Colab (Recommended)
1. Click here → [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1QJcMJVVthqqSUd2cgMejPL-U10cutfPO?usp=sharing)
2. Upload `hostel_bois.txt` to the session
3. Run all cells top to bottom ▶️

### On Local Machine
```bash
git clone https://github.com/YOUR_USERNAME/GroupDNA-WhatsApp-Analyzer
cd GroupDNA-WhatsApp-Analyzer
jupyter notebook GroupDNA_Shoyal_Haldar.ipynb
```

---

## 📁 Dataset
- File: `hostel_bois.txt`
- 60 days (April — May 2024)
- 3,174 messages
- 6 participants
- Synthetic dataset by The Unlox Academy

---

## 🛠️ Tech Stack
- Python 3.x
- NumPy
- datetime

---

## Author
**Shoyal Haldar**
IPEC — 2027 Batch

---

## Acknowledgements
- The Unlox Academy — for the project brief
- AI assisted cells are marked with comments in the notebook