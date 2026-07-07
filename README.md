# WSO2 API Manager Documentation

[![slack](https://img.shields.io/badge/slack-wso2--apim-blueviolet)](https://join.slack.com/t/wso2-apim/shared_invite/enQtNzEzMzk5Njc5MzM0LTgwODI3NmQ1MjI0ZDQyMGNmZGI4ZjdkZmI1ZWZmMjNkY2E0NmY3ZmExYjkxYThjNzNkOTU2NWJmYzM4YzZiOWU?)
[![StackOverflow](https://img.shields.io/badge/stackoverflow-wso2am-orange)](https://stackoverflow.com/tags/wso2-am/)
[![Jenkins Build](https://img.shields.io/jenkins/build?jobUrl=https%3A%2F%2Fwso2.org%2Fjenkins%2Fview%2Fdocs%2Fjob%2Fdocs%2Fjob%2Fdocs-apim%2F)](https://wso2.org/jenkins/view/docs/job/docs/job/docs-apim)

---

## Contributing to WSO2 API-M documentation

As an open source project, WSO2 API-M welcomes contributions from the community. To start contributing, read these contribution guidelines for information on how you should go about contributing to our project.

1. Accept the Contributor License Agreement (CLA)

    You need to Accept the Contributor License Agreement (CLA) when prompted by a GitHub email notification after sending your first Pull Request (PR). Subsequent PRs will not require CLA acceptance.

    If the CLA gets changed for some (unlikely) reason, you will be presented with the new CLA text after sending your first PR after the change.

2. Fork this repository, make your changes, and send in a pull request (PR). Make sure you are contributing to the correct branch (for example, if your change is relevant to WSO2 API-M 4.7.0 documentation, you should commit your changes to the 4.7.0 branch).

3. Send multiple pull requests to all the relevant branches.

    If your change is relevant to the latest API-M release, please send your change to the respective latest API-M release branch and the master branch, which is the upcoming API-M release documentation branch, as well.

    For example, if the latest API-M release is 4.7.0, and if your change is relevant to API-M 4.6.0, 4.5.0, 4.4.0, 4.3.0, and 4.2.0, send PRs to the 4.6.0, 4.5.0, 4.4.0, 4.3.0, 4.2.0, and the master branches.

Check the issue tracker for open issues that interest you. We look forward to receiving your contributions.

## Run the project locally

### Step 1 - Install Python 3

To run this project locally, you need Python 3 installed on your machine. You can verify if Python 3 is installed by running:

```shell
$ python3 --version
```
or on Windows:
```shell
$ python --version
```

If you do not have Python 3 installed, download and install it from the [official Python website](https://www.python.org/downloads/).

### Step 2 - Verify Pip

Pip is package manager for Python and is usually installed by default with Python 3. You can verify it and upgrade to the latest version by running:

```shell
$ python3 -m pip install --upgrade pip
```

### Step 3 - Clone and Install dependencies

Follow the steps below to clone the API-M documentation GitHub repository and install the dependencies:

1. Fork the GitHub repository: `https://github.com/wso2/docs-apim.git`
2. Navigate to the directory where you want to clone the repo.
3. Clone the forked repository:
   ```shell
   $ git clone https://github.com/[git-username]/docs-apim.git
   ```
4. Navigate to the language folder of the cloned repository:
   ```shell
   $ cd docs-apim/en/
   ```
5. Install the required packages listed in `requirements.txt`:
   ```shell
   $ pip3 install -r requirements.txt
   ```

### Step 4 - Run MkDocs

1. Run the following command to start the local development server:
   ```shell
   $ python3 -m mkdocs serve
   ```

   > **NOTE:**
   >
   > If you are making changes and want to see them on the fly, you can use the `--dirty` flag to make the server rebuild only the modified files, resulting in much faster reload times:
   > 1. Navigate to the `mkdocs.yml` file.
   > 2. Change the `strict` configuration to `false`:
   >     ```yaml
   >     strict: false
   >     ```
   > 3. Run the server with:
   >     ```shell
   >     $ python3 -m mkdocs serve --dirty
   >     ```

2. Open the following URL in a browser window to view the local site:
   [http://localhost:8000/](http://localhost:8000/)

   *(Note: The page will automatically redirect to the base path defined in the configuration, e.g., `/en/4.7.0/`)*

> **IMPORTANT:**
> Make sure to restore `strict: true` in `mkdocs.yml` before submitting your pull request. 

## License

Licenses this source under the Apache License, Version 2.0 ([LICENSE](LICENSE)), You may not use this file except in compliance with the License.
