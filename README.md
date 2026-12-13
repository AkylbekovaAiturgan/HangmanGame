# Project: Hangman Game
 
![Game Image](images/hangman.jpeg)
 
## Prepared By:
 
*(add your name here)*
 
## Contents
- [Presentation](#presentation-link)
- [Video](#video-link)
- [Description](#description)
- [Algorithm](#algorithm)
- [What I Learned](#this-is-code-i-learned-for-the-first-time)
- [Screenshots](#screenshots)
- [Tests](#tests)
- [Conclusion](#conclusion)
 
## Presentation Link
 
It is the link for my presentation: *(add the link here)*
 
## Video Link
 
It is the link for my video: *(add the link here)*
 
## Description
 
This **project** is a Hangman Game. It is written in **Java** and works in the console.
 
The computer chooses a secret word, and the player tries to guess it. The player has **5 lives**, shown as hearts ♥ ♥ ♥ ♥ ♥.
 
There are five categories. The words are saved in text files:
 
| Code | Category | File |
|------|----------|------|
| FR | Fruits | `fruits.txt` |
| VG | Vegetables | `vegetables.txt` |
| AN | Animals | `animals.txt` |
| FU | Furniture | `furniture.txt` |
| HP | Harry Potter | `harrypotter.txt` |
 
How it works:
- The player can guess one letter or the whole word.
- A wrong letter or a wrong word takes one life.
- A repeated letter does not take a life.
- Numbers and symbols are not accepted.
- **Q** ends the game. Then the program shows wins, losses and the words that were not guessed.
 
## Algorithm
 
1. Show the welcome message and ask for the player's name.
2. Show the categories and read the player's choice.
3. Read the words from the file.
4. Choose a random word.
5. Show the word as `_ _ _`, the wrong letters and the lives.
6. Read a letter or a word and check it.
7. Repeat steps 5 and 6 until the player wins or has no lives.
8. Go back to step 2. If the player chooses **Q**, show the results.
 
## This is code I learned for the first time
 
### static and final
 
```java
static final int LIVES=5;
static final int PENALTY=1;
```
 
`static` means the value belongs to the class. `final` means the value cannot change.
 
### Functions: void and return
 
```java
public static void drawHearts(int lives)
public static String chooseRandomWord(ArrayList<String> words)
```
 
A `void` function does something but returns nothing. Other functions return a result, for example a `String`.
 
### try and catch
 
```java
try{
    Scanner fileIn=new Scanner(new File(path));
}catch(FileNotFoundException e){
    System.out.println("Could not open file "+path);
}
```
 
`try` runs code that can fail. If the file is not found, `catch` shows a message and the program does not crash.
 
### Reading a file
 
```java
Scanner fileIn=new Scanner(new File(path));
while(fileIn.hasNextLine()){
    String line=fileIn.nextLine().trim().toLowerCase();
    if(line.length()>0){
        words.add(line);
    }
}
```
 
`File` points to the text file. `Scanner` reads it line by line, and each word goes into an `ArrayList`.
 
### Random
 
```java
Random random=new Random();
int index=random.nextInt(words.size());
```
 
`Random` gives a random number. The program uses it to choose a word.
 
## Screenshots
 
*(add screenshots here)*
 
## Tests
 
*(add tests here)*
 
## Conclusion
 
In this project, I made a Hangman Game in Java. I practiced loops, conditions, arrays, `ArrayList` and `String` methods. I also learned new things: functions, `static final`, `try` and `catch`, reading files and `Random`. At first, some topics were difficult for me, but now I understand them better. In the future, I want to add more categories and difficulty levels.
 
