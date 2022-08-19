## Functional Properties
1. Entertainment
    1. When the application is on, the system shall place a Goose character on the screen.
    2. The system shall allow the user to customize the accessories the Goose is wearing.
    3. The system shall allow the user to interact with the Goose in the following ways:
        1. The user can feed the Goose food and the Goose will make a funny sound.
        2. The user can drag the Goose around and off the screen.
        3. The user can collect Goose eggs.
        4. The user can clean the muddy Goose footprints off the screen.
    4. The system shall interact with the user by creating windows with memes and videos.
2. Productivity
    1. The system shall prompt the user to specify and set any applications on their phone that they deem unproductive.
    2. The system shall prompt the user to enter a time limit for how much time they want to spend on unproductive applications for this day.
    3. When the set period of time is reached for the day, the Goose drags a pop-up window onto the screen indicating that time is up.
    4. If the user continues to exceed their time limit:
        1. The system shall create muddy Goose footprints on the screen.
        2. The system shall interact with the user via the Goose character by creating windows containing productivity-related motivational messages.
    5. The user can dismiss the Greedy Goose notification banner to prevent the Goose from doing 2.2.4 if the user would like to continue using unproductive applications.

## Non-functional Properties

1. Privacy: Our system will track data, such as screen time, and control access to the inputs and outputs of the user’s phone. Given the app’s functionality, the user should be able to control what applications our system has access to and what phone functionalities our application can manage.
    1. Phone access (i.e. sound, touch screen, display) should be user prompted.
    2. The app should not request permissions that it is not utilizing.
    3. The app should keep screen time data private.
2. Usability: Frustrating experiences can lead to discontinuing usage of the app. Greedy Goose must consider users’ accessibility needs and be easily terminable.
    1. A user can terminate the app in less than 3 clicks.
    2. A user can snooze the app, and the Goose shall not return for at least 5 minutes.
    3. The Goose shall not open more than 1 window every minute.
3. Complexity: The internal structure of our app’s code should be readable and organized meaning the code should be as concise as possible and object-oriented programming should be practiced, as this helps with the maintainability of a project being worked on by a group of developers.
    1. Each file must not exceed 350 lines of code.
    2. The project should not contain unused imports.
