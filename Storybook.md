# Storybook

Storybook is a tool for viewing and developing UI components in isolation. It's useful for previewing component states, styling, and behavior without running the full application.

## Running Storybook Locally

1. Open your terminal and navigate to the `client` directory:
   `cd client`
2. Install dependencies (if not already installed): 
   `npm install`
3.  Start Storybook:
    `npm run storybook`
4. Open [ http://localhost:6006]( http://localhost:6006)/ in your browser.

Storybook will launch and show a list of available components and their stories (examples of different states and uses).

### Tips
New components should have a `.stories.jsx` file in the same folder

Stories should represent real use cases (different props, states, styles)

Storybook will automatically reload when files are updated


