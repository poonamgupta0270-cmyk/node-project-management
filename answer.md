# Understanding Project Management in NodeJS

## a. Package Managers

### What is a Package Manager?
A package manager is a tool that helps developers install, update, remove, and manage external libraries (packages) required for a project.

Example:
Instead of writing everything from scratch, we can use ready-made code like Express for server creation.

### Why do we need Package Managers in Backend Development?
- Backend projects use many libraries
- Package managers save time
- They automatically download required packages
- They keep versions consistent for all developers

### Problems Faced if Package Managers Are Not Used
- Manual downloading of libraries
- Version mismatch between developers
- Difficult to update or remove dependencies
- Project becomes hard to maintain

---

## b. NPM (Node Package Manager)

### What is NPM?
NPM is the default package manager for Node.js.  
It helps install and manage JavaScript packages used in backend applications.

### Why is NPM Important for Node.js Applications?
- Manages project dependencies
- Keeps track of installed packages
- Makes project setup easy
- Allows sharing projects with others

### How NPM Helps in Managing Dependencies
- Automatically installs required packages
- Stores dependency details in `package.json`
- Ensures same package versions using `package-lock.json`

Example:
```bash
npm install express
