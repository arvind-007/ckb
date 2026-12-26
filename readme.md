# Family Tree Profile Showcase

This project is a **static website** designed to visualize and explore a family tree structure. It displays profiles of individuals with their birth year, death year (if applicable), and their respective generations. The goal is to provide an interactive and user-friendly interface for exploring genealogical data through a hierarchical family tree.

## Features

- **Generational View**: Visualize multiple generations of a family tree and the relationships between family members.
- **Individual Profiles**: Each person in the tree has a profile containing details such as name, birth year, death year (if applicable), and family connections.
- **Age Calculation**: Age is calculated from the birth year and death year, which are displayed in the profile.
- **Interactive Tree**: Zoom, pan, and click on nodes to view more details about each person in the tree.
- **Customizable Data**: Easily update and manage family data in JSON format, making it easy to add or remove profiles.

## Demo

You can view a live demo of the family tree on this link (replace this with the actual link to your live project if available).

## Installation

Since this is a **static website**, it doesn't require any server-side configuration. You can simply open it in any modern web browser.

### 1. Clone the Repository

bash

Copy

`git clone https://github.com/yourusername/family-tree-profile-showcase.git`

### 2. Navigate to the Project Directory

bash

Copy

`cd family-tree-profile-showcase`

### 3. Open the Project in a Browser

Open the `index.html` file in your web browser. You can double-click on `index.html` to open it or use any web server if you prefer.

## Usage

### How to View the Family Tree:

1.  Open the `index.html` file in your browser.
2.  The family tree will be displayed with different generations and their relationships.
3.  Click on any person in the tree to view their profile details, such as name, age (calculated from birth year and death year), and family connections.

### How to Add a New Profile:

1.  Open the `data/familyTree.json` file.
2.  Add a new entry with the person's details, including their name, birth year, death year (if applicable), and relationships to other family members.
3.  Save the file, and the new profile will automatically be added to the tree when the page is reloaded.

### How to Customize the Tree Layout:

- The appearance and layout of the tree can be modified in the **CSS** file (`styles.css`).
- You can change colors, sizes, fonts, and tree spacing to better suit your style or needs.

### How to Edit Profile Details:

- Profile details, such as name, birth year, death year, and relationships, are stored in the `data/familyTree.json` file. You can manually edit this file to update profiles or add new ones.

## Project Structure

bash

Copy

`/family-tree-profile-showcase
  /assets # Images and static assets (e.g., icons, profile pictures) /data # JSON file storing family tree data (familyTree.json) /styles # CSS file for styling (styles.css) /scripts # JavaScript for tree logic and interactivity (app.js) index.html # Main HTML file to render the family tree README.md # This file`

### File Descriptions:

- **index.html**: The main HTML file that renders the family tree structure.
- **styles.css**: The CSS file used to style the webpage and tree structure.
- **app.js**: The JavaScript file that handles the interactivity of the tree (e.g., clicking on nodes, zooming, etc.).
- **familyTree.json**: The JSON file that contains the family data, including profiles, relationships, and other relevant details.

## Technologies Used

- **HTML**: Structure of the webpage and family tree.
- **CSS**: Styling for the webpage and tree visualization.
- **JavaScript**: Provides dynamic interactivity such as zooming, panning, and profile display.
- **JSON**: Used to store family tree data and profiles.

## Contributing

We welcome contributions to improve this project! If you’d like to contribute, please follow these steps:

1.  **Fork** the repository.
2.  **Clone** your forked repository to your local machine.
3.  **Create a new branch** (`git checkout -b feature/your-feature`).
4.  Make your changes and **commit** them (`git commit -am 'Add new feature'`).
5.  **Push** to your branch (`git push origin feature/your-feature`).
6.  **Create a pull request** on GitHub.

### Guidelines:

- Please ensure that your code is well-documented and follows the existing coding style.
- Make sure any new features or changes do not break existing functionality.
- Submit only one feature per pull request to make it easier to review.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgements

- Special thanks to the developers of libraries and tools that made it possible to create this family tree visualization.
- Thanks to the open-source community for continuously supporting these technologies.
