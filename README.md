<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="Fresh 'n Clean. A laundry pickup and delivery web app, built by a team of six at RPI, fall 2024." width="100%"></picture>

**A web app where a driver picks up your laundry, washes it at a laundromat and brings it back.**
Six of us built it at RPI in fall 2024 for ITWS 2110. A customer picks a laundromat on a map, the app finds the nearest free driver, and both follow the order until the laundry is returned.

**[Read the project proposal (PDF)](ProjectProposal/Project%20Proposal%20-%20Web%20Sys%20Team%2011.pdf)** · [Back to my profile](https://github.com/hargrh)

## What it does

| Part | What happens |
|---|---|
| Accounts | Customers and drivers sign up separately and log in with an email and password. Passwords are stored hashed |
| Map | Google Maps shows up to five laundromats near the customer, who picks one and fills in wash and dry instructions |
| Matching | The app assigns the nearest driver who is marked free |
| Tracking | The order moves through pickup, washing and drop-off. The map draws the route for each stage |
| History | Customers and drivers each see their past orders, and each can rate the other |
| Contact | A form on the Our Story page emails the team through PHPMailer |

## How it works

1. **Log in.** PHP pages check the email and password against a SQL database and keep the user in a session.
2. **Find a laundromat.** The browser shares its location, and the Google Maps Places search returns laundromats nearby.
3. **Match a driver.** Drivers who toggle "active" send their position to the database. A PHP script picks the closest free one and saves the order as an active trip.
4. **Follow the order.** The driver presses a button at each stage. The customer's page keeps asking the server for the latest status and driver position. A finished trip moves into the history table.

## Limits

- **No live site.** This repo is the code only. Nothing here is hosted.
- **No payments.** Every order is saved with the same fixed price, and no money moves.
- **Booking ahead is not finished.** The date and time form is labelled "Currently Not Implemented". "Get laundry now" is the working path.
- **No database setup file.** The table definitions are not in the repo, so the app cannot be set up from this code alone.
- **No automated tests.**

## What is in this repo

| Folder or file | What it is |
|---|---|
| `index.php`, `index.js` | The home page |
| `login/` | Create account, log in, profile, change name, email and picture |
| `Schedule/` | The map page and the PHP scripts for drivers, active trips and ratings |
| `History/` | The order history page |
| `ourStory/` | The about page and the contact form |
| `resources/` | The shared header and footer, styles, images, Bootstrap and jQuery |
| `uploads/` | The default profile picture |
| `vendor/`, `composer.json` | PHPMailer, installed with Composer |
| `Documentation/` | The site's legal pages |
| `ProjectProposal/` | The proposal as a PDF |

## Run it

There is no one-step setup. The code expects:

- a PHP web server serving this folder as the site root
- a MySQL-type database named `Users` on the same machine (the code connects with PHP's `mysqli`), with the tables `users`, `providers`, `driver_location`, `activetrips` and `history` (their definitions are not in the repo)
- four environment variables: `PHPUSER` and `PHPPWD` for the database login, `MAPSKEY` for Google Maps, and `GOOGLEPWD` for the contact form's mail account

## Team

Matthew Voynovich, Amanda Ruan, Cole Krushel, Caitlin Yau, Harry Hargreaves and Jackson Baimel. Rensselaer Polytechnic Institute, ITWS 2110, September to December 2024.

Harry made 22 of the team's 195 commits (merges not counted).

This repo is a clean copy of the class repo, [RPI-ITWS/ITWS-2110-F24-VisionaryVortex](https://github.com/RPI-ITWS/ITWS-2110-F24-VisionaryVortex): the same code without the commit history, with logins, meeting notes, photos of people, stock photos and an unrelated class assignment removed. Some pages show missing images as a result.

---

## Original team README

# ITWS-2110-F24-VisionaryVortex

Authors: Matthew Voynovich, Amanda Ruan, Cole Krushel, Caitlin Yau, Harry Hargreaves, Jackson Baimel

# Fresh 'n Clean

**Fresh 'n Clean** is a web-based laundry service platform that connects drivers with customers who need their laundry picked up, cleaned, and delivered. The service provides an easy-to-use interface for scheduling laundry pickups and deliveries, with drivers handling transportation between customers and laundromats.

## Features

- **Driver Signup:** Drivers can sign up to join the service by filling out a registration form.
- **Laundry Pickup/Drop-off:** Customers can schedule laundry pickups and deliveries through the platform.
- **Order Tracking:** Both drivers and customers can track the status of laundry orders. A history of orders is maintained for each user.
- **Location Integration:** Uses the Google Maps API for accurate pickup and delivery location management.

## Roles

- **Customer:** Can create an account, schedule laundry pickups, and track orders.
- **Driver:** Can sign up to pick up and deliver laundry for customers.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP, SQL
- **API:** Google Maps API (for location services)

## Getting Started

### Prerequisites

There are no special prerequisites for installing or running this project. The web app can be accessed via any modern web browser.

### Driver Signup Process

1. Visit the **Fresh 'n Clean** homepage.
2. Click on the "Create Account" link to access the sign-up form.
3. Complete the form with the necessary information to register as a driver.
4. Once registered, drivers can begin accepting delivery orders.

### Customer Workflow

1. Navigate to the **Fresh 'n Clean** homepage.
2. Click on "Login/Create Account" to sign up or log in as a customer.
3. After logging in, go to the "Schedule" page to create a new laundry pickup request.
4. Fill in the required information:
   - Pickup time
   - Pickup location
   - Special instructions (if any)
5. The order will be added to the customer's order history once placed.

## Order Tracking and History

- Customers can access a **History** page from the website to see past and current laundry orders.
- Each order will display important details, such as pickup time, delivery status, and other relevant information.

## Contact and Support

For any issues, questions, or feedback, please reach out via the contact email provided on the "About Us" page on the homepage.

## Contribution

At this time, **Fresh 'n Clean** is not open for external contributions.