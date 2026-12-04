FreeMind AI --- Android Edition 
Welcome to FreeMind AI! This project is a browser-based AI workspace made with phones in mind, especially Android. The idea is to bring a few useful tools together in one place: AI chat, model discovery, portable memory notes, and a Code Lab for exploring how different programming languages can work together.
 What can it do?
 Chat with different AI providers
FreeMind AI can connect to providers such as OpenRouter, Google Gemini, Groq, Hugging Face, and Cerebras using your own API key.
You can choose a provider, look for available models, and use the model controls to explore your options. The OpenRouter scanner checks its model catalog for models listed with zero text-input and text-output pricing. The model-ranking panel gives estimated capability tiers, so treat those as rough guides rather than official benchmark scores.
Keep in mind that each provider has its own rules, usage limits, and model availability. A model showing up in the list doesn't guarantee every request will work.
 Keep portable memory notes
You can save useful project details, preferences, or other notes that you want to include as chat context. You can also import and export notes as JSON, making it easier to move them between browsers or projects.
These notes aren't a cloud-sync service, so don't assume they automatically follow you to every device.
 Explore different coding languages
The Polyglot Code Lab gives you starter examples for ten combinations of technologies:
HTML + CSS + TypeScript + Python + SQL
TypeScript + Node.js + SQL
Java + SQL REST API
C# / .NET + SQL REST API
Go API + TypeScript frontend
PHP + MySQL + HTML
Kotlin Android + Python API
Rust service + Python client
C++ library + Python FFI
HTML + CSS + JavaScript
Pick a stack and an integration focus to generate a preview. You can browse the example files, copy code, download the selected file, or export the preview set as a JSON manifest.
One important thing: these are starter examples to help you understand how a project can be organized. They aren't complete, production-ready apps, and the languages won't automatically run together just because they're in the same stack. Depending on the example, you'll still need runtimes, packages, an API server, database setup, environment variables, or other configuration.
 Getting started
Open freemind_ai_polyglot_preview.html in a modern browser. Chrome on Android is a good option.
Choose an AI provider on the unlock screen.
Enter a valid API key for that provider and connect.
Use the model controls to find models or scan OpenRouter's catalog.
Start chatting, or open Polyglot Code Lab to explore the coding examples.
Add, import, or export memory notes whenever you want to keep project context handy.
The AI features need an internet connection and a working API key.
🌐 Host it on GitHub Pages
You can publish the browser interface as a website with GitHub Pages:
Create a repository on GitHub.
Upload freemind_ai_polyglot_preview.html.
Rename the file to index.html if you want it to open as the site's homepage.
Go to the repository's Settings → Pages.
Choose the branch and folder where index.html is stored, then save.
Once GitHub Pages publishes the site, open the URL shown in the Pages settings.
What GitHub Pages can---and can't---do
GitHub Pages serves static website files like HTML, CSS, and JavaScript. It doesn't run backend servers for Python, Java, C++, Go, PHP, or databases. If you want those languages to execute on a server or need a database, you'll need to host a backend separately and connect the website to it.
🔐 API keys and privacy
FreeMind AI asks you to provide your own API key. The app indicates that keys are kept in page memory instead of being saved to local storage, and browser requests go directly to the provider you choose.
Still, a key used in a browser can potentially be exposed while the app is running. Never paste API keys into the source code or commit them to a public GitHub repository. For a public-facing deployment, a separate backend with authentication, rate limiting, HTTPS, and suitable origin restrictions is safer. Keep database passwords and other server secrets out of frontend files, too.
🛠️ If something doesn't work
The model list is empty - Check that you've selected the right provider. - Make sure your API key is valid and your internet connection works. - Try scanning the OpenRouter catalog again if you're using OpenRouter.
Chat requests fail - Check that the API key belongs to the selected provider. - Check the provider's usage limits and whether the model is available. - Some providers restrict requests made directly from a browser, so a request may fail even when the key looks correct.
A code preview doesn't run - The Code Lab displays starter source files; it isn't a universal compiler or code execution service. - Check whether the example needs a runtime, dependencies, an API server, or a database before it can run.
