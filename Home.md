# Waypoints Map Frontend Project

## 1. Project Overview
This is a frontend application for managing routes composed of waypoints, where each waypoint has a position (latitude and longitude) and an ID. Users can:

* Add, edit, and remove routes.
* Edit waypoint positions via text inputs or directly on the map using drag-and-drop.
* Add or delete waypoints.

No persistence is required, and the list of waypoints is managed locally within the React application.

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



