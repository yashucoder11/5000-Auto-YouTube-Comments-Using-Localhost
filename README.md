# 5000-Auto-YouTube-Comments-Using-Localhost
5000 Auto YouTube Comments Using Localhost using python

Automate YouTube Video & Shorts comments using Selenium and Python on a localhost Chrome instance. 

> ⚠️ **Disclaimer:** This project is strictly for **educational purposes**. The author is not responsible for any misuse or illegal activity performed with this tool.

## 📺 Tutorial
Watch the setup guide here:https://www.youtube.com/watch?v=FVumnHy5Tzo&t=1s

*(Watch up to 3:46+ for the remaining code)*

## ⚙️ Setup & Installation

1. **Install Specific Selenium Version**  
   Latest Selenium versions will *not* work. Run:
   ```bash
   pip uninstall selenium
   pip install selenium==4.2.0
   python -c "import selenium; print(selenium.version)" # Verify it's 4.2.0

Launch Chrome in Debug Mode
Open Command Prompt in your Chrome installation folder (e.g., C:\Users\Hp\AppData\Local\Google\Chrome\Application) and run:

chrome.exe --remote-debugging-port=9222 --user-data-dir="C:\Your\Custom\Localhost\Path"

🛠️ Configuration
Before running, open video.py or shorts.py and update:

Lines 11 & 12: Change the comment text to your desired messages.

Line 19: Replace the placeholder URL with your target YouTube Video/Shorts URL.

Comment Limit: Press Ctrl + F, search for 50, and replace it with the number of comments you want per account.

python video.py   # For standard YouTube videos
# OR
python shorts.py  # For YouTube Shorts
