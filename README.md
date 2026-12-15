import java.util.ArrayList;

class Main {
    public static void main(String[] args) {
        ArrayList<Student> stdArrList = new ArrayList<>();

        stdArrList.add(new Student("Rayan", 20251200, 10));
        stdArrList.add(new Student("Sifa", 20251300, 8.5));

        System.out.println("\tStudent Name\tStudent Roll Number\tStudent Marks");
        for (Student std : stdArrList) {
            System.out.println("\t" + std.getStudName() + "\t" + std.getStudRollNumber() + "\t" + std.getStudMarks());
        }
    }

    static void displayMenu() {
        System.out.println("\t1. Add Student");
        System.out.println("\t2. Display Students");
        System.out.println("\t3. Search Student");
        System.out.println("\t4. Exit");
    }
}
