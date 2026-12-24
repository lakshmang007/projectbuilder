# Project Builder

A simple web page that helps beginners plan a project and get the right prompt for their AI coder at each step.

<img src="docs/screenshot.png" width="720" alt="Project Builder on the Build step: one question on the left, the ready-made prompt on the right">

## Features

- **Five steps:** Idea, Plan, Build, Share and Change.
- **One question at a time, one green button:** the button always leads to the next thing to do.
- **Ready-made prompts:** the prompt updates as you type. Copy it into any AI coder.
- **One feature at a time:** each feature goes through Build, Test, Fix, Review and Done. It cannot pass until you tick all four tests.
- **Examples to tap:** fill an empty box with one tap, or open a filled-in example project.
- **Undo:** take back a removed feature, a deleted project, a move or a change.
- **Private:** no account and no server. Your projects stay in your browser.

## Quick start

There is nothing to install.

1. On this page, choose **Code**, then **Download ZIP**, and unzip it.
2. Open `index.html` in your browser.
3. Answer the questions, press **Copy prompt**, and paste the prompt into your AI coder.
4. Come back and say what happened. The page takes you to the next step.

To look around first, press **See an example project** on the first screen. For a real one, open the menu at the top right, choose **Open a backup**, and pick [`examples/truthlens.json`](examples/truthlens.json). It is the plan for [TruthLens](https://github.com/lakshmang007/truthlens), a real app.

## Keep your work safe

Projects are saved only in the browser you use. Clearing the browser's site data deletes them. Open the menu at the top right (it shows your project's name) and choose **Back up** to download a copy, or **Open a backup** to load one on another device.

## The workflow

<img src="docs/workflow.png" width="640" alt="Workflow: understand, plan, then build, test, fix and review each feature, then share">

## Change it

Everything is in [`index.html`](index.html): plain HTML, CSS and JavaScript, with no libraries or build step. The script has three parts: words and examples, the engine (data, saving, undo and prompts), and the screens. The tap-to-fill examples are in the `EXAMPLES` list.

There are no automated tests in this repository. After a change, go through all five steps once, then try Back up and Open a backup.

## Licence

[MIT](LICENSE). You can use, change and share it if you keep the copyright notice.
