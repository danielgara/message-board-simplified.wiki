I provide two ways of installing the project.

# 1) Project installation with Composer and XAMPP

## Requirements

* Download and install [XAMPP](https://www.apachefriends.org/index.html). We need a XAMPP version which includes PHP 8.* to work with this project.
* Download and install [Composer](https://getcomposer.org/).

## Project installation 

Follow the next steps to install the project:

1. Download the [repository code](https://github.com/danielgara/message-board-simplified) as zip, and extract it in a location of your choice.
2. Open the project with a IDE tool (such as Visual Studio Code).
3. Launch XAMPP and create a database, you can follow these steps of this [tutorial](https://www.javatpoint.com/creating-mysql-database-with-xampp).
4. Rename the `.env.example` file to `.env`.
5. Modify the `.env` file with your database credentials.
6. Run the command `composer install`.
7. Run the command `php artisan key:generate`.
8. Run the command `php artisan migrate`.
9. Run the command `php artisan serve`. Then, you will see in `http://127.0.0.1:8000/` the laravel application running.

## Project for production

Before moving your product to production, remember to modify the `.env` file. Put the `APP_DEBUG` variable to `false`. And the `APP_ENV` variable to `production`.