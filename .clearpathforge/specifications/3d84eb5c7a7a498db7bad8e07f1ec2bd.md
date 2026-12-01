# PocketLedger Application Specification

## Overview

PocketLedger is a personal expense tracking application for recording, viewing, deleting, and analyzing daily expenses. The implementation must expose suitable API endpoints for the required capabilities and persist data across application restarts.

### Application name
PocketLedger

## Entity

### Welcome

Beautifully presented welcome screen for PocketLedger using supplied design.md. 
Provide navigation to the application's entities. From an entity, the user must be able to navigate to all other entities.

### Expense

- **ID:** Unique, system-generated identifier
- **Amount:** Required positive number with only two decimal places
- **Currency:** Required Code defaulting (AUD, CNY, EUR, INR, USD*)
- **Category:** Required classification (Food, Transport, Utilities, Entertainment, Other)
- **Description:** Optional text
- **Date:** Valid date in `YYYY-MM-DD` format; defaults to the current date when omitted

### Supported Categories

- Food
- Transport
- Utilities
- Entertainment
- Other

## Required Capabilities

- Create an expense
- Retrieve all expenses, ordered newest first
- Retrieve an individual expense by ID
- Delete an expense by ID
- Produce a monthly summary for a specified month and year

The monthly summary must include:

- Total expenditure
- Total expenditure by category
- Percentage contribution of each category to the monthly total

## Business and Validation Rules

- Amount must be numeric and greater than zero.
- Amount must not exceed two decimal places.
- Currency can only be one of those from the specified list
- Category must be one of the supported categories.
- Date must represent a valid calendar date.
- If no date is supplied, use the current date.
- Requests for nonexistent expenses must be handled clearly.
- Invalid input must not be persisted.

#### Persistence and Quality Requirements

- Expense data must remain available across application restarts.
- If storage is missing or empty, initialize an empty data store automatically.

### Monthly summary dashboard

- Total expenditure
- Total expenditure by category
- Percentage contribution of each category to the monthly total

#### Required Capabilities

- Specify a date range for the summary

#### Business and Validation Rules

- Amount must be numeric and greater than zero.

## Navigation Requirements

- User must be able to navigate between all screens easily
- navigation must be consistent across the application

## Delivery Expectations

Deliver a working implementation that includes:

- API endpoints derived from the capabilities above
- Appropriate request and response models
- Suitable HTTP methods and status codes
- Consistent error responses
- Automated tests covering core operations, validation rules, and monthly-summary calculations
- Basic instructions for running and testing the application
 
