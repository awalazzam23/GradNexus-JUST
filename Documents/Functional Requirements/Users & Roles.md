approve/accept/confirm - reject/decline/deny
Note: a "meeting" can be in-person, online audio, online video, or online text-based chat session
'timestamp>(in|out)request': either by himself/herself before a timestamp specified by the committee, or ...
... as a response to an incoming request, or as an outgoing request (from and to the committee)

# Type: New
What They Can Do:
* 01. (CRUD) Signs up to a new account using university email (to be either an instructor or a student)
* 01. (CRUD) Logs in to an existing account using university email (to continue as an instructor or a student)



# Type: Non-new - Any
What They Can Do:
* 11. Follows or follows back another user (instructor or student) or team
* 51. (CRUD) Creates a project idea to post it openly/freely within the system as a global suggestion for everyone
* 12. (CRUD) Schedules meetings; either with no body, then requests others to join; or as a response to a request
* 12. Requests from some users to schedule a meeting or to join a scheduled meeting; ...
* 12. ... as an individual; with another individual or some team (sent to its leader)
* 12. Accepts or declines a request to schedule a meeting or to join a meeting

# Type: Non-new - Not Enrolled
What They Can Do:
* 07. Requests to join a graduation program from its committee
* 07. Accepts or declines a request from a committee to join their graduation program

# Type: Non-new - Enrolled (Instructor or Student)
What They Can Do:
* 21. Specifies his/her preferences regarding graduation projects
* 51. (CRUD) Creates a project idea to keep for his/her own intended purpose, ...
* 51. ... within a timeframe specified by the committee, then it automatically becomes open/free if not adopted yet
* 52. Abandons his/her project idea and hands it over to another enrolled user, or makes it open/free



# Type: Instructor - Any
What They Can Do:
* 02. Obtains administrator privileges by entering the passcode pre-stored in the system, if ...
* 02. ... not obtained by any other instructor
* 03. Accepts or declines the offer to obtain administrator privileges
* 05. Accepts or declines the offer to coordinate a graduation program and obtain administrator privileges

# Type: Instructor - Not Enrolled
What They Can Do:

# Type: Instructor - Enrolled
What They Can Do:
* 09. Votes on the proposed change to the regulations, following a majority vote by the committee. ...
* 09. ... The percentage of affirmative votes must be more than 50% (not 'equal to')
* 32. Suggests to a leader that a specific student be invited to join their team
* 33. Suggests changing a team leadership to another teammate (or suggests a specific teammate as team leader)



### Role: Admin
Can be enrolled or not enrolled
What They Can Do:
* 03. Relinquishes his/her administrator privileges, either to another non-admin instructor, or ...
* 03. ... without transferring them to anyone else. If there will be no admin, ...
* 03. ... the system automatically backs to default, allowing using the pre-stored passcode ...
* 03. ... (a warning will be issued regarding it as 'not recommended' for security reasons)
* 03. Offers to share administrator privileges with a non-admin instructor
* 04. (CRUD) Creates a new graduation program (to be its coordinator), and sets its initial regulations

### Role: Commissioner - Any
Enrolled
What They Can Do:
* 09. Suggests a change to the regulations
* 09. Votes on the suggested change to the regulations (if the committee is more than one). ...
* 09. ... The percentage of affirmative votes must be more than 50% (not 'equal to')
* 07. Requests a user to join the graduation program
* 07. Approves or rejects requests from other users to join the graduation program
* 08. Initiates a vote to remove a specific enrolled user (instructor or student), ...
* 08. ... and the other commissioners cast their votes, either in favor or against. ...
* 08. ... The percentage of affirmative votes must be more than 50% (not 'equal to') for the removement to be done
* 42. Changes the maximum capacity for a specific supervisor, ...
* 42. ... either as an outgoing request or as a response to an incoming request
* 31. Creates a new team, gathers some students into it (as a request), and asks them to choose a leader ...
* 31. ... (for this, without specifying who that leader should be)
  * can select students from existing teams (requesting them to leave their teams), ...
  * ... but then, the percentage of affirmative responses must be 100% for the change to be done
* 32. Requests a student to join, leave, or create a team for organizational reasons
* 33. Requests a team to invite a student or change leadership for organizational reasons
* 32. Approves or rejects a request from a student to join, leave, or create a team
* 33. Approves or rejects a request from a team to invite a student or change leadership
* 45. Requests a specific supervisor to oversee a specific team for organizational reasons (regardless of capacity). ...
* 45. ... Automatically requesting overseeing supervisor to leave the team and the team to accept the change (if applicable)
* 45. Approves or rejects a request from a team (leader) to attempt to change their supervisor
* 45. Confirms to the team whether the supervisor can be changed or informs them that it is not possible to do so
* 92. Moves an evaluator from one group to another for organizational reasons, ...
* 92. ... either as an outgoing request or as a response to an incoming request

### Role: Commissioner - Coordinator (Admin)
Enrolled
What They Can Do:
* 05. Relinquishes the role of coordinator for a specific graduation program to another instructor ...
* 05. ... (automatically sharing administrator privileges)
* 06. Uploads a well-organized ready excel file of all students and instructors for automatic entry approval
* 08. Removes a specific member in the graduation program (enrolled user), without voting
* 41. Determines the default maximum capacity for every supervisor
* 72. Posts announcements for other members in the graduation program (enrolled users)
* 91. Divides supervisors into groups to serve as evaluators

