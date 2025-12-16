# data-str
ds
public class FiveLetterWords {

    public static void main(String[] args) {
        System.out.println("Bekzat ***");

        String[] words = StdIn.readAllStrings();

        System.out.println("Total number of words: " + words.length);

        int count = 0;
        for (String word : words) {
            if (word.length() == 5) {
                count++;
            }
        }
        System.out.println("Number of five-letter words: " + count);

        String[] fiveLetterWords = new String[count];
        int index = 0;
        for (String word : words) {
            if (word.length() == 5) {
                fiveLetterWords[index++] = word.toLowerCase();
            }
        }

        System.out.println("Five-letter words starting with a vowel:");
        for (String word : fiveLetterWords) {
            char ch = word.charAt(0);
            if (ch == 'a' || ch == 'e' || ch == 'i' || ch == 'o' || ch == 'u') {
                System.out.println(word);
            }
        }

        Arrays.sort(fiveLetterWords);
        System.out.println("Alphabetically first five-letter word: " + fiveLetterWords[0]);
        System.out.println("Alphabetically last five-letter word: " + fiveLetterWords[fiveLetterWords.length - 1]);
    }
}
