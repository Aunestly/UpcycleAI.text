## Project Title: UpcycleAI.text

Project Overview: The purpose of this project was to design and build a mobile application that encourages sustainability and creativity by leveraging generative AI. The app, UpcycleAI originally was meant for users to take a picture, undergo AI examination to output 10 creative upcycling projects based on uploaded common waste product. The prototype for UpcycleAI is currently under development, while UpcycleAI.text is in its final stages of development. The UpcycleAI.text app allows a user to input the name of a common waste item (e.g., "Plastic bottle," "cardboard box", etc) and receive three distinct, creative ideas for upcycling it, complete with a materials list, description, and a unique, AI-generated watercolor illustration for inspiration. This project was done with the assistance of Gemini Pro AI.

## Objective:
The overall objective of UpcycleAI was for a team of multiple two students pairs were assigned with the task to create an app that addressed a critical environmental issue. The environmental issue that we wanted to address was pollution. Team NightOwls wanted to create an app that is to be a simple, fast, and inspiring tool that helps people reduce waste by seeing the creative potential in everyday objects they might otherwise throw away reducing disposal rates by the ____________.

## Goals:
1. Build a working mobile app in MIT App Inventor that could successfully communicate with two different, powerful, third-party AI services (Google's Gemini and OpenAI's DALL-E).
2. Build a list containing a dictionary with a role and a parts key, where parts itself was another list of dictionaries, each with its own text key. This specific data structure directly mirrors how developers interact with modern conversational AI APIs.
3. Send a correctly formatted request to a sophisticated API and then receive and parse the AI's response (first with JSON, and then more robustly with text splitting | and -).
4. Take users input of common waste product. products name is then sent to Gemini AI along with request mention above.
5. Build a list containing a dictionary with a role and a parts key, where parts itself was another list of dictionaries, each with its own text key. This is a very specific data structure that directly mirrors how professional developers interact with modern conversational AI APIs.
6. Troubleshoot to avoid hidden dependencies and managed state conflicts. From UpcycleAI I re-architected the app's entire workflow to decouple the AI calls for UpcycleAI.text . By moving the image generation to a separate, user-initiated button press "Generate Image", ensured each API call was a fresh, independent event. This is a fundamental concept in robust software design.
7. Integrate app with both Google's Gemini API (for text generation) and OpenAI's DALL-E API (for image generation). Required the managment of two separate API keys, understanding two different potential error patterns, and using two different extensions in MIT App Inventor.
8. Create a diagnostic tool (the TestButton) to isolate a single point of failure. Learn to systematically remove variables (like the image, the complex prompt, etc.) to pinpoint the exact source of an error.
9. Add an AI-generated watercolor illustration to provide users with more than just text. Illustration was meant to add a "wow" factor and shift the user's perception of the waste item into something artistic and full of potential.
10. Add "Restart", "Regenerate", and "Generate Illustration" button, to give user control over the app's flow, allowing them to explore ideas at their own pace.
11. Move the final prompt from a conversational style to a direct, command-based structure with explicit formatting rules (| and ~ separators), forcing the AI to return predictable, machine-readable data and making the app more reliable.

## Methodology: Iterative and Diagnostic Development.
1. Translated a web-based logic from a complete source code (index.html, index.css, index.tsx, etc.) for a working web version of UpcycleAI. developed it into the event-driven, block-based paradigm of MIT App Inventor.
2. Used the web app as a guide, with the assistance of Gemini, quickly built a prototype in App Inventor that mimicked its structure and user interface. Attempted to implement the AI calls using the data structures seen in the original code.
3. In MIT APP Inventor Designer Components I created two main VerticalArrangement components: WelcomeLayout and ResultsLayout as "virtual screens". By programmatically changing their .Visible property in the Blocks editor (setting one to true and the other to false), showed the user exactly the right interface at the right time. to manage different UI states.
4. Gave components a clear, descriptive name such as ItemNameTextBox, AnalyzeButton, WatercolorImage, IdeasLabel, RestartButton, GenerateImageButton etc.(Using conventions: [Function][ComponentType]), like IdentifiedItem + Label.
5. On the welcome screen, used a TextBox for input because the user needs to type freely. Used its Hint property (Enter an item name...) to guide user.
6. On the results screen, used Labels to display the AI's response because this is information the user should read, not edit.
7. Grouped the final action buttons (Restart, Regenerate, Generate Illustration) inside a HorizontalArrangement at the bottom of screen and made Screen1.Scrollable.
8. Imported and used specialized tools: Notifier, Gemini, and OpenAI. The Notifier handles all pop-up dialogs. The Gemini1 and OpenAI1 extensions is intended to handle all the complex background communication with the AI servers. 
9. Started by building  treating the showWelcomeLayout and showResultsLayout procedures. This is a crucial methodology for apps with multiple "screens." Instead of duplicating code to hide and show layouts in many different places, we created a single, reliable procedure for each state.
10. Defined all necessary global variables at the top (API_KEY, currentItemName, etc.). This practice of declaring major variables upfront is fundamental for keeping track of the app's data.
11. Used the when Screen1.Initialize block to set the app's starting state by calling showWelcomeLayout, ensuring the user always starts in the correct place.
12. Started with the first user action, when AnalyzeButton.Click. to create a logical chain. The button click would call the startAnalysis procedure, which would call the AI. The AI response would trigger the RespondedToGemini event, which would then call the displayIdeas procedure to structure an event-driven program.
13. When the main app flow failed, we built a completely separate, minimal test case, "Test Button". The goal was to remove all complexity and test only one thing: the connection to the AI. 
14. When the image upload and Base64 conversion proved unreliable with the available tools, the strategic decision was made to pivot the entire apps input format. This was a major refactor to ensure UpcycleAI could still operate accordingly.
15. Upon test and troubleshooting we made the major strategic decision to refactor the entire app into the simpler, text-only UpcycleAI.text version to ensure it could still deliver the core value of the project.
16. Discovered the Gemini extension couldn't handle text and image generation requests simultaneously, re-architected the app to use two different AI services (Gemini for text, Dalle for images), triggered by separate user actions. Making the app more complex but infinitely more stable.
17. Implemented and created the startAnalysis procedure to hold the main logic, so both the AnalyzeButton and RegenerateButton could share the same code after initial analysis.

    ## Results
    
