# SmartTask Application Design and Development Wiki
## Introduction: The Importance of App Design
It is important to build proper design for the successful Android applications since design affects interaction with application, accessing of information and performing tasks. Proper design increases usability, productivity, accessibility and customer satisfaction. According to Babich (2018):
"You can’t create great user experience without having a proper visual hierarchy in your UI. That’s why when it comes to Android apps, the foundational elements of Material Design are grids & whitespace. You need to focus on removing all purely decorative elements and focus on what’s really important — content."
It is especially important in the case of SmartTask Employee Task Management App since it is necessary for employees and managers to quickly access assignments, deadlines, messages, company documents and etc. A comfortable interface, proper navigation, readability of text, spaces, buttons and etc. increase user friendliness of the application.
Babich (2018) also explains:
"When it comes to creating a mobile app, there no other choice than to prototype and test your design. Don’t attempt to create a perfect design right from the first attempt. In most cases, it’s simply impossible. Instead, be ready to iterate on your product. Having a great Android prototyping tool such as Mockplus can make your life easier much easier."
Therefore, testing and improving of SmartTask before the development of the application will help to identify the usability problems and avoid unnecessary costs during development.
## Understanding the Who, What, When, Where, How, and Why
* **Who:** SmartTask will be used by small business employees, supervisors, managers, and administrators. Their understanding of the responsibility involved is critical in defining the needs of the application.
* **What:** This application will be used for assignments, communication between employees, documentation, notifications, and productivity analysis.
* **When:** Employees will be able to access the application all day long to get notified of any news, assignments, and deadlines.
* **Where:** SmartTask will run on Android phones enabling the employees to access the data from different working locations.
* **How:** Android Studio, Java, XML, Firebase Authentication, Firestore, and Firebase Cloud Messaging will be used in developing the application.
* **Why:** This application will help fix disconnected communication systems, missed assignments, and ineffective information distribution.
Answers to these questions will make sure that design solutions are made according to the real business needs and not to the additional features.
## Google Conversation Design Guidelines and Their Application
As Google states, good design of the application includes both conversation and visual interfaces. The following aspects are described in the conversation design guidelines ([Google Conversation Design Guidelines](https://developers.google.com/assistant/conversation-design/welcome)):
1. **Conversation Design:** Provides for natural user and application interaction.
1. **Conversation Process:** Defines requirements, designs conversation, tests, and refines the design.
1. **User Research:** Determines the requirements, goals, and expectations of users.
1. **Personas:** Defines the target user and serves as an inspiration for design.
1. **Conversation Drafting:** Designs the way users will interact with the application.
1. **Multiple Devices:** Ensures usability across various screens and devices.
1. **Style Guide:** Keeps the consistency of the language and communication.
1. **Conversational Components:** Structures prompts, questions, and answers.
1. **Error Handling:** Assists users in recovering from their mistakes and unanticipated scenarios.
1. **Visual Components:** Utilizes cards, lists, buttons, and other interface components.
The above mentioned aspects are reflected in SmartTask by proper navigation, using of terminology, notifications and error messages. Moreover, Google recommends to use responsive interface, concise information and visual/voice interactions ([Google Interactive Canvas Guidelines](https://developers.google.com/assistant/interactivecanvas/design)).
## Wireframes, Prototyping, and Testing
Wireframe is an initial design of application screens. Before coding SmartTask, I will create wireframes for:
* **Login:** Employee Login.
* **Dashboard:** Assignment, deadline and assignment completion status.
* **Task Management:** Assignment creation and task completion.
* **Communication:** Department announcements.
* **Document Management:** Company documents.
* **Analytics:** Performance report.
I will first draw these screens and then create a prototype digitally using Justinmind or Mockplus. In keeping with Google's iterative design philosophy, I will test navigation, buttons, readibility and screen layouts before implementing the final design.
An example of combining conversational interface, visual elements, and user interaction with an application can be seen in Google's Interactive Canvas sample walkthrough. In the same way, SmartTask needs to allow important functions to be available via touch interaction and give appropriate feedback on user actions.
## Infrastructure and Conclusion
Application design needs to take into account infrastructure, security, scalability and performance. Cognizant (n.d.) highlights the importance of planning digital infrastructure for business transformation which includes cloud services, scalability and reliability. These factors justify the choice of Firebase and Google Cloud for SmartTask.
It is important to understand application design as there is more involved in the development process than just coding. User requirements, business requirements, accessibility and technology have to be considered. It is my intention to make SmartTask a reliable and secure business solution.
## References
Babich, N. (2018). The beginner's guide to Android app design. https://www.mockplus.com/blog/post/android-app-design

Google. (n.d.). Interactive Canvas design guidelines. https://developers.google.com/assistant/interactivecanvas/design

Google. (n.d.). Conversation design guidelines. https://developers.google.com/assistant/conversation-design/welcome

Google. (n.d.). Interactive Canvas sample walkthrough. https://codelabs.developers.google.com/codelabs/builder-canvas#0

Cognizant. (2022). 10 key digital infrastructure considerations. https://www.cognizant.com/en_us/insights/documents/10-key-digital-infrastructure-considerations-codex3520.pdf