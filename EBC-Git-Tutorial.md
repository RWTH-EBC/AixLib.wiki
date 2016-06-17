**This is currently under construction**

# Introduction

This tutorial aims at helping you to get started with version control using Git from an EBC-perspective. If you have suggestions on how to improve this tutorial, please make sure to bring this to our attention using the [issue tracker](https://github.com/RWTH-EBC/AixLib/issues). Don't be shy about this, if something does not become clear in this tutorial, it is likely not your fault, but a usability bug of this tutorial, so the issue tracker is a good place to talk about it. 

The intended audience of this tutorial are students with no prior experience in version control systems, but we hope that it is also helpful for every interested reader. 

# Motivation: Why version control?

There are many good reasons for using version control and we couldn't agree more with Michael Tiller's [What Engineers Need to Know About Version Control](http://blog.xogeny.com/blog/version-control/). We encourage you to take a minute and read that blog post. (Also, we like the image he uses to illustrate the dangers of not using version control.) In case you feel like [tl;dr](https://en.wikipedia.org/wiki/Wikipedia:Too_long;_didn't_read) (which you shouldn't) here is quick summary of the main arguments for using version control:

* **Danger**: You can lose work by computer crashes or accidentally deleting/not saving. Version control helps to prevent that.
* **History**: Especially when writing a thesis or developing code (e.g. in Modelica or Python), many people make safety copies along the way, resulting in file names like `thesis_2016-06-17_v4_corrected_final.docx` (often followed by `thesis_2016-06-17_v4_corrected_final2.docx`...)  or  `HeatingSystem_test-4_-new-control_valid.mo`. Version control helps to prevent that.
* **Collaboration**: When working with others, we often waste time exchanging and adapting different versions of files. Version control provides a strong platform to manage collaboration better.

We hope these reasons are motivation enough to read on and learn how version control can help us to improve our workflows.

# Understanding the concept

Unfortunately, before getting our hands on an example that demonstrates how to use Git for our version control we need to understand the concept of Git's version control system and introduce a few terms in order to make sure we speak the same language when talking about Git.

## The repository

If your computer is running a Windows system, you are used to files being displayed in the explorer. For a local copy of **AixLib**, this may look something like this:


