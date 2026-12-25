# Multi-User Chat with Voice (Flask)

A chat system with text and voice messages, designed to help educated and uneducated people communicate.

## Features

- Registration and login
- Text messages and recorded audio
- Admins view and delete users and messages

## Built with

- Python
- Flask
- MySQL (Flask-MySQLdb)
- Bootstrap
- jQuery
- DataTables
- Chart.js

## Getting started

1. Install Python 3.
2. Clone the repository and install the packages:

   ```bash
   git clone https://github.com/code-preacher/multiuser_chat.git
   cd multiuser_chat
   pip install -r requirements.txt
   ```
3. Extract this archive into the folder that contains it. It holds the CSS, JavaScript, image or other asset files: `extract_static_folder.zip`.
4. Create a MySQL database named `multiuser` and import `sql/multiuser.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `app.py`.
6. Run it:

   ```bash
   python app.py
   ```
7. Open `http://localhost:5000`.

## Database tables

`chat`, `login`, `user`

## Project structure

| Folder | Contents |
| --- | --- |
| `sql/` | Database file |
| `templates/` | HTML templates |

## Notes

- Audio is recorded with `sounddevice` on the computer running the server, not in the visitor's browser.
