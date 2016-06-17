```
date: 2016-06-08
type: barf
title: Barf 1 - Digits Implementationing
author: @mcburton
```

**DISCLAIMER**: Barfs are *literally* a barfing of ideas onto the page. These are not design documents and they will contradict themselves because they are *thinking through writing*. 

We have been talking about two distinct but intertwined *things*, purposefully I might add, but for the purposes of the technical architecture they need to be very clearly delineated. One of these, the hosting solution, is a very ambitious hosting platform, the other, the publication, is more reasonably scoped.

`http://digits.pub` - This is the name of a publication, called digits, which is the spiritual successor to Stanford LitLab Pamphlets. This is *Pittsburgh Digits*, although the Pittsburgh-ness is not indicated in the URL. It could be, but I like the elegance of `digits.pub`.
`http://digits.hosting` - This is the underlying hosting platform for the digits.pub, this is the spiritual successor to arXive, the thing open to a broader community.

In the first phase of the implementation of the digits-platform, I propose we first focus our energy on `digits.pub.` This will be a content-first effort whereby the underlying architecture is iteratively designed and built to accommodate the needs of the first *N* digits. By focusing on the digits, we can scope the development of the platform (note: I see a difference between the scoping of the development and the broader scope of the platform. The broader platform goals are to be a "hosting solution to all those project that don't fit neatly inside a PDF", but the development process must be staged) in a way that feels do-able.  

