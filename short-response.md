# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1:

Why is it unsafe to make requests to a third-party API (like Giphy) directly from frontend JavaScript code? What specific risk does this create, and how can a malicious user exploit it?

**Your answer here**:

It is unsafe to call a third-party API directly from frontend JavaScript because the API key must be included in the client-side code, which is visible to anyone using the application. A malicious user could inspect the network requests or view the source code in the browser to find the API key. Once they have the key, they could use it to make their own requests to the API, potentially exceeding usage limits or causing the owner to be charged. This exposes the application to abuse and unauthorized access.

## Question 2:

What is the proxy server strategy? How does it help avoid exposing API Keys in client-side code while still providing access to APIs that require keys?

**Your answer here**:

The proxy server strategy involves sending requests from the frontend to your own backend server instead of directly to the third-party API. The backend server stores the API key securely and makes the request to the external API on behalf of the client. The server then returns the data to the frontend without exposing the key. This allows the application to use APIs that require keys while keeping sensitive credentials hidden from users.

## Question 3:

What is an environment variable, and why do we store API keys in a .env file instead of directly in source code? What role does .gitignore play in this setup, and what could go wrong if the .env file were accidentally committed to GitHub?

**Your answer here**:

An environment variable is a value stored outside the source code that can be accessed by the application at runtime. API keys are stored in a .env file so they are not hardcoded into the codebase and can remain private. The .gitignore file prevents the .env file from being committed to GitHub, which protects the key from being publicly exposed. If the .env file were accidentally committed, anyone could access the API key and misuse it, potentially leading to security risks or unexpected costs.
