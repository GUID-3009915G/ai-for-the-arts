# AI for the Arts

GUID: 3009915G

This portfolio focuses on how choices in computing and editing affect people's understanding of creative and cultural materials. I have selected three tasks that can demonstrate these choices. An excerpt from Shakespeare's Sonnet 18 shows how word-counting rules affect the results; and the design of Chinese paper-cutting dissemination demonstrates how the editor's judgement influences the information readers obtain from AI-assisted drafts.

## Notebooks structure

### 1. [From Python basics to analysing a poem](https://github.com/LindaGong77/ai-for-the-arts/blob/main/01_python_basis_and_poem_analysis.ipynb)

- <b>Python basics with Copilot</b><br>
Greeting exercises introduce printing, variables, user input functions and loops. It is convenient to observe how the behaviour of the program changes with each addition of a concept through the same example.

- <b>Counting words frequency in poem</b><br>
The opening lines of Shakespeare’s Sonnet 18 provide a short text for comparing dictionary-based counting with Counter. The excerpt is small enough to check by hand and shows how loops and conditionals work together in a text analysis task.

- <b>Checking how words are counted</b><br>
The example art art, Art! tests how the program handles capitalisation and punctuation. It makes the rule for treating different forms as the same word easy to inspect.

- <b>Processing parallel word frequencies and generate graphs</b><br>
The task showcase identifies four words tied for the highest frequency and displays the leading counts in a bar chart.

- <b>Reflection</b><br>
Debugging the notebook shows how imports and cell execution order affect reproducibility. The reflection also considers how choices about what counts as a word shape the final chart.

### 2. [Explore image data with Python](https://github.com/LindaGong77/ai-for-the-arts/blob/main/02_image_data_with_python.ipynb)

- <b>Loading and displaying the photograph</b><br>
The original hedgehog image from Moodle provides a visual reference for interpreting the processed version.

- <b>Checking the RGB array</b><br>
The notebook examines the image dimensions, colour channels, data type and observed values. These checks show how the image is represented numerically before any processing takes place.

- <b>Changing pixel values and comparing results</b><br>
Scaling each RGB channel value to two-thirds of its original value produces a darker image and lowers the mean RGB value by approximately 33.33%. The side-by-side images and numerical results connect a visible change to a calculation the reader can check.

- <b>Reflection</b><br>
The notebook considers how calculation precision, the choices made during display and measurement criteria affect the interpretation of results. The image comparisons help readers determine what changes have occurred in the images.

### 3. [Designing a LLM-assisted application with Chinese paper-cutting example](https://github.com/LindaGong77/ai-for-the-arts/blob/main/03_LLM_design_with_Chinese_paper-cutting.ipynb)

- <b>Application design</b><br>
An input–output table and a workflow show how users set the target audience and identify cultural details to preserve, such as a paper-cut’s region and purpose.

- <b>Explaining generation and revision</b><br>
A flowchart and an interaction table show how a trained model generates a draft and how the user’s feedback becomes part of the next request. This section explains why the revised draft still needs to be verified against its original source.

- <b>Comparing formats and editorial choices</b><br>
Illustrative drafts for a video script, an image caption and a longer post show what each format can convey. On one hand, such comparisons help to clearly identify which information should be retained when trying to reduce the length of the text. The comparison further explains which claims need to be supported by information about specific work.

- <b>Design discussion and reflection</b><br>
The caption invites newcomers to ask what a paper-cut was used for, while the video and longer post develop an answer using the available sources.

### AI tool use

Microsoft Copilot was used to explore Python programming concepts, generate code suggestions and clarify unfamiliar instructions. Follow-up questions helped develop my understanding of the code and its underlying logic. I also reviewed and modified the suggested code according to the task requirements.

### [Critical reflection on AI assistance](https://github.com/LindaGong77/ai-for-the-arts/blob/main/02_image_data_with_python.ipynb)

- This section reflects on the role of AI assistance in the portfolio (before reflection part in [Explore image data with Python](https://github.com/LindaGong77/ai-for-the-arts/blob/main/02_image_data_with_python.ipynb)).

### [References](https://github.com/LindaGong77/ai-for-the-arts/blob/main/References.md)

- The notebooks identify the sources used for the poetry, image analysis and cultural design tasks.