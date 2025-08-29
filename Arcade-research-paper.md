# Svelte 4 + Electron Research Paper  
_The "Electron app" was developed in 2025._

---

## What They Had

### The Software

The original Arcade software was composed of multiple components:

1. A React web app  
2. An Express-based API  
3. Two separate scripts:  
   - One to load the LED matrix  
   - One to handle controller mappings  

When onboarding to the Arcade project, we immediately noticed how complex the setup process was. Users had to launch multiple independent services — a React app, an API server, and two separate scripts — just to get the software running. This made the system inaccessible to non-technical users, which was unacceptable given the intended audience.

Upon reviewing the codebase in more detail, we found several problematic coding practices. For example, when searching for installed games, the app would scan the entire Downloads folder — a slow and inefficient process. Additionally, the file path for the games directory was hardcoded, meaning users would need to modify the source code if they moved the project to a new machine.

The API was being used solely to fetch game names and file paths for the React front end to display and launch. This added unnecessary complexity, especially since all the files were local. The extra layer of communication introduced more points of failure and slowed down the system.

### The Problems

- Required extensive manual setup  
- Overly complex architecture  
- Many potential points of failure  
- Inefficient and fragile code  


---

## The Solution

We chose to scrap the legacy codebase and start from scratch. There were several reasons for this decision:

- The existing architecture was too complex for both developers and users  
- Modern alternatives could achieve the same goals with much less overhead  
- A single, unified application would be more maintainable and user-friendly  

Rather than maintaining two separate applications (a frontend and a backend), we decided to consolidate everything into one streamlined application.

---

## What We Changed

### Evaluated Options

We considered the following technologies:

1. A C# desktop application  
2. React Native  
3. Flutter  
4. Electron with a frontend framework  
5. A custom Linux-based OS  

### Our Choice

We chose **Electron** because it allowed us to build a cross-platform desktop application using technologies we were already familiar with (JavaScript, HTML, CSS). even thought currently we only be building to windows it also will allow up to grater our scop in the future if needed.  It also required the least amount of time to learn and implement, making it ideal for fast development.

Next, we had to choose a frontend framework. The options we considered were:

- React  
- Svelte  
- Vanilla JS  
- Angular
- Next JS

We ultimately chose **Svelte** for several reasons:

- It’s widely used across other projects in the BIT studio and in web development generally  
- It compiles to highly efficient JavaScript with minimal runtime overhead  
- Personally, I had the most experience with Svelte — and quite honestly, F React

---

## What is [Svelte](https://svelte.dev/)

Svelte is a modern frontend framework that compiles your code to vanilla JavaScript at build time, rather than using a virtual DOM like React or Vue. This means apps built with Svelte are generally faster and more lightweight. Its syntax is clean and beginner-friendly, making it ideal for rapid development and easy maintenance.

---

## What is [Electron](https://www.electronjs.org/)

Electron is a framework for building cross-platform desktop applications using web technologies. It combines Chromium and Node.js into a single runtime, enabling developers to build apps with HTML, CSS, and JavaScript that run on Windows, macOS, and Linux - all from one codebase. It's a popular choice for teams who want to avoid platform-specific development while maintaining full control of the user interface.

---

# User Interface
---

The user interface is all that the user will see, and the experience they will have with our cabinet is directly linked with how we choose to present our User Interface.

Ultimately as we are building an arcade cabinet, it seemed fitting to go with a more retro aesthetic. But the real struggle was more trying to figure out what that meant for us, and our machine.

## Considerations
--

When thinking of the feeling of retro, colour was the first thing that came to my mind, bright and happy feeling colours which is not only attention grabbing, but sends a feeling of joy. There is also the problem of showing all information possible on the screen, however being simple enough that it does not cause cognitive overload for the user. That is extremely important because if the first thing you experience, especially as a first time user (on a type of system a lot of people today may not be super familiar with) is friction. Friction points add up, and when older games that we are running also cause friction to those unfamiliar it was the best course of action to make this as simple as possible.

### Inspirations
--
Carousel from newer mobile apps:
<img width="1200" height="600" alt="carousel-ui" src="https://github.com/user-attachments/assets/2e529982-3e97-4870-933e-29b68c0f6b4f" />

Found Playstation UI:
![45067064555_25757b8198_b](https://github.com/user-attachments/assets/038676b4-1c7e-49e4-aa2b-7c94652d5a21)


## Decisions
--

Ultimately, we decided on sharp, bright colours to initially engage the players, this means that the eyes are caught and gives us an 'in'. Then we added a carousel so that we can present the first game in a list, while also being to present more options, giving a clear view that you can navigate left and right without having to conform to the modern grid based system, popularized by the Windows 8 operating system.

---
