🔍 Word Frequency Counter (C++)

This simple C++ program counts how many times a specific word appears in a given text file. It demonstrates basic file handling, string manipulation, and case-insensitive comparison using the C++ Standard Library.

🧠 Features

-Reads any text file from a user-specified path.
-Accepts a target word to search for.
-Counts the total number of times the word appears.
-Ignores case differences (e.g., Hello and hello are treated the same).

⚙️ How It Works

-The program asks the user for the path of the file to read.
-It then asks for a word to search.
-It reads the file word by word and compares each (in lowercase) with the search word.
-Finally, it prints the count of occurrences.

🧩 Example
Input:
enter path of file: example.txt
search your word: Hello

example.txt contents:
Hello world! 
This is a hello message.
HELLO everyone!

Output:
3

💻 Code Explanation

toLower(string s): Converts a string to lowercase using transform().

ifstream Myfile(path): Opens the specified file for reading.

while(Myfile >> text): Reads words one by one from the file.

Compares each lowercase word to the search word and increments word counter when matched.
