
---

## 🧩 Part I – String and Random Classes

### 1. Running `tech-support-complete`
The system simulates a technical support chatbot. Typing various issues produces random or fixed responses. Typing **“bye”** ends the program.

---

### 2. Structure of Java Class Documentation
All class documentation includes:
- **Package name**
- **Class description**
- **Constructor summary**
- **Method summary**
- **Field summary**
- **Detailed descriptions**  
These sections help developers understand a class’s functionality and usage.

---

### 3. `startsWith` Method
Two versions exist:
```java
boolean startsWith(String prefix)
boolean startsWith(String prefix, int toffset)
They test whether a string begins with the given prefix, optionally starting from a given offset.

4. Method Testing String End
java
Copy code
boolean endsWith(String suffix)
It checks whether the string ends with a given suffix.

5. Length of String
java
Copy code
int length()
Returns the number of characters in the string.

6. Method Discovery
Methods were found using the Java API search. The documentation’s alphabetical list makes it easy to locate desired methods.

7. trim Method Example
Header:

java
Copy code
public String trim()
Example:

java
Copy code
String clean = text.trim();
8. Ignore Extra Spaces for “bye”
In SupportSystem, modify input handling:

java
Copy code
if (input.trim().equals("bye")) {
    finished = true;
}
9. Ignore Case
Use toLowerCase():

java
Copy code
if (input.trim().toLowerCase().equals("bye")) {
    finished = true;
}
10. Return Type of equals
boolean

11. Use equals Instead of startsWith
Replace:

java
Copy code
if (input.startsWith("bye"))
with:

java
Copy code
if (input.equals("bye"))
12. Random Class Information
Package: java.util

Purpose: Generates pseudo-random numbers.

Constructor: new Random()

Usage: nextInt(), nextDouble(), etc.

13. Generate Random Integer (Example)
java
Copy code
Random rand = new Random();
int number = rand.nextInt();
14. Key Methods in RandomTester
java
Copy code
public void printOneRandom() {
    System.out.println(rand.nextInt());
}

public void printMultiRandom(int howMany) {
    for (int i = 0; i < howMany; i++)
        System.out.println(rand.nextInt());
}
15. nextInt(100)
Generates integers from 0 to 99.

16. Throw Dice
java
Copy code
public int throwDice() {
    return rand.nextInt(6) + 1;
}
17–18. Random getResponse (Using ArrayList)
java
Copy code
public String getResponse() {
    ArrayList<String> responses = new ArrayList<>();
    responses.add("yes");
    responses.add("no");
    responses.add("maybe");
    int index = rand.nextInt(responses.size());
    return responses.get(index);
}
19. Random 1 to Max
java
Copy code
public int randomUpTo(int max) {
    return rand.nextInt(max) + 1;
}
20. Random Between Min and Max
java
Copy code
public int randomBetween(int min, int max) {
    return rand.nextInt(max - min + 1) + min;
}
21. SecureRandom
SecureRandom (package java.security) is a cryptographically strong random generator. It is used for secure tokens and encryption because its sequence is unpredictable.

22. Random Response in Responder
java
Copy code
private ArrayList<String> responses;
private Random rand;

public Responder() {
    rand = new Random();
    responses = new ArrayList<>();
    fillResponses();
}

private void fillResponses() {
    responses.add("Have you tried restarting?");
    responses.add("Please check your settings.");
    responses.add("That sounds frustrating!");
}

public String generateResponse() {
    int index = rand.nextInt(responses.size());
    return responses.get(index);
}
23. Adding More Responses
It still works correctly, as nextInt(responses.size()) automatically adjusts to the list size.

⚙️ Part II – HashMap and HashSet Classes
24. What Is a HashMap?
A HashMap<K,V> stores key-value pairs, allowing quick lookup using keys. Keys must be unique.

25. Parameterized Methods
Methods such as put(K key, V value), get(K key), and containsKey(K key) depend on parameter types.
Both parameters could be the same type, but typically they differ.

26. Checking Entry Count
java
Copy code
map.size();
27. MapTester Example
java
Copy code
public class MapTester {
    private HashMap<String, String> phoneBook = new HashMap<>();

    public void enterNumber(String name, String number) {
        phoneBook.put(name, number);
    }

    public String lookupNumber(String name) {
        return phoneBook.get(name);
    }
}
28. Duplicate Key
The new value replaces the existing one.

29. Different Keys
Each key stores its own value; both remain.

30. Check if Key Exists
java
Copy code
if (phoneBook.containsKey("John"))
    System.out.println("Key found");
31. Missing Key
Returns null.

32. Print All Keys
java
Copy code
for (String key : phoneBook.keySet())
    System.out.println(key);
33. Use HashMap in TechSupport
The map links keywords to responses:

java
Copy code
private HashMap<String, String> responses;

private void fillResponsesMap() {
    responses.put("crash", "Try restarting your computer.");
    responses.put("slow", "Check for background apps.");
}
34. HashSet vs. ArrayList
Feature	HashSet	ArrayList
Duplicates	Not allowed	Allowed
Order	Unordered	Ordered
Access	By element	By index

35. Difference in Returned Words
HashSet returns words in no specific order; ArrayList preserves insertion order.

36. Multiple Spaces Issue
Extra spaces may create empty tokens when splitting. Use:

java
Copy code
text.trim().split("\\s+");
37. Using HashSet for Words
SupportSystem input should return a HashSet<String>.
Use:

java
Copy code
if (words.contains("bye")) finished = true;
38. Adding More Responses
Adding new entries increases system vocabulary and improves interaction.

39. Avoid Repeated Default Response
Store the last used response and regenerate if the same is selected.

40. Synonym Mapping
Map synonyms to the same response:

java
Copy code
responses.put("crash", "Try restarting.");
responses.put("freeze", responses.get("crash"));
41. Multiple Matching Words
If multiple words match, choose a more relevant response or combine messages.

42. Smart Default Responses
Use trigger words (“why”, “how”, “who”) to choose context-aware defaults.

📘 Part III – Javadoc and Documentation
43. putIfAbsent
Adds a key only if it does not already exist in the map.

44. Word Usage Count
Add a method in WordCounter:

java
Copy code
public void printWordCounts() {
    for (String w : wordCount.keySet())
        System.out.println(w + ": " + wordCount.get(w));
}
45. Skip Known Words
Filter out keys already in responseMap.

46. BlueJ Project Documentation
It is mostly accurate but sometimes incomplete (lacks private field details). Method descriptions and parameter lists are most useful.

47. Javadoc Key Symbols
Examples:
@param, @return, @author, @version
They format documentation in the generated HTML.

48. Other Javadoc Tags
Common tags include:

@see – references another class/method

@deprecated – marks outdated features

@throws – lists possible exceptions

49. Document All Classes
Use proper headers:

java
Copy code
/**
 * Generates random responses for tech support.
 * @author Ray’han Neeamuth
 * @version 1.0
 */
public class Responder { ... }
