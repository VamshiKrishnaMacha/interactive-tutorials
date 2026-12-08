<p align="center"><img src="docs/portfolio-banner.svg" alt="Interactive Programming Tutorials" width="100%"></p>
<p align="center">
  <img alt="Open Source" src="https://img.shields.io/badge/Open%20Source-0f3452?style=for-the-badge">
  <img alt="Python" src="https://img.shields.io/badge/Python-0f3452?style=for-the-badge">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#repository-navigation"><img alt="Browse" src="https://img.shields.io/badge/BROWSE-REPOSITORY-0f766e?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/interactive-tutorials/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

This repository is a fork of [ronreiter/interactive-tutorials](https://github.com/ronreiter/interactive-tutorials). The original authors and contributors retain credit; this presentation update does not imply original ownership or authorship of the upstream platform.

[![Upstream project](https://img.shields.io/badge/VIEW-UPSTREAM-0f766e?style=for-the-badge)](https://github.com/ronreiter/interactive-tutorials) [![Learn Python](https://img.shields.io/badge/LEARN-PYTHON-2563eb?style=for-the-badge)](https://www.learnpython.org)

## From lesson to execution

<p align="center"><img src="graphics/tutorial-storyboard.svg" width="100%" alt="Illustrative Markdown lesson, Flask and IDEOne execution, and learner output"></p>

**Problem:** Reading a programming tutorial is useful, but a learner also needs to experiment with code and inspect its output. **Solution:** the upstream platform combines Markdown lessons, Flask rendering and remote execution via IDEOne. This repository is a fork of [ronreiter/interactive-tutorials](https://github.com/ronreiter/interactive-tutorials); original authors retain credit.

| Layer | Inspect |
|---|---|
| Content | [Tutorials](tutorials/) and [courses metadata](courses.json) |
| Server | [Flask application](main.py) |
| Execution | [IDEOne integration](ideone/) |
| Local runtime | [Docker Compose](docker-compose.yaml), [Makefile](Makefile) |

*The illustration is conceptual; execution availability and upstream dependencies have not been tested.*

---

## Technical case study

<p align="center"><img src="docs/technical-capabilities.svg" width="100%" alt="Interactive Learning Platform technical capabilities"></p>

An architectural reading of the upstream open-source tutorial platform. This fork retains original attribution; the documentation enhancement is not a claim of authorship of its application code.

### Implementation evidence

| Technical layer | Evidence |
|---|---|
| **Content layer** | courses.json, tutorial files and Markdown conversion |
| **Application layer** | Flask routes, templates, language-domain configuration |
| **Execution layer** | IDEOne client submits code and polls for execution results |
| **Development layer** | Docker Compose, Makefile and app.env.example |

### Validation and engineering roadmap

The execution service requires appropriate credentials. Upstream dependencies, security controls, sandbox guarantees and service availability have not been tested here. Contributions should be made with original attribution and reviewed against upstream licensing.

### Technical competencies and search keywords

Open Source, Flask, Python, Markdown, Content Management, Localization, Template Rendering, REST Service Integration, Remote Code Execution Service, Docker Compose, Makefile, Web Application Architecture.

---

## Repository navigation

[courses/](courses/) · [tutorials/](tutorials/) · [markdown/](markdown/) · [templates/](templates/) · [Dockerfile](Dockerfile) · [Makefile](Makefile) · [LICENSE](LICENSE)

<details open><summary><b>Repository map — selected files</b></summary>

```text
├── courses/
├── tutorials/
├── markdown/
├── templates/
├── Dockerfile
├── Makefile
└── LICENSE
```
</details>

**Keywords:** Open Source · Python · Docker · Choose language · Read tutorial · Practice exercise

## Project documentation

Interactive Tutorials
=====================

This is the open source repository for the free interactive tutorial websites:

* [learnpython.org](https://www.learnpython.org)
* [learnjavaonline.org](https://www.learnjavaonline.org)
* [learn-html.org](https://www.learn-html.org)
* [learn-c.org](https://www.learn-c.org)
* [learn-cpp.org](https://www.learn-cpp.org)
* [learn-js.org](https://www.learn-js.org)
* [learn-php.org](https://www.learn-php.org)
* [learnshell.org](https://www.learnshell.org)
* [learncs.org](https://www.learncs.org)
* [learn-perl.org](https://www.learn-perl.org)
* [learnrubyonline.org](https://www.learnrubyonline.org)
* [learn-golang.org](https://www.learn-golang.org)
* [learnrust.org](https://learnrust.org)

Please feel free to contribute your tutorials or exercises by sending a pull request and adding yourself on the list.

To run locally, first create a new file called `app.env` based on `app.env.example`.
(you don't need working credentials to run the website, just to execute code).

### Running with Docker

Execute:

    DEFAULT_DOMAIN=learnpython.org make run

This command will run learnpython.org website by default using Docker Compose.

To run a specific website, run with the DEFAULT_DOMAIN option set, as follows:

    DEFAULT_DOMAIN=learn-js.org make run

By default, the server process will run at http://localhost:5000.

The web server will locally compile and load all Markdown files into memory. The docker needs to be rebuilt upon any change in the Python code or the Markdown code.

### Running without Docker (locally)

To run the development server outside of a Docker, run the following command once: 

    make build-local

And then run:

    DEFAULT_DOMAIN=learn-js.org make run-local
    

### IDEOne Credentials

To make the IDEOne execution API work locally, you must obtain a username and password, 
and add the credentials to a file called app.env.
(TBD: add an option to use the remote version) 

Contributors
============
- superreg
- JBoy Advance
- qwong95
- AddaxSoft
- derco0n
- ...<perhaps you>...

<p>This project is supported by:</p>
<p>
  <a href="https://www.digitalocean.com/">
    <img src="https://opensource.nyc3.cdn.digitaloceanspaces.com/attribution/assets/SVG/DO_Logo_horizontal_blue.svg" width="201px">
  </a>
</p>
