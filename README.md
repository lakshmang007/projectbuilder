# Project Builder

A simple web page that helps beginners plan a project and get the right prompt for their AI coder at each step.

<img src="docs/screenshot.png" width="560" alt="Project Builder on the Build step, showing one feature with its tests ticked">

## Features

- **Five steps:** Idea, Plan, Build, Release and Change.
- **Ready-made prompts:** the prompt updates as you type. Copy it into any AI coder.
- **One feature at a time:** each feature goes through Build, Test, Fix, Review and Saved. It cannot pass until you tick all four tests.
- **Examples to tap:** fill an empty box with one click.
- **Safe changes:** a change sends the features you pick back to Build, and asks you to agree to the plan again.
- **Private:** no account and no server. Your projects stay in your browser.

## Quick start

There is nothing to install.

1. On this page, choose **Code**, then **Download ZIP**, and unzip it.
2. Open `index.html` in your browser.
3. Fill in the Idea step, then press **Copy prompt** and paste it into your AI coder.

To see a filled-in project, choose **More**, then **Restore**, and pick [`examples/truthlens.json`](examples/truthlens.json). It is the plan for [TruthLens](https://github.com/lakshmang007/truthlens), a real app.

## Keep your work safe

Projects are saved only in the browser you use. Clearing the browser's site data deletes them. Choose **More**, then **Back up**, to download a copy, and **Restore** to load it on another device.

## The workflow

<img src="docs/workflow.png" width="640" alt="Workflow: understand, plan, then build, test, fix and review each feature, then release">

## Change it

Everything is in [`index.html`](index.html): plain HTML, CSS and JavaScript, with no libraries or build step. The tap-to-fill examples are in the `EXAMPLES` list near the top of the script.

There are no automated tests yet. After a change, go through all five steps once, then try Back up and Restore.

## Licence

[MIT](LICENSE). You can use, change and share it if you keep the copyright notice.
