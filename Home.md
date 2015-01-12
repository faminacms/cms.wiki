# Welcome to the Famina CMS wiki!

While named as a CMS, Famina is not a Content Management System. It's a Yii2 platform that help developers to build applications with good practices. Yii2 as a framework doesn't consider some issues in the application development process as a framework have to keep the solution open for developers. We create Famina CMS to address those issues (in one way that we see it's good in our projects).

Below are issues (or features) you may found common:

### Quickly initialize a new project
Clearly when starting a new project, having only a pure Yii2 application setup is far from ready.

### Standard implementations for standards features.
As a team with many people or even when you work for yourself among many projects, having standard codes for standard features help maintaining the applications easier.

### Modular application
* Reusable core modules among many projects. Yii2 advanced application template has problem with distributing code for reusable module.
* Extending core features without modifying core code. For your specific application you may need to alter or extend some core features. For example, one e-commerce site may have a different payment process than the common standard payment process.
* Install / Uninstall modules. This is a common scenario with any CMS. When your site is running you may want to turn off some features or you may want to install new module to add new features.

### One code base - multiple websites
* It's good to maintain only one code base for multiple websites where they all share the core code but have their own specific modules for their distinct features
* It's **critical** to have a deployment workflow for your large application where you can see the application works at different stages such as development, testing, staging, live

### Have your application customized by changing parameters
* While they are called parameters, Yii2 use a hard-coded approach for parameter values that you can only change by modifying code. This doesn't work if you want one code base for multiple websites.

### Watching errors on live site
Catch all errors with details that can be used to debug from live site