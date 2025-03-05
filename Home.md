# Usability Smell Annotation Tool

## Overview
The **Usability Smell Annotation Tool** is designed to facilitate the usability smells annotation process in user interfaces. This tool enables researchers and practitioners to analyze usability issues systematically, providing an intuitive interface for labeling, categorizing, and documenting usability-related problems for each defined task.

### Features:
- Intuitive interface for usability smell annotation.
- Export functionality for usability reports.
- Support for multiple annotation sessions.

### Screenshot
![Tool Screenshot](https://github.com/flassantos/annotation-usability-smells/blob/main/docs/img/annotation_tool.png)


### How to Use
1. Load the interface to be analyzed.
   - Identify the **video ID** of the screen recording you want to analyze.
   - Append the video ID to the tool's URL using the `videoId` parameter.  
     - Example format:  
       ```
       https://your-tool-url/index.html?videoId=YOUR_VIDEO_ID
       ```
   - If needed, you can also specify additional parameters, such as `networkName`.
   - Once the URL is correctly formatted, open it in your browser to start the annotation process.

2. Identify usability smells according to the predefined categories.

3. Annotate the issues directly in the tool.
   - The interface displays the annotator's data and the user's code.
   - Below this section, the video of the interaction under evaluation would normally be shown.
   - The annotation process includes two types of usability smells:
     - **Task-level smells:** These should be marked when the annotator identifies their presence in a task.
     - **Action-level smells:** These require specifying the time of occurrence in a `minute:seconds` format. Multiple occurrences of the same smell within a single task can be recorded.

4. Export the report for further analysis.

---

## Usability Smells
For more details on the usability smells used in this tool, visit the [Usability Smells](./Usability-Smells) page.
