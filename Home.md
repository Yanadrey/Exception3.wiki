package errorcourse.homework.final03;

import java.io.FileWriter;
import java.io.IOException;

public class CreateFile {

        public static void createFile(PersonData person) {
            try (FileWriter fileWriter = new FileWriter(person.getSurname() + ".txt", true)) {
                fileWriter.write(person.toString() + "\n");
            } catch (IOException e) {
                System.err.println("Ошибка записи файла.");
                throw new RuntimeException(e.getMessage());
            }
        }
    }
 14 changes: 14 additions & 0 deletions14  
[final03/FinalMain.java](https://github.com/EugeniaSkalnaya/GB_Exception_Course/commit/53a9374da26f3b9c647913427b2ed2f3f039b860#diff-62c99237047f7ee839998822cf9cf4da8e53c5fdb8909f1a37bb412254876264)
@@ -0,0 +1,14 @@
package errorcourse.homework.final03;

import java.util.Scanner;

public class FinalMain {
    public static void main(String[] args) throws Exception {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Введите фамилию, имя, отчество, дату рождения (в формате dd.mm.yyyy), номер телефона и пол(м/ж)\"");
        String input = scanner.nextLine();
        PersonData person = new PersonData(input.split("\\s"));
        CreateFile.createFile(person);

    }
}
 7 changes: 7 additions & 0 deletions7  
[final03/GenderException.java](https://github.com/EugeniaSkalnaya/GB_Exception_Course/commit/53a9374da26f3b9c647913427b2ed2f3f039b860#diff-10f2deacd07f1b183286ac261b294c54477022d81139f648ef53e1a8574cf82e)
@@ -0,0 +1,7 @@
package errorcourse.homework.final03;

    public class GenderException extends Exception {
        public GenderException() {
            super("Введены некорректные данные для значения 'пол'");
        }
    }
 67 changes: 67 additions & 0 deletions67  
[final03/PersonData.java](https://github.com/EugeniaSkalnaya/GB_Exception_Course/commit/53a9374da26f3b9c647913427b2ed2f3f039b860#diff-75a88e2803f6d330edf6e68d6598d669c85b09f8ac17d2e018babc1b09b4c954)
@@ -0,0 +1,67 @@
package errorcourse.homework.final03;


import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class PersonData {

    private String name;
    private String surname;
    private String patronymic;
    private LocalDate birthdate;
    private int phoneNumber;
    private String gender;

    public PersonData(String[] parseInput) throws Exception {
        if (parseInput.length != 6) {
            System.err.println("Введено неверное количество данных");
        }
        try {
            this.surname = parseInput[0];
            this.name = parseInput[1];
            this.patronymic = parseInput[2];
            this.birthdate = whatBirthdate(parseInput[3]);
            this.phoneNumber = whatPhonenumber(parseInput[4]);
            this.gender = whatGender(parseInput[5]);
        } catch (DateTimeParseException e) {
            System.err.println("Ошибка формата даты.");
            throw e;
        }  catch (NumberFormatException e) {
            System.err.println("Ошибка формата номера телефона.");
            throw e;
        }
    }

    private LocalDate whatBirthdate(String dateString) throws DateTimeParseException {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
        return LocalDate.parse(dateString, formatter);
    }

    private int whatPhonenumber(String phone) throws NumberFormatException {
        if (phone.length() != 7) {
            throw new NumberFormatException("Необходимо ввести 7 цифр");
        }
        return Integer.parseInt(phone);
    }

    private String whatGender(String gender) throws GenderException {
        if (!gender.equalsIgnoreCase("м") && !gender.equalsIgnoreCase("ж")) {
            throw new GenderException();
        }
        return gender;
    }

    public String getSurname() {
        return this.surname;
    }

    @Override
    public String toString() {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
        return String.format("<%s><%s><%s><%s><%s><%s>", this.surname, this.name, this.patronymic,
                this.birthdate.format(formatter),
                this.phoneNumber, this.gender);
    }
}