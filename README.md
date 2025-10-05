# Ticket Reservation (Tkinter + SQLite)

A simple desktop application for creating and managing ticket reservation requests using Python's Tkinter for the GUI and SQLite for storage. New requests can be added, listed, deleted, and updated via a straightforward interface.

## Features
- **Add reservation**: Capture full name, gender, and comments.
- **List reservations**: View all records in a table view.
- **Delete reservation**: Remove a record by its ID.
- **Update reservation**: Update the comment field for a record by its ID.
- **Local SQLite database**: Data is stored in `Reservation.db` alongside the app.

## Project Structure
- **`DB_connect.py`**: Database layer using `sqlite3`. Creates table and exposes CRUD helpers (`Add`, `ListRequest`, `DeleteRecord`, `UpdateRecord`).
- **`ListRequests.py`**: Displays all reservations in a `ttk.Treeview` window (`ListTicket`).
- **`Delete_Update.py`**: Two small windows for deletion (`delete`) and updating (`Update2`).
- **`Reservation.db`**: SQLite database file (auto-created on first run if missing).

 ## Requirements
 - **Python**: 3.10+ (tested with Python 3.11)
 - **Tkinter**: Included with standard Python on most platforms (Windows/macOS). On some Linux distros you may need to install it (e.g., `sudo apt-get install python3-tk`).
 - **SQLite**: Included in Python's standard library (`sqlite3`). No external dependencies.
 
 ## Installation
 - **Install Python**: Ensure Python 3.10+ is installed.
 - **Clone the repository**:
   ```bash
   git clone https://github.com/ahmedsamir45/Booking-Desktop.git
   cd Booking-Desktop
   ```
   Alternatively, download the ZIP from GitHub and extract it.
 - **(Optional) Create a virtual environment**:
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\activate
   # macOS/Linux
   source .venv/bin/activate
   ```
 - **Dependencies**: No external packages required. On Linux, you might need Tkinter:
   ```bash
   sudo apt-get update && sudo apt-get install -y python3-tk
   ```

 ## Running
 From the project directory, run:
 ```bash
 python main.py
 ```
 On some systems you may need `python3` instead of `python`.
 
 The app will create `Reservation.db` if it does not exist and open the main window titled "Ticket reservation".

## How to Use
- **Add**
  - Enter a full name.
  - Choose a gender (Male/Female).
  - Click **Submit**. A confirmation dialog will appear if saved successfully.

- **List Res.**
  - Opens a window listing all records with columns: ID, Name, Gender, Comment.

- **Delete**
  - Opens a small window. Enter the numeric record ID and click **DELETE**.
  - A dialog will indicate success or if the ID does not exist.

- **Update**
  - Opens a window. Enter the numeric record ID and the new comment, then click **Update**.
  - A dialog will indicate success or if the ID does not exist.

- **Exit**
  - Closes the main window.

## Database Schema
- Table: `Ticket`
  - `ID` INTEGER PRIMARY KEY AUTOINCREMENT
  - `Name` TEXT
  - `Gender` TEXT
  - `Comment` TEXT

The database is created automatically by `DB_connect.py` on startup:
```sql
create table if not exists Ticket(
  ID integer primary key autoincrement,
  Name text,
  Gender text,
  comment text
)
```

## Notes & Tips
- Data is stored locally in `Reservation.db` in the project root.
- IDs are assigned automatically. Use the List view to find an ID before deleting/updating.
- This app opens separate windows for listing, deleting, and updating.

## Known Limitations / Ideas
- Basic validation only; consider validating empty names or gender selection.
- Deleting/updating by ID assumes the user knows the correct ID; integrating actions directly from the list view would improve UX.
- A single application root (`Tk`) is typically recommended; using additional `Toplevel` windows instead of new `Tk()` instances could be a refinement.
- Exporting/importing data (CSV) could be added.

## License
This project does not currently include a license. If you plan to share or reuse it, consider adding a license (e.g., MIT).
