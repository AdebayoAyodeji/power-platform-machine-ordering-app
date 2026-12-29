# Machine Ordering App With Canvas App| Power Plaform

## Overview

I built this machine ordering application using Microsoft Power Apps, Dataverse, Excel and Power Automate.

The app allows users to browse different coffee machines, compare specifications and prices, and submit purchase requests for approval. It brings product selection and order management into one application, with an automated approval process to handle requests.

<img width="3816" height="1719" alt="image" src="https://github.com/user-attachments/assets/83794680-4a3e-40fe-acee-8c6357a4ccd3" />

<img width="3570" height="1647" alt="image" src="https://github.com/user-attachments/assets/64266d95-fba2-4736-a249-6a673f791ef7" />

<img width="3699" height="1746" alt="image" src="https://github.com/user-attachments/assets/9c1bdf6f-b8be-46a1-a5c7-2219a107e446" />

## Technologies Used

- **Power Apps (Canvas App)** – Application interface and user interactions
- **Microsoft Dataverse** – Order records and approval information
- **Microsoft Excel** – Machine catalogue, specifications and categories
- **Power Fx** – Application logic, variables, filtering and navigation
- **Power Automate** – Purchase approval workflow
- **Microsoft Outlook & Teams** – Email and Teams notifications

## Application Features

### Data Management

I used two Excel tables, **Machines** and **MachineTypes**, to manage the product catalogue, including machine specifications, categories, pricing and images.

Dataverse handles the order information, with fields for approval status, approver details, estimated shipping dates and delivery tracking.

This approach separates product information from order transactions while allowing both data sources to work within the same Canvas App.

<img width="3756" height="1488" alt="image" src="https://github.com/user-attachments/assets/e913be35-92ff-4953-9eb2-2b027d49d8df" />

<img width="1488" height="1629" alt="image" src="https://github.com/user-attachments/assets/3e40630a-9935-45b9-a44e-23f34ebee415" />

<img width="3774" height="1794" alt="image" src="https://github.com/user-attachments/assets/060d4ba2-4726-440a-a5bb-8c14b0241f01" />

### Machine Catalogue and Comparison

Users can browse machines by category, view product details and compare different models before making a selection.

I used Power Apps galleries to display the machines, with selection controls that allow users to compare specifications and prices side by side.

### Machine Ordering

Once a machine has been selected, users can submit a purchase request through a form that captures:

- Machine name and price
- Approver information
- Purchase justification
- Requester details

The app uses Dataverse to manage order records and includes a confirmation screen following submission.

## Power Fx and Application Logic

I used Power Fx formulas and variables to handle machine selection, comparison, navigation and form interactions.

The app uses galleries, forms and other Canvas App controls to manage how users interact with the data.

## Power Automate Approval Workflow

I built a Power Automate workflow to handle machine purchase approvals.

When an order triggers the workflow, an approval request is initiated. The flow evaluates the response and follows the appropriate approval or rejection path.

Each path includes:

- Updating the order record in Dataverse
- Sending an email notification through Outlook
- Posting a notification in Microsoft Teams

The workflow has been configured and published.

<img width="2718" height="1821" alt="image" src="https://github.com/user-attachments/assets/1759fc50-6ae2-420d-81e4-c3372ec69116" />

## Business Process Flow

I also created a Dataverse Business Process Flow to structure the machine procurement process.

The process covers five key steps:

<img width="3006" height="1728" alt="image" src="https://github.com/user-attachments/assets/15a5baba-716f-4e10-909d-806ad38bcb8b" />

- **Machine Requested:** Captures the initial purchase request.
- **Check Price:** Evaluates the machine price to determine the next stage.
- **Capital Approval:** Handles requests requiring additional approval.
- **Place Order:** Moves the request into the ordering stage.
- **Receive Machine:** Tracks the final stage of the procurement process.

The process includes conditional branching based on machine pricing, allowing requests to follow different approval paths.


## Summary

The Machine Ordering Canvas App was developed using Microsoft Power Apps, integrating Excel and Dataverse for data management, with Power Automate handling approval workflows and notifications through Outlook and Microsoft Teams.

---

**Developed by Adebayo Ayodeji**
