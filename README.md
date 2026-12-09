# 🐤 First Task 🧭
> _A small Spring Boot MVC web application that returns plain text and a Thymeleaf-rendered greeting page._

![First Task Demo](first_task_demo.gif)

## 👁️ Overview
First Project Java Spring is a Spring Boot application built with Spring Web, Thymeleaf and Lombok. It has a single controller (`HelloController`) that serves a plain-text response and an HTML view following the MVC (Model-View-Controller) pattern.

## ✨ Features
| Feature | Description |
| - | - |
| **Plain-text endpoint** | `GET /` returns the text `Hello Vistula, in my first Spring controller.` (uses `@ResponseBody`). |
| **Greeting page** | `GET /greeting` renders the `greeting.html` Thymeleaf template with a personalized message. |
| **Request parameter** | The optional `name` parameter sets who is greeted; the default value is `World`. |
| **Static resources** | The greeting page displays the `test.jpg` logo served from `static/images`. |

## 🛠️ Usage
1. Start the application and open `http://localhost:8080` in your browser to see the plain-text response.
2. Open `http://localhost:8080/greeting?name=Vistula` to see the greeting page with the Vistula logo. Without the `name` parameter, the page says `Hello, World!`.

## 📦 Installation
1. Install Java 17 or newer and Maven (or use the included `mvnw` wrapper).
2. Clone the repository and open the project folder.
3. Run `./mvnw spring-boot:run`, or run `FirstProjectJavaSpringApplication` from your IDE.

## 📃 License
Distributed under **MIT License**. See [LICENSE](LICENSE) for more information. Overall, one is allowed to use, copy, modify, distribute, etc. the application and its source code in any way.
