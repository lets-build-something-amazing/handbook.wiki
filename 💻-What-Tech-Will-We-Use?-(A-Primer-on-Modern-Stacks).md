**💻 What Tech Will We Use? (A Primer on Modern Stacks)**

One of the most common questions from beginners is: *"What programming language do I need to know?"* Because we haven't decided what we are building yet, we haven't decided what tech we will use! That decision will be made by the community.

However, to give you an idea of what a modern, cloud-based application looks like, here is a breakdown of the *layers* of technology we will likely be choosing from, and the specific tools developers use every day to interact with them.

> NOTE:  You may find this intimidating at first when you see just how much goes into a modern web / cloud-based application, but don't worry.  Very few people have mastered all of it, and probably only slightly more become proficient at all layers of the stack.  Once you find one or a few things that interest you feel free to spend your time digging into them.  A good goal is to become deeply proficient in one or a few things, and to acquire a shallow but useful understanding across everything else.

🎨 **1. The Frontend (The User Interface)**
This is what the user sees and interacts with. In modern web development, this is built on a few core layers of abstraction:

* **HTML & The DOM:** [HTML](https://developer.mozilla.org/en-US/docs/Web/HTML) provides the basic structure of the page. When your browser reads HTML, it constructs a tree-like structure in its memory called the **DOM (Document Object Model)**.

* **CSS (The Skin):** [CSS](https://developer.mozilla.org/en-US/docs/Web/CSS) makes it look good. We might use utility libraries like [Tailwind CSS](https://tailwindcss.com/).

* **JavaScript (The Muscle):** [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) manipulates the DOM to make the page interactive.

* **Web Components:** Browsers natively provide a way to package HTML, CSS, and JS together into reusable, custom elements. You can dive into the definitive resource on them via the [MDN Web Components Guide](https://developer.mozilla.org/en-US/docs/Web/API/Web_components).

* **Frameworks:** To solve the complexity of manual DOM manipulation, teams use frameworks. These span a massive spectrum:

  * **Micro-frameworks** (like [Alpine.js](https://alpinejs.dev/)): Ultra-lightweight tools designed to just sprinkle a little interactivity onto an otherwise simple web page.

  * **Enterprise-grade Frameworks** (like [Angular](https://angular.dev/) or [Next.js](https://nextjs.org/)): Massive, "batteries-included" tools that provide strict rules, built-in routing, and deep structure specifically designed for massive corporate teams.

  * **The Middle Ground:** Wildly popular core libraries like [React](https://react.dev/), [Vue.js](https://vuejs.org/), or [Svelte](https://svelte.dev/).

  * *The Takeaway:* Think of these frameworks as robust wrappers around the DOM—they handle the heavy lifting of figuring out what needs to update on the screen automatically.

* 🛠️ *Developer Tools:* You use a browser's built-in [Developer Tools (F12)](https://developer.chrome.com/docs/devtools) to inspect the DOM directly.

⚙️ **2. The Backend (The Brain/Logic)**
This is the hidden server-side code. It handles business logic, security, and talking to the database.

* **The Language:** The core programming language where the raw logic is written (e.g., [Python](https://www.python.org/), [Node.js](https://nodejs.org/), [Go](https://go.dev/), [C# (.NET)](https://learn.microsoft.com/en-us/dotnet/csharp/)), or [Java](https://docs.oracle.com/en/java/javase/26/docs/api/index.html).

  > 🧩 **A Note on Programming Paradigms:** Once a team picks a language, they have to decide *how* to organize their code. You will often hear developers discuss four main philosophies:

  > * [Procedural](https://en.wikipedia.org/wiki/Procedural_programming): Writing code top-to-bottom, like a step-by-step recipe.
  >
  > * [Object-Oriented (OOP)](https://en.wikipedia.org/wiki/Object-oriented_programming): Grouping data and actions into noun-like "Objects" (e.g., creating a `User` object that holds a name and has a `login()` action).
  >
  > * [Functional (FP)](https://en.wikipedia.org/wiki/Functional_programming): Treating code like a mathematical assembly line, where data is passed through [pure functions](https://en.wikipedia.org/wiki/Pure_function) without modifying the original data.
  >
  > * [Declarative](https://en.wikipedia.org/wiki/Declarative_programming): a software development paradigm that focuses on what the program should accomplish rather than how to achieve it.

  > ** *Often you will find that projects that become large enough will run a combination of all 4 in different places within their code.*

* **The Framework:** Developers use backend frameworks (like [FastAPI](https://fastapi.tiangolo.com/) or [Django](https://www.djangoproject.com/) for Python, or [Express](https://expressjs.com/) for Node.js), or the [Spring Framework](https://docs.spring.io/spring-framework/reference/index.html) for Java to provide a robust, structured foundation for building web servers quickly.

* **Libraries:** Pre-written chunks of code you pull in to solve specific problems (like handling encryption or secure logins) instead of writing them from scratch.

* 🔌 *A Note on APIs:* The Frontend talks to the Backend through an [API (Application Programming Interface)](https://aws.amazon.com/what-is/api/)! Think of it as a restaurant menu. The frontend "orders" data, and the backend "cooks" it up.

* 🛠️ *Developer Tools:* Backend engineers use API testing tools like [Postman](https://www.postman.com/) or [Insomnia](https://insomnia.rest/) to send fake "orders" to their code.

🗄️ **3. The Database (The Memory)**
Where user data and application states are stored securely.

* *Examples we might consider:* Relational tables like [PostgreSQL](https://www.postgresql.org/), or Document stores like [MongoDB](https://www.mongodb.com/).

* 🛠️ *Developer Tools:* Visual GUI clients like [DBeaver](https://dbeaver.io/) or [Prisma Studio](https://www.prisma.io/studio) to look at the data tables safely.

🚦 **4. Message Brokers & Queues (The Traffic Directors)**
Sometimes the backend gets asked to do a massive chore (like sending 10,000 welcome emails or processing a large video). Instead of making the user wait on a loading screen or crashing the server, the backend drops the task into a waiting line (a queue) to be processed safely in the background.

* *Examples we might consider:* [Apache Kafka](https://kafka.apache.org/) for massive real-time data streams, or [RabbitMQ](https://www.rabbitmq.com/) for traditional task routing.

* 🛠️ *Developer Tools:* Developers use Cloud Provider Consoles or specialized CLI tools to monitor the length and health of these queues in real-time.

  > ⚡ **A Note on Reactive Programming:** Historically, systems often relied heavily on **Batch Processing**—saving up a massive pile of data all day and running it through the system overnight. Message Brokers help facilitate a modern approach called [Reactive Programming](https://projectreactor.io/docs/core/release/reference/reactiveProgramming.html) (or Event-Driven Architecture). Instead of waiting for a batch, the system reacts *instantly* as new data arrives, processing it piece by piece in real-time. It’s the difference between doing your laundry once a month versus washing each shirt the second it gets dirty!

🧠 **5. AI Integration (The "BYOK" Layer)**
We want to learn modern AI workflows, likely integrating AI features where you "Bring Your Own Key" (BYOK).

* *Examples we might consider:* The [OpenAI API](https://platform.openai.com/docs/overview), [Anthropic (Claude)](https://docs.anthropic.com/en/docs/welcome), or [LangChain](https://www.langchain.com/) for orchestrating complex AI tasks.

🏗️ **6. The Dev Environment (How we code together)**
*This is the one thing we HAVE decided on!* We will use zero-cost [GitHub Codespaces](https://github.com/features/codespaces) & [DevContainers](https://containers.dev/).

* 🛠️ *Developer Tools:* You click a link and a fully configured [VS Code](https://code.visualstudio.com/) editor opens in your browser, identical to everyone else's on the team.

🚢 **7. DevOps & Kubernetes (Hosting & Scale)**
How the app gets to the internet and survives a million users.

* **Containers:** We pack the app into a standard box using a tool like [Docker](https://www.docker.com/) or [Podman](https://docs.podman.io/en/latest/) so it runs the same everywhere.

* **Orchestration:** If our app goes viral, [Kubernetes](https://kubernetes.io/docs/home/) acts like a traffic cop, cloning containers when traffic spikes and destroying them when it slows down.

* **Pipelines (CI/CD):** We use tools like [GitHub Actions](https://github.com/features/actions) to automate testing and deployment.

### 📖 The LBSA Tech Glossary

*A quick cheat sheet of the technologies and concepts linked above!*

**Frontend Tools**

* **Tailwind CSS:** A tool that lets you style web pages rapidly without writing custom CSS files.

* **React / Vue.js / Svelte:** Popular core tools that make building complex, interactive user interfaces much easier by breaking them into reusable "components".

* **Alpine.js (Micro-framework):** A tiny library you can add to a basic HTML page just to add simple things like dropdown menus or tabs without heavy setup.

* **Angular / Next.js (Enterprise-grade):** Massive frameworks that include everything a large corporate team needs out of the box, ensuring everyone writes code the exact same way.

**Backend & Architecture Concepts**

* **Object-Oriented Programming (OOP):** A style of coding where you organize logic into "Objects" (nouns) that have their own properties and actions.

* **Functional Programming (FP):** A style of coding where you organize logic into pure functions (verbs) that take in data, calculate a result, and return it without changing the original data.

* **Batch Processing:** Collecting a large amount of data over time and processing it all at once (like running an overnight server job).

* **Reactive Programming:** A style of architecture where the system responds to data or events the moment they happen, passing them through real-time pipelines rather than waiting on a schedule.

* **Node.js:** A tool that lets developers write backend server code using JavaScript (which was originally only used for the frontend).

* **Express / FastAPI / Django:** Frameworks that provide pre-built scaffolding for web servers so developers don't have to invent the wheel for every project.

* **Postman / Insomnia:** Software that lets you test an API without needing to build a frontend website first.

**Databases & Queues**

* **PostgreSQL:** A highly reliable, traditional database that stores data in strict rows and columns (like Excel).

* **MongoDB:** A flexible database that stores data as open-ended documents rather than strict tables.

* **Apache Kafka / RabbitMQ:** Tools that act as a waiting room for data. They hold onto tasks or messages safely until the backend is ready to process them.

* **DBeaver / Prisma Studio:** Applications that let developers look inside their databases visually, rather than using complex terminal commands.

**AI & Orchestration**

* **LangChain:** A framework that acts like "glue" for AI. It helps you chain together multiple AI steps (e.g., search Google -> read PDF -> summarize for user).

* **Docker:** A tool that bundles your code and all its dependencies into a single, portable "container."

* **Kubernetes:** A system originally built by Google that manages thousands of Docker containers automatically, keeping them online when traffic spikes.

* **GitHub Actions:** A robotic assistant built into GitHub that can automatically run your tests and push your code to a live server every time you hit "Save".

> 🤖 **A Pro-Tip on Learning (Use AI!):** If you ever feel lost reading the documentation linked above or run into a confusing concept, **ask an AI** (like ChatGPT, Claude, or Gemini)! Many people struggle to find everyday uses for AI, but technology and programming are where these models truly shine. Because there is such a massive wealth of free, open-source technical documentation and code on the internet, AI models are exceptionally good at explaining tech concepts, breaking down jargon, and acting as your personal 24/7 tutor. Lean on them!

**Your Homework:** Pick one of the links above that sounds interesting to you, dive into their official documentation, and try to read their "Getting Started" page! If you get stuck, test out the Pro-Tip above!