So, this means the technical architecture, or at least the generalized components of it, emerges from the technical requirements of the first *N* digits, what we call the *Pittsburgh Digits*. This *content-forward* platform design is rooted in empirical, rather than speculative, needs and also reduces the danger of falling too far into a [Big Design Up Front](https://en.wikipedia.org/wiki/Big_Design_Up_Front) sinkhole. I suppose what I am suggesting is we build and re-build `digits.hostin` as we author/built/publish things on `digits.pub`. This means, we need to think in vastly more detail what `0.digits.pub` is going to look like since the infrastructural trajectory `o.digits.pub` sets us on embodies our [Values in Design](http://d-scholarship.pitt.edu/5886/1/KnobelBowker_CACM201106.pdf)...*Values in Design Up Front* (ViDUF).



## What is a *digit*?

From a purely technical perspective, I see a *Digit* at its most base level as a git repository containing a Dockerfile. The git repository would include all the files--data, code, whatever--necessary for that Digit. The Dockerfile describes the environment needed to run/host/excute the Digit. Digits will need to built on top of a set of pre-configured Docker images, the *base-image*, authors will then design/build/compose their Digits *on top* of the base image. This requirement is pretty significant, we are asking Digits authors to be fluent in the language of Linux system configuration, and that is a tall order for many scholars. One of the ways we can mitigate this requirement is brew up an additional set of Docker images pre-configured to support various general *patterns* a particular Digit might need to build upon. This is similar to what [dhbox](http://dhbox.org/) does, but we'd be more focused on pre-configured publishing platforms rather than computational work environments.

At the very least, a Digit needs to be a web server hosting a resource at the location "/" on port 80. Digits as docker containers need at least one place where they are open to the world. Other ports and endpoints could be made accessible or could they? The option to make additional ports available, beyond say 443, depends upon how Digits are addressed. Does each digit become a sub-domain, or is each digit something living inside of a platform centric URL scheme. This is a significant decision because it affects the direction that the technical architecture and mechanisms of access take. Giving ever Digit its own sub-domain provides more flexibility and makes the platform behave a bit like a hosting provider. If we go with URL schemes, then we are acting a bit more like ArXive.

- base-image: a docker container built on a secure, lightweight linux distribution that is running a small, lightweight HTTP server (most likely NGINX).

### Digits Design Patterns

This is the technical architecture for a few patterns for Digits in order of complexity.

- Single file
- Static Website
- Generated Static Website (with scheduled updates)
- Web Application
- Jupyter Notebooks

#### A PDF (or other type of single file)

The most basic Digit I can envision, and uninspiring, is simply a Digit composed simply as a PDF. Such a Digit would consist of the following components:

- a PDF file containing the content
- a Dockerfile building upon the Digits base image. This docker file would do two things ADD the PDF file and point the base images web-server to automatically serve the PDF.
- a git repository containing the PDF, the Dockerfile, and Digits metadata

This design pattern could serve up any singular file. The main behavior of this Digit would be to simply serve the PDF file when someone visits the container's entry point (via sub-domain or URL scheme). Access might look like `http://0.digits.pub/` or `http://digits.pub/0`

#### A Static Website

Building from the lame PDF example, a Digit as a static website would be composed of HTML documents served by the base image web-server. Such a digit would consist of the following components:

- the HTML files and other media assets like Javascript, CSS, and multimedia files. Might also include a bit of data in CSV or JSON.
- Dockerfile building on the base image. This would ADD all of the files in the repository (except perhaps the metadata file and the Dockerfile itself)
- a git repository containing the HTML & media files, the Dockerfile, and Digits metadata file

#### Generated Static Website

Now we start to get a little interesting. Such a Digit might be built from markdown files and templates at the container build time. The final result might look like the Static Website pattern above, but the source wouldn't be HTML. The build process could happen at container build time or it could be *scheduled* such that the static site is semi-dynamic with periodic updates to the content (any changes would have to be checked into the git repository which should trigger a new container build).

- HTML templates and other assets (javascript, css) as defined by a static site generator like [jekyll](https://jekyllrb.com/) or [Lektor](https://www.getlektor.com/). 
- Markdown and other data files (JSON, CSV, etc) that are the content for the static site.
- Dockerfile building on the base image, with the static site generator libraries installed, and the repository ADDed. 
- A (make) script for building the static website, this script could reach out and download new content (to the repository) and then trigger a new build. If there is a schedule re-build, we need to think about what is the system that triggers the updates. Is it something inside the Docker container or is there something running within the infrastructure to trigger various jobs?

#### Web Application

With the Web Application pattern, the complexity of a Digit increases manyfold. Such a Digit will need to include the configuration for the underlying system, the database and web application framework, figure out deployment, and load the database with any data. The database, if it is a data driven web application, is a bit complicated because I (at present) am not sure about best practices for managing persistent data within a Docker container. We'll need to do some research on the best way to deploy Docker containers in the enterprise, we may need a new component in the infrastructure for persistent data (like Amazon S3 or something). At the very least, the repo should contain:

- Code for the web application (like a Django or Rails app)
- Assets like HTML templates, Javascript, & CSS
- Data, in some format (CSV, JSON, SQL) and a script for loading data into the database at build time
- A Dockerfile, building on the base, that installs the necessary stack for the web application. We might consider maintaining a generic Django or Rails stack so authors can just focus on the code and content and not worry about the deployment.

#### Jupyter Notebook

I use this as an example because it illustrates a particular kind of complexity not brought to light in the patterns discussed above. I'd like to particularly make the Digits platform suitable for "publishing" Jupyter Notebooks, but to do that we need to consider the fact a Notebook can't be run like a regular web application. Notebooks are not designed to be multi-user, that is, every visitor to the site needs to be provisioned their own Notebook instance. This is how [try.jupyter.org](https://try.jupyter.org/) works, when you visit the site it launches a new Jupyter environment running in a container. I envision a similar pattern (using the same underlying technology, [tmpnb](https://github.com/jupyter/tmpnb), to create temporary live notebooks) where someone can launch a live version of the Digit. I don't necessarily see this as the default behavior (although we can discuss this), instead I think the Digit should initially load a static notebook with a button so people can run it live (if they wish). This cuts down on computational expenditures (but also increases confusion). The Git repository would contain:

- Jupyter Notebook files
- Data files
- Static notebook templates & other assets
- A Dockerfile, building on the base, that builds a static notebook (based on the template) and sets up [tmpnb](https://github.com/jupyter/tmpnb) with this notebook in the event someone wants to run the notebook live.



## Docker & Research

- [An introduction to Docker for reproducible research](http://arxiv.org/abs/1410.0846)
- [Using docker for reproducible computational publications](http://melissagymrek.com/science/2014/08/29/docker-reproducible-research.html)

This blog post [why docker is not the answer to reproducible research](https://blog.wearewizards.io/why-docker-is-not-the-answer-to-reproducible-research-and-why-nix-may-be) argues that Docker is a bad choice because many Docker files specify the execution of apt-get when you build the container, over time this creates a different environment. This is a good point, but if we are also maintaining a Docker registry of blessed images this might be less of a problem for us because we are preserving the binary container images...if someone wants to fork the git repository and rebuild an image from the docker file using a different registry then the environment won't be the exact same. The solution here is that any docker images Digits are build `FROM` need to be carefully maintained by us, that is, we need to maintain some base images up to a certain level (operating system, bug/security fixes, etc.). People creating Digits need to build on top of these images, not any arbitrary Linux image. Or do they?

If we accept any arbitrary Docker dependencies, we reduce the base-image container maintenance problem, but we also open ourselves up to security issues or more basically things-will-stop-working problems. I suppose because we are running the infrastructure and the intent isn't that other people will fork and replicate digits on their own that this problem is less of an issue. That said, I don't really want to be stuck running extremely old versions of software in docker containers (especially if we go the sub-domain route). This problem might be a strong argument for designing the Digits-Platform more like ArXiv where individual digits are addressed via the URL rather than sub-domain.

## Architecture

`http://digits.hosting` - Visiting this URL would be like visiting [http://arxiv.org](http://arxiv.org) in that it would be a front page to the entire platform with pointers to the sub-categories.

One thing we need to consider is the categorization scheme, if any. ArXiv has a very [defined set of categories](http://arxiv.org/archive/) and any submission to the platform must fit inside of of these bins. This scheme defines the scope of ArXiv very small and focus on the "hard" sciences (Astrophysics, various High Energy Physics, etc.). *Do we want to specify a such a set of categories? Do we want to set a scope and how do we want to set that scope?*

Another thing to consider is how, in this architecture, we want to support the creation of overlay journals. I am beginning to think we should scope this whole project to focus just on the Pittsburgh digits (and leave the broader goal of an arXiv-like platform to a later phase of the project). Basically, I don't want to bite off more than we can chew and I won't want to promise too ambitious of a platform. The vision we have articulated,

## Platforms

A list 
of technical platforms we might consider incorporating:

- [Docker](https://www.docker.com/) - The container platform and format, but also a suite of other technologies such as the [Registry](https://docs.docker.com/registry/). Note, GitLab can function as a [container registry](https://about.gitlab.com/2016/05/23/gitlab-container-registry/). We should pay attention to the [Open Container Initiative](https://www.opencontainers.org/) because this will probably be mechanisms/group that creates a standardized container format. We should get some archivists/librarians in their [community](https://www.opencontainers.org/community)
- [GitLab](https://about.gitlab.com/) - an open source alternative to GitHub, although looking at the features we might need to run the Enterprise Edition of GitLab which gets pretty involved. I think for the initial deployment we might just use GitHub.
- [Binder](https://github.com/binder-project) - Binder automatically instantiates live Jupyter notebooks from GitHub repositories. While we are proposing a platform that is more open than just Jupyter, I think there are elements and designs we should draw from.
- [Flocker](https://clusterhq.com/flocker/introduction/) - a system for managing persistent storage in Docker containers.
- [git-lfs](https://git-lfs.github.com/) - for managing large data files and assets without bogging down the git repository. This requires running a git-lfs file server. GitLab supports git-lfs.
- [dat](http://dat-data.com/) - "Dat is an open source, decentralized data tool for distributing datasets small and large." I think it works like a package manager for data. Honestly, I'm not sure what the advantage would be beyond git-lfs, but it is worth looking at I suppose.
- [jekyll](https://jekyllrb.com/) - a static site generator, built into github. I really want to push static sites as a mode of publishing, they are low overhead and the long term sustainability is high. Static sites, with or without jekyll play a lot nicer with git repositories than web-application content management platforms like Wordpress.
- [dhbox](http://dhbox.org/) - a pre-configured computational environment for Digital Humanities work.



## Open Questions

**Updates** How can a digit be updated? Updates to the git repository associated with the digit should trigger an update and rebuild of the Docker container. 

**Persistent Data** What about data that needs to live inside databases? These data need some form of persistence. I don't want to be in the business of maintaining databases. Databases can run inside of digit, but given they are running inside docker containers there needs to be some stronger form of persistence. Is Flocker a solution? My feeling is I want persistent data to be serialized into a standard format (CSV or JSON) into the git repository that accompanies the digit. This creates a question about running digits updating their repository which might trigger an rebuild of the Docker container. 

**Provisioning Instances** When someone interacts with a digit, are they interacting with the live digit or just an *instance* of that digit? For example, lets say we put a Jupyter Notebook into the system as a digit. People could visit the static version, but if they wanted to interact with the live version we'd need to instantiate a separate container specifically for each user (this is how [Binder](https://github.com/binder-project) and [tmpnb](https://github.com/jupyter/tmpnb) work operate). We are going to need N arbitrary containers for each digit, depending upon how many users are engaging with that digit (and if the digit is designed for a single user or many users). I think this would be the design of a specific digit, not a pattern for digits overall. We want to keep the general pattern for digits as simple as possible.. Furthermore, we may not need ever digit running live all the time, only when users are interacting with it.

**Maintenance Costs** The ongoing costs, both in terms of time and money, need to be explicitly articulated. The ones I can think of in no particular order are:

- care and feeding of the underlying servers, updating hardware, upgrading and patching the Operating system.
- platform monitoring to keep an eye on traffic and information flow, for security reasons but also for resource usage. If there is a computationally intensive Digit, we need to know that.
- Care and feeding of the Docker base images. If we are going to require digits to be built upon particular base images, there will be an ongoing cost of keeping those images up to date, patched, and configured for the digits-platform.
- Care and feeding of authors. Contributing authors, regardless of how technical they may be, are going to need support learning the particulars of the platform. This might come in the form of technical documentation, but also providing more direct support to authors when they are trying to contribute to the platform.

**technical debt** something we need to keep track of, since we haven't built anything quite or made any hard and fast decisions about the technology stack (although this document certainly expresses some specific opinions). 