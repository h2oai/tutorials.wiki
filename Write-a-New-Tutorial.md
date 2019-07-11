# Write a New Tutorial

## Introduction

The H2O.ai community has provided a format to follow, and a corresponding template to use, when writing tutorials. This ensures that the tutorial is clear, orderly, and that readers are able to follow along smoothly.

## Prerequisites

-  Have experience with Markdown. If you are new to Markdown, visit [Appendix A: New to Markdown](#appendix-a-new-to-markdown)
-  Be familiar with [Contributing Tutorial Udpates](https://github.com/h2oai/tutorials/blob/master/.github/contribute-tutorial-updates.md)

## Outline
- [Create a New Issue](#create-a-new-issue)
- [Creating a New Tutorial](#creating-a-new-tutorial)
- [Naming and Placing Your Tutorial](#naming-and-placing-your-tutorial)
- [Review and Make a Pull Request](#review-and-make-a-pull-request)
- [Appendix A : New to Markdown](#appendix-a-new-to-markdown)

## Create a New Issue
So that the community can provide some feedback, it's a good idea to create a [new issue](https://github.com/h2oai/tutorials/issues) and outline the tutorial you will be working on and what will be covered.

Include the following on your new issue message:

~~~
**Tutorial name**: <Add tutorial name here>
**H2O.ai Product**: <Driverless AI, H2O-3, etc.>
**Link to tutorial**: <Either a H2O.ai link or GitHub link works fine>

### Description of issue:

### Proposed fix (if any):

~~~

## Creating a New Tutorial

As a jumping off point, the community has put together a [tutorial template](https://github.com/h2oai/tutorials/blob/master/Tutorial%20Template/tutorial-template/tutorial-template.md). You can also find it in your forked repository under the directory path /tutorials/templates/tutorial-template.

The template includes stubs and explanations of required sections as well as snippets of common Markdown you can use. Feel free to copy this template and use it as a starting point for your new tutorial.

Your tutorial folder will look like this:
~~~
|-- name-of-your-tutorial/
    |-- name-of-your-tutorial.md
    |-- assets/
        |-- your-images-here.jpg
        |-- your-files-here.txt

~~~

## Naming and Placing your Tutorial
Now that you have a tutorial created, let's correctly name your folder and place it in the right location in the repository.

Your tutorial folder should be all lowercase, with spaces replaced with dashes and no special characters included.

```
Example: A tutorial titled "Automatic Machine Learning with Driverless AI" would have its folder named "automatic-machine-learning-with-driverless-ai"
```

After you name your folder, you'll want to place it in the right location in the repository. Place it in the folder of the product and version for which it was written. For example, if the tutorial was written for DAI version 1.7.0, place it in ```h2oai/tutorials/tree/master/DriverlessAI```.

## Review and Make a Pull Request

Before making a pull request and getting your tutorial merged into the repository, make sure that you satisfy this **contributor checklist**:

- Issue created, outlining the tutorial that you're creating
- All tutorial assets (images, files, etc.) stored in the tutorials' assets folder
- Checked for typos, broken links, missing images in the tutorial
- You've successfully tested the tutorial
- **Github issue referenced** in your pull request

## Appendix A: New to Markdown?

For reference material and getting up to speed with Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)


