## Repository Contents
This repository only hosts the files used to generate a static website using Docusaurus and host it with GitHub Pages. Below is a summary of the architecture of the file system and its contents:



### Generic GitHub Files

- `.github/workflows/` - Contains workflow file for the repository's actions
    - `*.yml`
- `.gitignore` - Specifies intentionally untracked files to ignore
- `.gitmodules` Configures the URLs and file paths of any submodules, which are repositories nested within the repository *(see below)*
- `LICENSE.md` - Generic descriptor for the repository's licensing
- `README.md` - Generic descriptor for the repository and its contents



### Docusaurus Files

- `docs/` - Contains the website content
- `src/` - Contains files configure the appearance of the webpage
- `static/` - Contains any static assets for the website; files are copied to the root of the build directory 
    - `img/` - Contains images for the website
        - `favicon.ico` - Image used for the website's favicon (icon shown in broswer tab)
    - `files/` - Contains files for the website
- `docusaurus.config.ts` - Configuration file for building a website with the Docusaurus SSG
- `sidebar.ts` - Configuration file for content layout of the sections and individual webpages
- `package.json` - Manifest of the node modules used to build the website
- `package-lock.json` - An exact, versioned dependency tree for package.json
- `tsconfig.json` - Not used by Docusaurus; added just for editor experience



## Instructions
This is a brief summary of how to utilize this repository, when updating the content of the website:


1. Clone the repository
1. Install all the Node packages
    ```sh
    npm install
    ```

> [!IMPORTANT]  
> Users will need to install Node.js on their computer before they can install the required Node packages.




### Serve Locally
To build and serve the website locally on your computer, run the `npm run start` command. This allows users to preview their changes before commiting them. Additional [option flags](https://docusaurus.io/docs/cli#options) can be used to control the IP address, port, if a browser tab opens, etc.


> [!TIP]
> Don't forget to install the node packages first. They are required to build and serve the website locally on your computer.
>
> ```
> npm install
> npm run start
> ```
>
> To serve the website locally without opening a new tab, use the `--no-open` flag:
>
> ```
> npm run start -- --no-open
> ```



### Deploy Website
A GitHub action is used to update, build, and deploy the website to GitHub Pages.
