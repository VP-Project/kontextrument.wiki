# **Kontextrument**

In this demonstration, I will show how to work with Kontextrument to create and modify the classic "Snake" game, a traditional choice for testing chatbots.

## Step 1: Selecting the Working Directory

[<img width="800" height="450" alt="Screenshot 2025-10-08 233354" src="https://github.com/user-attachments/assets/4cee0f9b-7d79-4ac1-aecc-13ae50d0260c" />](https://github.com/user-attachments/assets/4cee0f9b-7d79-4ac1-aecc-13ae50d0260c)

When launching the application, the first thing you need to do is select a working directory. This is the folder where we will be working. To do this, we click the "Browse for Directory..." button.

## Step 2: Creating and selecting the project folder

In the dialog box that opens, we create and select a folder for our project. I named mine "kontextrument-demo". After that, we click "Select Folder".

## Step 3: Preparing the request for the AI

[<img width="800" height="450" alt="Screenshot 2025-10-08 234214" src="https://github.com/user-attachments/assets/f15dcb88-7ba5-46bb-ac00-6d26672866a1" />](https://github.com/user-attachments/assets/f15dcb88-7ba5-46bb-ac00-6d26672866a1)

We land on the "Create Content" tab, which is intimidating in its emptiness. This is where we typically formulate our tasks for the artificial intelligence. In the "Preamble" field, we briefly describe the project as a whole in one or two sentences. In the "Appendix" field, we enter the task description.

I usually start with the word "TASK" in all caps. In the settings, we enable the inclusion of code formatting rules in the instructions so that the AI provides the response in the format we need. You can take this opportunity to check the boxes as shown in the screenshot. This configuration is suitable for use with Gemini, ChatGPT, and Claude. (Of the AIs I've tested, only Perplexity AI requires slightly different settings).

If it's difficult to formulate the first task for the AI, you can ask the same AI for help to formulate the task based on a rough explanation of the desired result.

## Step 4: Sending the request to ChatGPT

[<img width="800" height="450" alt="Screenshot 2025-10-08 234336" src="https://github.com/user-attachments/assets/9c134974-4e32-4e9f-8446-a9553b253dfa" />](https://github.com/user-attachments/assets/9c134974-4e32-4e9f-8446-a9553b253dfa)

For convenience, you can use the browser built into the application. We select the chatbot we are interested in from the bookmarks and send it the request, after copying it to the clipboard.

## Step 5: Receiving the response from the AI

[<img width="800" height="450" alt="Screenshot 2025-10-08 234350" src="https://github.com/user-attachments/assets/a1a2a45a-bd87-4a7a-b0cf-20850e3b715e" />](https://github.com/user-attachments/assets/a1a2a45a-bd87-4a7a-b0cf-20850e3b715e)

The artificial intelligence processes our request and generates a response that includes the complete project structure and the code for all necessary files (HTML, JavaScript, etc.).

## Step 6: Creating the project files

[<img width="800" height="450" alt="Screenshot 2025-10-08 234439" src="https://github.com/user-attachments/assets/4d1fd4c6-1819-4ab6-baee-c034ad13f1b2" />](https://github.com/user-attachments/assets/4d1fd4c6-1819-4ab6-baee-c034ad13f1b2)

We copy the code received from the AI and paste it into the "Apply Content" tab. In the "Output Folder" field, we put a period (.) to work in the current folder.

After clicking the "Parse & Create" button, the application automatically analyzes the AI's response and creates all the specified files and folders in our working directory.

Sometimes the AI gives a response with formatting errors, and the automatic parsing fails partially or completely. In this case, you can remind it of the formatting rules or, better yet, start a new conversation with the updated code and task formulation. For testing the parsing without making any changes, there is a "Dry run" button that will show what will happen after parsing but will not make any changes to the files on the disk.

## Step 7: Checking and running the project

[<img width="800" height="450" alt="Screenshot 2025-10-08 234852" src="https://github.com/user-attachments/assets/4824d458-0978-4bab-b5a1-1602e3f46d0d" />](https://github.com/user-attachments/assets/4824d458-0978-4bab-b5a1-1602e3f46d0d)

After applying the changes, we switch to the "Workspace" tab, where we see the complete structure of the created project. In the editor window, I opened the README.md file with launch instructions. Using the built-in terminal, you can enter the suggested command python \-m http.server 8000 to start a local web server and press "Run".

## Step 8: Testing the first version

<img width="400" height="400" alt="Screenshot 2025-10-08 234952" src="https://github.com/user-attachments/assets/fdefbe24-85c0-42b2-af0c-d59ec1b234ff" />

After starting the server, we open the game in the browser at http://localhost:8000. I was lucky, and the first version worked right away: the snake moved, ate food, and the score increased. However, when it hit the walls, it teleported to the other side of the field. This was clearly not a bug, but intended behavior. But this behavior didn't suit me, so let's ask to change it.

## Step 9: Formulating the change request

[<img width="1586" height="893" alt="Screenshot 2025-10-08 235344" src="https://github.com/user-attachments/assets/cf030b86-2bb8-44e5-83b5-eaabefc096ad" />](https://github.com/user-attachments/assets/cf030b86-2bb8-44e5-83b5-eaabefc096ad)

We return to the "Create Content" tab. For convenience, we enable the "ALL" setting for subdirectories so their contents are included in the context, and check the "Include File Tree" box. In the "Appendix" field, we add new requirements: lose the game upon hitting a wall and, for good measure, add sounds.

## Step 10: Sending the modification request

[<img width="800" height="450" alt="Screenshot 2025-10-08 235407" src="https://github.com/user-attachments/assets/381b7c67-81b7-4772-b2e3-3d23f20318dc" />](https://github.com/user-attachments/assets/381b7c67-81b7-4772-b2e3-3d23f20318dc)

We send the updated request, containing the entire project code and new instructions, to ChatGPT again. For requests formulated on the "Create Content" tab, we always create a new chat.

## Step 11: Receiving instructions for code changes

[<img width="800" height="450" alt="Screenshot 2025-10-08 235437" src="https://github.com/user-attachments/assets/4279d800-e20e-4cbf-ab17-0ae390f940a7" />](https://github.com/user-attachments/assets/4279d800-e20e-4cbf-ab17-0ae390f940a7)

In response to our request, the AI often provides not the entire code again, but only the fragments that need to be changed. It can provide entire files or use "REPLACE IN" blocks to replace specific blocks in a file. Thanks to this, the response speed and the number of tokens in them are significantly reduced.

Unfortunately, sometimes the AI tries to make very large replacements or makes mistakes in what needs to be replaced, and then the log will show an error that the replacement failed. In this case, I usually ask for the complete file that the AI was trying to change.

## Step 12: Automatically applying changes

[<img width="800" height="450" alt="Screenshot 2025-10-08 235511" src="https://github.com/user-attachments/assets/2283ff44-4cad-4cbd-a18f-819df260e66f" />](https://github.com/user-attachments/assets/2283ff44-4cad-4cbd-a18f-819df260e66f)

We copy the AI's response and paste it into the "Apply Content" tab. The logs will confirm the successful application of all changes or inform you if something went wrong.

## Step 13: Testing and debugging the second version

[<img width="665" height="450" alt="Screenshot 2025-10-08 235640" src="https://github.com/user-attachments/assets/0962b5a0-6ecf-4517-b190-2346c0f3f12a" />](https://github.com/user-attachments/assets/0962b5a0-6ecf-4517-b190-2346c0f3f12a)

We restart the game and encounter an error in the browser console: sound files not found. This demonstrates an important aspect of working with AI: it wrote the code to load the sounds, but we need the actual files.

## Step 14: Finding and adding resources

[<img width="800" height="450" alt="Screenshot 2025-10-09 000028" src="https://github.com/user-attachments/assets/89dc65c5-153c-4dd4-b4e5-e14139f6bdd2" />](https://github.com/user-attachments/assets/89dc65c5-153c-4dd4-b4e5-e14139f6bdd2)

For simplicity, we ask the AI to help us find free sound files. Seeing a link to OpenGameArt, I manually downloaded the recommended arcade sound pack from there, chose two suitable ones, and renamed them to eat.wav and gameover.wav. You have to add the files to the assets folder manually. After adding the missing files, the game started working correctly and with sounds.

<img width="665" height="450" alt="Screenshot 2025-10-09 000548" src="https://github.com/user-attachments/assets/175043f9-9448-4b4b-a8a0-a427862f0dde" />

## Step 15: Formulating the request for a main screen

[<img width="1586" height="893" alt="Screenshot 2025-10-09 000733" src="https://github.com/user-attachments/assets/8c5940ee-ffe6-4c28-a1d0-a783ae7496d8" />](https://github.com/user-attachments/assets/8c5940ee-ffe6-4c28-a1d0-a783ae7496d8)

As an example, let's try to add a start screen to the game. We return to the "Create Content" tab, and in the "Appendix", we write a new task: add a main menu with a "Play" button and the game title.

## Step 16: Generating code for the main menu

[<img width="1586" height="893" alt="Screenshot 2025-10-09 000843" src="https://github.com/user-attachments/assets/67c8378b-1576-4134-999e-1b361d82b79a" />](https://github.com/user-attachments/assets/67c8378b-1576-4134-999e-1b361d82b79a)

The AI generates code for a new scene, MenuScene.js, as well as instructions for integrating it into the main game code. It also indicates that we need a title.png image for the title.

## Step 17: Generating an image with AI

[<img width="800" height="450" alt="Screenshot 2025-10-09 001626" src="https://github.com/user-attachments/assets/57c9ef28-64e3-4249-8e53-96a3a7541dbd" />](https://github.com/user-attachments/assets/57c9ef28-64e3-4249-8e53-96a3a7541dbd)

We ask the AI to generate an image for the title based on a screenshot of the game. The AI creates a stylistically appropriate title.png image, which we save to the assets folder. In my case, on the first try, it added a "Play" button to the image, so I had to ask it to remove the button. We download the image and add it to the assets folder manually.

## Step 18: Final application of changes

As before, we copy the code and instructions from the AI to the "Apply Content" tab and automatically apply all the changes. We will get a new file, MenuScene.js, and the others will be modified.

## Step 19: The final result

<img width="666" height="450" alt="Screenshot 2025-10-09 001659" src="https://github.com/user-attachments/assets/2cfff0b7-8c16-45ea-b42d-f23e92286764" />

We run the latest version of the project. Now, when we enter the game, we are greeted by a main screen with a title and a "Play" button. After clicking the button, the game itself begins. Let's stop here for now.

## Conclusion

What I didn't cover:

* **How to set tasks in general.** It's best to always solve tasks one at a time. My example with the wall and the sounds was a bad one because it required solving two tasks at once. In practice, it's better not to do this, or to combine small tasks related to editing the same file in the code.  
* **How to add files to the context.** If you enable subdirectories, all files except binaries will be added automatically. Those you don't want to send to the chatbot (if there are many of them or they contain some secret data) can be excluded by dragging them to the disabled section (or by excluding them through the context menu).  
* **How to work with Perplexity AI** (which not long ago gave out free annual subscriptions to many lucky people). In the case of Perplexity, I needed to create a Space, in whose instructions I added formatting rules with a small system prompt explaining what I generally expect in response. In the settings, I removed the formatting instructions and the Appendix from the context. Then, I copy the context and paste it into the Perplexity chat (it often turns the pasted content into a file). After that, I go back, copy the Appendix, and paste it separately. This allows the AI not to lose either the formatting instructions or the task text in its response.  
* **Kontextrument itself was created almost entirely in Kontextrument.** So the principles of bootstrapping and "eating your own dog food" are observed.

I'm sure I've forgotten something else. I'll add more when there are questions.