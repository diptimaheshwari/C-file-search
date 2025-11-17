🔍 # Word Search Project (C++)
## 1. Simple Word Search

This simple C++ program counts how many times a specific word appears in a given text file. It demonstrates basic file handling, string manipulation, and case-insensitive comparison using the C++ Standard Library.

🧠 Features:
-Reads any text file from a user-specified path.
-Accepts a target word to search for.
-Counts the total number of times the word appears.
-Ignores case differences (e.g., Hello and hello are treated the same).

⚙️ How It Works:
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

💻 Code Explanation:
- toLower(string s): Converts a string to lowercase using transform().
- ifstream Myfile(path): Opens the specified file for reading.
- while(Myfile >> text): Reads words one by one from the file.
- Compares each lowercase word to the search word and increments word counter when matched.





## 2. OOP + Constructor Based Word Search

* This project is a simple C++ word search tool that:
* Reads a text file
* Converts content to lowercase (case-insensitive search)
* Finds exact word matches using stringstream
* Prints which line the word appears in
* Prints how many times it repeats in each line
* Prints total occurrences in the file
* Uses OOP + constructor for clean structure

🚀 Features
✔ 1. Case-Insensitive Search
 Both the file text and search word convert to lowercase using:
      transform(s.begin(), s.end(), s.begin(), ::tolower);

✔ 2. Exact Word Matching (not substring match)
- The program uses:
    stringstream ss(lowerText);

- This splits the line into words, so:
     Searching “he” will NOT match “the”
     Searching “apple” matches only entire word “apple”

✔ 3. Constructor-Based Execution
 Object create hote hi:
    Path input
    File open
    Search word input
    Searching start
    All inside the constructor.
    filesearch file;

✔ 4. Displays Line Number & Repetition Count
 Example output:
    found in line: 3 repeated: 2 times
    found in line: 7 repeated: 1 times
    number of times word occuring: 3

📌 How It Works
1. User enters file path
   Program opens the file using:
   ifstream Myfile(path);

2. User enters the word to search
  Word is converted to lowercase.

3. Each line is processed
  Converted to lowercase
  Passed to stringstream to extract words
  Compared with search word

4. Program prints results per line and overall total
📦 Code Structure (Simplified)
class filesearch {
private:
    string path;
    string d;

public:
    filesearch();  // constructor performs everything
};


The constructor:
   Takes input
   Reads file
   Searches word
   Prints output

There is no need for functions because everything is encapsulated.

🧪 Example Run
enter path of file: data.txt
search your word: apple
found in line: 1 repeated: 2 times
found in line: 4 repeated: 1 times
found in line: 6 repeated: 3 times
number of times word occuring: 6

