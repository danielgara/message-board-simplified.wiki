# Additional interesting features
Following I present some additional interesting features designed during the development of this project.

## 1) Message board sqlite project with minimalistic CI/CD
Based on a board message project version that doesn't use Laravel Sail. I created a repository called "[message-board-simplified-sqlite](https://github.com/danielgara/message-board-simplified-sqlite)", which can be found [here](https://github.com/danielgara/message-board-simplified-sqlite).

**This sqlite project was:**
* Configured to work with sqlite and a minimal database was added.
* [Dockerized](https://github.com/danielgara/message-board-simplified-sqlite/blob/main/Dockerfile).
* A new un-authenticated route and [controller method](https://github.com/danielgara/message-board-simplified-sqlite/blob/main/app/Http/Controllers/V1/Threads/ThreadController.php#L85) was added to show all threads by pagination.
* A couple of [simple tests](https://github.com/danielgara/message-board-simplified-sqlite/blob/main/tests/Feature/BoardTest.php) were added. 
* A couple of [github workflow actions](https://github.com/danielgara/message-board-simplified-sqlite/tree/main/.github/workflows) were included.
* And a minimalistic CI/CD was defined. 

Next figure shows the minimalistic CI/CD workflow. It is a complete automated process. When the process starts, it takes like five minutes to automatically deploy to production. It uses Watchtower.

**Watchtower** is an application that will monitor your running Docker containers and watch for changes to the images that those containers were originally started from. If watchtower detects that an image has changed, it will automatically restart the container using the new image.

![CI/CD workflow](https://i.ibb.co/52WBhYh/Story-Hunter-drawio.png)

**Note:** the previous implementation has many issues and concerns, about data persistence and more, but it is just a simple example of what I can do.

### Running or checking the sqlite project

* You can find a running version of the sqlite project [here](http://35.232.78.130/public/api/v1/threads).
* If you want to run this project, you just need to install docker and execute the next command `sudo docker run -d -p 80:80 --name message-board danielgara/message-board-simplified-sqlite`

## 2) Message board complex first version

Before implementing this repository, I created a more complex version of the message board project. That version can be found [here](https://github.com/danielgara/laravel-message-board).

This version includes a more flexible but complex architecture. It was designed with:
* [DTOs:](https://github.com/danielgara/laravel-message-board/tree/main/app/DTOs) to transform request into eloquent models.
* [Repositories:](https://github.com/danielgara/laravel-message-board/tree/main/app/Repositories) to separate the database actions in another layer.
* [Interfaces:](https://github.com/danielgara/laravel-message-board/tree/main/app/Interfaces) to define contracts to repositories and allow Dependency inversion.
* [Controllers with dependency inversion of repositories:](https://github.com/danielgara/laravel-message-board/blob/main/app/Http/Controllers/V1/Auth/AuthController.php) to make the system more flexible in case of use another repository with another storage information system.
* [Provider:](https://github.com/danielgara/laravel-message-board/blob/main/app/Providers/RepositoryServiceProvider.php) to inject the proper dependency.

However, code was more complex, methods contained more lines of code, and I cannot use some Laravel elements to avoid breaking some of the architecture rules of the message board complex project. So, that is an unfinished project, and I decided to create the simplified version that I presented to you.