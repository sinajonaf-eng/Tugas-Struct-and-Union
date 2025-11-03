#include <iostream>
#include <string>
using namespace std;

struct studentType {
    string studentFName;
    string studentLName;
    int testScore;
    char grade;
};

// Fungsi untuk menentukan grade dari nilai
char calculateGrade(int score) {
    if (score >= 90) return 'A';
    else if (score >= 80) return 'B';
    else if (score >= 70) return 'C';
    else if (score >= 60) return 'D';
    else return 'F';
}

int main() {
    const int numStudents = 20;
    studentType students[numStudents];
    int highestScore = -1;

    // Input data untuk 20 siswa
    cout << "Enter first name, last name, and test score for each student:\n";
    for (int i = 0; i < numStudents; i++) {
        cout << "Student " << i + 1 << ": ";
        cin >> students[i].studentFName >> students[i].studentLName >> students[i].testScore;

        // Tentukan grade
        students[i].grade = calculateGrade(students[i].testScore);

        // Cari nilai tertinggi
        if (students[i].testScore > highestScore) {
            highestScore = students[i].testScore;
        }
    }

    cout << "\n===== Student Results =====\n";
    for (int i = 0; i < numStudents; i++) {
        cout << students[i].studentFName << " " 
             << students[i].studentLName << " — Score: " 
             << students[i].testScore << " — Grade: " 
             << students[i].grade << endl;
    }

    cout << "\nHighest Test Score: " << highestScore << endl;
    cout << "Student(s) with the highest score:\n";
    for (int i = 0; i < numStudents; i++) {
        if (students[i].testScore == highestScore) {
            cout << students[i].studentFName << " " << students[i].studentLName << endl;
        }
    }

    return 0;
}
