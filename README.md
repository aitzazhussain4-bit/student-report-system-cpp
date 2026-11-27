# Student Report Card System (C++)

#include <iostream>
#include<string>
using namespace std;
const int Max_students=50;
const int subjects=5;

void inputClassData(int rollno[], string names[], string subjectNames[], float marks[][subjects], int totalstudents);
void displayReport(int rollno[], string names[], string subjectNames[], float marks[][subjects], int totalstudents);
int main() 
{
    int rollno[Max_students];
    string names[Max_students];

    float marks[Max_students][subjects];
    string subjectNames[subjects]={"Discrete","English","Physics","ICT","Programming"};

    int totalstudents;

    cout<<"Enter the total number of students"<<"\n";
    cin>>totalstudents;
    while(totalstudents<1|| totalstudents>Max_students)
    {
cout<<"Invalid Number.Enter the number between 1 to 50"<<"\n";
cin>>totalstudents;
}
inputClassData(rollno, names, subjectNames, marks, totalstudents);
displayReport(rollno, names, subjectNames, marks, totalstudents);
 cout << "Setup complete for " << totalstudents << " students!" << endl;

    return 0;

}
void inputClassData(int rollno[], string names[], string subjectNames[], float marks[][subjects], int totalStudents) 
{
    for (int i = 0; i < totalStudents; i++) {
        cout << "\n--- Enter details for Student " << i + 1 << " ---" << endl;
        
        cout << "Enter Roll Number: ";
        cin >> rollno[i];   

        cout << "Enter Name: ";
        cin >> names[i];
        for (int j = 0; j < subjects; j++) {
            cout << "Enter marks for " << subjectNames[j] << ": "; 
            cin >> marks[i][j]; 
        }
    }
}
void displayReport(int rollno[], string names[], string subjectNames[], float marks[][subjects], int totalstudents)
{
for(int i=0;i<totalstudents;i++)
{
float sum=0;
cout<<rollno[i]<<"  "<<names[i]<<"\n";
for(int j=0;j<subjects;j++)
{
cout<<subjectNames[j]<<"  "<<marks[i][j]<<"\n";
sum += marks[i][j];
}
float average=sum/subjects;
cout << "Total: " << sum << " | Average: " << average << "%\n\n";

}


}


