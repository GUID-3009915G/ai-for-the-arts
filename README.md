# AI for the Arts

GUID: 3009915G

This portfolio focuses on how choices in computing and editing affect people's understanding of creative and cultural materials. I have selected three tasks that can demonstrate these choices. Poetry excerpts present how the rules of word frequency statistics affect the results; photos link the changes in pixel values with visible effects; and the design of Chinese paper-cutting dissemination demonstrates how the editor's judgment influences the information readers obtain from AI-assisted drafts. 

## Notebooks structure

### 1. [From Python basics to analysing a poem](https://github.com/LindaGong77/ai-for-the-arts/blob/main/01_python_basis_and_poem_analysis.ipynb)

- <b>Python basis with Copilot.</b> Introducing printing, variables, user input functions and loops through greeting phrases exercises. It is convenient to observe how the behaviour of the program changes with each addition of a concept through the same example.

- <b>Counting the frequency of words in poem.</b> The opening lines of Shakespeare’s Sonnet 18 provide a short text for comparing dictionary-based counting with Counter. The excerpt is small enough to check by hand and shows how loops and conditionals work together in a text analysis task.

- <b>Checking how words are counted.</b> The example art art, Art! tests how the program handles capitalisation and punctuation. It makes the rule for treating different forms as the same word easy to inspect.

- <b>Processing parallel word frequencies and generate graphs.</b> Find four words that are tied for the highest frequency, and then display the frequency of the top-ranked words in a bar chart. This result was chosen because reporting only one word with the highest frequency would miss other equally common words.

- <b>Reflection.</b> Debugging the notebook shows how imports and cell execution order affect reproducibility. The reflection also considers how choices about what counts as a word shape the final chart.

### 2. [Explore image data with Python](https://github.com/LindaGong77/ai-for-the-arts/blob/main/02_image_data_with_python.ipynb)

- <b>Loading and displaying the photograph.</b> The original hedgehog image from Moodle provides a visual reference for interpreting the processed version.

- <b>Checking the RGB array.</b> The notebook examines the image dimensions, colour channels, data type and observed values. And these checks show how the image is represented numerically before any processing takes place.

- <b>Changing pixel values and comparing results.</b> Scaling each RGB channel value to two-thirds of its original value produces a darker image and lowers the mean RGB value by approximately 33.33%. The side-by-side images and numerical results connect a visible change to a calculation the reader can check.

- <b>Critically reviewing AI assistance.</b> A Copilot response is checked against Matplotlib’s documentation on RGB input. This example demonstrates how a seemingly reasonable technical explanation can describe an optional numerical conversion as a necessary step.

- <b>Reflection.</b> The notebook considers how calculation precision, the choices made during display and measurement criteria affect the interpretation of results. The image comparisons help readers determine what changes have occurred in the images.

### 3. [Designing an LLM-assisted application with sharing Chinese paper-cutting example](https://github.com/LindaGong77/ai-for-the-arts/blob/main/03_LLM_design_with_Chinese_paper-cutting.ipynb)

- <b>Application design</b><br>
An input–output table and a workflow diagram show how the user supplies sources, sets the target audience and identifies essential cultural context. The choice of Chinese paper-cutting as a case study is due to the fact that the region where the works are located and their purpose can influence how readers understand them.

- <b>Explaining generation and revision</b><br>
A flowchart and an interaction table show how a trained model generates a draft and how the user’s feedback becomes part of the next request. This section explains why the revised draft still needs to be verified against its original source.

- <b>Comparing formats and editorial choices</b><br>
Illustrative drafts for a video script, an image caption and a longer post show what each format can convey. On one hand, such comparisons help to clearly identify which information should be retained when trying to reduce the length of the text. On the other hand, it further explains which claims need to be supported by information about specific work.

- <b>Design discussion and reflection</b><br>
Discussing with peers and starting the caption with a question to attract readers. And then the video shows the same work and introduces the purpose of the record with the long post, which explains the relevant cultural background. The discussion shows how the formats could work together for readers new to paper-cutting and the reflection considers how source coverage and editorial judgement affect the answer those readers receive.