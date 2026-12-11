# Development Postmortem

## Improvement area from Iteration 2
**What we identified:** After Iteration 2, it became clear that time management was our biggest issue. In Iteration 1, we postponed migrating our SDK and Gradle versions to the ones specified in the instructions, which resulted in us not being able to run our application one hour before the deadline. In Iteration 2, we discovered a number of application-breaking bugs, and also discovered issues with our architecture diagram right before the deadline. Both iterations were submitted within 30 minutes of the deadline. Having so many last minute changes did not leave any time for a thorough inspection of the app before submission, which reduced confidence in our code.

**What changed:** For the final iteration, we decided to allocate a lot more time towards seeking out issues with the code and the documentation, so that we could resolve any issues well in advance and avoid any major last-minute changes. We did so by prioritizing implementing all of the main features at the beginning of the phase.

**Was it successful?** This approach was successful, as we finished the main features early, which allowed us to focus on bug fixes, feedback from the previous iterations, and documentation.

## What went well
Our group excelled in communication and responsiveness in this project. Throughout the entire semester, we would attend meetings twice a week, reflecting on the state of the project, planning next steps, and assigning tasks. When meeting in person was impossible, we would set up online meetings to keep on top of the assigned tasks and keep everyone informed. Aside from regularly scheduled meetings, everyone in the group was also able to respond to messages, and there was always someone to review incoming merge requests.
Our group also excelled in completion of individual tasks within a reasonable time frame. Everyone on the team was able to finish their assigned work on time, and there was never any instance where a teammate would hold the group back by failing to complete their share of assigned tasks.
Another thing the group did well was charting the scope of the project. We were able to complete all of the features planned, leaving nothing unfinished. The amount of features implemented was also well above the minimum, resulting in a feature-rich final version of the project.

## What went wrong
[a process problem, described as a system issue] Grok, elaborate
The core issue we struggled with across the project’s iterations was time management, particularly with respect to smaller, unexpected changes toward iteration deadlines. While we had strong management of features and known bugs, our final inspections before submission often revealed bugs in the project or discrepancies between the project’s documentation and the project’s code (often due to last-minute merge requests). Due to how close the final inspection was to the deadline, it was difficult to fix the issues we discovered in time. We also underestimated how long it would take to fix seemingly simple problems.

For example, during Iteration 1, we underestimated the time it would take to downgrade our project to the Gradle, AGP, and SDK versions specified in the rubric, leading us to submit our release within hours of the deadline. During Iteration 2, we discovered small bugs that we patched on the day of the deadline, and had to quickly adjust our architecture diagram because we did not realize that it was out of date before we performed the final inspection.

The core problem was our weakness in giving accurate time estimates for tasks that seemed simple on the surface, and not scheduling enough time to fix issues that surfaced after our final inspections of our code. While we had robust procedures for managing much of the project, this narrow pain point put us under significant pressure close to deadlines.

## Unexpected technical challenges
One unexpected technical challenge faced during the project was a bug that would cause a crash when loading a recipe that had an image with a large file size. The bug almost escaped our testing because we had been testing the app in the emulator using the images provided by the emulated camera app or clipart downloaded through the Chrome web browser on the emulator. The bug was only caught when we attempted to run the app on a real Android device and use the real camera to create the image. The result was an image file much larger than any file we had thought to test previously.

The result was that the app would crash when attempting to load the recipe with the large image due to the image file being larger than the maximum amount of data that can be held in an SQL Cursor on Android. The solution was to determine how large the image was before loading it and use the SQL substring method to read the byte array in smaller parts that would not exceed the data limit on the Cursor object.

## Use of techniques covered in the course
Our project utilized a variety of techniques discussed in the course to improve our team’s productivity. For example, our team exercised good version control practices, with active use of feature branches, merge requests, and mandatory code reviews by teammates to ensure that quality code was being merged in an organized manner. We also made use of frequent, small commits to ensure that code would be easy to review.

Our project also used a robust test suite including unit, integration, and UI tests to ensure confidence that our project’s code was behaving as expected. We also maintained high test coverage in our code. Our robust testing and high coverage allowed us to easily make changes and refactor our app while ensuring that the app still behaved correctly. While our heavy use of testing did not guarantee that our app was absent of bugs, it gave us some degree of confidence in the correctness of our app.

We also made use of the Builder design pattern to validate user input, throwing custom exceptions when the user entered invalid data. This allowed us to create our domain objects and trust that they existed in a valid state by validating the fields before the object could be created.
