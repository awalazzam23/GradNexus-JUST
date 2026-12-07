
# Case: Graduation Program
* Can have only one coordinator

### Data: Graduation Program Details
* Program university id. (auto)
* Academic year and semester
* The coordinator (admin)
* Who created this program (for instructors to ensure that it's created by the department head)
* Allowed project categories



# Case: Team

### Data: Team Details
* Team university id. (auto)
* Team custom identifier
* Team name
* Type of final product (application or research)
* Preferred project categories
* Team membership preferences
* Links for communication among team members (with each other)
* Links for communication between team members and other users
* Project idea id
* Project name
* Project custom identifier

### Data: Team Membership Preferences
* Number of members
* The specific aspect of problems to focus on
* The desired level of perfection in the work
* Profile details
* Personality



# Case: Projects

### Data: Project Idea Details
* Auto id
* Project name
* Project category
* Brief description
* Main problems to solve
* Main goals to reach
* Main aspects interested in
* Main features to add (if applicable)
* Technical Specification
* Who suggested or proposed this idea
* Ids of other project ideas that served as inspiration

### Data: In-Flight Project Details
* Id of project idea that of which this project is an application or realization. (auto id)
* Project custom identifier
* Project name
* Project idea details
* Work link (e.g. GitHub)
