[Document in Google Drive](https://docs.google.com/document/d/11mj9MDUT6P0piF6UWOwueuc8XePjXNRQRzDwk715HB0/edit)

[Live Site](https://intranet-277714.ue.r.appspot.com/)

# Intranet Project

### Problem: 

Callibrity consultants that spend time on the bench sometimes do not have useful things to work on. You can only study for certifications or do tutorials so many hours a day before you begin to feel burnt out. In addition Callibrity has a lot of knowledge spread out across its consultants, we need a better way for consultants to leverage each other and for our sales and marketing team to tell Callibrity client-engagement stories. Finally, due to the proprietary nature of much of Callibrity’s work, we have a lack of ‘show and tell’ type projects that we can use with prospective clients to prove our competency.

### Goal: 

Provide consultants that are on the bench with a project to work on. This project will be a sandbox for consultants to try out different technologies and work toward something tangible. The project will provide a work environment that will feel similar to client work but without the constraints around technology choices. Those that wish to participate can organize standups, create user stories, work in sprints, and even hold retros if they choose.

Provide a place for Callibrity consultants to document aspects of their client engagements for other consultants as well as the sales and marketing teams.

Provide a showcase of Callibrity’s competencies with certain toolsets.


### Proposal: 

Callibrity builds an Intranet Site. This site will be for internal use only except where deemed appropriate.

### Feature Ideas:
* People Page
* Callibrity website is going through a refresh and the people page will be removed. It would be nice to have something internal still. Employees can provide their own pictures so we don’t have to worry about professional headshots.
* Ability for employees to login and edit their own page
* Internal Wiki
* A place for consultants to put together write ups describing problems they are solving at clients or experience choosing a particular technology.
* This will also help to drive content for sales
* The goal is to have a place that gets into the details of our engagements, so that Callibrity can better leverage its experience as an organization. The current case study format is very sales focused and leaves out a lot of the details.
* Secured Login
* Home page with any internal announcements
* Company Calendar that lists company events and important dates
* Permissions associated with users so only certain people can edit content of the home page or modify the calendar.
* IoT dashboards for things like doorbit or the tetris game that Emre has. In the future we could have dashboards associated with the state of the coffee pot or nitro coffee.

### Technology: 

The goal is to create all aspects of the intranet to be as modular as possible. We should define consistent interfaces so that we can swap out individual pieces of technology. For example we could swap a dotnet service for java or nodejs or python or go, etc. Same can be true of authentication or databases. It would be awesome if we could develop completely functional backends in multiple different stacks, then allow the frontend to choose its stack through a drop down. This would just change the backend endpoints. The same could be set for front end frameworks. We could have different URLs for different front ends. React.callibrity.com would be react, angular.callibrity.com would be angular, etc.

### Focus on Software Development & Callibrity Best Practices:
Test coverage should be included throughout the project. Practice TDD when possible.
CI/CD pipelines should be created
Use this as an opportunity to try out different tools
Try different hosting solutions (Azure, GCP, AWS, Heroku, Netlify)
