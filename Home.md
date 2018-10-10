Welcome to the APEX Web wiki. The purpose of this documentation is to introduce you to your instance of APEX Web and walk you through the basics of how it's intended to be used. 

Visit the setup page to learn how to get started.

# Making changes

The basic anatomy of your repository is as follows. The files that are safe to edit are highlighted in **bold**.

| file | description |
| --- | --- |
📁**local** | **location for local files and config**
📁static | the APEX Web platform files
📁**vendor** | **external dependencies**
📄Web.config | IIS web server configuration
📄favicon.ico | favorites icon
📄**index.html** | **landing page**
📄mitek.html | may be required KYC integration
📄package.json | used to set up the app

When you make changes to your repository, please make sure you merge all changes into your **master** branch. All changes will be deployed from **master**.