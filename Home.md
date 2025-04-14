# Voice Assistant: Barpsy

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [Installation](#installation)
- [Usage](#usage)
- [Commands](#commands)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction
Barpsy is a voice-activated personal assistant designed to simplify tasks such as managing notes, sending WhatsApp messages, managing contacts and calendar events, and more. Activated by the keyword "Hey Barpsy," it listens for commands and responds accordingly.

## Features
- **Voice Activation**: Activated by saying "Hey Barpsy."
- **WhatsApp Integration**: Send messages to your contacts.
- **Notes Management**: Create and read notes via voice commands.
- **Contact Management**: Add, delete, and manage contacts.
- **Calendar Events**: Create and view calendar events.
- **YouTube Integration**: Search and play videos on YouTube.
- **Google Search**: Conduct internet searches using your voice.
- **App Launcher**: Open desktop applications via voice commands.


## Installation

### Windows

There are some binaries available in the [releases page](https://github.com/HermaDC/releases)

### Built from source

### Prerequisites
Ensure the following are installed on your system:
- Python 3.7 or later
- `pip` (Python package manager)
- Internet connection for Google API-based voice recognition

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/your-repo/barpsy.git
   cd barpsy
   ```

2. Create a virtual environment (optional but recommended):
    ```bash
    python -m venv venv
    source venv/bin/activate # On Windows: venv\Scripts\activate
    ```
3. Install dependencies:
    ```bash
    pip install -r requirements.txt 
    ```
4. Run the assistant:
    ```bash
    python main.py
    ```
## Usage
### Start the Assistant: Run the script:
```bash
python main.py
```
The assistant will listen for the activation phrase "Hey Barpsy."

### Give Commands:
Speak clearly, and Barpsy will process and execute your commands.

### Stop the Assistant 
Use the command exit or goodbye to shut down Barpsy.

## Commands
Below are some of the commands you can use with Barpsy:

### General
Activation: Say "Hey Barpsy."
Exit: Say "Goodbye" or "Exit."
### WhatsApp
"Send a message."
Barpsy will ask for the recipient and the message content.
### Notes
"Create a note."
Barpsy will ask for the content of the note.
"Read the notes."
Barpsy will read all saved notes.
### Contacts
"Create a contact."
Barpsy will guide you to provide the name, phone number, and email.
"Delete a contact."
Specify the contact name to delete.
### Calendar
"Create a calendar event."
Provide the event name, date, and time.
"Read the calendar."
Barpsy will list upcoming events.
### YouTube
"Play a video on YouTube."
Barpsy will ask for the video you want to watch.
### Google Search
"Search for [topic] on Google."
Barpsy will return and read the top search results.
### Open Applications
"Open [application name]."
Launches the specified application on your system.

## Troubleshooting
- **Microphone Not Detected:** Ensure your microphone is connected and enabled.

- **Recognition Issues:** Verify your internet connection and ensure speech_recognition is installed.

- **Dependencies Missing:** Run pip install -r requirements.txt to ensure all dependencies are installed.
## Contributing
Contributions are welcome! To contribute:

- Fork the repository.
- Create a feature branch:
    ```bash
    git checkout -b feature-name
    ```
- Commit changes:
    ```bash
    git commit -m "Add feature name"
    ```
- Push to the branch:
    ```bash
    git push origin feature-name
    ```
- Open a pull request.

## License
This project is licensed under the MIT License. See the LICENSE file for details.






