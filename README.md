# Project Builder

A simple web page that helps beginners plan a project and get the right prompt for their AI coder at each step.

**[Open Project Builder](https://lakshmang007.github.io/projectbuilder/)**: free, with nothing to install and no account.

<img src="docs/screenshot.png" width="720" alt="Project Builder on the Build step: one question on the left, the ready-made prompt on the right">

## Features

- **Five steps:** Idea, Plan, Build, Share and Change.
- **One question at a time, one green button:** the button always leads to the next thing to do.
- **Ready-made prompts:** the prompt updates as you type. Copy it into any AI coder.
- **One feature at a time:** each feature goes through Build, Test, Fix, Review and Done. It cannot pass until you tick all four tests.
- **Examples to tap:** fill an empty box with one tap, or open a filled-in example project.
- **Undo:** take back a removed feature, a deleted project, a move or a change.
- **Private:** no account. Your projects stay in your browser, and the page never sends them anywhere. GitHub, which hosts the page, logs visitors' IP addresses.

## Quick start

1. Open [Project Builder](https://lakshmang007.github.io/projectbuilder/) on your phone or computer.
2. Answer the questions, press **Copy prompt**, and paste the prompt into your AI coder.
3. Come back and say what happened. The page takes you to the next step.

To look around first, press **See an example project** on the first screen. For a real one, open [`examples/truthlens.json`](examples/truthlens.json) and press **Download raw file** (on a phone: **...**, then **Download**). Then, in Project Builder, open the menu at the top right, choose **Open a backup**, and pick that file. It is the plan for [TruthLens](https://github.com/lakshmang007/truthlens), a real app.

To use it without internet, choose **Code**, then **Download ZIP** on this page, unzip it, and open `index.html` in your browser.

## Keep your work safe

Projects are saved only in the browser you use. Clearing the browser's site data deletes them. Safari on iPhone, iPad and Mac may also delete them if you do not use the page for 7 days, so back up often.

Open the menu at the top right (it says **Menu**, or your project's name once you have started) and choose **Back up** to download a copy, or **Open a backup** to load one on another device.

The website and a downloaded copy do not share projects. Use **Back up** and **Open a backup** to move your work between them.

## The workflow

On the page, step 1 is called Idea, steps 3 to 6 are inside Build, and step 7 is called Share.

<img src="docs/workflow.png" width="640" alt="Workflow: understand, plan, then build, test, fix and review each feature, then release">

## Change it

Everything is in [`index.html`](index.html): plain HTML, CSS and JavaScript, with no libraries or build step. The script has three parts: words and examples, the engine (data, saving, undo and prompts), and the screens. The tap-to-fill examples are in the `EXAMPLES` list. Those for "How will you know it works?" are just below it, in `DONE`, `FRAMES` and `LINES`.

There are no automated tests in this repository. After a change, go through all five steps once, then try Back up and Open a backup.

The website is hosted free on GitHub Pages. It updates by itself a few minutes after a change reaches the `main` branch.

## Licence

[MIT](LICENSE). You can use, change and share it if you keep the copyright notice.
