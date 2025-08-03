import java.io.*;
import java.nio.file.*;
import java.util.*;
import java.util.regex.Pattern;

public class StudentManagementSystem {

    // ====== MODEL ======
    static class Student implements Serializable {
        private String name;
        private int rollNumber;
        private String grade;
        private String email;     // extra field to show extensibility
        private String phone;     // extra field

        public Student(String name, int rollNumber, String grade, String email, String phone) {
            this.name = name;
            this.rollNumber = rollNumber;
            this.grade = grade;
            this.email = email;
            this.phone = phone;
        }

        public String getName() { return name; }
        public int getRollNumber() { return rollNumber; }
        public String getGrade() { return grade; }
        public String getEmail() { return email; }
        public String getPhone() { return phone; }

        public void setName(String name) { this.name = name; }
        public void setGrade(String grade) { this.grade = grade; }
        public void setEmail(String email) { this.email = email; }
        public void setPhone(String phone) { this.phone = phone; }

        // CSV serialization (escape commas by wrapping with quotes)
        public String toCsv() {
            return csv(name) + "," + rollNumber + "," + csv(grade) + "," + csv(email) + "," + csv(phone);
        }

        public static Student fromCsv(String line) {
            // Very small CSV parser for 5 columns: name, roll, grade, email, phone
            List<String> cols = splitCsv(line, 5);
            if (cols.size() < 5) throw new IllegalArgumentException("Bad CSV line: " + line);
            return new Student(cols.get(0), Integer.parseInt(cols.get(1)), cols.get(2), cols.get(3), cols.get(4));
        }

        private static String csv(String s) {
            if (s == null) return "";
            if (s.contains(",") || s.contains("\"") || s.contains("\n")) {
                return "\"" + s.replace("\"", "\"\"") + "\"";
            }
            return s;
        }

        private static List<String> splitCsv(String line, int expected) {
            List<String> result = new ArrayList<>(expected);
            StringBuilder cur = new StringBuilder();
            boolean inQuotes = false;
            for (int i = 0; i < line.length(); i++) {
                char c = line.charAt(i);
                if (inQuotes) {
                    if (c == '"') {
                        if (i + 1 < line.length() && line.charAt(i + 1) == '"') {
                            cur.append('"'); i++; // escaped quote
                        } else {
                            inQuotes = false;
                        }
                    } else cur.append(c);
                } else {
                    if (c == ',') {
                        result.add(cur.toString());
                        cur.setLength(0);
                    } else if (c == '"') {
                        inQuotes = true;
                    } else cur.append(c);
                }
            }
            result.add(cur.toString());
            return result;
        }

        @Override
        public String toString() {
            return String.format("Roll: %d | Name: %s | Grade: %s | Email: %s | Phone: %s",
                    rollNumber, name, grade, email, phone);
        }
    }

    // ====== REPOSITORY / SERVICE ======
    static class SMS {
        private final Map<Integer, Student> students = new LinkedHashMap<>();
        private final Path dbPath;

        public SMS(String filePath) {
            this.dbPath = Paths.get(filePath);
        }

        public boolean addStudent(Student s) {
            if (students.containsKey(s.getRollNumber())) return false;
            students.put(s.getRollNumber(), s);
            return true;
        }

        public boolean removeStudent(int roll) {
            return students.remove(roll) != null;
        }

        public Student search(int roll) {
            return students.get(roll);
        }

        public Collection<Student> all() {
            return students.values();
        }

        public void load() {
            if (!Files.exists(dbPath)) return;
            try (BufferedReader br = Files.newBufferedReader(dbPath)) {
                String line;
                while ((line = br.readLine()) != null) {
                    line = line.trim();
                    if (line.isEmpty() || line.startsWith("#")) continue;
                    try {
                        Student s = Student.fromCsv(line);
                        students.put(s.getRollNumber(), s);
                    } catch (Exception e) {
                        System.err.println("Skipping bad line: " + line);
                    }
                }
            } catch (IOException e) {
                System.err.println("Failed to load data: " + e.getMessage());
            }
        }

        public void save() {
            try (BufferedWriter bw = Files.newBufferedWriter(dbPath)) {
                bw.write("# name,roll,grade,email,phone\n");
                for (Student s : students.values()) {
                    bw.write(s.toCsv());
                    bw.newLine();
                }
            } catch (IOException e) {
                System.err.println("Failed to save data: " + e.getMessage());
            }
        }
    }

    // ====== INPUT / VALIDATION HELPERS ======
    private static final Scanner sc = new Scanner(System.in);
    private static final Pattern EMAIL_RE = Pattern.compile("^[^@\\s]+@[^@\\s]+\\.[^@\\s]+$");
    private static final Pattern PHONE_RE = Pattern.compile("^\\+?[0-9]{7,15}$");
    private static final Pattern GRADE_RE = Pattern.compile("^(A|B|C|D|E|F|A\\+|B\\+|C\\+|D\\+|PASS|FAIL)$", Pattern.CASE_INSENSITIVE);

