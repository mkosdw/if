import java.util.Scanner;

public class a {
public static void main(String[] args) {
Scanner scanner = new Scanner(System.in);

        System.out.println("Digite o 1° número");
        int numero = scanner.nextInt();

        System.out.println("Digite o 2° número");
        int numero2 = scanner.nextInt();

        if (numero > numero2) {
            System.out.println("O maior número é " + numero);
        } else if (numero2 > numero) {
            System.out.println("O maior número é " + numero2);
        } else {
            System.out.println("Os dois números são iguais!");
        }

        System.out.print("Fim do código");
        scanner.close();
    }
}

asdadadasa