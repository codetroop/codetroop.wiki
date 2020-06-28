# The Agendarr project - technology stack and developer practice

> Read this document carefully if you're going to contribute to the Agendarr project!

Agendarr, the first product being developed by the Codetroop community, is a tool for collaboratively create meeting agendas. The vision is that meetings should be efficient, effective and enjoyable.

The service is online at <https://agendarr.com>.

## User experience of the service
The meeting host goes to the service, and fills out items for the agenda, and shares the link with the other participants of the meeting. They can now add, change, remove and reorder items on the agenda. When they meet up for the meeting (physical or virtual meeting) they use the agenda they have created in advance.

### Future ideas
In the future the service will add features for preparing the meeting with more details, handle security, and support the participants in various ways during and after the actual meeting.

# About Codetroop
Codetroop is the organization developing the Agendarr service. It’s a virtual coder community, creating simple utilities to make life easier for people. When you do an assignment for Codetroop, you will temporarily be added to the Codetroop GitHub Team.

<https://github.com/codetroop>

# Technology stack
The service is built with ReactJS, Redux and Firebase (Firestore). We use [Cypress](https://www.cypress.io/) as framework for testing. We use [Material UI](https://material-ui.com/) as framework for user interface design.

## The complete dependency list from package.json

Updated: `27 June 2020`

`"dependencies":`

    "@atlaskit/css-reset": "^5.0.10",
    "@material-ui/core": "^4.10.0",
    "@material-ui/icons": "^4.9.1",
    "@testing-library/jest-dom": "^5.8.0",
    "@testing-library/react": "^10.0.4",
    "@testing-library/user-event": "^10.3.4",
    "css-reset": "^0.0.1",
    "cuid": "^2.1.1",
    "firebase": "^7.14.5",
    "react": "^16.13.1",
    "react-dom": "^16.13.1",
    "react-redux": "^5.0.7",
    "react-redux-firebase": "^2.0.6",
    "react-router-dom": "^5.2.0",
    "react-scripts": "^3.4.1",
    "react-text-mask": "^5.4.3",
    "redux": "^3.7.2",
    "redux-firestore": "^0.3.2",
    "redux-logger": "^3.0.6",
    "redux-thunk": "^2.2.0",
    "sortablejs": "^1.10.2"

`"devDependencies":`

    "clipboardy": "^2.3.0",
    "cypress": "^4.8.0",
    "eslint": "^6.6.0",
    "eslint-config-airbnb-base": "^14.1.0",
    "eslint-config-prettier": "^6.11.0",
    "eslint-plugin-prettier": "^3.1.3",
    "eslint-plugin-react": "^7.20.0",
    "husky": "^4.2.5",
    "prettier": "2.0.5",
    "pretty-quick": "^2.0.1",
    "redux-devtools-extension": "^2.13.2"

## Editor and code conventions

Updated: `27 June 2020`

`.eslintrc.json:`

    "extends": ["plugin:prettier/recommended"],
    "plugins": ["prettier"],
    "rules": {
      "prettier/prettier": "error"
    },
    "parserOptions": {
      "sourceType": "module",
      "ecmaVersion": 2015
    }

`.editorconfig:`

    # https://editorconfig.org/

    # Using airbnb template:
    # https://github.com/airbnb/javascript/blob/master/.editorconfig

    root = true

    [*]
    indent_style = space
    indent_size = 2
    charset = utf-8
    trim_trailing_whitespace = true
    insert_final_newline = true
    end_of_line = lf
    # editorconfig-tools is unable to ignore longs strings or urls
    max_line_length = off

    [CHANGELOG.md]
    indent_size = false

# Firestore data model

There’s currently two objects stored in Firestore, the meetings and the activities that make up the meeting agenda.

    /meetings/{meeting}
    /meetings/{meeting}/agendaActivities/{activities}

# Code and directory structure

The directory structure is loosely based on the ideas of:
<https://medium.com/@alexmngn/how-to-better-organize-your-react-applications-2fd3ea1920f1>

Current file structure:

    src/scenes/App/index.js
    src/scenes/App/app.js
    src/app/config/config.js
    src/app/common/util/reducerUtil.js
    src/app/common/util/keyCodes.js
    src/app/common/util/durationUtil.js
    src/app/reducers/rootReducer.js
    src/app/store/configureStore.js
    src/index.js
    src/theme.js
    src/components/Footer/index.js
    src/components/Footer/footer.js
    src/components/Meeting/index.js
    src/components/Meeting/meeting.js
    src/components/Agenda/activity.js
    src/components/Agenda/agenda.js
    src/components/Agenda/index.js
    src/components/Header/index.js
    src/components/Header/header.js
    src/serviceWorker.js
    src/services/types.js
    src/services/reducer.js
    src/services/actions.js

# React component tree (DOM)
See picture below for current high-level React component tree.

`Header component above App with logotype and instructions`

![App component tree](/codetroop/codetroop/wiki/images/Agendarr_App_component_tree.png)

`Footer component beneath App with User Feedback Form and copyright notice`

# Development process
We use GitHub and JIRA as the main tools for development. Other tools include: Slack, Figma, Zeplin, and more.

## Source code versioning with GitHub
We use GitHub in a private repository. When you work on the project, you will be added to the Team where you can create development branches for your assignment, and do pull requests against the master. You can’t push directly to the master.

IMPORTANT - follow the rules:

* Create a branch of the master that you work with
* Fetch/Pull regularly (at least daily) to keep your local copy in sync with the repository
* Make commits with one feature/bug-fix per commit
* Write proper commit comments in English, and follow best practice
* Push your work to the branch continuously
* Open pull request to merge with master - code will be reviewed by CODEOWNER

### Commit message practice

This is an excellent article on [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/). 

### The seven rules of a great Git commit message
1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

## Issue management in JIRA

We use the issues and roadmap tracking tool in JIRA for communication.

When you work on the project, you will be added to JIRA where you will find the tickets to work on, with details on functionality. Use JIRA for commenting and asking questions.
