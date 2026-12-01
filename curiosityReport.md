# Curiosity Report: Playwright and Browser Agents

Playwright is a great tool we used in creating frontend tests for our jwt-pizza project. Recently, I have been exploring different tools I can give to my AI agents to automate different aspects of life. I am doing this for two reasons. First, I think AI agents have a lot of power and I like finding their boundaries. Second, I think AI agents have and will continue to change how humans interact with computers. Now during the class it was pretty easy to create the necessary Playwright tests by simply clicking through the website and recording the actions. But I started thinking about how Playwright could be used by AI agents. From a DevOPS perspective AI agents can explore your site, conduct exploratory and smoke tests on new UI’s and interfaces, and overall help identify trouble areas. In this use case it the best practice is to only allow the agent access to development or staging environments. Giving the agent access to the production environment could cause unexpected issues. AI agents with Playwright also allow for automating low frequency tests easier. For example complete end-to-end testing is expensive and takes a long time and so is usually a low frequency test. Using AI agents with Playwright tools to complete these tests when needed allows for developers to spend time else where while the tests run.

What I am more interested in is how it can be used to automate things like market research, finding suppliers, advertising assessment, and other business functions. In other words, can it be a tool used to automate tasks that small business owners need to do but take time away from what makes them money. AI agents can already access the internet through a myriad of tools but in my experience these tools are mostly for searching the web not interacting with web apps and tools. So, I wondered if anyone had adapted Playwright to fill in the gap. The short answer is yes but guardrails are needed.

Browser agents, as they are called, are powerful tools that can interact with webapps to perform actions other than research. The Microsoft Playwright dev team has provided an MCP server, and a Playwright CLI that agents can use. This provides significant advantages over vision-based browser agents. First, it is rather simple to use with existing agent frameworks. Second, it is more deterministic and allows the agents to perform task with fewer tokens. Third, it is layout independent as it works with the entity tree for the websites. Fourth, the AI agent is merely the brain while the tools execute the work it prescribes. The main issue with using these tools with an ai agent in your browser is the agent works with your authority. This means it can do things with real world consequences hence the need for guard rails. Based on the articles I read these guardrails generally follow the same path. Only allow the agent to do certain well-defined tasks and keep a human-in-the-loop and permission structure for the tasks given to the agent. Overall, Playwright and other browser tools help agent perform tasks that would otherwise require a human.

I was also interested in how these tools could be used with local agents. In *Webwright: A Terminal Is All You Need* by Yadong Lu, Lingrui Xu, Chao Huang, and Ahmed Awadallah, Microsoft Research, The University of Hong Kong, they showed a local agent using bash and writing Playwright code could perform tasks reasonably well.

In conclusion give AI agents the ability to interact with a browser and webapps via Playwright is an amazing tool that allows people to automate everyday tasks with natural language. It is especially powerful when used in DevOPS for exploratory tests, smoke tests, and expensive-long end-to-end tests. Playwright has given agents a way to interact with the web and humans a new way to interface with technology.

# Installing Webwright

Installing and setting up Webwright is easy. Follow the steps below.

1. Clone the repository here: <https://github.com/microsoft/CUAWright.git>
2. In the projects root directory run the following to set up the project
    1. `pip install -e .`
    2. `playwright install chromium`
3. Set your model key as an environment variable, for example `export OPENAI_API_KEY="your-key"`, or put it in a shell file that exports it and point the `credentials_file` setting in `base.yaml` to that file. If you are using a local model you will need to create a new .yml file with the run configuration for your local model.
4. Start a task by running a command that looks like the following

    ```bash
    python -m cuawright.webwright.run.cli main \
        -c base.yaml -c model_openai.yaml \
        -t "Report the page title and the destination of its main link." \
        --start-url https://example.com \
        --task-id demo_openai \
        -o outputs/default
    ```

This uses your api key to start a session with your model. Then the model will go to the website designated by `--start-url` and write a Playwright file to complete the task you gave it in -t. The generated Playwright script can be run whenever you need to without using an AI agent. This is powerful because you can automate any repeatable task such as looking at a suppliers inventory and it will only return the product you told the AI agent to find. Since Webwright works off of shell commands using a coding agent as the brain, then having it use Webwright to automate browser sessions works well. If you want a persistent browser session for each script you need to either use Browserbase with a paid api key, or change -c base.yaml to -c persistent_browser.yaml for a local browser to stay active as each task is created.

# Sources

Lu, Y., Xu, L., Huang, C., & Awadallah, A. (2026, May 4). *Webwright: A terminal is all you need for web agents*. Microsoft Research. <https://www.microsoft.com/en-us/research/articles/webwright-a-terminal-is-all-you-need-for-web-agents/>

Mehta, G. (2026, June 29). *What is Playwright MCP? The complete guide for QA & engineering teams (2026)*. ThinkSys. <https://thinksys.com/qa-testing/what-is-playwright-mcp/>

Microsoft. (2026). *CUAWright* (Version 0.2.0) [Computer software]. GitHub. <https://github.com/microsoft/CUAWright>

Zhou, S., Xu, F. F., Zhu, H., Zhou, X., Lo, R., Sridhar, A., Cheng, X., Ou, T., Bisk, Y., Fried, D., Alon, U., & Neubig, G. (2024). *WebArena: A realistic web environment for building autonomous agents* (arXiv:2307.13854v4) [Preprint]. arXiv. <https://doi.org/10.48550/arXiv.2307.13854>
