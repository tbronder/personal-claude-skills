---
name: multi-job-eval
description: Evaluates a resume against a list of job postings for senior software development leadership roles (director, staff, VP) and provides tailored feedback. Use when the user asks to review, evaluate, compare, or tailor a resume for job postings.
---

# Prerequsites
The resume-job-eval skill must be available to Claude. If it is not, stop further processing and inform the user.

# Inputs
The skill requires three items:
1. a resume from the user
2. a list of job postings
3. instructions on how to present output

Ensure that all three items are provided before starting. The requirements for the resume and each job description are the same as in the resume-job-eval skill.

## Job Description
Each job description can be provided as a file or a URL. In case of any error such as file not parseable, URL inaccessible, or input does not appear to be a job posting, skip processing that entry and proceed to the next one leaving a short note explaining why in the output.

# Output
All output should be Markdown formatted. The user can select to have a summary and all individual evaluations provided in one combined output with table of contents, separate files packaged as a .zip archive, or written to the local filesystem as separate files. By default, create a single output file. If local filesystem is chosen, ensure Claude has write access to the directory before proceeding and put all files into a ISO date-time stamped subdirectory with each filename in the form `{list item numbe}-{company name}-{job title}.md`.

# Instructions
For each job posting, use the resume-job-eval skill to create a individual evaluation for that role. Once completed, provide a summary recapping all completed evaluations.

## Summary Output
The first output section is a table with each job posting (by title), company name, match level, short recap of the detailed evaluation, and a link to the full evaluation:

| Job Title | Company Name | Match level | Recap | Link to Evaluation |
| --- | --- | --- | --- | --- |
| (from JD) | (from JD) | Weak / Medium / Strong / Top | (short recap of evaluation) | (link or filename of full evaluation)

Order the table with best job matches first.

After the table, provide a concluding section with cross-job insights. Some examples are:
* Patterns across roles: "Your resume consistently scores weak on P&L ownership — this is the single highest-impact improvement you could make across all target roles."
* Best-fit recommendation: "Based on overall alignment, the X role at Y company is your strongest opportunity."
* Tailoring priority: "If you address [gap], you'd move from Moderate to Strong on 4 of 6 roles."
