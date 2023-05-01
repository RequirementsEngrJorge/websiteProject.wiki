# Website Software Requirements Specification
## Version 1.0

## Table of Contents
1. Introduction
* 1.1 Purpose
* 1.2 Scope
* 1.3 Product overview
* 1.3.1 Product perspective
* 1.3.2 Product functions
* 1.3.3 User characteristics
* 1.3.4 Limitations
* 1.4 Definitions
2. References
3. Specific requirements
* 3.1 Functions
* 3.2 Performance Requirements
* 3.3 Usability Requirements
* 3.4 Interface Requirements
* 3.5 Logical Database Requirements
* 3.6 Design Constraints
* 3.7 Software System Attributes
* 3.8 Supporting Information
4. Verification
5. Appendices
* 5.1 Assumptions and dependencies
* 5.2 Acronyms and abbreviations

## List of Figures

* DFD Diagram
* Use Case Diagram

# 1. Introduction

## 1.1 Purpose
The reason why the organization is seeking new business is because they want to have site that accessed by potential customers to have a better idea of what the company is about, what services they provide, and which areas that they are available to work in.

## 1.2 Scope
Product Name: B&J Painting Website

The product is a website that will allow users to find information about the company, find information about the company owner, see the types of services that the company provides, see the area of operation of the company, see examples of jobs that the company has performed in the past, leave a review of the company's work, and schedule an appointment with the company for an estimate.

The goals that this product will accomplish include providing a way for users to find company information in a convenient way, it will increase the amount potential customers by being advertised on the side of company work vehicles, and it will provide a more efficient alternative to scheduling appointments by phone call, now customers will be able to schedule appointments on the website.

## 1.3 Product Overview

