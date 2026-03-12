#include <iostream>
#include <vector>
#include <string>

using namespace std;

class Subject {
public:
    string name;
    int credit;
    float grade;

    Subject(string n, int c, float g) {
        name = n;
        credit = c;
        grade = g;
    }
};


class Student {
public:
    string studentName;
    vector<Subject> subjects;

    Student(string name) {
        studentName = name;
    }

    void addSubject(string n, int c, float g) {
        Subject newSub(n, c, g);
        subjects.push_back(newSub);
    }

    float calculate() {
        int totalCredits = 0;
        float totalPoints = 0;
        for (size_t i = 0; i < subjects.size(); i++) {
            totalCredits += subjects[i].credit;
            totalPoints += (subjects[i].grade * subjects[i].credit);
        }

        return (totalCredits > 0) ? (totalPoints / totalCredits) : 0;
    }


    void display() {
        cout << "\nStudent: " << studentName << endl;
        cout << "Individual Course Grades:" << endl;
        for (size_t i = 0; i < subjects.size(); i++) {
            cout << "Course: " << subjects[i].name 
                 << " | Grade: " << subjects[i].grade 
                 << " | Credits: " << subjects[i].credit << endl;
        }
        float result = calculate();
        cout << "\nSemester GPA: " << result << endl;
        cout << "Overall CGPA: " << result << endl;
    }
};


int main() {
    string name;
    int count;

    cout << "Enter student name: ";
    getline(cin, name);

    cout << "Enter number of courses: ";
    cin >> count;

    Student s(name);

    for (int i = 0; i < count; i++) {
        string sName;
        int cr;
        float gr;

        cout << "\nCourse " << i + 1 << " Name: ";
        cin.ignore();
        getline(cin, sName);

        cout << "Credit Hours: ";
        cin >> cr;

        cout << "Grade: ";
        cin >> gr;

        s.addSubject(sName, cr, gr);
    }

    s.display();

    return 0;
}
