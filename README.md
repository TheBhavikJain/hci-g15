# UMEvents

A university event discovery website built for COMP 3020 Human Computer Interaction at the University of Manitoba.

Live website  
https://thebhavikjain.github.io/UMEvents/

## Overview

UMEvents is a front end web prototype designed to help University of Manitoba students discover campus events, see what their friends are attending, filter events by interest, and register for events through calendar files.

The project was created with a human centered design focus. Instead of showing events as a plain list, UMEvents combines event recommendations, category filters, social context, event detail modals, and calendar integration to make campus event discovery easier and more engaging for students.

## Contributors

Bhavik Jain  
Iya Monterola  
Ilia Mazor  
Richard Shalchi  
Sage Stoddart

## Problem

Students often hear about campus events through scattered channels such as posters, club pages, emails, social media, and word of mouth. This can make it difficult to find relevant events, know which ones are popular, or decide whether an event is worth attending.

UMEvents explores a more centralized experience where students can browse events in one place and use social signals, search, filters, and simple registration tools to make decisions faster.

## Goals

The main goals of this project were to

1. Make campus events easier to discover
2. Help students filter events by interest
3. Show friend activity to support social decision making
4. Provide clear event details in a simple interface
5. Allow students to register through downloadable calendar files
6. Create an interface that is approachable for both technical and non technical users

## Key Features

### Event discovery

The home page shows a list of campus events with event images, titles, organizations, descriptions, dates, times, locations, and quick access arrows.

### Search

Students can search for events by name, organization, description, or related event information.

### Category filters

The sidebar includes filters such as Trending, New, Social, Science, Research, Food, Culture, Arts, and Nature. Filters help users narrow the event list without needing to know the exact event name.

### Popular and recommended events

Some events are marked as recommended for the user. This gives the prototype a more personalized feel and demonstrates how a real event platform could highlight relevant events.

### Event detail modal

Clicking an event opens a modal with more complete information including

1. Event image
2. Event category tags
3. Full event description
4. Date and time
5. Location
6. Participant count
7. Friend participation
8. Registration button
9. Sharing options

### Calendar registration

Each event includes a registration link connected to an `.ics` calendar file. This lets the user download the event and add it to their calendar.

### Register and unregister interaction

The event modal updates after registration, changing the registration state and participant information. This makes the prototype feel interactive and demonstrates the intended user flow.

### Friends panel

The My Friends drawer shows friends and the events they are attending. Users can search friends by name, date, or event name.

### Add friends section

The friends drawer includes an Add Friends area where users can browse suggested people and add them through the interface.

### Empty states

When filters return no results, the interface shows a clear empty state instead of leaving the page blank. This improves usability and makes the filtering system easier to understand.

### Help panel

A help button explains how to use the website, including search, filters, event cards, registration, and the friends feature.

## Architecture

UMEvents is a static client side web application.

The project does not require a backend server, database, build step, or external framework. It runs directly in the browser and is hosted using GitHub Pages.

### High level structure

```text
User Browser
    |
    | opens GitHub Pages website
    |
index.html
    |
    | loads styling
    |
style.css
    |
    | loads client side behavior
    |
main.js
    |
    | uses static assets
    |
images and .ics calendar files
````

### Application flow

```text
User opens UMEvents
    |
Browse popular events
    |
Search or apply filters
    |
Open event details
    |
View participants and friend activity
    |
Register for event
    |
Download calendar file
```

### Client side responsibilities

The browser handles

1. Rendering the event list
2. Opening and closing event modals
3. Filtering events
4. Searching events
5. Showing empty states
6. Opening the friends drawer
7. Searching friends
8. Updating registration state
9. Triggering `.ics` calendar downloads

### Static assets

The project uses local images for event photos, profile pictures, organization icons, and UI graphics. Calendar registration is handled through local `.ics` files.

## Technology Stack

### Front end

HTML
CSS
JavaScript

### Design and UI

Custom CSS layout
Responsive sidebar based interface
Modal based event details
Drawer based friends panel
Google Fonts with Inter
SVG icons from Lucide
Local image assets

### Deployment

GitHub Pages

## Repository Structure

```text
UMEvents/
│
├── index.html
├── style.css
├── main.js
├── README.md
│
├── *.png
├── *.jpg
├── *.jpeg
│
└── *.ics
```

## Main Files

### index.html

Contains the structure of the website, including the sidebar, search area, filter list, event cards, friends drawer, help panel, and event detail modals.

### style.css

Contains the visual design of the website, including layout, spacing, typography, buttons, cards, modals, drawers, filters, friend previews, and responsive behavior.

### main.js

Contains the interactive behavior of the website, including event filtering, search, modal controls, carousel behavior, registration interactions, friends panel behavior, and UI state changes.

### .ics files

Calendar files used for event registration. When a user clicks Register, the corresponding event calendar file can be downloaded and added to a calendar app.

## Design Approach

UMEvents was designed around common HCI principles.

### Visibility

Important actions such as search, filters, event details, registration, and friends are visible without requiring users to explore hidden menus.

### Feedback

The interface gives feedback when filters are active, when no results match, and when a user registers for an event.

### Recognition over recall

Users do not need to remember event names. They can browse categories, scan event cards, or use friend activity to discover events.

### Social context

Friend participation helps users make decisions by showing who else is attending an event.

### Error prevention

The reset button helps users quickly recover if their filters or search terms narrow the list too much.

### Simple navigation

Most interactions happen on one page through modals and drawers, reducing page changes and keeping the experience focused.

## How to Run Locally

Clone the repository.

```bash
git clone https://github.com/TheBhavikJain/UMEvents.git
```

Move into the project folder.

```bash
cd UMEvents
```

Open `index.html` in a browser.

You can also use a local static server if preferred.

```bash
python -m http.server 8000
```

Then open

```text
http://localhost:8000
```

## Deployment

The project is deployed using GitHub Pages.

Deployment source

```text
Branch main
Folder root
```

Live website

```text
https://thebhavikjain.github.io/UMEvents/
```

## Current Limitations

UMEvents is a front end prototype. It does not currently include user authentication, a real database, a live recommendation engine, or server side event storage.

Some interactions are simulated on the client side to demonstrate the intended experience.

## Future Improvements

Possible future improvements include

1. Real user accounts
2. Persistent friend lists
3. A database for events and organizations
4. Admin tools for clubs to create events
5. Real event registration tracking
6. Personalized recommendations based on saved interests
7. Integration with University of Manitoba calendars
8. Mobile first layout improvements
9. Accessibility testing with screen readers and keyboard navigation
10. Backend API for event search and registration

## Project Context

This project was completed for COMP 3020 Human Computer Interaction. The focus was on designing and prototyping a usable event discovery experience for university students, with attention to usability, navigation, feedback, and social decision making.
