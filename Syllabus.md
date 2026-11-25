# Course Policies

## Classroom Policies

1. Please keep this class a welcoming place by never having explicit content.
1. This class is "bell to bell" cellphone and earbud free unless it is time when you can work on your projects.
1. You are responsible to check your University-provided email regularly, since this is where I will send communications.

## Grading Policies
1. All grades are final a week after they are posted or when the final starts, whichever comes sooner.
2. I often leave comments when I grade. You are responsible to check these comments.
3. It is your responsibility to review your grade regularly.
4. Many grades are given based on the amount of time you spend out of class on this class. The expected number of hours a student spends out of class per credit hour is given [in the University Catalog](https://catalog.unomaha.edu/aboutuno/registration-to-graduation/course-information).

## Attendance Policies

1. I expect you to be in class on time. Class starts at the time indicated on the registrar's website, regardless of when I start or end taking roll.
2. I will treat your attendance like a tardy if you leave class early.
1. I will mark you absent if you miss a large part of class.
1. I will mark you absent if you attend class but blatantly do not participate in class activities when specifically asked to do so.
1. You must attend Sprint days to receive credit on that sprint day. The only exception are excused absences.

## Attendance and Grades
1. I track the number of combined unexcused tardies and unexcused absences, aka attendance violations.
1. After 2 attendance violations, you will start losing points at a rate of 20 points per additional attendance violation.
1. Per the Computer Science Department Policies, if you have four unexcused absences, you will be dropped from the class.
1. You will also automatically fail the class if you do not take the final.

## Cheating/AI

1. The cheating policy of this class is defined by the university policy on academic integrity and the Computer Science Policy of academic integrity.
   1. The instructor will post code during the semester. You are free to use this code as a reference. You can even transcribe its contents (excluding comments), but you may not copy directly in any electronic way.
1. When determining if use of AI violates academic integrity policies, I treat AI as if it were a "person". If your use of the AI would violate either of the previously mentioned policies, then the full consequences of cheating will be applied. You can see further details on the official [Student Guiding Principles Website](https://www.unomaha.edu/artificial-intelligence/guiding-principles/student-guiding-principles.php)
1. The minimum consequence for cheating is a 0 on the respective assignment. If cheating is identified during a sprint, the minimum consequence will be a 0 on that sprint's score.
   

## AI FAQ

1. How can I prompt AI so that it helps me without violating the academic integrity policy?
   - Consider explicitly stating what you want from the LLM. For example: `I am a college student in a computer science class. My code has a bug. I want you to help me identify what is wrong without changing my code or giving me the correct code. Instead, explain what is wrong and prompt me on what I can do to fix the problem.` Using this (or any prompt) doesn't guarantee that you won't get code directly from the LLM, but its a start.
   - If you are using AI inside an IDE (such as VS Code), change the prompt type from `Agent` to `Ask`. This helps the LLM know what kind of help you want.
   -  Disable inline ghost hints. In VS Code, click on the Copilot/Chat status icon in the bottom right and uncheck inline suggestions (or Next Edit Suggestions, etc.). Another way to disable this is to add the following to a file in the root of your project at `.vscode/settings.json`:
     `{
  "github.copilot.enable": {
    "*": false
  }
}`
1. I had AI contribute significantly to my code (or debugging). Afterword I studied the changes in detail and commented them. Am I still cheating? 
   1. Yes. If you asked another person to contribute to your code significantly and then studied the changes in detail and commented them, it would be cheating.
1. I had AI contribute significantly to my code (or debugging). Afterword I attributed the work to AI. Am I still cheating?
   1. Yes. If someone contributed significantly to your code (or debugging) and you attributed it to them, it would still be cheating.
1. At work I am encouraged to use AI as much as possible. Why is class different?
   1. Companies have different AI policies to produce quality products. In a classroom environment, the "product" is each student, and the best way to create a quality student is by having everyone do their own work as defined in the academic integrity policies.
1. Does this mean I can never use AI?
   1. No. It is appropriate to use the internet and other people to learn and do simple debugging. Similar use of AI is appropriate.
