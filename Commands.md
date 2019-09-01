# Commands That BookMenus Adds Into the Game
### Book
'/book' Is the base command of the mod. Upon use, it lists all of the available commands with a short description of them.
- '/book open <book>' opens the selected saved book from its file. 
- '/book save <book> [-o]' saves the held book to a file under the given name.
  - If you are saving the book to a file name that is already taken, you can add the flag '-o' to the command to overwrite the file.
- '/book copy <book>' gives you a copy of the selected book as an item.
- '/book send <player> <book> sends the selected book from its file to the target players screen.
- '/book print [book]' - prints a held book, line for line, to the user's chat.
  - You can add a book name from a file to print that book to the user's chat instead.
- '/book openheld' opens a held book to your screen like it was from a file to see what it will look like when saved.
- '/book serialize' serializes any color codes and formatting within a held book.
  - Does not work on book and quills, only written books.
