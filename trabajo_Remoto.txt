import java.util.Scanner;

public class index {

    public static void main(String[] args) {

        Scanner jm = new Scanner(System.in);

        System.out.print("\n--- Inicio del sistema de clasificar usuarios ---");
        
        int edad;
        int nivel;
        int nota;
        int faltas;
        String matricula;

        System.out.print("\nIngrese su dad: ");
        edad = jm.nextInt();

        System.out.print("Nivel socioeconomico (1 - 6): ");
        nivel = jm.nextInt();

        System.out.print("Nota promedio (0 - 100): ");
        nota = jm.nextInt();

        System.out.print("Numero de faltas: ");
        faltas = jm.nextInt();

        jm.nextLine();

        System.out.print("Ingrese el estado de la matricula (Activa o Inactiva): ");
        matricula = jm.nextLine();

        if (matricula.equalsIgnoreCase("activa")) {

            if (nota >= 85 && faltas <5) {

                    if (nivel <= 3) {
                        System.err.print("Puede acceder a una beca. ");
                    } else {
                        System.err.print("Buen rendimiemnto, pero su nivel socioeconomico no aplica para beca. ");
                    }
                } else if (nota >= 60) {
                    System.err.print("Puede acceder a tutorias academicas. ");
                } else {
                    System.err.print("No cumple con el promedio minimo para beneficios.");
                }

                if (nivel <= 2) {
                    System.err.print("Tambien puede solicitar prestamo esducativo. ");
                }

                if (edad < 18) {
                    System.err.print("Deve presentar autorizaacion de acudiente. ");
                } 
            } else {
                System.err.print("No puede acceder a beneficios porque su matricula esta inactiva");
            }

            System.out.print("\n--- Fin del sistema de clasificar usuarios");
        }

    }
