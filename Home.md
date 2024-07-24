# **Overview**
University Clubs and Events Management System is a Laravel 10 web application designed to streamline the management of university clubs and events. The application supports three distinct user roles: Admin, Student, and Event Coordinator, each with specific permissions and functionalities.

## **Features**

### Admin

* **Full Access**: Admins have comprehensive control over the application.
* **Manage Clubs**: Create, update, and delete clubs.
* **Manage Events**: Schedule, update, and cancel events.
* **Manage Students**: Add, remove, and update student details.
* **Approve Requests**: Approve or reject Event Coordinator requests to join clubs.

### Event Coordinator

* **Join Clubs**: Request to join clubs created by Admins.
* **Organize Events**: Create and manage events within approved clubs.
* **Pending Approval**: Await Admin approval for club join requests.

### Student

* **View Clubs**: Browse and view details of all available clubs.
* **Join Clubs**: Join clubs created by Admins.
* **Join Events**: Participate in events organized by specific Event Coordinators.

### Screenshot

**Dashboard**

![image](https://github.com/user-attachments/assets/e36c1951-552f-4eb8-9dd1-bc7dafc2bb54)

### Student View

![image](https://github.com/user-attachments/assets/19c7d9ac-9416-4cce-a9ba-7e774d6f3ed6)

### Event Creation

![image](https://github.com/user-attachments/assets/66f2b7c2-eb6c-45f7-bdb5-c1dfad248a35)


# Getting Started

## Prerequisites

* PHP 8.x
* Composer
* MySQL or other compatible database

## Installation

**1. Clone the Repository**

> git clone https://github.com/yourusername/university-clubs-events-management.git

**2. Navigate to the Project Directory**

> cd university-clubs-events-management

**3. Install Dependencies**

> composer install

**4. Set Up Environment Variables**

* Copy .env.example to .env
* Configure your database and other environment variables in the .env file

**5. Run Migrations and Seeders**

> php artisan migrate --seed

6. **Start the Application**

> php artisan serve

## Usage

* **Admin Dashboard**: Access to manage clubs, events, and students.
* **Event Coordinator Panel**: Interface for requesting club joins and managing events.
* **Student Interface**: Simple and intuitive view for joining clubs and events.

## Contributing

1. Fork the repository
2. Create a new branch (git checkout -b feature/YourFeature)
3. Commit your changes (git commit -m 'Add some feature')
4. Push to the branch (git push origin feature/YourFeature)
5. Open a pull request

## License

This project is licensed under the MIT License. See the LICENSE file for details.

## Contact

or any queries or issues, please open an issue in this repository or contact the project maintainers.







