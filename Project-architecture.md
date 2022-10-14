# Project architecture

Next figure shows the project architecture.

![project architecture](https://i.ibb.co/yns9wZY/Story-Hunter-architecture-drawio.png)

## Project execution flow example

1. Other applications communicate to the system trough the REST mechanism. The point of entry is the [api.php](https://github.com/danielgara/message-board-simplified/blob/main/routes/api.php) file.
2. The `api.php` file applies some middlewares and authentications to specific group of routes (when it applies). Then, the `api.php` file passes the request to controllers methods.
3. Some controllers methods receives as a parameter classes which inherited the Laravel `FormRequest` class. If the current route is associated with a controller method which receives some of these classes, such as the [UserThreadMessageController.updateMessage](https://github.com/danielgara/message-board-simplified/blob/main/app/Http/Controllers/V1/Threads/UserThreadMessageController.php#L79), then the FormRequest class is executed and some validations and authorizations are applied. In this example, the [UpdateMessageRequest](https://github.com/danielgara/message-board-simplified/blob/main/app/Http/Requests/Message/UpdateMessageRequest.php) is executed.
4. The controller methods are executed. Commonly, controller methods import Eloquent models, to access data from the database, such as the [Message](https://github.com/danielgara/message-board-simplified/blob/main/app/Models/Message.php) model. And before sending the response to the user, the data is transformed using Laravel resources, such as using the [MessageResource](https://github.com/danielgara/message-board-simplified/blob/main/app/Http/Resources/MessageResource.php).

## Project main layers and elements
* **app/Http/Controllers/:** contains the controllers.
* **app/Http/Requests/:** contains the request validations and authorizations.
* **app/Http/Resources/:** contains the model resources to transform the data before sending the response.
* **app/Jobs/:** contains the project jobs.
* **app/Models/:** contains the Eloquent models with their relationships and methods.
* **database/migrations/:** contains the database migrations.
* **routes/api.php:** contains the api routes with the use of middlewares when applies.
