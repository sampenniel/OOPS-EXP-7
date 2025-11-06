# OOPS-EXP-7
import java.util.Scanner;

// Custom Exception for Invalid Employee Name
class NameException extends Exception {
    public NameException(String message) {
        super(message);
    }
}

// Custom Exception for Invalid Employee Age
class AgeException extends Exception {
    public AgeException(String message) {
        super(message);
    }
}

// Employee class
class Employee {
    private String name;
    private int age;
    private double salary;

    public Employee(String name, int age, double salary) throws NameException, AgeException {
        if (isNumeric(name)) {
            throw new NameException("NameException: Employee name cannot be a number.");
        }
        if (age > 50) {
            throw new AgeException("AgeException: Employee age cannot be greater than 50.");
        }
        this.name = name;
        this.age = age;
        this.salary = salary;
    }

    private boolean isNumeric(String str) {
        try {
            Double.parseDouble(str);
            return true;
        } catch (NumberFormatException e) {
            return false;
        }
    }

    public void displayDetails() {
        System.out.println("\nEmployee Details:");
        System.out.println("Name: " + name);
        System.out.println("Age : " + age);
        System.out.println("Salary: " + salary);
    }
}

// Main Class
public class EmployeeApp {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        try {
            System.out.println("----- Employee Details Entry -----");
            System.out.print("Enter employee name: ");
            String name = sc.nextLine();

            System.out.print("Enter employee age: ");
            int age = sc.nextInt();

            System.out.print("Enter employee salary: ");
            double salary = sc.nextDouble();

            try {
                Employee emp = new Employee(name, age, salary);
                System.out.println("\nEmployee object created successfully!");
                emp.displayDetails();
            } catch (NameException | AgeException e) {
                System.out.println(e.getMessage());
            }

        } finally {
            sc.close();
        }
    }
}
