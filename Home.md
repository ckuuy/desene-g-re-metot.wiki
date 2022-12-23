import java.util.Scanner;

public class Main {
    static int patternRule(int sayi, int derece, int dur) {
        if (sayi > 0) {
            System.out.print(sayi + " ");
            return patternRule(sayi - 5, derece - 5, dur);
        }
        if (derece <= dur) {
            System.out.print(derece + " ");
            return patternRule(sayi, derece + 5, dur);
        }
        return dur;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int sayi;
        do {
            System.out.print("Pozitif bir sayı giriniz: ");
            sayi = scanner.nextInt();
            patternRule(sayi, sayi, sayi);
            System.out.println();
        } while (sayi > 0);
    }
}