    private static String readNonEmpty(String prompt) {
        while (true) {
            System.out.print(prompt);
            String s = sc.nextLine().trim();
            if (!s.isEmpty()) return s;
            System.out.println("Value cannot be empty. Try again.");
        }
    }

    private static int readInt(String prompt) {
        while (true) {
            System.out.print(prompt);
            String s = sc.nextLine().trim();
            try {
                return Integer.parseInt(s);
            } catch (NumberFormatException e) {
                System.out.println("Enter a valid integer.");
            }
        }
    }

    private static String readEmail(String prompt) {
        while (true) {
            String email = readNonEmpty(prompt);
            if (EMAIL_RE.matcher(email).matches()) return email;
            System.out.println("Invalid email format.");
        }
    }

    private static String readPhone(String prompt) {
        while (true) {
            String phone = readNonEmpty(prompt);
            if (PHONE_RE.matcher(phone).matches()) return phone;
            System.out.println("Invalid phone. Use digits only, optional leading '+', 7–15 digits.");
        }
    }

    private static String readGrade(String prompt) {
        while (true) {
            String grade = readNonEmpty(prompt).toUpperCase();
            if (GRADE_RE.matcher(grade).matches()) return grade;
            System.out.println("Invalid grade. Allowed: A, B, C, D, E, F, A+, B+, C+, D+, PASS, FAIL");
        }
    }

    // ====== UI ======
    private static void menu() {
        System.out.println("\n===== Student Management System =====");
        System.out.println("1. Add student");
        System.out.println("2. Edit student");
        System.out.println("3. Remove student");
        System.out.println("4. Search student");
        System.out.println("5. Display all students");
        System.out.println("6. Save now");
        System.out.println("0. Exit");
        System.out.print("Choose: ");
    }

    private static void addStudentUI(SMS sms) {
        int roll = readInt("Roll number: ");
        if (sms.search(roll) != null) {
            System.out.println("Roll already exists!");
            return;
        }
        String name = readNonEmpty("Name: ");
        String grade = readGrade("Grade: ");
        String email = readEmail("Email: ");
        String phone = readPhone("Phone: ");
        Student s = new Student(name, roll, grade, email, phone);
        if (sms.addStudent(s)) System.out.println("Student added.");
        else System.out.println("Failed to add student (duplicate roll?).");
    }

    private static void editStudentUI(SMS sms) {
        int roll = readInt("Enter roll number to edit: ");
        Student s = sms.search(roll);
        if (s == null) {
            System.out.println("Student not found.");
            return;
        }
        System.out.println("Editing -> " + s);
        System.out.print("New name (leave empty to keep): ");
        String name = sc.nextLine().trim();
        if (!name.isEmpty()) s.setName(name);

        System.out.print("New grade (leave empty to keep): ");
        String grade = sc.nextLine().trim();
        if (!grade.isEmpty()) {
            if (GRADE_RE.matcher(grade.toUpperCase()).matches()) s.setGrade(grade.toUpperCase());
            else System.out.println("Invalid grade; keeping old.");
        }

        System.out.print("New email (leave empty to keep): ");
        String email = sc.nextLine().trim();
        if (!email.isEmpty()) {
            if (EMAIL_RE.matcher(email).matches()) s.setEmail(email);
            else System.out.println("Invalid email; keeping old.");
        }

        System.out.print("New phone (leave empty to keep): ");
        String phone = sc.nextLine().trim();
        if (!phone.isEmpty()) {
            if (PHONE_RE.matcher(phone).matches()) s.setPhone(phone);
            else System.out.println("Invalid phone; keeping old.");
        }

        System.out.println("Updated -> " + s);
    }

    private static void removeStudentUI(SMS sms) {
        int roll = readInt("Enter roll number to remove: ");
        if (sms.removeStudent(roll)) System.out.println("Removed.");
        else System.out.println("Student not found.");
    }

    private static void searchStudentUI(SMS sms) {
        int roll = readInt("Enter roll number to search: ");
        Student s = sms.search(roll);
        if (s == null) System.out.println("Student not found.");
        else System.out.println(s);
    }

    private static void displayAllUI(SMS sms) {
        Collection<Student> all = sms.all();
        if (all.isEmpty()) {
            System.out.println("No students to display.");
            return;
        }
        all.forEach(System.out::println);
    }

    public static void main(String[] args) {
        SMS sms = new SMS("students.csv");
        sms.load();
        System.out.println("Loaded " + sms.all().size() + " student(s).");

        while (true) {
            menu();
            String choice = sc.nextLine().trim();
            switch (choice) {
                case "1": addStudentUI(sms); break;
                case "2": editStudentUI(sms); break;
                case "3": removeStudentUI(sms); break;
                case "4": searchStudentUI(sms); break;
                case "5": displayAllUI(sms); break;
                case "6": sms.save(); System.out.println("Saved."); break;
                case "0":
                    sms.save();
                    System.out.println("Saved & exiting. Bye!");
                    return;
                default: System.out.println("Invalid choice.");
            }
        }
    }
}
