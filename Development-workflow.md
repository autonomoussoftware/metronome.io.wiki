## Previous state

Previously to the Metronome launch set on June 18th, the website was composed by a set of HTML, CCS file and other resources as images and documents and, most importantly, all interactivity or dynamic content was achieved through JavaScript code and libraries as jQuery and related plugins.

Using this architecture, development of the website is straightforward. Changes are applied to the source files, and if served locally with any development web server, the results can be immediately seen, tested, iterated until the desire result is achieved.

But given the requirement for launch time was to provide the users/visitors with more advanced and complex interactions like being able to see auction status in realtime or to be able to participate in the auctions to buy tokens in-browser, this architecture was not adequate.

The complexities of the new interactions would have lead to long development times, high risk of logic errors, a highly complex JavaScript codebase, hard to read, understand, debug and update as new features or changes are required.

## Current website architecture 

The new website was built with those requirements in mind so the base architecture had to be changed, more advanced UI libraries had to be used to lower the development complexity and time, while reducing the risk of bugs in the rendering logic at the same time.

The website is now built on top of state-of-the-art libraries such as:

- React: to compose the UI dynamically, integrating complex JavaScript logic with fully reusable components.

- Redux: to manage the underlying data, auction state, rates, data for charts, user input.

- Socket.IO: to get realtime information from data services.ç

- Web3.js: to interact with Ethereum wallets and Ethereum nodes, get network information and send transactions.

- Webpack: to process all source files and generate bundles ready to be deployed to the target web servers.

The addition of all this libraries alters significantly the development workflow as additional tools, steps and knowledge is required to address almost any change from now on.

## Repository structure

On the previous architecture, the repository was a mirror of what had to be deployed to the web server. Under the new structure, all that structure was moved to the “public” folder.

The most important files and folders of the new structure are:

- public: It contains all the HTML, CSS, images, documents previously located in the root. Mostly all the static (non-dynamic, non-interactive) content of the website goes here.

- src: It contains all the JavaScript code, images, styles, components involved in the dynamic sections of the website such as the auction status card, auction buy drawer, auction dashboard.

- lib, node_modules, patches and root files: All those are needed to support the new architecture and its tools.

- README.md: It documents basic information related to this development workflow.

## Configuration management

In addition to the architecture changes, configuration management had to be altered too to allow different teams to work on the website. Instead of having only a single repository branch where all changes land after development, properly isolation of the development activities had to be set in place through the use of different branches:

- master: This branch is a replica of what is currently on production. No changes should be performed on this branch other than the final set intended to be deployed to the production servers. This branch is full responsibility of the configuration manager.

- staging: This branch is a replica of what is in the pre-produciton web server. It is used mainly to test, validate and approve any changes before being promoted to the production serves by merging the changes to the master branch. This branch is also full responsibility of the configuration manager.

- development branches: All development work has to be done in their own branches, that have to be based on the staging branch. Once the development is done, those changes shall be requested to be merged into staging by opening corresponding PRs.

## Development environment setup

On top of cloning the repository, Node.JS LTS is required and shall be installed.

The use of specialized text editors such as Visual Studio Code or Atom Editor is highly recommended. Those text editor have a very useful set of plugins that aid in the development and reduce the possibilities of bugs by detecting many errors before the code even is deployed to any web server for testing.

Development libraries and tools are automatically installed by executing the command “npm install” in the root of the repository.

Current development workflow is only set up for Linux or macOS. No Windows support is included but could be added if absolutely required.

## Developing new features or updates

In order to develop new features for the site, the following steps are recommended:

- Sync the repository with latest commit on the “staging” branch.

- Open/checkout a new working branch to isolate the changes form any other development task.

- Run “npm start” to open a development web server and open the website in the default developer’s browser.

- Develop the required features or updates. The development web server shall automatically notify the browser to reload to incorporate the latest changes. In the rare case the auto-reload does not trigger, the developer can manually reload the page. It is advised to turn off the browser’s cache.

- Commit the changes to the development branch and open a PR.

## Testing & deployment

The development tools allow the creation of a production (non-development) version of the website by compiling all the HTML, CSS, JavaScript files and resources. This compiled version of the site is created by running “npm run build” and the results will be placed in the “build” directory.

The “build” directory contents are ready to be deployed to any testing/production web servers. This directory shall not be checked into the repository as is not source but derived code from the actual sources.

## Important considerations

The HTML files under “public” folder were slightly altered from their original versions. i.e. special tags where the interactive content is injected in realtime. Following is a summary of the changes that shall not be altered:

- Google Tag Manager script was added to the HEAD tag. This enables realtime analytics collection.

- An “Auction” menu item with an “id="auctions-menu-item"” attribute was added. It is dynamically shown based on the auctions status.

- A special DIV with “id="root"” attribute. All interactive/dynamic content of the page managed by React will be placed inside.

- The use of jQuery is now discouraged as might interfere with React.

- There are additional style files at “src/css” and resources at “src/img”. Updates to styles and resources in the “public” folder could also interfere with the former.

- The site defaults to the production services (*.metronome.io) and to the main Ethereum network. If other setup is desired such as using testing services or the Ropsten network, a “.env.local” file shall be created in the root folder with overwrites prior to launching the development server or building the site.