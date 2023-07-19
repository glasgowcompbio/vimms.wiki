Welcome to the ViMMS wiki!

Here are some useful notes on how to do things related to ViMMS.

##  1. Website

The ViMMS website (vimms.xyz) is hosted on GitHub Pages for this repo. This can be configured from [here](https://github.com/glasgowcompbio/vimms/settings/pages). The pages themselves are written in markdown which is converted by Jekyll into static HTML pages. This happens automatically whenever the `master` branch is updated. 

The page structure is:
- [README.md](https://github.com/glasgowcompbio/vimms/blob/master/README.md) (main)
- All the markdown files inside the [pages](https://github.com/glasgowcompbio/vimms/tree/master/pages) folder (children).

The main Jekyll config file, which is read by GitHub pages, is [here](https://github.com/glasgowcompbio/vimms/blob/master/_config.yml). You can edit this file to add links, etc.

The website uses this remote theme: [just-the-docs](https://just-the-docs.com/). Please refer to the theme documentation to customise it.

## 2. Domain Name

The domain name [vimms.xyz](https://vimms.xyz) is paid by me (Joe). It's managed by [namecheap](https://www.namecheap.com). It's fairly cheap, only a few pounds per year, so I don't mind paying.

## 3. Continuous Integration

CI happens using GitHub Actions, which can be monitored [here](https://github.com/glasgowcompbio/vimms/actions). Whenever the `master` branch is updated, the `Vimms` workflow is run. This workflow yml file is defined [here](https://github.com/glasgowcompbio/vimms/blob/master/.github/workflows/python-package.yml). As you can see, it sets up a Python 3.9 environment, runs linting using flake8, then run all the unit tests.

## 4. Project Documentation

The project API documentation is hosted at [ReadTheDocs](https://readthedocs.org/projects/vimms) under my login (sorry!). This is set to automatically build whenever the `master` branch is updated. You can monitor the build status from the [Builds](https://readthedocs.org/projects/vimms/builds/) page, and also from the badge on the main repo page. 

## 5. Running ViMMS on the instrument (Thermo Fusion)

This is the tricky bit that I assume other team members are not really familiar. Here are detailed steps of how I usually do it:

1. The first step is to contact Stefan Weidt at Glasgow Polyomics, and ask when the instrument is available. Stefan works closely with us since the start of the project, so he'd know what to do. If Stefan is not available, you might be able to ask for help from Clement Regnault, but he won't be familiar with how we've set things up. But otherwise Ronan could recommend suitable people at Polyomics who could help.

2. Once a suitable time is found, you need to prepare the codes to run. Usually this takes the form of a Jupyter notebook, although I don't see why a normal Python script wouldn't work too.

