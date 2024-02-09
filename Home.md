# Welcome to the aegex-components wiki!

## Development
The master branch is currently unused and locked (read-only).

All the current works should merged into dev.

The latest released version (working) is always should merged the into the storybook-deployed, here a github action deploys the StoryBook page to GitHub Pages to the [following url](https://viktorbozzay.github.io/aegex-components/?path=/docs/testcomponent--docs).

Every development task should have a separated branch that pulled out form the dev. THese branch should named like this: feature/####_task_description.
Bugfixes similar to features named regarding to this: bugfix/####_description
We can save the releases also using grouped name: release/VERSION_NUMBER e.g. release/1.0.0
If a release is went in production the branch should made read-only (archived). The bugfixes of every release should pulled from the affected branch and merged onto there and to dev as well.

## Starting the project
You can start the project with:
`npm run dev`
This command starts the StoryBook and SvelteKit as well.

`npm run publish`
Complies the components project and pushes to NPM.

This package you can find on NPM, [here](https://www.npmjs.com/package/aegex-components):