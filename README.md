# VIGENERE-CIPHER
## EX. NO: 4
 

## IMPLEMETATION OF VIGENERE CIPHER
 

## AIM:

To implement the Vigenere Cipher substitution technique using C program.

## DESCRIPTION:

To encrypt, a table of alphabets can be used, termed a tabula recta, Vigenère square,or Vigenère table. It consists of the alphabet written out 26 times in differnt rows, each
 
alphabet shifted cyclically to the left compared to the previous alphabet, corresponding to the 26 possible Caesar ciphers. At different points in the encryption process, the cipher uses adifferent alphabet from one of the rows. The alphabet used at each point repeating keyword.depends on a Each row starts with a key letter. The remainder of the row holds the letters A to Z. Although there are 26 key rows shown, you will only use as many keys as there are unique letters in the key string, here just 5 keys, {L, E, M, O, N}. For successive letters of the message, we are going to take successive letters of the key string, and encipher each message letter using its corresponding key row. Choose the next letter of the key, go along that row to find the column heading that	atches the message character; the letter at the intersection of
[key-row, msg-col] is the enciphered letter.


## ALGORITHM:

STEP-1: Arrange the alphabets in row and column of a 26*26 matrix.

STEP-2: Circulate the alphabets in each row to position left such that the first letter is attached to last.

STEP-3: Repeat this process for all 26 rows and construct the final key matrix.

STEP-4: The keyword and the plain text is read from the user.

STEP-5: The characters in the keyword are repeated sequentially so as to match with that of the plain text.

STEP-6: Pick the first letter of the plain text and that of the keyword as the row indices and column indices respectively.

STEP-7: The junction character where these two meet forms the cipher character.

STEP-8: Repeat the above steps to generate the entire cipher text.


## PROGRAM

```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX 100

// Function to generate the Vigenere Square (Tabula Recta)
void generateVigenereSquare(char square[26][26]) {
    for (int i = 0; i < 26; i++) {
        for (int j = 0; j < 26; j++) {
            square[i][j] = ((i + j) % 26) + 'A';
        }
    }
}

// Function to convert string to uppercase and remove spaces/non-alphabetic characters
void cleanString(char *src, char *dest) {
    int j = 0;
    for (int i = 0; src[i] != '\0'; i++) {
        if (isalpha(src[i])) {
            dest[j++] = toupper(src[i]);
        }
    }
    dest[j] = '\0';
}

// Function to generate the repeated keyword matching the plaintext length
void generateKey(char *plainText, char *keyword, char *key) {
    int pLen = strlen(plainText);
    int kLen = strlen(keyword);
    int i, j;

    for (i = 0, j = 0; i < pLen; i++, j++) {
        if (j == kLen) {
            j = 0;
        }
        key[i] = keyword[j];
    }
    key[i] = '\0';
}

// Function to encrypt the plaintext
void encrypt(char *plainText, char *key, char *cipherText, char square[26][26]) {
    int len = strlen(plainText);
    for (int i = 0; i < len; i++) {
        int row = key[i] - 'A';
        int col = plainText[i] - 'A';
        cipherText[i] = square[row][col];
    }
    cipherText[len] = '\0';
}

// Function to decrypt the ciphertext
void decrypt(char *cipherText, char *key, char *decryptedText, char square[26][26]) {
    int len = strlen(cipherText);
    for (int i = 0; i < len; i++) {
        int row = key[i] - 'A';
        int col = 0;
        // Find the column where the ciphertext matches in the key row
        for (int j = 0; j < 26; j++) {
            if (square[row][j] == cipherText[i]) {
                col = j;
                break;
            }
        }
        decryptedText[i] = col + 'A';
    }
    decryptedText[len] = '\0';
}

int main() {
    char square[26][26];
    char rawPlain[MAX], rawKeyword[MAX];
    char plainText[MAX], keyword[MAX], key[MAX];
    char cipherText[MAX], decryptedText[MAX];

    // Step 1-3: Generate the 26x26 Vigenere matrix
    generateVigenereSquare(square);

    // Step 4: Read plaintext and keyword from the user
    printf("--- VIGENERE CIPHER IMPLEMENTATION ---\n");
    printf("Enter Plain Text: ");
    fgets(rawPlain, sizeof(rawPlain), stdin);
    // Remove newline character if present
    rawPlain[strcspn(rawPlain, "\n")] = 0;

    printf("Enter Keyword: ");
    fgets(rawKeyword, sizeof(rawKeyword), stdin);
    rawKeyword[strcspn(rawKeyword, "\n")] = 0;

    // Clean strings (convert to uppercase, filter letters only)
    cleanString(rawPlain, plainText);
    cleanString(rawKeyword, keyword);

    if (strlen(keyword) == 0 || strlen(plainText) == 0) {
        printf("Error: Plaintext and keyword must contain alphabetic characters.\n");
        return 1;
    }

    // Step 5: Repeat the keyword to match the plaintext length
    generateKey(plainText, keyword, key);

    printf("\nProcessed Plain Text : %s\n", plainText);
    printf("Generated Key Stream : %s\n", key);

    // Step 6-8: Encrypt the text using table intersection
    encrypt(plainText, key, cipherText, square);
    printf("Cipher Text          : %s\n", cipherText);

    // Decrypt the text back to verify
    decrypt(cipherText, key, decryptedText, square);
    printf("Decrypted Text       : %s\n", decryptedText);

    return 0;
}
```

## OUTPUT

<img width="559" height="305" alt="image" src="https://github.com/user-attachments/assets/1992a14b-be22-4fb8-aa1d-bf60fc37c6af" />


## RESULT

Thus we were able to implement the Vigenere Cipher substitution technique using C program.
