# Count-Consonants
Write a function to count the number of consonants in a given string.     Input: "hello" Output: 3

#include <string>
using namespace std;

int countConsonants(string str) {
    int count = 0;
    for (int i = 0; i < str.length(); i++) {
        char c = str[i];
        if (c >= 'A' && c <= 'Z') {
            c = c + 32;  // convert uppercase to lowercase
        }
        if (c >= 'a' && c <= 'z' && c != 'a' && c != 'e' && c != 'i' && c != 'o' && c != 'u') {
            count++;
        }
    }
    return count;
}
