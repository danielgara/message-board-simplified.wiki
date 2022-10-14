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

## Project execution

1. Once the application is running, you can use postman or another tool to test the project.
2. Before testing the application you should open another command line, to execute the command `php artisan queue:work`. Running this command will instruct Laravel to create an instance of your application and start executing jobs.
3. Then you can test the project. [Here](https://documenter.getpostman.com/view/23843699/2s8479yw2e) you can find the available API endpoints and how to use them.

## Project for production

Before moving your product to production, remember to modify the `.env` file. Put the `APP_DEBUG` variable to `false`. And the `APP_ENV` variable to `production`.

# 2) Project installation with Sail

**Not working not implemented.**

Since I work on a Windows machine, I didn't use Sail. I tried several ways of running the project with Sail in my windows machine, but I got "Ports not available", "Command not found", and many other errores. I have Docker Desktop and the ubuntu app, but it didn't worked for me.

If I found a solution today I will update this page. Thanks!