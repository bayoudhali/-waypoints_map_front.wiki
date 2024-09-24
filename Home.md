# Waypoints Map Frontend Project

## 1. Project Overview
This is a frontend application for managing routes composed of waypoints, where each waypoint has a position (latitude and longitude) and an ID. Users can:

* Add, edit, and remove routes.
* Edit waypoint positions via text inputs or directly on the map using drag-and-drop.
* Add or delete waypoints.

## 2. Libraries and Technologies Used

* React: Frontend framework.
* TypeScript: Type safety and development support.
* MobX: State management.
* Leaflet & React-Leaflet: Mapping library.
* Leaflet Routing Machine: Route management on maps.
* Axios: HTTP client for making API requests.
* Material UI (MUI): UI component library.
* Commitizen: For standardized Git commits.
* Yarn: Package manager.
* Node.js (v20.10.0): Runtime environment.

## 3. Installation

### Prerequisites:

* Node.js v20.10.0(v20 or higher)
* Yarn (recommended)

### Steps to Install and Run:

**1. Clone the repository:**

`git clone https://github.com/bayoudhali/-waypoints_map_front.git`

`cd -waypoints_map_front`

**2. Install dependencies using Yarn:**

`yarn install`

**3. Start the development server:**

`yarn start`

**4. Build the project for production:**

`yarn build`


## 4. Project Structure

![image](https://github.com/user-attachments/assets/4722020d-8f65-460a-9924-b61f245d40c3)

* **Component-based architecture:** The application is built using a modular approach where each UI component is self-contained.
* **MobX for state management:** State is centralized and managed through MobX stores, allowing for reactivity and cleaner code.
* **Separation of concerns:** Services handle business logic and API interactions, while components focus on rendering UI elements.

## 5. Design Pattern

![image](https://github.com/user-attachments/assets/ea099719-9912-4227-9356-9c9da0eded61)

This architectural blueprint for a React project demonstrates a well-organized and efficient structure where reusable components, built with TypeScript interfaces and styled using Sass, form the foundation. These components are utilized by various pages, which then communicate with the MobX store. The store acts as the **single source of truth**, ensuring consistent and centralized state management across the application. Service functions, invoked by the store, handle the logic and processing needed before interacting with external APIs. This flow ensures a clear separation of concerns, promotes reusability, and maintains a robust and scalable architecture, enhancing both development and maintenance efficiency.

## 6. Usage

### Adding a Route:
* Navigate to the "Add Route" section.
* Enter the route name and add at least two waypoints with latitude and longitude coordinates.

### Editing Waypoints:
* You can edit waypoints directly on the map using drag-and-drop, or by adjusting the latitude and longitude values through text inputs.

### Map Functionality:
* The map is rendered using Leaflet and React-Leaflet. Waypoints are displayed and can be manipulated visually.

### State Management:
* MobX is used to manage the application state across components, providing reactive updates to the user interface.

## 7. Version Control
The project follows a standardized commit message format using Commitizen to ensure consistent and readable commit messages.

### To push the code:
1. Stage your changes:

`git add .`

2. Create a commit using Commitizen by running:

`yarn run commit`

This will guide you through a series of prompts to format your commit message properly.

3. Push the commit to the repository:

`git push origin <branch-name>`

