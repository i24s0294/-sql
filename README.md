# -sql
CREATE TABLE Faculty (
    Faculty_Name VARCHAR(100) PRIMARY KEY,
    Dean_Name VARCHAR(100) NOT NULL
);


CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Full_Name VARCHAR(100) NOT NULL,
    Group_Number VARCHAR(10) NOT NULL,
    Faculty_Name VARCHAR(100),
    FOREIGN KEY (Faculty_Name) REFERENCES Faculty(Faculty_Name)
);

INSERT INTO Faculty (Faculty_Name, Dean_Name) VALUES
('ИВТ', 'Петров П.П.'),
('Экономика', 'Павлова О.И.');

INSERT INTO Student (Student_ID, Full_Name, Group_Number, Faculty_Name) VALUES
(1, 'Иванов А.А.', '101', 'ИВТ'),
(2, 'Сидорова Б.Б.', '102', 'Экономика'),
(3, 'Кузнецов В.В.', '101', 'ИВТ');
