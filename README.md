# GenericMethodExample
public class GenericMethodExample {

    // Generic method: T herhangi bir veri tipini temsil eder
    public static <T> void printArray(T[] array) {
        for (T element : array) {
            System.out.print(element + " ");
        }
        System.out.println(); // satır atlatmak için
    }

    public static void main(String[] args) {
        // Integer tipinde dizi
        Integer[] numbers = {1, 2, 3, 4, 5};

        // String tipinde dizi
        String[] words = {"Java", "Generics", "Ödev"};

        // Double tipinde dizi
        Double[] decimals = {3.14, 2.71, 1.41};

        // Metodun çağrılması
        printArray(numbers);
        printArray(words);
        printArray(decimals);
    }
}
