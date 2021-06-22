# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

[You can add a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)
![Google Pie Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Pie%20Chart.jpg)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)

![Use Case](https://github.com/100179653/Apps3and4/blob/main/Pictures/Use%20Case%20Diagram%20for%20App03.png)

### UML: Class Diagram (16 Marks)

![Class Diagram](https://github.com/100179653/Apps3and4/blob/main/Pictures/Class%20Diagram%20for%20app03.png)

## Testing

### Example Screen Shots (36 Marks)

#### Option 1

![Option 1 Screenshot 1](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt1Scr1.PNG)

#### Option 2

![Option 2 Screenshot 1](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt2Scr1.PNG)

![Option 2 Screenshot 2](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt2Scr2.PNG)

#### Option 3

![Option 3 Screenshot 1](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt3Scr1.PNG)

#### Option 4

![Option 4 Screenshot 1](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt4Scr1.PNG)

#### Option 5

![Option 5 Screenshot 1](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03Opt5Scr1.PNG)

### Results of Unit Testing (44 Marks)

![App03 Unit Test](https://github.com/100179653/Apps3and4/blob/main/Pictures/App03UnitTest.PNG)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. The first limitation on this code is that you can only add all 10 student's marks at once
2. There is an issue sometimes with the colour of the console staying the stay colour as the heading/content
3. To improve this work, I could have added a method to make sure only 1 student's mark can be added
4. To improve this work, I could have added a method to be able to change and/or remove a student's mark
5. Another limitation is that I did not include anything below an F (like an ungraded) for students that did not hand anything in