### Role: Supervisor
Enrolled
What They Can Do:
* 42. Requests the committee to increase or decrease his/her maximum capacity, as an outgoing request
* 42. Accepts or declines changing maximum capacity, as a response to an incoming request
* 26. Specifies his/her preferences regarding the teams he/she will oversee
* 44. Chooses which teams he/she will oversee when number of teams selected him/her is more than capacity
* 45. Accepts or declines a request from the committee to oversee or leave a specific team (increasing capacity when needed)
* 53. Suggests project ideas for his/her teams
* 54. Puts forward a project idea to a team (leader) to propose it
* 63. Re-sends project proposal back to the team leader, accompanied by notes and modifications, ...
* 63. ... awaiting either an agreement, a disagreement, or a further re-proposition
* 67. Approves or rejects project proposal
* 69. Approves or rejects changing the project idea adopted by a team to another one
  * can not request to change the idea, because he/she approved it
* 71. Defines the project plan, milestones, required deliverables, and deadlines for the teams
* 72. Posts announcements for his/her teams
* 15. Schedules meetings with some team (without requesting)
* 73. Provides feedback and preliminary grades for every submission, either to the team as a whole or to each teammate

### Role: Evaluator - Any
Enrolled
What They Can Do:
* 92. Leaves current group, to be with another group or a specific evaluator
* 92. ... either as an outgoing request or as a response to an incoming request
* 93. Determines the grade he/she awards to a team as a whole or to each teammate within a team

### Role: Evaluator - Advisor (Supervisor)
Enrolled
What They Can Do:



# Type: Student - Any
What They Can Do:

# Type: Student - Not Enrolled
What They Can Do:

# Type: Student - Enrolled
What They Can Do:
* 22. Specifies his/her preferences regarding the students or teams he/she will join
* 31. (CRUD) Creates a new team (to be its leader), by selecting other enrolled students (as requests to join), to ...
* 31. ... complete the minimum number of team members, which is specified by the committee ('timestamp>(in|out)request')
  * can select students from other teams (requesting them to leave their teams) ...
  * ... only if it's still before the specified timestamp
* 32. Requests to join a specific team from its leader
* 32. Accepts or declines an invitation to join a team from its leader ('timestamp>(out)request')
* 32. Accepts or declines a request from the committee to join a team



### Role: Teammate - Any
Enrolled
What They Can Do:
* 32. Suggests to the leader that a specific enrolled student be invited to join the team
* 32. Leaves the team ('timestamp>(in|out)request'). ...
* 32. ... If number of members will be less than minimum, the leader needs to convince other enrolled students to join, ...
* 32. ... within a timeframe specified by the committee; otherwise, the team will automatically be disbanded.
* 32. ... If the one who left them is the leader, the team needs to choose one of them to be the leader, ...
* 32. ... within a timeframe specified by the committee; otherwise, the team will automatically be disbanded.
* 33. Suggests changing the team leadership to another teammate, or suggests a specific teammate as team leader
* 33. Votes on 'which teammate' or 'whether the suggested teammate' should be the leader of the team. ...
* 33. ... For a suggested teammate, the percentage of affirmative votes must be more than 50% (not 'equal to'). ...
* 33. ... For leader choosing, for a specific teammate to be the leader, ...
* 33. ... votes on them must be more than anyone in the team (not equal to any of them)
* 34. Accepts or declines the offer to lead the team
* 35. Initiates a vote to remove a specific teammate, ...
* 35. ... and the other teammates cast their votes, either in favor or against. ...
* 35. ... The percentage of affirmative votes must be more than 50% (not 'equal to') for the removement to be done
* 54. Puts forward a project idea to the leader to propose it
* 55. Initiates a vote on a project idea, and the other teammates cast their votes, either in favor or against ...
* 55. ... (this is separate from idea proposition or adoption)
* 62. Confirms or denies his/her agreement with the project idea chosen or modified by the leader, before ...
* 62. ... it's proposed to the supervisor. ...
* 65. Confirms or denies his/her agreement with the project idea modified by the supervisor, after ...
* 65. ... it's accepted by the leader. ...
  * ... ... The percentage of affirmative votes must be 100% for the project idea to be adopted
* 14. Requests from the leader to schedule a meeting with other teammates in the team (as a complete team)
* 14. Requests from the leader to schedule a meeting with some user or some team (as a complete team)

### Role: Teammate - Leader
Enrolled
What They Can Do:
* 23. Specifies the team's preferences regarding the students who will join them
* 32. Invites an enrolled student to join the team
* 32. Approves or rejects requests from other students to join the team ('timestamp>(out)request')
  * can give a reason for current teammates
* 32. Accepts or declines a request from the committee to include an enrolled student in the team
* 33. Relinquishes leadership of the team to another teammate
* 35. Removes a specific member in the team (teammate), without voting
* 24. Specifies the team's preferences regarding graduation projects
* 25. Specifies the team's preferences regarding the supervisor who will oversee them
* 43. Selects a supervisor to oversee the team
* 45. Requests from the committee to attempt to change the supervisor to any other one
* 45. Changes the supervisor to a specific different one ('timestamp>(in|out)request') ...
  * after auto matching; teams have more priority than supervisors
* 61. Proposes project idea
* 61. Repurposes a project idea suggestion into a project idea proposal
* 64. Accepts the supervisor's modifications to the project proposal, revokes idea adoption, or ...
* 64. ... re-proposes the idea with further modifications
* 66. Revokes idea adoption after the disagreement from the other teammates, or ...
* 66. ... re-proposes the idea with further modifications
* 68. Requests from the supervisor that the in-flight project be changed, and ...
* 68. ... proposes an alternative project idea to be approved instead
* 72. Posts announcements for other teammates in the team
* 74. Submits work links for each milestone
* 13. Schedules meetings with other teammates in the team (as a complete team; without requesting teammates)
* 13. Requests from some user or some team to schedule a meeting or to join a scheduled meeting ...
* 13. ... (as a complete team; without requesting teammates)
* 13. Accepts or declines a request to schedule a meeting or to join a meeting ...
* 13. ... (as a complete team; without requesting teammates)
