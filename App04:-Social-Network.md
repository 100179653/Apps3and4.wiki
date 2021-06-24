# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Use Case Diagram](https://github.com/100179653/Apps3and4/blob/main/Pictures/App04UCD.png)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/100179653/Apps3and4/blob/main/Pictures/App04Class.png)
## Testing (18 marks)
[Test 1](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test1)

[Test 2](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test2)

[Test 3](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test3)

[Test 4](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test4.PNG)

[Test 5](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test5.PNG)

[Test 7](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test7.PNG)

[Test 8](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test8)

[Test 9](https://github.com/100179653/Apps3and4/tree/main/Pictures/App04Test9)

## Evaluation (20 Marks)

1. There should be an option to add a user's name to the comments/likes
2. There could be an option to be an option to delete all of a user's posts
3. There could be error handling on a couple of pieces of code
4. There seems to be an issue if you put a space after a person's name that it does not seem to detect it is the same person
5. My final improvement would have to have a WebApps version for this app to make it look and function better

