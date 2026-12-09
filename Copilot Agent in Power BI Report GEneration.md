# Prompts for Copilot agent in Power BI


<table style="width:100%; border-collapse:collapse; text-align:center;">
  <tr>
    <td style="padding:12px; border:1px solid #d0d7de;">
      <a href="https://github.com/SammyKrosoft/Copilot-Prompts-for-Activity-Reports/blob/main/README.md">
        📘 Full Walkthrough
      </a>
    </td>
    <td style="padding:12px; border:1px solid #d0d7de;">
      <a href="https://github.com/SammyKrosoft/Copilot-Prompts-for-Activity-Reports/blob/main/ReadMe_Simple.md">
        ⚡ Simplified Walkthrough
      </a>
    </td>
    <td style="padding:12px; border:1px solid #d0d7de; background-color:#dbeafe;">
      <b>📊 Copilot in Power BI</b><br>
      <sub>👉 You are here</sub>
    </td>
  </tr>
</table>



## General summary prompt

```
Summarize the customer activities on this page, excluding "Unknown" which corresponds to logged time for internal projects, internal meetings, general admin, ...
```

## Magic Prompt

```
Fill this template for customer selected on this page, for the dates filtered in this page, using the Copilot Prompt suggested for each part. Do not change the titles. Use nice formatting. Don't put references to the source.

Title: Activity Report for <Customer Name>

Period covered: <month or dates covered in this activity report>

Executive Summary
Copilot prompt: Can you give me an executive summary about the activity for the customer <Customer Name> / <the selected customer>, and for the month(s) of <Month Name>, without the information about the Overhead and without any hours information, and without any references please ? Also, Provide more details on the specific actions taken please

Main tasks and projects
2.1 Tasks & Projects description

Copilot prompt: Source: the same customer. Context: the log notes represent tasks that were realized under specific projects. Can you try to group the tasks into global project titles [still without any references please] ?

2.2 Proposed status & follow-up table

Copilot prompt: Can you create a table with the above projects, and with a Title column containing the project name, a Description column containing a short description for the project, a Health column containing 3 smileys (one happy, one meh, one unhappy), a Progress column a Start date and an ETA (Estimated Time of Arrival) column ?

Note: An Excel companion with data validation can be generated if required.

Risks / Challenges
3.1 Current

Manually populate the below table if there are some risks that were not covered in the Logged notes:

Risk	Severity	Action taken	Status
3.2 Addressed in the activities

Copilot prompt: Can you identify the top 3 risks and challenges from the logged notes ?

Conclusion / Next Actions
Copilot prompt: Write a conclusion from the logged notes.

ANNEX - Activities Details

Copilot prompt: List all the logged notes in a table, with the following columns: Project Title, Logged Notes, Date using the exact precise dates from the source activity file
```

## https://word.cloud.microsoft Prompt:

```
Generate a nicely formatted report with the following text, including a table of contents at the beginning:

<Paste response from above prompt>
```
