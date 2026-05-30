**🗺️ What is an SDLC? (The Lifecycle of a Feature)**

Welcome! To bridge the gap between beginner tutorials and real-world engineering, we aren't just going to blindly type code. We are going to build this project using standard industry workflows, also known as a **Software Development Life Cycle (SDLC)**.

If you want to know "how the sausage is made" on a professional team, here is the exact lifecycle of how a feature gets built:

📋 **1. The Backlog & Tickets**
Work doesn't happen randomly. It starts with planning and reporting (e.g., a community member requests a feature or reports a bug).

* **Ticketing:** These requests are turned into "Tickets."

* **Triage:** We prioritize the tickets and map out *dependencies* (e.g., "Nobody can start Ticket B until Ticket A is finished").

* **Assignment:** Small tickets are assigned to individuals. Large features are assigned to a team, who then break the work down into even smaller tasks for each member.

🌿 **2. Branching Out**
You never write code directly into the main, live application.

* When a developer takes a ticket, they create a **Branch**.

* A branch is essentially a safe, forked copy of the current application. The developer writes, breaks, and fixes their code inside this isolated personal branch without affecting anyone else on the team.

🤖 **3. Automation (CI/CD) & Environments**
Once the code in a branch is ready, it moves through different "Environments." This process is highly automated:

* 💻 **1️⃣ DevContainers & Automated Tests (CI):** You build the code in your personal branch (using our zero-cost DevContainers). When you add a new feature or fix a bug, it is best practice to write code that *tests* your changes to ensure nobody else accidentally breaks your work in the future. We generally write two types:

  * **Unit Tests:** Checking one tiny, isolated piece of code (e.g., "does this math calculation work?").

  * **Integration Tests:** Checking if different pieces of the app play nicely together (e.g., "does the submit button successfully talk to the database?").
    Before you are allowed to merge your code, automated robots (Continuous Integration) run all these tests. Your code cannot move forward until every single test passes!

* 🧪 **2️⃣ QA / Staging Environment:** Once your code passes the robots, it gets merged into a "Staging" branch—a perfect replica of the live app, with the single exception being that your code is also now part of that replica. This is where *humans* get involved. Testers and community members act as end-users to deliberately try and break the app, find hidden bugs, and suggest improvements to the User Experience (UX).

  > 🤝 **A Note on QA Collaboration:** Sometimes testers and developers might disagree on how a feature should behave, look, or be worded—especially if the original ticket wasn't perfectly explicit. *This friction is completely normal!* Everyone's opinion is valid, and this is strictly a collaborative part of the process, never a place to get upset or defensive. As we work together and refine our understanding of the goal, a "best option" almost always emerges naturally. Always frame this stage in your mind as a **process of discovery, not a process of debate.**

* 🚀 **3️⃣ Production:** Once human QA has reviewed your changes and have not found any issues, and documentation is updated, the code is merged into Production! This is the live app the end user sees. At this point, all other developers sync their personal branches to match this new, updated version of the app.

### 📚 Deep Dive Resources (Optional Homework)

Want to dig deeper into how the pros do this? Here are some fantastic, beginner-friendly resources to explore:

* **The Process:** [Atlassian's Agile Coach Guide](https://www.atlassian.com/agile) (The gold standard for understanding Agile teams and tickets).

* **The Code Splitting:** [Understanding GitHub Flow](https://docs.github.com/en/get-started/quickstart/github-flow) (A great visual guide to how branches and Pull Requests work).

* **The Robots:** [What is CI/CD? by Red Hat](https://www.redhat.com/en/topics/devops/what-is-ci-cd) (A fantastic plain-English explanation of automation).

* **Unit Testing:** [Engineering Fundamentals Playbook](https://microsoft.github.io/code-with-engineering-playbook/automated-testing/unit-testing/)

* **Integration Testing:** [Engineering Fundamentals Playbook](https://microsoft.github.io/code-with-engineering-playbook/automated-testing/integration-testing/)

> 🧪 **A Note on Experimentation:** While these resources outline standard industry practices, you will have the freedom to experiment here! We want you to get a feel for how these processes work so you can formulate your own opinion on what works best for *you*. For example, I have done development work using almost all of the Agile frameworks explained in the Atlassian link above. I've found that if I am just as meticulous about my planning as I am about my work, my personal preference for development is actually **Kanban**—even though it is often listed as a process favored by IT or HR. We will figure out our own perfect rhythm together!
