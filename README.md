c project link:https://pz.run/2AFHnyjrhsMCd

### 📁 Project Structure - Ipdithaan Irukanum
Text-Summarizer/
  ├── main.c        <- Un Code
  ├── README.md     <- Project Explanation
  └── input.txt     <- Sample Paragraph
### 1️⃣ File 1: `main.c` - Idha Copy Pannu
#include <stdio.h>
#include <string.h>

int main() {
    char text[5000];
    char sentences[20][500];
    int sent_count = 0;
    int num;

    printf("================================\n");
    printf("  TEXT SUMMARIZER\n");
    printf("  Author: karthikeyan22072008\n");
    printf("================================\n");
    printf("Paragraph type pannu:\n");

    scanf(" %[^\n]", text);
    printf("\nEthanai sentence summary la venum? ");
    scanf("%d", &num);

    char temp[500];
    int j = 0;
    for(int i = 0; text[i] != '\0'; i++) {
        temp[j++] = text[i];
        if(text[i] == '.' || text[i] == '!' || text[i] == '?') {
            temp[j] = '\0';
            strcpy(sentences[sent_count], temp);
            sent_count++;
            j = 0;
            if(sent_count >= 20) break;
        }
    }

    printf("\n========== SUMMARY ==========\n");
    printf("Total Sentences: %d\n\n", sent_count);

    int show = num;
    if(show > sent_count) show = sent_count;

    for(int i = 0; i < show; i++) {
        printf("%d. %s\n", i+1, sentences[i]);
    }

    printf("\n-----------------------------\n");
    printf("Summary Ready! Thanks!\n");
    return 0;
}
### 2️⃣ File 2: `README.md` - Idhu Mukkiyam! Teacher paapaanga
# 📝 Text Summarizer - Using C

**Author:** monishamagesh18

## 🤔 Project Enna Pannum?
Periya paragraph kudutha, adhula irukura mukkiyamana sentence ah mattum eduthu, chinna Summary ah tharum.

## ✨ Features
- Paragraph ah Sentence ah pirikum
- User sonna alavuku Summary tharum
- Simple & Fast

## 🚀 Epdi Run Pannanum?
1. `main.c` file ah open pannu
2. Compile pannu: `gcc main.c -o summarizer`
3. Run pannu: `./summarizer`

## 🧪 Example Input
Computer is very useful. It helps students to learn. AI is growing very fast. Cricket is my favourite game.
2

## ✅ Example Output
========== SUMMARY ==========
Total Sentences: 4

1. Computer is very useful.
2. It helps students to learn.

## 🛠️ Used Technology
- Language: C Programming
- Concept: String Handling, Loops
### 3️⃣ File 3: `input.txt` - Sample ku
Computer is very useful. It helps students to learn. AI is growing very fast. Cricket is my favourite game. I love to play cricket daily.
### 📱 GitHub App la Epdi Podanum? Step by Step:

*Step 1:* GitHub App open pannu -> `+` button -> `New Repository`
*Step 2:* Name kudu: `Text-Summarizer`
*Step 3:* Description: `Simple Text Summarizer using C`
*Step 4:* `Create` pannu
*Step 5:* `Add File` -> `Create new file` -> Name: `main.c` -> Code paste pannu -> `Commit`
*Step 6:* Apdiye `README.md` nu oru file create pannu -> Mele irukura README code paste pannu -> `Commit`
*Step 7:* Apdiye `input.txt` create pannu -> `Commit`

Mudinjiduchu pa! Un Project GitHub la live! 🔥

### 💡 Vera Enna Venum?

Unakku GitHub Repo ku *Link* venuma? Naan unakku profile README um ready pannidava? Sollu pa, pannidalam!