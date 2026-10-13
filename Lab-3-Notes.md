Requirements Document for the project, syllabus updated.
Lab 5 and 6 have been spread out, you will have 2 weeks to do source code and unit testing, unit testing won't be due until Lab 6.

- The system test plan has a section that talks about where you're going to do your problem reporting and tracking.

> [!WARNING] Update and complete the Requirements Document with NFR.

We will follow the arc42 architectural design standards
# Architectural Design Description

What are the constraints?
 - Has to be a command line utility
 - Context: It will operate at the command line with JDK 25 long term support.
--- 
What are you going to build?

Technology Decisions:
	They are typically constraints

Diagramming: Building Block view

Deployment view has examples.

If it's a command line utility, there are other processes but it should be self-contained and not affect what is there. And you can go through it and pull out something you decided on for your implementation that would guide the developer who is going to be taking the architecural components at this levle.

We don't identify the interfaces between the design.

So we need hardware to run a utility, but we don't say what the parameters are, like command line arguments

Keep in mind, the architectural design guides the low-level design. The programming itself just looks at detailed design,.

runtime wrapper (java runtime) > architectural constraint

what is the hardware
what is the operating system

Quality Requirements need to be in our software requirements specm which can be high-level when you get to section 10 of the architectural design document, you will just repear what you have in the software requirements.

Glossary, labels in our diagrams:

Things like were focused on I-90

# Acceptance Test Plan

We already have the purpose
the acceptance criteria should be all of the must have, you can have "should have, could have"

Acceptance Test Scenarios are going to be similar to the functional and non-functional requirements, and link them back to the FR, its only going to be looking at FR, non functional will be in the systems test plan.

We are going to put some acceptance results in a document or a separate spreadsheet. 
In the acceptance results we can say that we are going to track the acceptance tests which will come out of section 3 of the example.

And then we will have a sign off for when the system works. It will come when the acceprance testing comes in Lab 8, but this is our plan. We want to do the plan at the time of the requirements.

# System Test Plan
The system test plan will be everything (functional and non-functional requirements)

NR should have stress testing. (things like lots of transactions)

With a command line utility, what kind of performance should we have? Think maybe size of the input files. 

List what will and will not be tested (everything with **shall** will be tested).

Maybe different hardware or software or maybe mobile devices.

We will have input files.

Use code ST-##

When you report the results you can list the test number. Then you have the test cases it will just be like the acceptance test plan abd describe what it takes for the test to pass.

Defect reporting will have a requirement of an excel worksheet with the included fields and some dropdown values for the type. This is how you will be reporting defects. You should be reporting issues with the detailed design or architectural design and you realize its a design issue and not a coding issue, well theres a field An architectural design item, you could figure out what needs to be changed in the design and make a change to the design ecision and update the code.


If its close - why.
 Deliverables. 
 
 Completed FR and NFR
 The architectural design document.
 Acceptance Test Plan
 System Test Plan
 Defect Tracking System will just be item 7 in the system test plan report.

---
We've defined the GPS log and the json file
 

#### The JSON file

What you have to end up with is a geohash index file, and you will be converting the geolocation into a log file and you have to account for duplicates a resolve which one you're going to pick.

All of the coordinate pairs need to be converted to geohash indexes it will always be I90

You can use the FIPS code or you can use something else for your input value but FIPS is a standard valule that many federal affiliations use. 

You may want to convert the begin and end milepost to a channel value, that way your utility doesn't need to convert it.

Leave out the unnecessary values but they could be valuable for helping you prepare your input value.

---

On lab 2, some teams included preprocessor in the files themselves some efforts say well these are the development requirements, but the end user fiunctional requirement to load the input file to find the channel. only the input file itself is a deliverable, but the work should be scheduled in.