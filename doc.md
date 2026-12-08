# Zed Attack Proxy : Documentation

## Project Overview

ZAP, also known as Zed Attack Proxy, is an open source cybersecurity tool that is used to identify possible vulnerabilities in web applications. It acts like a proxy between a browser and an application, allowing us to review the request and responses made.

Web applications may have vulnerabilities that may allow the attacker to gain access to the data or abuse the application. ZAP is used to enable people to discover some of these vulnerabilities and then investigate and fix them.

One of the ways ZAP works is by acting as a proxy server between the browser and the website. For instance, when I visit a website via a browser started using ZAP, the browser makes a request to the website, the website makes a response, and ZAP shows me the request and the response.

ZAP is capable of checking for possible security issues and showing the results as an alert. An alert does not necessarily mean that there is a vulnerability; it must be investigated.

ZAP may be used by developers, security testers, and students of cybersecurity to analyze web applications, and is also a cross platform tool, meaning that it can be used on multiple operating systems.

## Repo Structure

Github repo: https://github.com/zaproxy/zaproxy/tree/main

The repository has several folders and files. Some important ones include:

1. https://github.com/zaproxy/zaproxy/tree/main/zap/src/main/java : Main java source code
2. https://github.com/zaproxy/zaproxy/tree/main/docs : Documentation files related to the project
3. https://github.com/zaproxy/zaproxy/blob/main/README.md : Readme markdown file that contains short intro to ZAP and additional links
4. https://github.com/zaproxy/zaproxy/blob/main/BUILDING.md : Instructions for building ZAP from the source code and running tests with it
5. https://github.com/zaproxy/zaproxy/blob/main/CONTRIBUTING.md : Instructions for contributing to project and reporting bugs/issues
6.

## Technologies Used

**Programming language**: Most of the codes in ZAP are coded using the Java language. The Java codes are contained in the zap/src/main/java directory in the main repository.

**Build technology**: ZAP uses Gradle to help developers build the application, manage dependencies, and run tests. Some of the files in relation to Gradle used are build.gradle.kts, gradlew and gradlew.bat files.

**Browser Integration**: ZAP has a Heads Up Display (HUD) add-on that brings some ZAP information and functionality into the browser. It can be enabled while using a browser launched through ZAP to explore a web application.
