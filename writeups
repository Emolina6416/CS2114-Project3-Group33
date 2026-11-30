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
