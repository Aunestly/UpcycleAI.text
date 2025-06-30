## AI & Application Development | MIT App Inventor

## Project Title: UpcycleAI.text

### Project Overview:
The purpose of this project was to design and build a mobile application that encourages sustainability and creativity by leveraging generative AI. The app, UpcycleAI originally was meant for users to take a picture, undergo AI examination to output 10 creative upcycling projects based on uploaded common waste product. The prototype for UpcycleAI is currently under development, while UpcycleAI.text is in its final stages of development. 

<p>The UpcycleAI.text app allows a user to input the name of a common waste item (e.g., "Plastic bottle," "cardboard box", etc) and receive three distinct, creative ideas for upcycling it, complete with a materials list, description, and a unique, AI-generated watercolor illustration for inspiration. This project was done with the assistance of Gemini Pro AI.
## Core Technologies: 
* MIT App Inventor
* Google Gemini API
* Open AI DALL-E API

## Table of Contents:
- [Project Overview](https://github.com/Aunestly/UpcycleAI.text?tab=readme-ov-file#project-overview)
- [Objective](https://github.com/Aunestly/UpcycleAI.text/tree/main?tab=readme-ov-file#objective)
- [Goals](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#goals)
- [Methodology](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#methodology-iterative-and-diagnostic-development)
- [Results](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#results)
- [Key Findings](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#key-findings)
- [Visualizations](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#visualizations)
- [Future Work](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#future-work)
- [Individual Contributions](https://github.com/Aunestly/UpcycleAI.text/blob/main/README.md#individual-contributions)

## Objective:
The AI & App Development Bootcamp Summer 2025 Hackathon's assignment was to create a mobile app in MIT App Inventor to address a critical environmental issue as part of a two-student team project. We agreed to focus on pollution, creating an app designed to be a simple, fast, and inspiring tool, UpcycleAI was intended to help people reduce waste by seeing the creative potential in everyday objects they might otherwise throw away.

<p>To illustrate its potential impact, imagine the app becomes moderately successful with 100,000 active users. If each user is inspired to upcycle just one plastic bottle and one cardboard box per month, that would result in 200,000 items being diverted from the waste stream monthly. Scaled across the user base, this would result in 2.4 million items kept out of landfills each year.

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
9. The next portion involved building showWelcomeLayout and showResultsLayout procedures for multiple screens. Instead of duplicating code to hide and show layouts in many different places, we created a single, reliable procedure for each state.
10. Defined all necessary global variables at the top (API_KEY, currentItemName, DALLE_API_KEY) for keeping track of the app's data.
11. Used the when Screen1.Initialize block to set the app's starting state by calling showWelcomeLayout, ensuring the user always starts in the correct place.
12. Built the blocks for the first user action, when AnalyzeButton.Click. to create a logical chain. The button click calls the startAnalysis procedure, which calls the AI. The AI responsen triggers the RespondedToGemini event, which then calls the displayIdeas procedure to structure an event-driven program.
13. When the main app flow failed, we built a completely separate, minimal test case, "Test Button". The goal was to remove all complexity and test the connection to the AI. 
14. When the image upload and Base64 conversion proved unreliable with the available tools, the strategic decision was made to pivot the entire apps input format. This was a major refactor to ensure UpcycleAI could still operate accordingly.
15. Upon test and troubleshooting we made the major strategic decision to refactor the entire app into the simpler, text-only UpcycleAI.text version to ensure it could still deliver the core value of the project.
16. Discovered the Gemini extension couldn't handle text and image generation requests simultaneously, re-architected the app to use two different AI services (Gemini for text, Dalle for images), triggered by separate user actions. Making the app more complex but infinitely more stable.
17. Implemented and created the startAnalysis procedure to hold the main logic, so both the AnalyzeButton and RegenerateButton could share the same code after initial analysis.

    ## Results
1. The app acts as a tool to fundamentally change how a user perceives "waste." An empty glass jar is no longer just trash; it's a potential candle holder, a terrarium, or a spice container. This new perspective can lead to more conscious consumption habits in all areas of their life.

2. The final architecture was achieved through extensive troubleshooting and debugging. we discovered separates prompts were required for the text-generation AI call and for the image-generation AI call

3. The app successfully uses two different major AI services: Google's Gemini for generating text-based ideas and OpenAI's DALL-E for creating custom, artistic images.

4. Initially the goal was to generate three ideas, A key result of testing was the decision to request only ONE upcycling idea. This proved to be more reliable and ensured the AI could consistently provide a high-quality result in the exact format we rquested (Title|Materials|Description).

5. The app's first output is a single, detailed upcycling idea generated by Gemini, engineered to have the AI return the data in a specific format using separators | and ~. This give the results cleanly for the user with labels like "Materials:" and "Description:" and proper line breaks. The final description is also formatted as a numbered list based on "#" separators in the AI's response.

6. Improved code structure for stability and reuse by creating the startAnalysis procedure to hold the main logic. Now both the AnalyzeButton and RegenerateButton could call the same code without duplication.

7. The final design includes a clean interface that separates the delivery of text ideas from the generation of the image, giving the user control over the process with a purple "Generate Illustration" button, as well as "Restart" and "Regenerate" options.

8. The second output is a unique digital art image file generated by DALL-E. The prompt is specifically engineered to request an image in a "watercolor style," giving the app a consistent and creative aesthetic that is inspired by the upcycling idea.

9. The app helps reduce the demand for new consumer goods, thereby reducing the "pre-pollution" associated with manufacturing and transportation.

10. Dynamically leverages the vast knowledge and creative "reasoning" capabilities of the powerful Large Language Model (LLM) it's connected to (Google's Gemini).

11. Forcing the AI to access its knowledge of inputed item through the "lens" of creative upcycling, UpcycleAI.text can now actively search for connections between a unique item like a motherboard's properties and the concepts of art, decoration, and utility.

12.  UpcycleAI.text acts as a universal "creativity engine," capable of providing interesting ideas for virtually any object by relying on the AI's massive database of knowledge and ability to make creative connections based on our specific instructions.

## Key Findings:
1. The first major finding was that we had to adapt our concepts event path rather than copy code. By beginning with a blueprint from a working web application (.html, .tsx files), we initially intended on re-implementing the logic in MIT App Inventor.
   *  _However, we quickly found that a direcrt translation was impossible. The methodology for handling file uploads, API requests, and even user interface flow was fundamentally          different in a block-based mobile environment compared to a web development environment._
   
2. The longest and most frustrating challenge was the "infinite loading screen." A lot of time  was spent reviewing blocks, but the problem was discovered to be external.
   * _Apps that rely on external services, most likely points of failure are often in the setup and permissions, not always the app's internal logic. Our key finding was that a            methodical checklist for the service provider's website (checking that the API is enabled, that Billing is active, and that the API Key is correct and unrestricted) is a critical       first step in debugging._

3. Simplicity and Strictness in AI Prompts Yields Higher Reliability. Treating the AI like a creative partner with a conversational prompt led to failure. The AI would ignore our formatting rules and caused the app to crash.
   * _If structured data is needed from an AI, a forceful, direct, and simple prompt is more effective than a complex one. Switching from a json structure to Separators was more           effective. Also reducing the request from three ideas to one idea significantly increased the reliability of the AI's formatting. The lesson was to ask for the minimum required data    in the strictest possible format._
   
4. The Extension Limitation was perhaps the most important discovery. After fixing the connection and the prompt, we hit a final wall with the "Multi-modal output is not supported" error.
    * _Third-party extensions can have deep, hidden limitations. Testing proved that the specific Gemini extension used could not handle a text-generation request followed by an           image-generation request. Even when triggered by separate buttons, It had an internal "state" that got confused. The finding was that the only way to solve this was to                  architecturally decouple the tasks by using two completely separate, specialized tools: Gemini for text and OpenAI/DALL-E for images._
   
5. Isolated Testing is the Most Powerful Debugging Tool. When faced with the "infinite loading" progress wheel, the problem couldn't be solved by fixing the main code, or designer components.
   * _The only was by creating a minimal, isolated test environment (first the TestButton, then the FinalCameraTest App project). This removeed all suspicion and complexity, by testing only one thing at a time we proved that the blocks were correct and that the failure was external, which eventually led us to a solution._
   
6.  The API's Rigid Data Structure was discovered. Sending data to the Gemini API was not as simple as just providing the text and the image. A series of very specific errors key and parts errors led to this discovery. Error messages like "Each item in its contents must be a dictionary..." and "Each part must contain a ‘text’ key" were not just failures; they were the AI's way of giving us a precise blueprint.
    * _We found that the API required a deeply nested and rigid structure: A list containing a dictionary (for the conversational role), which contained a parts key, whose value was       another list of dictionaries, where every single one of those final dictionaries had to use a text key. This finding taught us that modern APIs can be extremely specific, and the       debugging process involves building the data structure to match its exact demands._
## Visualizations
<center></center>
<b>Mobile App Version: upcycleAI.text V3</b><br><br>
<img src="/upcycleai_text/IMG_1645 (1).PNG" width="200" height="390" />
<img src="/upcycleai_text/IMG_1643.PNG" width="200" height="390"/>
<img src="/upcycleai_text/IMG_1644.PNG" width="200" height="390"/>
<br>
<b>Mobile App Version: upcycleAI.text V2</b><br><br>
<img src="/upcycleai_text/Screenshot 2025-06-29 014718.png" width="200" height="390"/>
<img src="/upcycleai_text/Screenshot 2025-06-29 014936.png" width="200" height="390"/>
<img src="/upcycleai_text/Screenshot 2025-06-29 015017.png" width="200" height="390"/>
</center>
## Future Work

While the current text-based version of UpcycleAI is not yet fully functional, it represents the foundational first step toward a more ambitious goal. The primary objective on the project roadmap is to complete the app's core vision: implementing multi-modal AI to allow users to upload a photo of their waste item for instant analysis and idea generation.
<br><br>
Beyond this feature, future development will focus on deepening the user's creative experience. We plan to introduce user-driven style themes, encouraging users to request ideas that align with a specific aesthetic like "modern" or "bohemian." This personalization will extend to the AI-generated artwork, with plans for advanced prompt engineering to create higher-resolution and more stylistically consistent illustrations.
<br><br>
Finally, the user interface itself will be refined. The current text description of the upcycling ideas will be re-architected into a clear, instructional step-by-step list, making the projects easier to understand and follow, truly closing the loop from creative idea to practical execution.

## Individual Contribution
<b>UpcycleAI/UpcycleAI.text:</b> Aunesty Moreland: Application Developer/Debugger and Systems Integrator
<br>
<b>UpcycleAI:</b> Ashley Green: Application Developer


   

