```
date: 2016-07-14
type: barf
title: barf 4 - enumerating components as Docker images
author: @mcburton
```

In a meeting/working session with Dan and Matt we sketched out the architecture of Digits and broke it into a series of component parts. Each of these components (or baseline components) is represented as a Docker image.

* `digits-proxy` - This image would be the public facing proxy server for the Digits Platform. It will run on port 80 of the bare metal server and serve as a pass-through proxy server to all of the other components in the platform. 
* `digits.hosting` - This image would serve the http://digits.hosting website and digits index. The hosting web application would list all of the digits in the platform and serve up metadata about them. This may end up needing to be more than one image if consider that this component will manage the GitLab instance and the Docker Repository.
* `digits.pub` - This image would serve http://digits.pub website and platform for listing all the currently published "dot pubs" (a subdomain/overlay journal). This platform would include machinery for creating a new "dot-pub."
* `dot-pub-base` - This is a base image for a "dot pub", running the "dot-pub" publishing and management application. Base image makes it easy to copy and modify so people can easily create their own "dot-pubs." Also includes tools for curating a "dot-pub" and adding digits from `digits.hosting` to the "dot-pub".
* `pgh.digits.pub` - This would be the first "dot-pub" image we build from the `dot-pub-base` image, this would be the website for the Pittsburgh Digits collection/journal/publication. 
* `digit-base` - This is the base image for a Digit. Anyone building a new digit would build on-top of this base image. To keep file-sizes down we should focus on one of the new [minimalist OSes](https://blog.docker.com/2015/02/the-new-minimalist-operating-systems/) to keep Digits focused. Update: I think we should go with [Alpine Linux](https://www.alpinelinux.org/) for the Digits to keep the images really small. 
* `digit-templates` - This would be a set of images, built on `digits-base` that are templates for Digits that don't need a ton of customization (such as a static site or jupyter notebook). 
* `pgh-digit-0` - This is the first digit, the PGH Digits manifesto. Built on top of `digits-base` and possible one of the templates. 

This architecture might be needlessly complicated. There are a lot of pieces and parts as well as some fairly redundant functionality (for example, `digits.pub` and `pgh.digits.pub` may just be webservers). One of the rationals for breaking up the entire system into these discrete components, as Docker images, is to make the system as *document oriented* as possible. My vision is the entire system can be described as a set of `Dockerfiles` (and `docker-compose.yml`s) which can be documented, versioned, and preserved. This document orientation stems from some of the thoughts I had in [[barf 3]] about dealing with the stewardship. Additionally, the relentless dockerization of the platform makes it easier to move.

[[architecture.png]]
  