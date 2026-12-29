# CerbIDE
CerbIDE - IDE for Cerberus X

Available for Windows, MacOS and Linux

DOWNLOAD LINK
https://github.com/bosh77/CerbIDE/releases/tag/cerberus

# CerbIDE v2026-12-24 - What's new

Changes since the late August release (v2026-08-25).

## New features

**Find & Replace**
- **Previous** button (Shift+F3), alongside Find Next (F3).
- **Match case** and **Whole word** options.
- Shows the current position and the total: "Line 12 - 3 of 27".
- Replace All reports how many replacements it made.
- The Find and Replace fields keep their own Undo/Redo when you go back to the editor.

**Find in project (Ctrl+Shift+F)**
- Searches the main program, its imported files (native ones too), the project folder and the files in the solution. Cerberus system modules are excluded.
- In open files it also searches text you have not saved yet.
- Results appear in a window: click one to open the file at the right line.

**Go to line (Ctrl+G)**
- Shows the valid line range and warns you if the number is wrong.

**Native compiler errors**
- C++ and Java build errors now appear in the Error List, not just in the console.
- When possible, the error takes you to the original native file instead of the generated `main.cpp`.
- Linker errors are recognized too: undefined symbols and missing libraries.

**"Project Files" column**
- Lists the files in the solution folder or, with no solution open, in the active file's folder.

**Code hints** (View menu, off by default)
- **Underline unresolved names**: underlines names that do not appear to be declared.
- **Dim unused routines**: dims functions and methods that are never used.

**Editor**
- Dedicated syntax coloring for C/C++ and Java files.
- In `For ... Eachin` loops the variable's type is worked out from the collection, so its fields and methods get the right color.
- New toolbar icons.
- The dark theme is now the default on Linux.

## Speed

**Parser**: time to re-analyze a file after an edit (Windows 64-bit, test files).

| Lines | Before | Now |
|---:|---:|---:|
| 600 | 125 ms | 11 ms |
| 3,000 | 897 ms | 23 ms |
| 12,000 | 11.8 s | 0.07 s |

**Editor**
- First character typed in a 50,000-line file: from about 3 seconds to under 0.1.
- Typing, deleting and Undo stay smooth even in 50,000-line files.
- Much faster autocomplete in files with thousands of declarations.
- Lighter text drawing.

## Bug fixes

- **Parser crash** when the Cerberus path was empty or wrong, for example on first launch. A message is now shown and the parser keeps running.
- **Parser stopping while typing**: incomplete or wrong code, such as `New` with an unknown name, an unfinished `For ... Eachin` or a `#Rem` not closed yet, could stop it. Syntax coloring and suggestions disappeared until F8 was pressed.
- **Automatic parser restart**: if it stops, or does not answer for 90 seconds, the IDE restarts it at the next edit.
- **False follow-up errors**: a single error in your own code could make other, non-existent ones appear inside the Cerberus modules.
- **Files that no longer exist** in a solution: their tab blocked syntax coloring and the function list ("Invalid source file"). It is now closed on opening. If all the files are missing, the tabs are left as they were.
- **F12 on comments and strings** could freeze the IDE for 5-6 seconds in very large files. F12 on a name that does not exist is faster too: from about 5.5 to 1.4 seconds.
- **Autocomplete in native files** changed C++ words (`return` became `Return`), so the file no longer compiled. It is now disabled in those files.
- **Error List** showed only one error at a time. It now shows as many as fit.
- **Last character of a file** was ignored by the parser when there was no final line break.
- **Horizontal scrollbar**: the handle could disappear when there was nothing to scroll, and its clickable area did not match what was drawn.


<img width="947" height="596" alt="image" src="https://github.com/user-attachments/assets/1b71b1f3-f086-45e4-8fd5-5029d9f90b97" />