### 1.3.1 Product Perspective
![Untitled Diagram-Page-3 (1)](https://user-images.githubusercontent.com/101839024/234412993-9007c0a9-0e27-48c6-bfd2-93401ca0111d.jpg)

An external interface that this product will interact with is email. The product will interact with both user emails, and emails belonging to the business. This interaction will occur when the customer schedules an appointment through the website or writes a review of the business, then the business will receive confirmation emails in both scenarios and the user/customer will receive an email about the status of their appointment or review.

### 1.3.2 Product Functions
The functions of this product include:
* Providing easily accessible business information
* Providing users with a list of services that the business can perform
* Facilitating the scheduling of appointments for estimates
* Allow users to post reviews of the business on the website
* Allow users to check the map, highlighting the areas that business operates in
* Show users examples of previous jobs done by the business
* Users shall be able to check if their specific address is in area of operation

### 1.3.3 User Characteristics
The intended user groups of the website would be home owners and business owners that are interested in hiring a painting company. This means that the intended users are likely to be above the age of 30, because of this there may be some people that are not too familiar with technology in the ages of 50 and above so it would be beneficial to make the site simple and intuitive.

The probability of having largely mature user base is also the reason why the website's appointment and review feature will make use of emails, since it is likely that the users will be more familiar and more comfortable with using their own email than creating and using an account specifically for the site.

### 1.3.4 Limitations
List of limitations:
* Small dev team, particularly advanced features would not be possible
* Limited experience means that the team will need sufficient time to develop the product
* Site will not be able to handle very large amounts of traffic.

## 1.4 Definitions
* Customer - people that visit the site with the intention of hiring the company 
* Users - people that visit the site in general that don't necessarily have the intent of hiring the company

# 2.References
Guidance:

Bourque, P., &amp; Fairley, R. E. (2014). Swebok: Guide to the software engineering body of knowledge (3rd Edition). IEEE 
Computer Society.


"ISO/IEC/IEEE International Standard - Systems and software engineering -- Life cycle processes -- Requirements engineering," in ISO/IEC/IEEE 29148:2018(E) , vol., no., pp.1-104, 30 Nov. 2018, doi: 10.1109/IEEESTD.2018.8559686.

# 3. Requirements
1. Multiple languages available

In order to ensure that the website is accessible to as many people as possible, the business shall provide an option to change the language displayed on the site so that customers that do not speak English can also use the site without confusion. (Business Requirement)

2. Colorblind Support

In order to aid customers who are colorblind, the business will provide different color schemes for use on the website so they have an easier time navigating the site.(Business Requirement)

3. Platform Accessibility

In order to ensure that the website is accessible to as many people as possible, the business must make the website accessible on both PC/Mac and on mobile devices as well.(Business Requirement)

4. Advertisements

In order to ensure that customers are safely browsing the site, the business must not add an excessive amount of advertisements on the site.(Business Requirement)

5. Dropdown menu on home page

The website shall have a dropdown menu on the home page that lists clickable links to other pages on the website. (Priority: Medium) (Functional Requirement)

CON-1. Dropdown menu must be at the top right of the page.

6. Operating area map

The website shall have a map on the "Map/Locations Page" highlighting the counties that the business is willing to operate in. (Priority: High) (Functional Requirement)

7. Address search feature

The website shall have a section on the map page where an address can be input and the page will display a message indicating whether the address is within the area of operation. (Priority: Low) (Functional Requirement)

8. Scheduling an appointment for an estimate

The website shall allow for customers to schedule an appointment for an estimate on the scheduling page. (Priority: High) (Functional Requirement)

CON-1. The appointment must be confirmed manually since the dev team does not have the ability to automate the process.

9. Emailing appointment information

The website shall send an email to the business owner notifying him of appointments that have been scheduled on the scheduling page. (Priority: High) (Functional Requirement)

10. Available dates and times for appointments

The website shall display a calendar on the scheduling page showing the days that are available for appointment as well as the time slots that are available on those days. (Priority: High) (Functional Requirements)

11. Leaving a review

The website shall allow for customers to leave a review of the company's service on the "Reviews Page" with a five star rating system and a description of the service. (Priority: Medium) (Functional Requirement)

12. Review validation

The website shall allow the business owner to validate if reviews come from previous customers before the review is posted onto the "Reviews Page". (Priority: Medium) (Functional Requirement)

13. The about page

The website shall have an about page that lists information about the business owner and the business including the mission statement. (Priority: High) (Functional Requirement)

14. The services page

The website shall have a services page that lists and describes the services that are provided by the company. (Priority: High) (Functional Requirement)

15. Inquiries section

The website shall allow users to submit a question at the bottom of the home page. (Priority: Low) (Functional Requirement)

16. Previous work page

The website shall have a previous work page which features images of previous jobs that the business has done. (Priority: Medium) (Functional Requirement)

17. Colorblind Support

The website shall have an option to change the colors of the website for users that are colorblind. (Priority: High) (Functional Requirement)

CON-1. Multiple color options must be offered to ensure that every type of colorblindness is aided.

18. Calendar appointment updates

The website shall update the calendar on the scheduling page to list a date and time as unavailable when a user schedules an appointment on that time. (Priority: High) (Functional Requirement)

19. Expand picture size

The website shall expand the size of an image when it is clicked on by a user. (Priority: Low) (Functional Requirement)

20. Appointment notification

The website should send the notification email of an appointment within 10 minutes of it being scheduled. (Non-Functional Requirement)

21. Website text presentation

The website's text should be written in a font that is dark and easy to read in order to improve the user experience on mobile devices. (Non-Functional Requirement)

22. Available language alternatives

The website should offer the top 3 most common languages for the operational areas as options to display on the site. (Non-Functional Requirement)

23. Reviewer name

The website should only display the reviewers first name with the review when it is posted. (Non-Functional Requirement)

24. Default website colors

The website should use softer colors by default to reduce eye strain on the user. (Non-Functional Requirement)

## 3.1 Functions
5. Dropdown menu on home page

The website shall have a dropdown menu on the home page that lists clickable links to other pages on the website. (Priority: Medium) (Functional Requirement)

CON-1. Dropdown menu must be at the top right of the page.

6. Operating area map

The website shall have a map on the "Map/Locations Page" highlighting the counties that the business is willing to operate in. (Priority: High) (Functional Requirement)

7. Address search feature

The website shall have a section on the map page where an address can be input and the page will display a message indicating whether the address is within the area of operation. (Priority: Low) (Functional Requirement)

8. Scheduling an appointment for an estimate

The website shall allow for customers to schedule an appointment for an estimate on the scheduling page. (Priority: High) (Functional Requirement)

CON-1. The appointment must be confirmed manually since the dev team does not have the ability to automate the process.

9. Emailing appointment information

The website shall send an email to the business owner notifying him of appointments that have been scheduled on the scheduling page. (Priority: High) (Functional Requirement)

10. Available dates and times for appointments

The website shall display a calendar on the scheduling page showing the days that are available for appointment as well as the time slots that are available on those days. (Priority: High) (Functional Requirements)

11. Leaving a review

The website shall allow for customers to leave a review of the company's service on the "Reviews Page" with a five star rating system and a description of the service. (Priority: Medium) (Functional Requirement)

12. Review validation

The website shall allow the business owner to validate if reviews come from previous customers before the review is posted onto the "Reviews Page". (Priority: Medium) (Functional Requirement)

13. The about page

The website shall have an about page that lists information about the business owner and the business including the mission statement. (Priority: High) (Functional Requirement)

14. The services page

The website shall have a services page that lists and describes the services that are provided by the company. (Priority: High) (Functional Requirement)

15. Inquiries section

The website shall allow users to submit a question at the bottom of the home page. (Priority: Low) (Functional Requirement)

16. Previous work page

The website shall have a previous work page which features images of previous jobs that the business has done. (Priority: Medium) (Functional Requirement)

17. Colorblind Support

The website shall have an option to change the colors of the website for users that are colorblind. (Priority: High) (Functional Requirement)

CON-1. Multiple color options must be offered to ensure that every type of colorblindness is aided.

18. Calendar appointment updates

The website shall update the calendar on the scheduling page to list a date and time as unavailable when a user schedules an appointment on that time. (Priority: High) (Functional Requirement)

19. Expand picture size

The website shall expand the size of an image when it is clicked on by a user. (Priority: Low) (Functional Requirement)


Use Cases:

1. Scheduling an Appointment for an Estimate Through the Website 

Primary Actor: User, Secondary Actor: B&J Painting 

Preconditions: The building for the appointment must be within the operating area of the company, the user must also have a working phone number in order to communicate with the company. 

1. Go to scheduling page 

2. Provide the building information 

3. Select appointment date and time 

3. Provide contact information 

4. Submit appointment 

Alternate Path: 

If the user does not have a working phone number, then they must provide an email address. 

Postcondition: The user will wait for their appointment to be confirmed by B&J Painting. 

 

The preconditions for this use case are that the building for the appointment must be within the operating area of the company, the user must also have a working phone number in order to communicate with the company. The actors for this use case are the users, and the secondary actor is B&J Painting. In this case the user would need to maneuver to the scheduling page of the website from the homepage. Afterwards the user would then follow the steps to setup an appointment which would start by the user providing the address of the building that they want an estimate on, then they would provide the type of building that will be looked at, whether it is a home or business etc. Afterwards the user will select from a choice of available dates and times for the appointment. Then the user would provide their name, phone number, and their email address and they will submit the appointment. Then the company will receive the appointment request for confirmation and then they will either confirm the appointment or reject it if there is a conflict.   
![Untitled Diagram-Page-1](https://user-images.githubusercontent.com/101839024/235263585-196247e8-ab2a-40c2-8f0a-37ae85747074.jpg)


2. Leaving a Review of the Service on the Website 

Primary Actor: Customer, Secondary Actor: B&J Painting 

Preconditions: The customer writing the review would have to have already hired the company in the past, this is to prevent invalid reviews from people who have never interacted or hired the company from being posted. 

1. Go to reviews page 

2. Provide name and email address 

3. Give rating 

4. Write review 

5. Submit Review 

Post Condition: The user will wait for their review to be confirmed by B&J Painting. 


The precondition for this use case are that the customer writing the review would have to have already hired the company in the past, this is to prevent invalid reviews from people who have never interacted or hired the company from being posted. The primary actors for this use case are the customers and the secondary user is B&J Painting. In this case the customer would maneuver to the reviews page from the home page. Then the customer would click on the add review button and provide their name and their email address. Afterwards the customer would then provide their rating in the form of stars from 1 to 5, they then would be able to type their review in the provided text box. After the review is done the customer will click the submit button, from there the review will be sent to the company so that they can verify if they are an actual customer before posting the review on the site.  

## 3.2 Performance Requirements
20. Appointment notification

The website should send the notification email of an appointment within 10 minutes of it being scheduled. (Non-Functional Requirement)

## 3.3 Usability Requirements
21. Website text presentation

The website's text should be written in a font that is dark and easy to read in order to improve the user experience on mobile devices. (Non-Functional Requirement)

22. Available language alternatives

The website should offer the top 3 most common languages for the operational areas as options to display on the site. (Non-Functional Requirement)

23. Reviewer name

The website should only display the reviewers first name with the review when it is posted. (Non-Functional Requirement)

24. Default website colors

The website should use softer colors by default to reduce eye strain on the user. (Non-Functional Requirement)

## 3.4 Interface Requirements

## 3.5 Logical Database requirements

## 3.6 Design Constraints

## 3.7 Software System attributes
Maintenance:

Users will be able to report bugs by clicking on the "Report Bugs" button at the bottom of every page, this will pull up a form for the user to fill out. The user will type their email, and then they will click on a drop down that lists "report bug" and "request feature", then they will type their complaint in a dialogue box and submit when finished. Then the user will receive an email when a developer starts to work on the issue, and an email when the issue is fixed.

## 3.8 Supporting Information

One of the main problems that this product is attempting to solve is the inconvenience of not having a place to find information about the business on the users own time, typically a user would need to call the business and ask questions in order to get information, this could be unreliable if the business is busy or if it is past working hours for the business, but with a website in place the user would be able to find information whenever they have the time to do so.

# 4. Validation
The requirements review was done by myself, the product owner, and two employees of the company, one with the perspective of a regular employee and the other with the perspective of a user. The review consisted of me reading the individual requirements and then explaining what is meant by the requirement, then the other members of the group depending on their role would provide feedback about whether the requirement accurately represents what they want the system to do, then if anyone had ideas for improvement, they would share them. This would continue until all the requirements were revised and validated. The same group was then shown the prototype of the product to confirm if their expectations were met for the content that was displayed and format that it was presented in. The prototype was then tested for usability, each validation member clicked through the prototype to see if they could reach every page on the site, then they rated it based on how easy the process was.

# 5. Appendices

## 5.1 Assumptions and Dependencies
* The only way to find information about the company is to call the owner.
* Customers would rather go on a website to research than to make a phone call.
* A website would increase interest in customers hiring the company.
* The website would be the only system and would not need to interact with any other system.

## 5.2 Acronyms and Abbreviations