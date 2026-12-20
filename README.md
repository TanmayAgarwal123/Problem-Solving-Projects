# Problem-Solving Projects

A collection of small tools, each built to remove one specific everyday annoyance. Every folder is one project and starts from a one-line "Problem Solved" statement. Some are finished, working tools; others are ideas that so far have only their problem statement written down.

## Projects

### Built

| Project | Problem it solves | Stack |
|---|---|---|
| [`Intelligent_File_Organizer_2/`](Intelligent_File_Organizer_2) | A messy Downloads folder. Sorts files into folders by type, finds duplicates and near-duplicates, can run on a schedule, and reports what it did | Python, PyQt5, SQLite, scikit-learn, TensorFlow, OpenCV |
| [`WhatsApp Bulk Messaging/`](WhatsApp%20Bulk%20Messaging) | Sending the same personalised message to many contacts by hand. Reads contacts from a CSV, personalises each message, paces the sends, tracks delivery and schedules follow-ups | Python, Selenium (WhatsApp Web) |
| [`linkedin-message-personalizer/`](linkedin-message-personalizer) | Writing a fresh connection note for every profile. A Chrome extension that reads the profile you are viewing and drafts a personalised message | JavaScript, Chrome Extension Manifest V3 |
| [`QR-Code-Generator/`](QR-Code-Generator) | Needing a quick QR code. A single-page generator | HTML, JavaScript |

### Planned (problem statement only)

| Project | Problem it solves |
|---|---|
| `AI-Powered Cover Letter Generator/` | Saves time by generating tailored cover letters for each job |
| `Bulk LinkedIn Message Personalizer/` | Sends customised networking messages, manually or through a Chrome plug-in |
| `Chrome History Analyzer/` | Shows where your time goes online and helps you manage it |
| `Expense Tracker with SMS Parsing/` | Tracks expenses automatically from bank SMS messages |
| `Focus Mode Website Blocker/` | Blocks distracting websites during work hours |
| `Networking Manager/` | Organises professional contacts with context and reminders |
| `Smart Invoice Generator/` | Generates invoices automatically for freelancers or businesses |

## Project details

### Intelligent File Organizer 2.0

```
Intelligent_File_Organizer_2/
  main.py              entry point
  config.json          folder rules, duplicate threshold, organisation mode
  find_files.py        locate files that were moved
  restore_files.py     put organised files back
  src/core/            organizer.py, duplicates.py, scheduler.py
  src/ai/              classifier.py, clustering.py
  src/gui/             main_window.py (PyQt5)
  src/utils/           analytics.py, file_utils.py
```

`config.json` maps file extensions to folders (documents, images, videos, audio, archives, code, spreadsheets, presentations, ebooks, executables), sets size categories, and switches the optional features on or off: AI classification, content analysis, clustering of similar files, and the minimum similarity for duplicates (0.85 by default). Moves are logged so they can be undone with `restore_files.py`, and run statistics are kept in a SQLite database.

```bash
cd Intelligent_File_Organizer_2
python -m venv venv && venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Scheduling uses Windows Task Scheduler, so the tool targets Windows. It has its own [README](Intelligent_File_Organizer_2/README.md).

### WhatsApp Bulk Messaging

`main.py` is the full application and `main_simple.py` / `simple_whatsapp.py` are a minimal version. Supporting modules: `whatsapp_automation.py` (drives WhatsApp Web), `ai_engine.py` (message personalisation and response analysis), `delivery_confirmation.py`, `follow_up_system.py`, `event_trigger.py`, and `chrome_diagnostic.py` / `test_*.py` for checking the browser set-up. Contacts are read from a CSV with `Name,Phone` columns. Full instructions are in its [readme](WhatsApp%20Bulk%20Messaging/readme.md).

Use it only for people who have agreed to hear from you; bulk unsolicited messaging breaks WhatsApp's terms and can get a number banned.

### LinkedIn AI Message Personalizer

A Manifest V3 extension with `content.js` (reads the open profile), `ai-processor.js` (builds the message), `popup.html` / `popup.js` (the UI) and `background.js`. It uses the `storage`, `activeTab` and `scripting` permissions. To try it: open `chrome://extensions`, turn on Developer mode, choose **Load unpacked**, and select the `linkedin-message-personalizer` folder. Messages are drafted for you to review and send yourself.

## Getting the code

```bash
git clone https://github.com/TanmayAgarwal123/Problem-Solving-Projects.git
```

Each project is independent: change into its folder and follow its own instructions.
