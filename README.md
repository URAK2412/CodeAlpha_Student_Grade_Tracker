import java.util.Scanner;

public class StudentGradeTracker {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);

        System.out.print("Enter student name: ");
        String name = input.nextLine();

        System.out.print("How many grades do you want to enter? ");
        int count = input.nextInt();

        if (count <= 0) {
            System.out.println("Please enter at least one grade.");
            input.close();
            return;
        }

        double total = 0;

        for (int i = 1; i <= count; i++) {
            System.out.print("Enter grade " + i + " (0-100): ");
            double grade = input.nextDouble();

            while (grade < 0 || grade > 100) {
                System.out.print("Grade must be between 0 and 100. Try again: ");
                grade = input.nextDouble();
            }

            total += grade;
        }

        double average = total / count;
        String letterGrade;

        if (average >= 90) {
            letterGrade = "A";
        } else if (average >= 80) {
            letterGrade = "B";
        } else if (average >= 70) {
            letterGrade = "C";
        } else if (average >= 60) {
            letterGrade = "D";
        } else {
            letterGrade = "F";
        }

        System.out.println("\n--- Student Report ---");
        System.out.println("Name: " + name);
        System.out.printf("Average: %.2f%n", average);
        System.out.println("Letter grade: " + letterGrade);

        input.close();
    }
}
