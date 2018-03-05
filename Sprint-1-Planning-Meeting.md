# Agenda
Date: 26 Feb 2018

## Review last meeting's actions
See the [minutes of last meeting](https://github.com/chingu-voyage4/Bears-Team-19/wiki/Meeting-2-of-Act-1#actions)

## Sprint Planning
We plan the whole sprint as a team. Everyone should be aware of what is happening during the whole of the sprint, as least on a conceptual level. See https://github.com/Chingu-cohorts/pmrok/wiki/Voyage-Roadmap#plan-the-sprint for a description of the process.

- Choose features to include in sprint 1
- Break them down into individual tasks
- Identify which tasks depend on another task's completion and which tasks are independent or can be done in parallel
- The PM will make cards on Waffle with descriptive titles, details as bullet points, links to any reference, notes that shouldn't be forgotten. 
- Review the cards as a team. Team members will need to have Waffle open in order to see the cards. (or maybe we could use Google Hangouts with sound muted for screen sharing?)
- Assign cards as a team: Everybody should know who is doing what.

## Plan the next steps of Sprint 1
The Chingu guidelines say we need to do:

- a Team Stand Up Review after a few days, e.g. on Wednesday. 
    - 15 min: report progress and roadblocks
    - Individuals volunteer to work on the issues. No problem solving takes place during the meeting.
    - Aim: Keep track of team's progress and allow early tackling of roadblocks

- a Progress Review toward the end of the week, e.g. on Friday. 
    - 15 min: report progress and roadblocks
    - This is similar to the previous review, but it takes place at the end of the coding period, just before the code review

- a Code Review and Merge session, e.g. on Saturday. 
    - This is where we review each other's code, ask for clarification and discuss the solutions. We also test the code and look for bugs.
    - This should end with merging into the `master` branch and putting the code in production

- a Review of the completed sprint, e.g. on Sunday. 
    - This is to reflect on how the sprint went so we can improve the process: We assess the unfinished tasks, determine why they were not finished, discuss how to apply the lessons learned to the next sprint, review if our workflow works for us, make cards for new ideas.

We need to decide when we do all these reviews, and how (face-to-face, Slack, audio).

# Meetings Notes
## Sprint Planning
### Features chosen for Sprint 1:
- Welcome a new user to the site (landing page)
- Browse Projects

### Tasks
#### Tasks for the Welcome feature:
- update the wireframe with a button for accessing the Browse Project page
- create the landing page with React

#### Tasks for the Browse Project feature:
- create a wireframe for the user interface
- create the front-end with React
- write the back-end API (endpoint: api/projects)
- implement storage into a database (Sprint 2)

Guido proposed to use MongoDB instead of a relational database. The choice of the database will require some research.
It was agreed to postpone that part until the next sprint and that the back-end would return a hard-coded list of projects in the meantime.

### Sprint 2
Features identified for Sprint 2 (or to be included in Sprint 1 if we finish early):
- Browse Project (database task)
- Register

## Sprint Meetings
It was agreed that we would have:
- a 15 min Stand-up meeting on Slack on Wednesday
- a 15 min Progress meeting on Slack on Friday
- a Code Review meeting on Saturday
- a Sprint review on Sunday