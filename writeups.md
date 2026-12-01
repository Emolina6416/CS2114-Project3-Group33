# Individual Write-Up: Suhana Chowdhury (View)

**Group 33 | CS 2114 Project 3 | Course Waitlist and Registration**

## What changed from the spec, and why?

Most changes came from writing the code, not from the spec being wrong.

- `Node` became a private inner class of `Queue`.
- `addCredits()` and `removeCredits()` lost their `int` parameter because every class is worth 3 credits.
- We added `Queue.contains`, `Queue.findStudent` and `Course.isEnrolled`, a `getEnrolledCourses()` helper in `RegistrationController`, and a separate `Main` class.
- In my layer, the UML listed `getIntInput`, but the final `ConsoleView` has only `showMainMenu(String studentName)`, `displayMessage`, `getUserInput`, a `getStringInput` alias and `close()`. The controller's `getValidInt` does the parsing, which keeps validation out of the view.
- The admin portal added `getStudentsInOrder()` and `getQueueStudents()`.
- Testing showed that two students could share an ID, so `handleLogin` was rebuilt around `registeredStudents` and `authenticateStudent`.
- We dropped the future-semester stretch goal because it would have forced a rework of how courses are stored.

## What does "separation of concerns" mean to me now?

In Week 10 I thought of it as sorting classes into model, view and controller by what they do. Now it means every class has one reason to change, and I can name it before opening the file. `ConsoleView` changes when the screen changes, and nothing else should force an edit to it. I can build and check my piece without the other pieces existing.

## Where did keeping the model and view apart pay off?

I wrote `ConsoleView` in parallel with the model and controller, working only from the method signatures in the spec. It never imports `Course`, `Student` or `Queue`, so it was finished early and never broke when the model changed. Force add and the admin portal both needed zero edits to it, because `displayMessage(String)` was enough. The model also has no I/O, so our 57 JUnit tests run without a console.

## What did adding force add reveal about the design, and what would I draw differently?

Our prediction (model and controller change, view doesn't) was right, but it showed that my layer is thinner than the spec made it sound. The Y/N force-add prompt, the course list and the admin menus are all built as strings inside `RegistrationController` and sent through `displayMessage`. Only the A-D main menu really lives in `ConsoleView`. 
If I started over, I would give the view named methods such as `showCourseList`, `showAdminMenu` and `promptYesNo`, so the controller passes data and the view decides how it looks. That would also make the "more visually appealing menu" goal in our Next Steps a view-only change.

## Where did MVC feel like overhead, and how did I handle it?

Because the view is so thin, routing every message through `controller -> displayMessage -> println` felt like ceremony, and I wasn't sure what my part was beyond a few `println` calls. I handled it by keeping `ConsoleView` free of logic on purpose and putting my effort into the test plan and menu feedback for the controller. The cost is that menu design ended up in the controller, where a view would normally own it.

## How did my approach to GenAI shift across the three projects?

- **Project 1:** I used GenAI mostly to explain concepts and help debug, and I trusted its answers fairly quickly.
- **Project 2:** I used it to brainstorm and draft pieces of our work, and I started rewriting its output to fit our design.
- **Project 3:** I wrote `ConsoleView` without GenAI. In the spec, GenAI drafted a general list for "Where Validation Lives" and example bad inputs for the test plan. I revised them against our scope and expanded them into the full normal and bad-input list. The revision mattered: the list says an empty or "non-string" name is caught by `getValidString`, but that method only rejects empty input, so a name like `3.5` is accepted.
- **Shift:** I went from asking GenAI for answers to asking it for first drafts and then checking each item against what the code actually does.


# Individual Write-Up: Andrew Shamloo (Model)

**Group 33 | CS 2114 Project 3 | Course Waitlist and Registration**

## What changed from the spec, and why?

We removed parameters from addCredits() and removeCredits() because every course is worth three credits. We added enrollment checks by student ID to prevent duplicates, along with helper methods and a separate Main class to reduce repetition and organize the code. We also improved login handling after testing showed that different studetns could incorrectly reuse the same ID. 

## What does "separation of concerns" mean to me now?

Separation of concerns now means giving each part of the program a distinct responsibility, rather than just placing classes into model, view, and controller groups. I kept the enrollment rules, credit tracking, and queu operations separate from user input and printing. This let me test the model on its owna dn change its logic without changing the view. 

## Where did keeping the model and view apart pay off?

It paid off when we tested enrollment, credits, and queue operations without running the console interface. It also let us add and support the admin portal without changing ConsoleView, since the controller passed the results to the view. This let us work on our separate parts with fewer integration problems. 

## What did adding force add reveal about the design, and what would I draw differently?

Adding force add revealed that our model/view separation worked, but our validation was not consistent. The model's force add method can override the controller's enforcement. I would redesign this so the model owns the enrollment rules and shared limits, while the controller handles requests and the view shows the results. 

## Where did MVC feel like overhead, and how did I handle it?

It felt like overhead when simple actions like adding a course required calls across the controller, model, and view. I handled this by keeping my model methods focsued on updating data and returning results, leaving input and messages for other areas of the program. 

## How did my approach to GenAI shift across the three projects?

I shifted from using GenAI mainly for brainstomring and drafting to using it more for debugging, revising, and testing. In project 3, I used it to help draft the model and tests, then checked its suggestions against our specification and actual behavior. 

# Individual Write-Up: Emerson Molina (Controller)

**Group 33 | CS 2114 Project 3 | Course Waitlist and Registration**

## What changed from the spec, and why?

One of the biggest changes from the spec was helper methods. Methods that would make it easier and cleaner to run the program such as List<Course> getEnrolledCourses which helped with getting the courses of the students in multiple methods. In the controller the menu was cleaned up and authentication checks for students were added in order to help with making sure students didnt use repeat IDs. Parameters were also removed from addCredits() and removeCredits() since all classes are worth 3 credits there was no need to specify the credit amount being decreased. 

## What does "separation of concerns" mean to me now?

Seperation of concerns means having a system with multiple parts that each have their own concern/purpose. We had multiple pieces come together the Model, View, and Controller. Each had their seperate concern but worked towards building an overall product. 

## Where did keeping the model and view apart pay off?

It helped with working towards the end result without having to depend on each others work. The model didnt need the view to do anything it simply needed to form the behind the scenes while the View worked on the front end. These seperations allowed for work to occur at the same time wihtout needing to verify things with the other. 

## What did adding force add reveal about the design, and what would I draw differently?

The force add revealed that our predictions prior with Model and Controller changes was right but it also revealed that the Controller might have had too much in it. I think something that could have been done differently was offloading some of the work/strings that the Controller was outputting on to the View. 

## Where did MVC feel like overhead, and how did I handle it?

It felt like overhead when adding trivial methods would require a connection between the controller and model then relaying that back to the view. I think its just a design im not comfortable with and I believe that the Controller I created went beyond what it should have done in terms of the View side of things. I handled it by making careful considerations in adding different methods sometimes it would end up adding things to the model but overall sticking with what we talked about in the spec helped. 

## How did my approach to GenAI shift across the three projects?

I think I was a little more scared to use GenAI at the beginning in that it would affect my thinking but over the semester learning how to use GenAI more effectively helped in making sure that my work was efficient and clean. By the end GenAI was used to revise and ask for feedback and implementations were double checked by me and pushed through with my understanding. 