# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git

1. What is it?

Git is a version control system that is used to track changes in projects used by developers.

2. What is commit, push and pull

A commit is a snapshot of your project's working directory at a specific point in time, taken by a specific author.

A push is the sending of the changes that is made to the local repository based on the online version. 

A pull is the updating of the local repository based on the changes made to the online version.

3. What is clone

The clone function is used to create a copy of the repository in a new directory. 

4. What is branching

Branching is when a sperate area is created for commits to be saved that will not affect the main project. 

5. What is a pull request

A pull request is when a contributor asks a project maintainer to review code they want to add to the project. 

6. What is an Issue

An issue is a feature that allows contributors to report bugs or problems with the project. 

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

Code minification is the process of minimizing the amount of written code used in a project. This is useful because this will help to improve performance of the project and make maintaining the code easier for developers.

## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

Bootstrap is CSS framework that is used to create websites. The Bootstrap library is easy use and it is an open-source framework which means it can be edited. Bootstrap is based on the 12 grid system. 

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It would not be good to recreate this function because the function is already created and this would be a waste of development time. The ASP.NET Core Identity has this function.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

This means that the int value is nullable.  This means that the int value can be left empty. 

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers.
<p>The MVC design pattern is architectural pattern that is used to design interfaces and the structure of an application. It divides the application into three parts called Models, Views, and Controllers. The model part deals deals with the application information only which is the logic and rules for the application. The view deals with how the data is shown by the application. The controller is used to manipulate the model which helps to update the view.  Most of the work is done by the controller. </p>

2. Razor syntax, Using C# mixed with html in your Views/Pages?
<p>Razor Syntax is for adding server based code to your pages. The main goal is to add server code to previous code like html and CSS. The server will run the code first before sending the page to the browser.</p>


3. The MVVM design pattern used by Razor Pages
<p>The MVVM model can be explained using the two parts called the controllers and view models. The controllers are objects that handle all requests for a page or a function on the website. The view model that represents the data and the behaviour of that view. One main feature of the view model is that can update automatically to show changes.</p>
 
4. Explain Dependancy Injection
<p>Is design pattern in which an object or function receives other objects or functions that it depends on.</P>
