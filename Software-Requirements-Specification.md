
# Technology Requirements

This explains the different technologies used to build **ClassConnect**:

## User interface:
* **SvelteKit**: This is a modern and efficient framework that helps create **ClassConnect's** responsive and interactive design.
* **Threlte**: This library combines 3D features (from Three.js) with SvelteKit, allowing for the creation of 3D elements within the educational platform.

## Backend:
* **SvelteKit Server Actions**: Instead of using a separate backend framework, ClassConnect utilizes SvelteKit's built-in forms and server actions for handling backend logic. This keeps the application tightly integrated and simplifies development.

## Testing:
* **Svelte Testing Library**: This is a tool for testing the individual parts (components) of the user interface.
* **Vitest**: This uses built-in NestJS tools to test how the application interacts with data (APIs).
* **Cypress**: This is a more advanced tool for testing the entire user experience from start to finish.

## Storage:
* **AWS S3 Bucket**: This is used to handle form submissions and efficiently store user docs and images, including 3D elements used in **ClassConnect**.
* **MongoDB Atlas**: This is the database that holds all of **ClassConnect's** information, chosen for its flexibility and ability to handle growth.

# Appendix

[Software Requirements Specification V1](SRS-V1)